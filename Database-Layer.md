# Database: SQLite layer

**Status:** Complete
**Scope:** `internal/db`, `internal/config`, `internal/httpx` (health), `cmd/server` wiring
**Replaces:** MongoDB/Mongoose from the legacy Node server

---

## 1. Summary

This wiki introduces the persistence layer every later epic builds on: a single
SQLite file, opened with sane concurrency settings, migrated from embedded SQL
files, queried through type-safe generated Go, and snapshotted for recovery.

The organising principle is the epic goal — **a layer where forgetting an owner
check is hard**. Ownership is enforced three ways: by the query shape, by a lint
that fails CI when a user-owned query isn't scoped, and by tests that exercise
cross-user reads.

Nothing in this epic runs against a network service. It replaces MongoDB with
one file on the Fly volume.

---

## 2. Acceptance criteria

| ID | Story | Acceptance criteria |
| --- | --- | --- |
| E2.1 | Open SQLite with WAL, `busy_timeout`, `foreign_keys`; one writer connection, a reader pool | A concurrent read/write test runs without `SQLITE_BUSY` errors |
| E2.2 | Migration runner over embedded `.sql` files, run at startup; initial schema | Fresh and already-migrated databases both start cleanly |
| E2.3 | sqlc setup; every query on a user-owned table takes `user_id` | A CI check fails if a query on an owned table lacks `user_id` |
| E2.4 | Backups via `VACUUM INTO` | A documented restore has been run once successfully |
| E2.5 | Test helper that gives each test a fresh migrated database | Tests run in parallel without sharing state |

All five are implemented and covered by tests.

---

## 3. Design decisions

These were settled before implementation. Each had a plausible alternative.

| Decision | Choice | Why | Rejected alternative |
| --- | --- | --- | --- |
| Primary key type | `INTEGER PRIMARY KEY` | Matches the schema sketch, cheap foreign keys, fast indexes. Enumeration is harmless because every owned query is user-scoped. | Random string IDs (ULID/UUID): hides row counts, but larger indexes, a generation step, and divergence from the spec. |
| Initial schema scope | Foundation + resumes: `users`, `sessions`, `email_tokens`, `usage`, `resumes` | Locks the relationships the auth and resume epics need. Cover letters/interviews are deferred so their columns aren't guessed before E8/E9. | Full sketch now (would guess future columns); auth tables only (would leave too little to exercise the query layer). |
| Migration tooling | Hand-rolled `embed.FS` runner | ~150 lines, no dependency, full control of the bookkeeping table. Fits "standard library first". | `goose`: battle-tested, but a new external binary and its own conventions. |
| Query layer | sqlc, generated code committed | Compile-time query safety from plain SQL. Committing the output means builds and CI need no sqlc binary — only regenerating does. | Generate in CI (cleaner repo, more CI); hand-written `database/sql` (no generator, more boilerplate). |
| Owner-check enforcement | CI lint + convention | Catches the common mistake with no runtime cost or abstraction over sqlc. | A typed repository wrapper that structurally requires `userID`; or both. |
| Backup mechanism | `VACUUM INTO` snapshots | In-process, no sidecar, no bucket credentials; trivially restorable. | Litestream continuous streaming (better RPO, but a new process, bucket and credentials) — deferred to E14 if wanted. |
| Offsite copy | Deferred to E14 | Snapshots land on the volume now; a separate scheduled job pulls them off. Avoids a heavy S3 dependency before the ops epic. | Upload to S3/Tigris from the app now. |
| Backup schedule | Once at startup | Fly's `auto_stop_machines` starts the machine on demand, so each generation gets a fresh snapshot without a long-running timer. | Startup + 24h ticker; Fly scheduled cron machine. |
| Backup failure policy | Log and continue | Serving and health never depend on a backup succeeding. | Fail startup on first backup failure (a backup problem would take the app down). |

---

## 4. Files added or changed

