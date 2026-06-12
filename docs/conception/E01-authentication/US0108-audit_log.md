# US0108 — Audit log (auth actions) — Conception

> Phase: **P3 — Hardening** · Implementation: [US0108-audit_log-imp.md](../../implementation/E01-authentication/US0108-audit_log-imp.md)

## User story

- **As a** Superadmin / Admin,
- **I need** significant **authentication** actions to be recorded and viewable,
- **so that** I can investigate access incidents and prove who signed in and changed credentials.

## Description

- A central **`AuditLog`** capturing **auth-relevant** actions: login success/failure, logout,
  password change/reset, forced password change, MFA verification, and session revoke.
- Admins can **view and filter** the log (by user, action, date).

## Why

- Sensitive school data demands **accountability** — an append-only trail is the backbone of any
  later compliance or incident review.

## How it should work

- Reuse the **`AuditLog`** entity ( `userId, action, resource, timestamp, ipAddress` ).
- Provide a small **server-side helper** other auth handlers call (`audit(action, resource, ctx)`),
  so every auth feature writes consistent entries (referenced from US0102/0303/0304/0310/0311).
- **`GET /auth/audit`** (admin-only): paginated, filterable list.
- Frontend: an admin **Audit log** page (table + filters).

## What should be done (rules)

- The log is **append-only** — no edits or deletes from the app.
- Reading is **admin-only**, enforced on the backend.
- Never log secrets (passwords, tokens) — only action metadata.
- Scope here is **auth actions only**; account-lifecycle actions (create/enable/disable, email
  changes, profile edits) are audited by the future **Users epic**, ideally into the **same
  `AuditLog`** via the same shared helper.

## Technical Stories

| ID       | Side     | Technical Story        | What to do                                                                                                       | Status     |
| -------- | -------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------- |
| TS010801 | Backend  | Audit writer + read API | Shared `audit()` helper writing `AuditLog` entries (used by all auth handlers) + `GET /auth/audit` admin-only paginated/filterable read endpoint. | Conception |
| TS010802 | Frontend | Audit log page          | Admin-only `/audit` page + `AuditLogTable` + `useAuditLog` hook + `authApi.getAuditLog()`; filters (user/action/date), pagination; hidden for non-admins. | Conception |
| TS010803 | Frontend | Mock + tests            | MSW handler serving paginated/filtered audit entries from mockStore; tests for filtering, pagination, admin-only gating. | Conception |
