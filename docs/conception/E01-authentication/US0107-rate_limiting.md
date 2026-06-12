# US0107 — Rate limiting — Conception

> Phase: **P3 — Hardening** · Implementation: [US0107-rate_limiting-imp.md](../../implementation/E01-authentication/US0107-rate_limiting-imp.md)

## User story

- **As a** platform owner responsible for security,
- **I need** auth endpoints to throttle excessive requests per client,
- **so that** abuse, scraping, and floods are blunted before they reach business logic.

## Description

- A **coarse, per-IP (and optionally per-account) request limit** on sensitive auth endpoints
  (login, refresh, forgot/reset, OTP verify/resend).
- Over the limit → **`429 Too Many Requests`** with `Retry-After`.

## Why

- Even with backoff ([US0106](./US0106-failed_login_tracking.md)), endpoints need a **blanket
  ceiling** on request volume to resist floods and automated abuse cheaply.

## How it should work

- Middleware applies a **sliding/fixed window** limit per IP per endpoint group
  (e.g. login: 10/min/IP; forgot: 5/min/IP). Limits are **config-driven**.
- Returns `429` + `Retry-After`; counters live in memory now (pluggable store later).
- Applies **before** handler logic; complements, not replaces, identity backoff.

## What should be done (rules)

- This is **backend-owned**; the frontend only needs to **handle `429` gracefully**.
- Limits are **configurable** and documented per endpoint group.
- Don't rate-limit `GET /auth/session` so hard that normal session restore breaks.
- The middleware is **reusable** — account/user endpoints in the future Users epic plug into it too.

## Technical Stories

| ID       | Side     | Technical Story        | What to do                                                                                                       | Status     |
| -------- | -------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------- |
| TS010701 | Backend  | Rate-limit middleware   | Per-IP/endpoint-group sliding-window limiter middleware with config; return `429` + `Retry-After`; apply to login/refresh/forgot/reset/otp. | Conception |
| TS010702 | Frontend | 429 handling            | Centralize `429` handling in the axios client/interceptor: surface a neutral "too many requests, try again" message + honor `Retry-After`; avoid auto-retry storms. | Conception |
| TS010703 | Frontend | Mock + tests             | MSW can return `429` for a flooded endpoint; tests assert the client surfaces the throttled state and respects `Retry-After`. | Conception |