```
sqlc.yaml                              sqlc config (engine, schema, queries, output)
go.mod / go.sum                        first dependency: modernc.org/sqlite v1.64.0

cmd/server/main.go                     open + migrate + backup at startup, close on shutdown,
                                       health now pings the DB

internal/config/env.go                 DATABASE_PATH, BACKUP_DIR, BACKUP_KEEP
internal/config/env_test.go            table cases for the new variables

internal/db/db.go                      Open/Close/Ping, pragmas, writer+reader pools
internal/db/migrate.go                 embed.FS migration runner
internal/db/migrations/0001_initial.sql initial schema
internal/db/queries.go                 ReaderQueries()/WriterQueries() accessors
internal/db/backup.go                  VACUUM INTO snapshot + retention
internal/db/db_test.go                 pragmas, idempotency, FK cascade, concurrency
internal/db/queries_test.go            sqlc round trip + cross-user miss
internal/db/backup_test.go             snapshot, prune, restore
internal/db/querylint_test.go          the ownership lint (runs as a test)
internal/db/dbtest/dbtest.go           fresh migrated DB per test
internal/db/queries/users.sql          SQL sources
internal/db/queries/sessions.sql
internal/db/queries/resumes.sql
internal/db/sqlcgen/*.go               generated (committed)

internal/httpx/health.go               HealthHandler(Pinger)
internal/httpx/health_test.go          ok + unreachable cases

Makefile                               lint-sql target, lint depends on it, generate runs sqlc
.github/workflows/ci.yml               explicit `make lint-sql` step
README.md                              DATABASE_PATH/BACKUP_* docs, migration + backup runbook
```

---

## 5. Connection model — `internal/db/db.go`

### 5.1 Two pools, one file

SQLite serialises writers. Rather than fight that, the handle exposes two
`*sql.DB` pools over the same file:

```go
type DB struct {
	writer *sql.DB // MaxOpenConns(1)
	reader *sql.DB // MaxOpenConns(4)
	path   string
}
```

In WAL mode readers don't block the writer and vice-versa, so the reader pool
can serve concurrent requests while a write is in flight. The single writer
connection means writes queue inside `database/sql` rather than racing at the
SQLite level.

### 5.2 Pragmas applied on every connection

The DSN carries the pragmas as `_pragma` parameters, so each new connection in
both pools picks them up:

```go
func dsn(path string) string {
	q := url.Values{}
	q.Add("_pragma", "busy_timeout(5000)")
	q.Add("_pragma", "journal_mode(WAL)")
	q.Add("_pragma", "foreign_keys(ON)")
	q.Add("_pragma", "synchronous(NORMAL)")
	return "file:" + path + "?" + q.Encode()
}
```

- **`journal_mode(WAL)`** — concurrent readers during a write.
- **`busy_timeout(5000)`** — wait up to 5 s for a lock instead of returning
  `SQLITE_BUSY` immediately.
- **`foreign_keys(ON)`** — off by default per connection in SQLite; we rely on
  `ON DELETE CASCADE`.
- **`synchronous(NORMAL)`** — safe with WAL and much faster than `FULL`;
  durability trade-off is acceptable because backups exist (E2.4).

### 5.3 Pragmas are verified, not assumed

A silent failure to apply a pragma would be a latent bug, so `checkPragmas`
reads them back after opening and refuses to start if WAL or foreign keys
aren't in force:

```go
if journalMode != "wal" { return fmt.Errorf("journal_mode = %q, want wal", journalMode) }
if foreignKeys != 1    { return fmt.Errorf("foreign_keys = %d, want 1", foreignKeys) }
```

### 5.4 Directory creation, ping, lifecycle

`Open` creates the parent directory (`os.MkdirAll`), since Fly mounts an empty
volume and the app must be able to create `/data/resumetitan.db`. `Ping`
bounds the health check with a 2 s timeout. `Close` closes both pools.

---

## 6. Configuration — `internal/config/env.go`

