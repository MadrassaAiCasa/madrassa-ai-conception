# US0102 — Change password — Conception

> Phase: **P2 — Recovery** · Implementation: [US0102-change_password-imp.md](../../implementation/E01-authentication/US0102-change_password-imp.md)

## User story

- **As a** signed-in user (student / teacher / staff),
- **I need to** change my own password by giving my current one and a new one,
- **so that** I can keep my account secure without involving an admin.

## Description

- A logged-in user opens a "Change password" form and sets a new password.
- Requires **current password** (re-auth) + **new password** + **confirm new password**.
- On success, the user stays signed in; other sessions may be ended (see rules).

## Why

- Users must be able to **rotate a compromised or weak password** themselves.
- Re-asking the current password prevents a hijacked open session from silently changing it.

## How it should work

- New endpoint **`POST /auth/password/change`** (authenticated): `{ currentPassword, newPassword }`.
- Backend verifies `currentPassword` against `passwordHash`, applies the **password policy**
  ([US0105](./US0105-password_policy.md)), stores the new hash, bumps `updatedAt`.
- On success the action is recorded for audit ([US0108](./US0108-audit_log.md)).
- **Other sessions are revoked** (all `RefreshToken` rows except the current) so a stolen
  session can't survive a password change; the current session keeps working.

## What should be done (rules)

- **Logic in a hook, UI in a component** — form is presentation only.
- Never send the current/new password anywhere except the change endpoint over HTTPS.
- Reject if `newPassword == currentPassword` or policy fails — with a clear field error.
- Success and failure both return generic, non-enumerating messages.

## Technical Stories

| ID       | Side     | Technical Story         | What to do                                                                                                          | Status     |
| -------- | -------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------- | ---------- |
| TS010201 | Backend  | Change-password endpoint | `POST /auth/password/change`: verify current password, enforce policy, hash + persist new password, revoke other refresh tokens, write audit entry. | Conception |
| TS010202 | Frontend | API + hook + form        | `authApi.changePassword()`, `useChangePassword` hook (state/errors), MUI `ChangePasswordForm` (current/new/confirm, errors, loading). Presentation/logic split. | Conception |
| TS010203 | Frontend | Mock handler + tests     | MSW handler for `POST /auth/password/change` in `mocks/handlers/auth/` (validates current pwd against mockStore, policy errors), plus hook/form/handler tests. | Conception |
