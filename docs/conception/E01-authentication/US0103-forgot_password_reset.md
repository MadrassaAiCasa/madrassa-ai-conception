# US0103 — Forgot / reset password — Conception

> Phase: **P2 — Recovery** · Implementation: [US0103-forgot_password_reset-imp.md](../../implementation/E01-authentication/US0103-forgot_password_reset-imp.md)

## User story

- **As a** staff user who forgot my password,
- **I need to** request a reset link by email and set a new password,
- **so that** I can regain access without an admin resetting it for me.

## Description

- Two-step flow: **request** (enter email) → **reset** (open emailed link, set new password).
- The reset link carries a **single-use, time-limited token**.

## Why

- A forgotten password must be **self-recoverable** — locking users out is unacceptable.
- The reset path must not let attackers **discover which emails exist** or reuse links.

## How it should work

- **`POST /auth/password/forgot`** `{ email }` → always returns `200` (no enumeration);
  if the email exists, create a `PasswordResetToken` (hashed, ~30 min TTL) and email a link.
- **`POST /auth/password/reset`** `{ token, newPassword }` → validate token (exists, unexpired,
  unused), enforce policy ([US0105](./US0105-password_policy.md)), set new hash, mark token used,
  **revoke all refresh tokens** (force re-login everywhere), write audit entry.
- Frontend pages: `/forgot-password` (request) and `/reset-password?token=…` (set new).

## What should be done (rules)

- **Never reveal** whether an email is registered — identical response either way.
- Reset token is **single-use** and expires; store only its **hash**.
- A successful reset **logs out all sessions**.
- New entity **`PasswordResetToken`** ( `id, userId, tokenHash, expiresAt, usedAt, createdAt` )
  — to add to [entities.md](../common/entities.md) at design time.

## Technical Stories

| ID       | Side     | Technical Story          | What to do                                                                                                       | Status     |
| -------- | -------- | ------------------------ | ---------------------------------------------------------------------------------------------------------------- | ---------- |
| TS010301 | Backend  | Forgot + reset endpoints  | `POST /auth/password/forgot` (issue hashed token, send email, no enumeration) + `POST /auth/password/reset` (validate token, enforce policy, set password, revoke sessions, audit). Add `PasswordResetToken` entity. | Conception |
| TS010302 | Frontend | Request flow             | `/forgot-password` page + `ForgotPasswordForm` + `useForgotPassword` hook + `authApi.forgotPassword()`; always shows a neutral "check your email" confirmation. | Conception |
| TS010303 | Frontend | Reset flow               | `/reset-password` page reading `token` from query + `ResetPasswordForm` (new/confirm, policy hints) + `useResetPassword` hook + `authApi.resetPassword()`; redirect to `/login` on success. | Conception |
| TS010304 | Frontend | Mock handlers + tests    | MSW handlers for forgot/reset in `mocks/handlers/auth/` with in-memory reset tokens in mockStore; tests for both flows incl. expired/used token. | Conception |