| Variable | Default | Notes |
| --- | --- | --- |
| `DATABASE_PATH` | `./db/resumetitan.db` | Parent directory is created on open. Fly sets `/data/resumetitan.db`. |
| `BACKUP_DIR` | `<database dir>/backups` | Derived from `DATABASE_PATH`, so no second variable is needed in the common case. |
| `BACKUP_KEEP` | `7` | Must parse as an integer ≥ 1. |

`BACKUP_DIR` is only overridden explicitly; its default is
`filepath.Join(filepath.Dir(databasePath), "backups")`, which yields `db/backups`
locally and `/data/backups` on Fly. Validation accumulates into a `problems`
slice so a misconfigured deployment gets every error at once, not just the
first.

---

## 7. Migrations — `internal/db/migrate.go`

### 7.1 Design

Migrations are `.sql` files embedded in the binary:

```go
//go:embed migrations/*.sql
var migrationsFS embed.FS
```

The runner:

1. Ensures the `schema_migrations` bookkeeping table exists.
2. Reads applied versions.
3. Loads and sorts embedded files by numeric prefix.
4. Applies each unapplied file **in its own transaction**, inserting the
   version row in the same transaction.

```sql
CREATE TABLE IF NOT EXISTS schema_migrations (
	version    INTEGER PRIMARY KEY,
	name       TEXT NOT NULL,
	applied_at INTEGER NOT NULL DEFAULT (unixepoch())
);
```

Because the schema change and the version insert share a transaction, a crash
mid-migration leaves neither applied — the database stays consistent and the
migration re-runs next start.

### 7.2 Filenames

Files are `<version>_<name>.sql`, e.g. `0001_initial.sql`. `loadMigrations`
rejects a duplicate version, so two branches can't quietly collide.

### 7.3 Adding a migration

Drop `internal/db/migrations/0002_<name>.sql` into the directory. No wiring,
no code change — it is embedded at build time and applied on the next start.
This is documented in the README.

---

## 8. Initial schema — `migrations/0001_initial.sql`

```sql
CREATE TABLE users (
	id                INTEGER PRIMARY KEY,
	email             TEXT NOT NULL UNIQUE COLLATE NOCASE,
	password_hash     TEXT,                 -- NULL until set (imported users)
	name              TEXT,
	email_verified_at INTEGER,
	legacy_clerk_id   TEXT UNIQUE,          -- for the Mongo/Clerk import
	created_at        INTEGER NOT NULL DEFAULT (unixepoch())
);

CREATE TABLE sessions (
	token_hash BLOB PRIMARY KEY,            -- sha256 of the cookie value
	user_id    INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
	expires_at INTEGER NOT NULL,
	created_at INTEGER NOT NULL DEFAULT (unixepoch())
);
CREATE INDEX sessions_by_user ON sessions(user_id);

CREATE TABLE email_tokens (               -- password reset + email verification
	token_hash BLOB PRIMARY KEY,
	user_id    INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
	purpose    TEXT NOT NULL CHECK (purpose IN ('reset','verify')),
	expires_at INTEGER NOT NULL
);
CREATE INDEX email_tokens_by_user ON email_tokens(user_id);

CREATE TABLE usage (                      -- per-user AI call counters
	id         INTEGER PRIMARY KEY,
	user_id    INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
	kind       TEXT NOT NULL,
	day        TEXT NOT NULL,               -- UTC date, 'YYYY-MM-DD'
	count      INTEGER NOT NULL DEFAULT 0,
	updated_at INTEGER NOT NULL DEFAULT (unixepoch()),
	UNIQUE (user_id, kind, day)
);

CREATE TABLE resumes (
	id         INTEGER PRIMARY KEY,
	user_id    INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
	name       TEXT NOT NULL DEFAULT 'Resume',
	theme      TEXT NOT NULL DEFAULT 'professional',
	font       TEXT NOT NULL DEFAULT 'times-new-roman',
	data       TEXT NOT NULL CHECK (json_valid(data)),
	created_at INTEGER NOT NULL DEFAULT (unixepoch()),
	updated_at INTEGER NOT NULL DEFAULT (unixepoch())
);
CREATE INDEX resumes_by_user ON resumes(user_id, updated_at DESC);
```

