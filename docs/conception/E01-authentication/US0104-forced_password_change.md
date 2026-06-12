# US0104 — Forced password change — Conception

> Phase: **P2 — Recovery** · Implementation: [US0104-forced_password_change-imp.md](../../implementation/E01-authentication/US0104-forced_password_change-imp.md)

## User story

- **As a** user with a temporary password (set when my account was provisioned, or after a reset),
- **I need to** be forced to set my own password before I can use the app,
- **so that** no one keeps working with a password someone else knows.

## Description

- When an account has `mustChangePassword = true`, the first successful login does **not**
  grant full access — the user is routed to a mandatory "set new password" screen.
- After setting a compliant new password, the flag clears and normal access resumes.

## Why

- Provisioned accounts and password resets often hand out a **known temporary password** — it
  must be replaced before real use. (Account provisioning itself lives in the future **Users epic**;
  here we handle only the auth-side forced change when `mustChangePassword` is set.)

## How it should work

- Login response (or `GET /auth/session`) exposes **`mustChangePassword`** on the user.
- While the flag is set, **route guards** send the user to `/change-password-required`
  and block all other protected routes.
- The forced screen calls **`POST /auth/password/change`** (reusing [US0102](./US0102-change_password.md))
  but **without requiring the current password is "remembered"** — the user is already
  authenticated; backend clears `mustChangePassword` on success.
- Clearing the flag + new hash is recorded for audit ([US0108](./US0108-audit_log.md)).

## What should be done (rules)

- A flagged user can reach **only** the forced-change screen and logout — nothing else.
- New password must pass the **password policy** ([US0105](./US0105-password_policy.md)) and
  differ from the temporary one.
- The flag clears **server-side**, never trusted from the client alone.

## Technical Stories

| ID       | Side     | Technical Story            | What to do                                                                                                     | Status     |
| -------- | -------- | -------------------------- | -------------------------------------------------------------------------------------------------------------- | ---------- |
| TS010401 | Backend  | Flag handling on auth       | Expose `mustChangePassword` in login/session payloads; in the change-password handler, clear the flag and audit when it was set; reject normal API calls? (handled client-side via guard). | Conception |
| TS010402 | Frontend | Forced-change guard + screen | Extend route guards: if `user.mustChangePassword`, force-redirect to `/change-password-required` and block other protected routes; build the mandatory screen reusing the change-password form/hook. | Conception |
| TS010403 | Frontend | Mock + tests                | Seed a mock user with `mustChangePassword`; MSW login returns the flag; tests assert the guard redirects and that clearing the flag restores normal navigation. | Conception |
