# US0109 — Login history — Conception

> Phase: **P3 — Hardening** · Implementation: [US0109-login_history-imp.md](../../implementation/E01-authentication/US0109-login_history-imp.md)

## User story

- **As a** signed-in user (and as an admin),
- **I need to** see recent login activity for an account,
- **so that** I can spot suspicious access and confirm "it was me".

## Description

- Surface **recent login attempts** (success/failure, time, IP/device) and the **last login**.
- A user sees **their own** history; an admin can see **any user's**.

## Why

- Visible history is a cheap, powerful way for users to **notice account misuse** early.

## How it should work

- Built on **`LoginAttempt`** data from [US0106](./US0106-failed_login_tracking.md).
- **`GET /auth/login-history`** → current user's recent attempts (time, IP, success, user-agent).
- **`GET /auth/users/:id/login-history`** (admin-only) → any user's history.
- Show **last successful login** prominently (e.g. on profile/dashboard).

## What should be done (rules)

- A user reads **only their own** history; cross-user reads are **admin-only** (backend-enforced).
- Read-only — derived from `LoginAttempt`, no new writes here.
- Show enough to identify a session (time, IP, device) without leaking other accounts' data.

## Technical Stories

| ID       | Side     | Technical Story        | What to do                                                                                                       | Status     |
| -------- | -------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------- |
| TS010901 | Backend  | Login-history endpoints | `GET /auth/login-history` (self) + `GET /auth/users/:id/login-history` (admin-only), reading recent `LoginAttempt` rows with pagination. | Conception |
| TS010902 | Frontend | History view            | `useLoginHistory` hook + `authApi.getLoginHistory()` + a `LoginHistoryTable` on profile, plus a "last login" badge on the dashboard. | Conception |
| TS010903 | Frontend | Mock + tests            | MSW handler returning login-attempt history from mockStore; tests for self vs admin access and the "last login" display. | Conception |
