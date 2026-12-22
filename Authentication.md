# Authentication

ResumeTitan signs users in with sessions and passwords it owns: no third-party
identity provider, no external user store. One Go binary holds the accounts in
SQLite, sets an opaque session cookie, and mails the reset and verification
links itself.

This page records how it is built, the API it exposes, and the decisions worth
knowing before changing it.

## Scope

- Sign up, log in and log out with email and password.
- Server-side sessions with sliding expiry, resolved by middleware.
- Password reset and email verification through single-use links.
- Rate limiting on the credential endpoints.
- Account management: read your own account, change your password, delete it.
- The frontend: sign-up, log-in, reset and verification pages, and a header that
  knows whether you are signed in.

Out of scope: roles and permissions, passkeys and social sign-in.

## API surface

All of it lives under `/api/auth`. Every error is the same envelope, so a client
can branch on `code` and show `message`:

```json
{"error": {"code": "bad_request", "message": "field \"password\" must be between 10 and 128 characters"}}
```

Codes in use: `bad_request`, `unauthorized`, `not_found`, `too_large`,
`too_many_requests`, `internal`.

| Method | Path | Needs a session | Success | Notable failures |
| --- | --- | --- | --- | --- |
| `POST` | `/api/auth/signup` | no | `201` `{user}` + session cookie | `400` invalid or duplicate |
| `POST` | `/api/auth/login` | no | `200` `{user}` + session cookie | `401` bad credentials, `429` throttled |
| `POST` | `/api/auth/logout` | no (idempotent) | `204` | — |
| `POST` | `/api/auth/reset/request` | no | `204` always | `400` malformed email, `429` throttled |
| `POST` | `/api/auth/reset/confirm` | no | `204` | `400` unknown/expired/used link, `429` throttled |
| `POST` | `/api/auth/verify` | no | `204` | `400` unknown/expired/used link |
| `GET` | `/api/auth/me` | yes | `200` `{user}` | `401` |
| `POST` | `/api/auth/password` | yes | `204` | `400` weak password, `401` wrong current password |
| `DELETE` | `/api/auth/me` | yes | `204` | `401` |

`{user}` is `{id, email, name, email_verified}`. Nothing that returns a user can
return a password hash: the type used for responses has no field for one.

## How it works

### Sessions

Sign up and log in create a session row and set one cookie:

```
__Host-session: <32 random bytes, base64url>   HttpOnly; Secure; SameSite=Lax; Path=/
```

Only the SHA-256 of that value is stored, so a leaked database still cannot be
used to authenticate. Sessions expire 30 days out and slide forward on use, at
most one write a day per session. An hourly job deletes expired rows.

Middleware resolves the cookie to a user ID in the request context, and never
fails a request over a bad session: it just stays anonymous. Routes that need a
session wrap themselves in `RequireUser`, which answers `401` when the context
has no user. Handlers read the user from the context only — never from a body or
query parameter.

### Passwords

Passwords are hashed with argon2id at 19 MiB, t=2, p=1, with the parameters
encoded in the hash string so an old hash keeps verifying after the parameters
change. bcrypt hashes (`$2…`) are accepted for accounts imported from the
previous system and re-hashed to argon2id on the next successful login.

Login compares like with like: an unknown email, an account with no password and
a wrong password all verify against *some* argon2id hash — a dummy one when
there is nothing real to check — and all return the same error, so the response
and its timing cannot be used to find out which addresses are registered.

### Emailed links

Reset and verification links are rows in `email_tokens` keyed by the SHA-256 of
the token, carrying a `purpose` (`reset` or `verify`) and an expiry. A link is
*claimed* rather than read and deleted, so it cannot be used twice even by two
racing requests:

```sql
-- name: ClaimEmailToken :one
DELETE FROM email_tokens
WHERE token_hash = ? AND purpose = ? AND expires_at > unixepoch()
RETURNING user_id;
```

The `purpose` check means one kind of link can never do another kind of job.
Reset links last an hour, verification links 24 hours. Asking for a new reset
link retires the previous one.

