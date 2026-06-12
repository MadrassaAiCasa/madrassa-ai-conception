# US0106 — Failed-login tracking + timed backoff — Conception

> Phase: **P3 — Hardening** · Implementation: [US0106-failed_login_tracking-imp.md](../../implementation/E01-authentication/US0106-failed_login_tracking-imp.md)

## User story

- **As a** platform owner responsible for security,
- **I need** repeated failed logins to be tracked and progressively slowed,
- **so that** password guessing is impractical — **without ever locking a real user out**.

## Description

- Every login attempt (success or failure) is recorded as a **`LoginAttempt`**.
- After consecutive failures for an identity, the backend adds a **growing delay / soft block**
  to further attempts (timed backoff), which **resets after a cooldown or a success**.
- **No permanent lock** — the account is never disabled by this feature.

## Why

- Brute force must be slowed, but **locking accounts is a denial-of-service** an attacker can
  trigger on purpose. A timed backoff resists guessing while real users just wait briefly.

## How it should work

- Record `LoginAttempt` ( `userId?, ipAddress, attemptedAt, success` ) on each attempt.
- Track recent failures **per identity (username/email) and/or IP**; compute a backoff window
  (e.g. after N fails, require a short wait that grows: 1s → 5s → 30s, capped).
- While in backoff, login returns a generic "try again shortly" with a `Retry-After` hint;
  a successful login (once allowed) **clears the counter**.
- Distinct from [US0107](./US0107-rate_limiting.md): this is **identity-focused** failure
  tracking; rate limiting is **coarse per-IP request throttling**.

## What should be done (rules)

- **Never lock** the account — only delay; the user can always succeed by waiting.
- Don't reveal whether the **username exists** via timing/messages.
- Backoff state is server-side; client only sees a generic delayed response.
- Failed-attempt data feeds **login history** ([US0109](./US0109-login_history.md)).

## Technical Stories

| ID       | Side     | Technical Story          | What to do                                                                                                      | Status     |
| -------- | -------- | ------------------------ | --------------------------------------------------------------------------------------------------------------- | ---------- |
| TS010601 | Backend  | Attempt tracking + backoff | Record `LoginAttempt` on every login; compute per-identity/IP failure count; apply growing delay / soft block with `Retry-After`; reset on success/cooldown. No locking. | Conception |
| TS010602 | Frontend | Backoff-aware login UX    | Login hook/form handle the throttled response: show a neutral "try again shortly" message, optionally a countdown from `Retry-After`, disable submit meanwhile. | Conception |
| TS010603 | Frontend | Mock + tests             | MSW login handler simulates increasing delay after repeated failures via mockStore counters; tests assert backoff grows, resets on success, and never locks. | Conception |
