**Dates:** Nov–Dec 2026

The first step of this rewrite was turning an empty repository into a deployable Go service: one static binary that
serves an embedded frontend and a JSON API, ships as a ~3.4 MB distroless image,
runs on a 512 MB Fly machine with a persistent volume, and is guarded by CI on
every pull request.

This page records **what shipped**, the **decisions behind it**, and **why** —
including the trade-offs we consciously accepted.

---

## Goal

> A deployable Go skeleton with the cross-cutting pieces every later epic relies on.

This section is the foundation the rest of the project builds on: configuration, HTTP server,
middleware, an error contract, static-asset serving, packaging, deployment, and CI.

---

## What shipped

| Story | What it delivered | Size |
|---|---|---|
| **E1.1** | Go module, `cmd/`/`internal/`/`web/` layout, Makefile (`run`, `test`, `lint`, `generate`) | S |
| **E1.2** | Environment-driven config with validation (`HOST`, `PORT`) | S |
| **E1.3** | HTTP server with read/header/write/idle timeouts, graceful shutdown on SIGINT/SIGTERM, `GET /api/health` | S |
| **E1.4** | Middleware: request ID, structured access log, panic recovery, body limit, security headers, cross-origin protection | M |
| **E1.5** | JSON helpers, one `{"error":{"code","message"}}` envelope, strict request decoding | S |
| **E1.6** | Embedded frontend, runtime content hashing, `immutable` asset caching / `no-cache` HTML | S |
| **E1.7** | Multi-stage distroless Dockerfile, `fly.toml` with a volume and 512 MB shared-cpu machine | S |
| **E1.8** | PR CI: `go vet`, race tests, `golangci-lint`, `govulncheck`, build | S |

---

## Layout

```
cmd/server/main.go        wiring, config, graceful shutdown
internal/
  config/                 env parsing + validation
  httpx/                  middleware, JSON/error helpers, static handler
  webassets/              asset manifest + reference rewriting
web/                      embedded frontend (HTML, CSS, JS, partials, mock)
Dockerfile                multi-stage build → distroless
fly.toml                  app, VM, volume, health check
.dockerignore             small build context
.github/workflows/ci.yml  pull-request CI
```

### Request path

```
CrossOriginProtection          ← rejects unsafe cross-origin requests
  └─ SecurityHeaders           ← nosniff, frame/CSP, referrer, permissions, HSTS
       └─ RequestID            ← generate/forward X-Request-ID, add to context
            └─ AccessLog       ← one slog line per request
                 └─ MaxBodySize (1 MB)
                      └─ Recovery
                           └─ ServeMux
                                ├─ GET /api/health
                                ├─ GET /api/ping
                                ├─ /api/            (JSON 404)
                                └─ /                (static: manifest, rewrite, cache)
```

---

## Design decisions

### 1. Standard library first, no framework

**Decision.** `net/http` with Go 1.22+ method patterns, `log/slog`, `embed`,
`html/template`, `crypto/sha256`. No router, ORM, or HTTP framework.

**Why.** The project's stated principle is a dependency only when it removes real
work. The stdlib now covers routing, JSON, logging, embedding and CSRF-ish
cross-origin checks, so a framework would add weight without removing a task. It
also keeps the binary small and the build dependency-free — which directly serves
the "under 30 MB image / one binary" goal.

**Trade-off.** We hand-roll a few things a framework would give for free (strict
decoding, cache policy, asset hashing). Each is small and well-tested.

### 2. Configuration from the environment

**Decision.** `internal/config.Load` reads `HOST` (default `0.0.0.0`) and `PORT`
(default `8080`, validated 1–65535) via `os.LookupEnv`, collecting all problems
into one error. Empty/whitespace values fall back to defaults.

**Why.** Twelve-factor style: the same image runs locally and in production. Fly
supplies `[env]` and secrets at runtime; nothing is baked into the image. Invalid
config stops startup with a clear message rather than failing later.

`SESSION_SECRET`, `OPENROUTER_BASE_URL` and `OPENROUTER_API_KEY` are staged in
`.env.example` but not read yet — they arrive with E3 and E5.

### 3. Timeouts and graceful shutdown

**Decision.** `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout` and `IdleTimeout`
are set on `http.Server`. `signal.NotifyContext` listens for SIGINT/SIGTERM; the
server calls `Shutdown` with a 15 s deadline, then force-closes.

**Why.** An unbounded server is a slowloris target, and Fly sends signals during
deploys and idle stops. Draining in-flight requests avoids truncated responses.
`fly.toml` allows 20 s (`kill_timeout`) so the 15 s drain always fits.

### 4. Middleware order

**Decision.** The chain is composed deliberately (see the request path above):
cross-origin outermost, then security headers, request ID, access log, body limit,
and recovery closest to the handlers.

**Why.**

- **Cross-origin outermost** rejects cross-site state-changing requests before any
  other work.
- **Security headers early** so normal responses carry them.
- **Request ID before logging and handlers** so every log line and handler can
  correlate.