### 8.1 Notes on the schema

- **Timestamps are Unix seconds** (`unixepoch()`), not text. Compact, sortable,
  and avoids timezone ambiguity. `updated_at` is maintained by the writer, not a
  trigger, because SQLite has no `ON UPDATE`.
- **`email` is `COLLATE NOCASE`** so lookups are case-insensitive without
  normalising in every code path.
- **A resume body is one JSON column.** The client reads and writes the whole
  document, so ten tables would add joins and no value; SQLite's `json_*`
  functions can still query inside it. `CHECK (json_valid(data))` rejects
  non-JSON at the database boundary.
- **`password_hash` is nullable** so users imported from Clerk (E13) can exist
  before they set a password.
- **Foreign keys cascade**, so deleting a user removes their sessions, tokens,
  usage rows and resumes. Indexes on the FK columns keep the cascade from doing
  a full scan.
- **`usage` is intentionally minimal** and may evolve by migration when E5
  pins down AI quota accounting.

---

## 9. Query layer — sqlc

### 9.1 Configuration (`sqlc.yaml`)

```yaml
version: "2"
sql:
  - engine: "sqlite"
    schema: "internal/db/migrations"
    queries: "internal/db/queries"
    gen:
      go:
        package: "sqlcgen"
        out: "internal/db/sqlcgen"
        emit_interface: true
        emit_empty_slices: true
        emit_json_tags: false
        emit_pointers_for_null_types: true
```

The schema comes from the migration files, so sqlc always reflects what the
database actually creates. `emit_pointers_for_null_types` turns nullable columns
into `*T` (e.g. `PasswordHash *string`) rather than `sql.NullString`, which is
easier to consume. `emit_empty_slices` makes `:many` queries return `[]T{}`
instead of `nil`, avoiding nil checks in callers.

### 9.2 Generated code is committed

`internal/db/sqlcgen/` is checked in and carries the `// Code generated by
sqlc. DO NOT EDIT.` header. This means `go build`, `go test` and CI need **no
sqlc binary** — only `make generate` does. The trade-off is a larger diff when
queries change; the payoff is a hermetic build.

### 9.3 Accessors (`internal/db/queries.go`)

```go
func (d *DB) ReaderQueries() *sqlcgen.Queries { return sqlcgen.New(d.reader) }
func (d *DB) WriterQueries() *sqlcgen.Queries { return sqlcgen.New(d.writer) }
```

These bind the generated `Queries` to the correct pool. Read paths use
`ReaderQueries`; write paths use `WriterQueries`. `WithTx(tx)` on the generated
type supports transactional work later.

### 9.4 Re-generating

```sh
make generate        # finds sqlc on PATH or in $GOPATH/bin
```

If sqlc is missing the target prints the install command:
`go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest`.

---

## 10. Ownership enforcement — `internal/db/querylint_test.go`

The core safety property of the epic. There are three classes of table.

| Class | Tables | Rule |
| --- | --- | --- |
| Owned by id | `resumes`, `cover_letters`, `interviews` | The statement must name `user_id`. |
| Owned by token or user | `sessions`, `email_tokens` | Must name `user_id` or `token_hash`. |
| Owned by user | `usage` | Must name `user_id`. |
| Not owned | `users` | The owner row itself. |

### 10.1 Why a test, not a shell script

The lint is implemented as a Go test, so:

- CI already runs it via `go test -race ./...`; the explicit `make lint-sql`
  step just makes the intent visible.
- It ships with the tests, needs no extra binary, and can be run locally with
  `make lint-sql`.

### 10.2 How it works

