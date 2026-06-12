# US0112 — Remember-me / trusted device — Conception

> Phase: **P4 — Advanced** · Implementation: [US0112-remember_me-imp.md](../../implementation/E01-authentication/US0112-remember_me-imp.md)

## User story

- **As a** user on my own device,
- **I need** an optional "remember me" so my session lasts longer,
- **so that** I don't have to log in so often on a device I trust.

## Description

- A **"Remember me"** checkbox at login. When checked, the refresh token (and its cookie) gets a
  **longer lifetime**; when unchecked, the session is **short-lived** (default behaviour).

## Why

- Frequent re-login on a personal device is friction; on a shared device it's a risk. Letting the
  user choose balances **convenience vs. security**.

## How it should work

- `POST /auth/login` accepts **`rememberMe: boolean`**.
- Backend sets the **refresh token TTL + cookie `maxAge`** accordingly:
  - remember on → long (e.g. 30 days), persistent cookie;
  - remember off → short (e.g. session/1 day), ideally a session cookie.
- Stored on the **`RefreshToken`** row (its `expiresAt`), so [session management](./US0111-session_management.md)
  shows the right expiry.
- Interacts with MFA ([US0110](./US0110-mfa_email_otp.md)): "remember this device" could later
  skip OTP on trusted devices — **out of scope here**, noted for the future.

## What should be done (rules)

- Default (**unchecked**) stays **short-lived** — long sessions are opt-in only.
- TTLs are **config-driven**, not hard-coded in the UI.
- A longer session still respects logout and revoke ([US0111](./US0111-session_management.md)),
  and any account deactivation handled by the future **Users epic**.

## Technical Stories

| ID       | Side     | Technical Story        | What to do                                                                                                       | Status     |
| -------- | -------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------- |
| TS011201 | Backend  | Remember-me TTL handling | Accept `rememberMe` on login; choose refresh TTL + cookie `maxAge` (config-driven long vs short); persist `expiresAt` on the `RefreshToken`. | Conception |
| TS011202 | Frontend | Remember-me control     | Add a "Remember me" checkbox to the login form/hook and pass `rememberMe` through `authApi.login()`; default unchecked. | Conception |
| TS011203 | Frontend | Mock + tests            | MSW login honors `rememberMe` (longer mock expiry / persistence flag); tests assert short vs long session behaviour and default-off. | Conception |
