# US0111 — Session management — Conception

> Phase: **P4 — Advanced** · Implementation: [US0111-session_management-imp.md](../../implementation/E01-authentication/US0111-session_management-imp.md)

## User story

- **As a** signed-in user,
- **I need to** see my active sessions/devices and sign any (or all) of them out,
- **so that** I can cut off access from a lost device or a session I don't recognize.

## Description

- A "Devices & sessions" view listing each active session (device/browser, IP, last used).
- The user can **revoke one** session or **"log out everywhere"** (all but, optionally, current).

## Why

- A leaked refresh token or a forgotten public-computer login needs a **self-serve kill switch**.

## How it should work

- Built on **`RefreshToken`** rows (already one per active session, with `ipAddress`,
  `userAgent`, `lastUsedAt`).
- **`GET /auth/sessions`** → list current user's active sessions (mark the current one).
- **`DELETE /auth/sessions/:id`** → revoke that session (set `revokedAt`).
- **`POST /auth/sessions/revoke-all`** → revoke all except the current. Each action audited
  ([US0108](./US0108-audit_log.md)).
- A revoked session's next refresh fails → it's effectively logged out.

## What should be done (rules)

- A user manages **only their own** sessions (admin cross-user revoke is a later RBAC/Users concern).
- Revocation takes effect at the **next refresh** at the latest; the current session is clearly marked.
- Never expose the raw token — only metadata + an opaque session id.

## Technical Stories

| ID       | Side     | Technical Story        | What to do                                                                                                       | Status     |
| -------- | -------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------- |
| TS011101 | Backend  | Session list + revoke   | `GET /auth/sessions` (list active `RefreshToken` rows, mark current) + `DELETE /auth/sessions/:id` + `POST /auth/sessions/revoke-all`; set `revokedAt`, audit; refresh checks `revokedAt`. | Conception |
| TS011102 | Frontend | Sessions page           | `/sessions` page + `SessionList` + `useSessions` hook + `authApi.getSessions()/revokeSession()/revokeAllSessions()`; mark current device; confirm dialogs. | Conception |
| TS011103 | Frontend | Mock + tests            | MSW handlers over mockStore sessions; tests for listing, single revoke, revoke-all-except-current, and revoked-session refresh failure. | Conception |