`TestQueriesAreOwnerScoped` reads every `queries/*.sql` file, splits it on the
sqlc `-- name: ...` markers, lowercases each statement, and applies the rules
above using whole-word matching. A failure looks like:

```
sessions.sql: query "BadGetResume" touches resumes without user_id
```

`TestEveryTableIsClassified` parses `CREATE TABLE` from the migrations and fails
if any table is neither in the owned lists nor the `users` allow-list. This
closes the loophole where someone adds a new owned table and the query lint
silently ignores it.

### 10.3 The escape hatch

Some statements are legitimately global — deleting expired sessions for every
user is not a cross-user access. Those opt out with a comment:

```sql
-- name: DeleteExpiredSessions :exec
-- owner-scope: global (maintenance: removes dead rows for every user)
DELETE FROM sessions WHERE expires_at <= unixepoch();
```

The opt-out is explicit and reviewable in the diff, rather than a rule that
quietly permits id-only deletes.

### 10.4 Proof the guard works

During development a probe query,
`SELECT * FROM resumes WHERE id = ?`, was added and the lint failed as expected;
the probe was then deleted. The current test suite includes the round-trip test
that confirms a cross-user `GetResume` returns `sql.ErrNoRows`.

---

## 11. Backups — `internal/db/backup.go`

### 11.1 Mechanism

`VACUUM INTO ?` writes a compacted, transactionally consistent copy of the
database to a new file without modifying the source:

```go
dest := filepath.Join(dir, backupName(time.Now()))
vctx, cancel := context.WithTimeout(ctx, backupTimeout) // 5 minutes
defer cancel()
if _, err := d.writer.ExecContext(vctx, "VACUUM INTO ?", dest); err != nil {
	_ = os.Remove(dest) // never leave a partial snapshot
	return "", fmt.Errorf("vacuum into %q: %w", dest, err)
}
```

Notes:
- The destination is a bound parameter, and the name is generated by the app, so
  there is no injection surface.
- A timeout bounds a slow disk so startup can't hang forever.
- On failure the partial file is removed.

### 11.2 Naming and retention

Snapshots are `resumetitan-<UTC timestamp>.db` with a nanosecond timestamp, so
lexicographic order equals chronological order and two snapshots can't collide:

```go
const backupTimeLayout = "20060102T150405.000000000Z"
```

`pruneBackups` keeps the newest `keep` files matching our prefix/suffix and
deletes the rest. It only ever considers files that match the naming pattern, so
the live database is never a candidate.

### 11.3 Schedule and failure handling

`cmd/server/main.go` runs the backup **once, synchronously, at startup**, after
migrating and before listening:

```go
if snapshot, err := database.Backup(ctx, cfg.BackupDir, cfg.BackupKeep); err != nil {
	slog.Error("database backup failed", "err", err)
} else {
	slog.Info("database backup written", "path", snapshot)
}
```

Fly's `auto_stop_machines = "stop"` means the machine starts on demand, so this
produces a snapshot per generation without a long-running timer. A failure is
logged and never blocks serving — health stays 200.

### 11.4 Restore

Documented in the README and exercised by `TestBackupAndRestore`. Manually:

```sh
# 1. Stop the app so nothing is writing.
# 2. Replace the live file with a snapshot, and drop stale WAL sidecars.
cp "$BACKUP_DIR/resumetitan-<timestamp>.db" "$DATABASE_PATH"
rm -f "$DATABASE_PATH-wal" "$DATABASE_PATH-shm"
# 3. Start the app; it re-runs migrations and takes a fresh startup snapshot.
```

Removing `-wal`/`-shm` matters: leaving a stale write-ahead log beside a
replaced database can replay old frames over the new file.

This procedure was run against the real binary: a startup snapshot was written,
`PRAGMA integrity_check` returned `ok`, all six tables were present, and a
second instance served `/api/health` = 200 from the restored copy.

### 11.5 Not offsite yet