A reset link lands on `/reset.html` and a verification link on `/verify.html`;
both read the token from the query string and post it back to the API.

### Email delivery

Auth email goes through a small `Sender` interface:

- `SMTPSender` talks to a relay with `net/smtp`, upgrading to STARTTLS whenever
  the relay offers it, authenticating only when a username is configured, and
  bounding the whole exchange with a deadline so a stalled relay cannot hold up
  the request that triggered the email.
- `LogSender` is the dev-mode sender: it writes the message to the log and never
  opens a connection, so you can follow the link without a relay.

Messages are rendered from embedded text templates, with links built from
`APP_BASE_URL`. The `From` address belongs to the sender, not the message, so a
caller cannot spoof it, and line breaks in `To` or `Subject` are rejected so a
caller cannot inject headers.

### Throttling

The credential endpoints are limited by a keyed in-memory limiter: ten attempts
per key in a fifteen-minute window, per client IP and per email address. Each
endpoint has its own budget, so exhausting logins does not spend signup attempts,
and an attempt is counted whether or not the credentials turn out to be right.
Over the limit is `429 too_many_requests`.

Keys whose window has passed are dropped, so memory stays proportional to the
keys seen in the current window.

### The frontend

No build step. `web/js/api.js` is the only module that calls the API: it sends
`credentials: "same-origin"`, turns the error envelope into an `ApiError`
carrying `status` and `code`, and offers two ways to ask about the session —
`session()` resolves to the user or `null` (the header asks on every page,
including public ones, and must not bounce a visitor) and `requireSession()`
sends the browser to the login page on `401`.

`web/js/auth-pages.js` drives five pages in two groups: form pages (sign up, log
in, request a reset) and token pages (set a new password, confirm an address).
Each page shows one `[data-state]` block at a time, so a dead link never leaves a
password form on screen. The header's signed-in/signed-out state lives in
`web/js/components.js`, which already owns the header fragment.

Static assets are content-hashed by the binary at startup; pages are served
`no-cache` and hashed assets `immutable`.

## Decisions and trade-offs

**Server-side sessions, not tokens in the client.** A session row can be
revoked, which is what makes "reset the password, sign every device out" and
"delete the account, everything goes" possible at all.

**Only the hash of the session token or link token is stored.** The raw value
exists once, in the cookie or the email.

**Uniform failure and comparable timing for logins.** Combined with a duplicate
signup answering generically, no endpoint tells an attacker whether an address
has an account.

**The reset request never reports failure.** A dead relay, an unknown address and
a delivered email all look identical from outside; problems are logged instead.
That is a deliberate trade: a delivery outage is invisible to the user, and
visible to the operator.

**Verification is soft and best effort.** The account works unconfirmed, so the
verification email is triggered from the signup *handler* and can never fail the
signup itself.

**Links are claimed atomically rather than read-then-deleted.** One `DELETE …
RETURNING` is both the check and the consumption, so it needs no transaction and
cannot be raced.

**The new password is hashed before the link is claimed.** A rejected password
(a typo, a weak one) therefore does not spend the link, and the user retries the
same one.

**A fixed window, not a token bucket, for throttling.** A token bucket refills
continuously, so attempts paced out across the window are never refused and the
requirement "the eleventh attempt in fifteen minutes is refused" cannot hold.
Counting attempts needs no dependency.

**The client IP comes from the edge header, not `RemoteAddr`.** The app runs
behind a proxy, so `RemoteAddr` is the proxy and keying on it would put every
user in one bucket. `X-Forwarded-For` is deliberately ignored: its left-most
entry is attacker-controlled, which would let a caller rotate the value and dodge
the limit. A different proxy needs a different header there.

**Changing a password does not revoke other sessions; resetting does.** Changing
a password requires the session *and* the current password, and the user expects
their other devices to keep working. A reset is the flow you reach for when you
think someone else has your password, so it revokes everything.