- **Access log outside body-limit and recovery** so `413`s and recovered `500`s are
  still logged.
- **Body limit before handlers** so oversized bodies are cut before allocation.
- **Recovery innermost** converts a handler panic into a `500` envelope and keeps
  the process serving; the outer access log records the status.

**Known nuance.** Cross-origin rejections are produced *outside* the
security-header middleware, so those `403`s do not carry the security headers.
This is minor (they are empty rejections) but worth knowing.

### 5. One error envelope and one strict decoder (E1.5)

**Decision.** Every API error is an `*APIError` (`Code`, `Message`) rendered by a
single `writeError(w, *APIError)` as:

```json
{"error":{"code":"bad_request","message":"..."}}
```

Codes are a stable set (`bad_request`, `not_found`, `too_large`, `internal`) and
map to HTTP status in **one** table. Unmapped or nil errors fail closed to
`internal`. Requests are decoded with `DisallowUnknownFields`, a trailing-data
check, and typed error mapping (`*json.SyntaxError`, `*json.UnmarshalTypeError`,
`*http.MaxBytesError`, `io.EOF`).

**Why.** Security finding #13 in `GO_REWRITE.md` was that the old server returned
`err.message` and raw AI output, and logged whole documents. A single envelope
with a fixed code catalog and a renderer that never reads `err.Error()` makes
leaking an internal string structurally hard. Strict decoding rejects typo'd
fields instead of silently ignoring them.

**Refinement from the tracker.** The tracker first sketched
`writeError(w, status, code, message)`. We changed it to `writeError(w, *APIError)`
with the status derived from the code, so the status and code cannot drift apart.
Likewise the internal-error helper logs the real error server-side and returns a
generic message.

**Trade-off.** Codes must be granular (one status per code). Adding a code means
adding a table entry; a test asserts every code has a status.

### 6. JSON writing fails closed (E1.5)

**Decision.** `writeJSON` marshals **before** writing the status. If marshalling
fails it logs via `slog` and emits a `500` internal envelope. Encode/write errors
are logged, not printed with `log.Printf`.

**Why.** `json.Encoder.Encode` writes directly to the response, so a mid-stream
failure leaves a truncated body under an already-committed `200`. Marshalling
first lets us choose the status after knowing the payload is valid.

### 7. Embedded frontend with runtime content hashing (E1.6)

This is the most opinionated piece of E1.

**Decision.** `web/` is embedded with `//go:embed` and served from the binary. At
startup the server builds an **asset manifest**:

- root `*.html` files are **pages**;
- everything else (`css/`, `js/`, `assets/`, `partials/`, `mock/`) is an **asset**;
- a single SHA-256 **build hash** over the sorted, length-prefixed asset contents
  is inserted before each asset's extension (`base.css` → `base.<hash>.css`);
- HTML `href`/`src` and JS `import`/`fetch("/...")` references are rewritten at
  serve time to the hashed URLs.

Cache policy:

- **pages**: `Cache-Control: no-cache` + content `ETag` (so revalidation can `304`);
- **hashed assets**: `public, max-age=31536000, immutable`;
- **unhashed asset URLs**: `no-cache` (their URL does not change with content);
- **unknown paths**: the `404.html` page, `no-cache`.

**Why.** The frontend is plain HTML/CSS/JS with **no bundler**. We wanted the
performance win of immutable caching without adding a build step or letting users
get stale CSS/JS after a deploy. Content-hashed URLs change whenever content
changes, which is exactly what makes `immutable` safe; `no-cache` HTML always
revalidates and points at the current hashes.

**Why runtime hashing (decided in E1.6).** The alternatives were a `go generate`
fingerprinting step or shipping a bundler. Runtime hashing keeps the source tree
clean, the dev loop unchanged (edit file, restart), and the deploy a single binary.
It also fits the "standard library first / one deploy" principles.

**Why one shared hash.** The JS modules import one another
(`./state.js`, `../format.js`), so per-file hashing would be circular: an
importer's bytes change when a dependency's hash changes, which requires hashing
rewritten content in topological order. A shared build hash is order-independent
and cannot go stale. It is coarser — any asset change renames every asset — but at
~208 KB that is irrelevant.

**Trade-offs.** Sharing one hash means all-or-nothing cache invalidation. The
rewriter is regex-based (HTML attribute values, JS string literals) rather than a
full parser; it is deliberately conservative — only references that resolve to a
known asset in the manifest are changed, so pages, external URLs and `#` anchors
pass through untouched.

### 8. Distroless image and Fly deployment (E1.7)

**Decision.** A two-stage Dockerfile builds a `CGO_ENABLED=0` static binary in
`golang:1.27` and copies it into `gcr.io/distroless/static-debian12`. The runtime
image has no shell or package manager but does include CA certificates (needed
later for outbound HTTPS to the LLM and SMTP). `ENTRYPOINT ["/server"]` runs the
binary as PID 1, so signals reach our `signal.NotifyContext` directly.