Snapshots share the Fly volume with the live database. Pulling them off the
machine is a separate scheduled job and is **deferred to E14 (Operations)**.
The README states this explicitly so the limitation is not forgotten.

---

## 12. Testing strategy

| Test file | Coverage |
| --- | --- |
| `internal/db/db_test.go` | Parent-dir creation; WAL/FK/busy_timeout verify; migration idempotency; migration survives reopen; FK enforcement + cascade; 8 writers + 8 readers concurrently with no `SQLITE_BUSY` under `-race`. |
| `internal/db/queries_test.go` | sqlc round trip: create user, NOCASE email lookup, create/list resume, cross-user `GetResume` returns `sql.ErrNoRows`. |
| `internal/db/backup_test.go` | Snapshot is non-empty and named correctly; `integrity_check` is `ok`; retention prunes the oldest and keeps the newest; full backup → open snapshot → read rows back (the restore). |
| `internal/db/querylint_test.go` | Ownership rules; every migration table is classified. |
| `internal/config/env_test.go` | Defaults, custom `DATABASE_PATH`/`BACKUP_DIR`/`BACKUP_KEEP`, invalid `BACKUP_KEEP`, invalid `PORT`. |
| `internal/httpx/health_test.go` | Health with no dependency, with a reachable DB, and with an unreachable DB (500 envelope, no error text leaked). |

`internal/db/dbtest` is the E2.5 helper: each test gets its own `t.TempDir()`
database, migrated, closed via `t.Cleanup`, so parallel tests never share state.

### 12.1 Why temp files, not `:memory:`

WAL mode requires a real file, and the production path uses WAL, so tests use a
temp file in a per-test directory to exercise the same code path.

---

## 13. Wiring and operations

`cmd/server/main.go` startup order:

1. Load and validate config.
2. `db.Open` — create/verify the file and pragmas.
3. `db.Migrate` — bring the schema up to date.
4. `db.Backup` — take a startup snapshot (log-and-continue on error).
5. Build the mux; `/api/health` is `httpx.HealthHandler(database)`.
6. Serve; on SIGTERM/SIGINT shut down gracefully, then the deferred
   `database.Close()` runs.

On Fly, `fly.toml` already provides `DATABASE_PATH = "/data/resumetitan.db"` on
the mounted volume, so no app change is needed there; the defaults derived from
it place backups in `/data/backups`.

---

## 14. Verifying locally

```sh
make lint-sql      # ownership lint
make test          # go test -v -race ./...
make lint          # fmt + vet + lint-sql + golangci-lint
make generate      # regenerate sqlc output (needs sqlc)
make run           # build and start; writes a startup snapshot
```

Full CI parity: `go vet ./...`, `make lint-sql`, `go test -race ./...`,
`golangci-lint run ./...`, `make build` — all pass with 0 lint issues.

---

## 15. Deferred / follow-ups

- **Offsite backup copy** — snapshots are local-only until E14.
- **`usage` table shape** — expected to change when E5 defines AI quotas.
- **Cover letters and interviews tables** — added by E8/E9 with their own
  migrations and query files; the lint's classification test will force them to
  be declared owned.
- **Litestream** — if continuous streaming is wanted later, E14 is the place.
- **ID type revisit** — integer IDs were chosen; the interface (sqlc `int64`)
  would need a migration and type change if that ever changes.

---

## 16. Recipes

**Add a migration**

1. Create `internal/db/migrations/0002_<name>.sql`.
2. If it adds a user-owned table, add the table to the right list in
   `internal/db/querylint_test.go` (the classification test fails until you do).
3. Restart; it applies automatically.

**Add a query**

1. Add it to the right `internal/db/queries/*.sql` with a `-- name: X :one/:many/:exec`
   marker and `user_id` where required.
2. `make generate`.
3. `make lint-sql` and `go test ./internal/db/...`.

**Add a table that isn't user-owned**

Add it to the `notOwned` map in `querylint_test.go` with a reason in the diff.