**Deleting an account leans on foreign keys.** One `DELETE` from `users`, with
`ON DELETE CASCADE` removing sessions, email tokens, resumes and usage rows, so
there is no list of tables to keep in step and nothing left behind to be reached
later.

**The change-password route keeps the `POST /api/auth/<action>` shape** of every
other auth route.

**Email is sent inside the request, not in the background.** Signup and the
reset request wait for the relay, bounded by the mail sender's deadline. Sending
in the background would need a context detached from the request and would make
the behavior untestable; the deadline keeps the worst case bounded.

**A quote-pairing bug in the asset rewriter was fixed while wiring the pages.**
References in JavaScript files were rewritten by pairing quote characters over
the whole file, so an apostrophe in a comment (`the nav's links`) matched the
next apostrophe and swallowed every string literal between them. The affected
references — an `import` and two `fetch` calls — were served unhashed, defeating
the caching contract. The opening quote now has to follow a non-word character,
and a regression test covers it.

## Code map

| Path | What it owns |
| --- | --- |
| `internal/db/migrations/0001_initial.sql` | `users`, `sessions`, `email_tokens`, `usage`, `resumes` |
| `internal/db/queries/*.sql` | sqlc queries, generated into `internal/db/sqlcgen` |
| `internal/auth/password.go` | argon2id hashing and verification, bcrypt fallback |
| `internal/auth/session.go` | token creation, hashing, the session cookie |
| `internal/auth/service.go` | `Signup`, `Login`, `Logout`, service wiring |
| `internal/auth/middleware.go` | session middleware, `RequireUser`, sliding expiry, cleanup |
| `internal/auth/limiter.go` | the keyed limiter and the client-IP key |
| `internal/auth/reset.go` | password reset |
| `internal/auth/verify.go` | email verification |
| `internal/auth/account.go` | read account, change password, delete account |
| `internal/auth/handler.go` | the HTTP handlers and their error mapping |
| `internal/mail/` | `Sender`, SMTP and log senders, templates |
| `web/js/api.js` | the only caller of the API |
| `web/js/auth-pages.js` | behaviour of the five auth pages |
| `web/js/components.js` | header/footer fragments, signed-in state |
| `web/*.html` | `register`, `login`, `forgot-password`, `reset`, `verify` |
| `cmd/server/main.go` | wiring: database, mailer, routes, middleware chain |

## Testing

- Handler and service tests run under `-race`. They cover password hashing and
  the bcrypt upgrade, uniform login failures, signup and login cookies, session
  middleware and expiry, the limiter's window and key isolation, reset and
  verification (identical responses, expired and reused links, sessions revoked,
  cascades), and account management.
- An ownership lint over the SQL fails the build when a query on a user-owned
  table is not scoped by user or token.
- The reset and verification flows were checked end to end against the running
  binary by taking the real links out of the dev-mode log and driving the actual
  frontend module from Node: the link confirms or sets the password, neither link
  can be reused, and the old password stops working.
- There is no browser automation, so the visual click-through of the pages is
  still done by hand.

## Configuration

| Variable | Purpose |
| --- | --- |
| `APP_BASE_URL` | origin used to build links in auth email |
| `DEV_MODE` | print email to the log instead of sending it |
| `SESSION_TTL` | session lifetime between touches (default 30 days) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | the relay |
| `MAIL_FROM` | the `From` address on outbound auth email |

`SMTP_HOST` and `MAIL_FROM` are required unless `DEV_MODE` is on.

## Known gaps

- `POST /api/auth/verify` is not throttled: it hashes nothing and sends nothing,
  and guessing a 256-bit token is not a threat, so a limiter would mostly add a
  way to lock a user out of confirming.
- Changing a password is not throttled and, as noted above, does not sign other
  devices out.
- There is no "send me another verification link" endpoint; verification is soft,
  so an unconfirmed account can still use the app.
- `requireSession()` is in place but no page calls it yet: the dashboard and the
  editor are the first that will need to.