**Result.** The image is **3.4 MB compressed** — far under the 30 MB target.

**Fly config.** `shared-cpu-1x` with `512mb`, a `[[mounts]]` volume at `/data`,
`internal_port = 8080`, `force_https`, a `/api/health` check, `kill_signal =
"SIGTERM"` and `kill_timeout = "20s"`. `auto_stop_machines = "stop"` with
`min_machines_running = 0` lets the single machine sleep when idle.

**Why a single machine.** SQLite plus a Fly volume is single-attach: only one
machine can own the volume. That is why the app must not scale out.

**Why root in the image.** Distroless `:nonroot` cannot write a Fly volume (mounted
root-owned), and distroless has no shell to `chown`. Running as root makes `/data`
writable out of the box. `:nonroot` is the documented hardening follow-up once
volume ownership is handled.

**Why the DB path is an env var.** `DATABASE_PATH=/data/resumetitan.db` is inert
today; E2 will open SQLite there. Putting it on the volume is what makes the DB
survive machine stop/restart/redeploy.

**Secrets.** Non-secret config lives in `[env]`; sensitive values go through
`fly secrets set` / `make secrets`, never `fly.toml`. `make secrets` reads `.env`,
drops `HOST`/`PORT` (those are `[env]`), skips empty values and comments, and
imports the rest with `fly secrets import --stage`. Apply with
`fly secrets deploy` (or the next `fly deploy`).

### 9. CI on pull requests (E1.8)

**Decision.** `.github/workflows/ci.yml` runs four parallel jobs on every PR:
`go vet` + `go test -race`, `golangci-lint`, `govulncheck`, and `make build`.

**Why.** "Prove the security fixes hold and keep them holding" (E15) starts here:
every change is vetted, tested, linted, vulnerability-scanned and built before it
can merge. Running the jobs in parallel keeps feedback fast.

**Details.** `go-version-file: go.mod` pins the Go toolchain to the module.
`golangci-lint` is pinned to **v2.15.0** to match the local binary, installed via
the official `install.sh`. `govulncheck` goes through `make vulncheck` so local and
CI cannot drift.

**Outside the YAML.** "A failing check blocks merge" requires branch protection in
GitHub settings requiring those four checks. The workflow alone does not block
anything.

---

## Trade-offs and known gaps

- **Shared asset hash** gives coarse invalidation (see §7). Per-file hashing would
  need topological JS rewriting.
- **Image runs as root** for volume writability; `:nonroot` needs an ownership
  plan.
- **`.env` is not auto-loaded** by the app or `make run`; source it locally
  (`set -a; source .env; set +a`). The README documents this.
- **Health is liveness only.** `/api/health` returns `{"ok":true}`; the
  "DB reachable" readiness check depends on E2.
- **`GET /api/ping` writes no body** — it is a logging demo, not a real endpoint.
- **`govulncheck@latest`** in `make vulncheck` tracks the latest tool/DB. That is
  desirable for scanning but not byte-reproducible; pin it if that matters.
- **Branch protection** is a repo setting, not code.

---

## How it was verified

- **Unit tests** with `httptest` and `fstest.MapFS` (no disk access), all under
  `-race`. The E1.5 error/decode helpers and the E1.6 manifest/rewriter reach
  ~100% coverage; package totals sit in the 90s.
- **Leak tests** assert that panic paths, internal errors and unmapped codes never
  put Go error strings or stack traces in a response body.
- **Live smoke test** of the real binary: `/` returned `200` with `no-cache` and
  hashed references; the hashed CSS returned `200` with
  `public, max-age=31536000, immutable`; `/missing` returned a `no-cache` HTML
  `404`.
- **Real-embed smoke test** builds the manifest from the actual `web.Files`, so
  `main` cannot fail at startup for a wiring reason.
- **Image** built and deployed to Fly at **3.4 MB compressed**.
- **`govulncheck`**: "No vulnerabilities found."

---

## How later epics build on this foundation

- **E2 (Database)** opens SQLite at `/data/resumetitan.db` on the attached volume
  and adds the migration runner, owner-checked queries, and backups.
- **E3 (Auth)** uses the error envelope, `SameSite=Lax` `__Host-session` cookies
  (the other half of the CSRF story whose server half is E1.4.6), and the
  environment/secret plumbing.
- **E4/E8/E9** rely on the `not_found` code for cross-user access, so a missing and
  a not-owned resource are indistinguishable.
- **E5** benefits from the CA certificates in the distroless image and the
  `llm.Client` seam.
- **E14** builds on the structured `slog` access log and request IDs.
- **E15** extends the test and CI foundation established here.

---

## References

- Key files: `cmd/server/main.go`, `internal/config/env.go`,
  `internal/httpx/{middleware,json,decode,errors,static}.go`,
  `internal/webassets/{manifest,rewrite}.go`, `web/embed.go`, `Dockerfile`,
  `fly.toml`, `.github/workflows/ci.yml`, `Makefile`.