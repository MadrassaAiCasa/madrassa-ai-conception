# E01 — Authentication

## Goal

- Give the app secure sign-in, session handling, and account management.
- Make sure **only authorized users** can reach the system and its data.

## Who uses it (personas)

> See [project_overview.md](../project_overview.md) for the product personas.

- **Student** — **primary** authenticated user; learns (understand, train, exams). Signs in at launch.
- **Teacher** — validates AI-generated content; assigns & tracks later. Signs in at launch.
- **Admin** — manages the platform (accounts, content, standards). Later phase.
- **Superadmin** — full access.

## Why we need it

- The app holds **sensitive school data** (students, grades, staff) — it must not be open.
- Access must be **restricted to known accounts**, never anonymous.
- Sessions must be **secure**: short-lived access tokens, long-lived refresh kept out of JS.
- We must **limit abuse** (repeated login attempts) and **keep a trail** of key actions.

## Scope decisions (Discovery)

- **One school** per deployment — no multi-tenancy.
- **Login = username/email + password** — single primary method.
- **Student is the primary user** (signs in at launch), alongside teachers; admin/superadmin later.
- **MFA** is email-OTP only, opt-in via `FEATURE_MFA` (off by default).
- **No account locking** — abuse is handled by **failed-login tracking + timed backoff** and
  **rate limiting**, never by locking a user out permanently.
- **E01 is authentication only.** Account lifecycle — **creating accounts** (superadmin/admin
  provision and communicate them, students self-register later, teachers stay admin-managed),
  **email verification**, **enable/disable**, and **profile editing** — moves to a future
  **Users epic**, together with **RBAC** (roles & permissions).

## Security model

- **Access token** — short-lived, stored **in memory** (lost on tab close).
- **Refresh token** — long-lived, stored in an **httpOnly cookie**, **rotated** on each refresh.
- Core endpoints: `POST /auth/login`, `GET /auth/session`, `POST /auth/refresh`, `POST /auth/logout`.
  Each feature below adds its own endpoints.
- Data model in [entities.md](../common/entities.md); endpoints in
  [endpoints.md](../common/endpoints.md); full contract in [openapi.yaml](../common/openapi.yaml).

## Feature flags

| Flag          | Default | Controls                                  |
| ------------- | ------- | ----------------------------------------- |
| `FEATURE_MFA` | off     | Email-OTP second factor at login (US0110) |

## Phases (roadmap)

| Phase             | Theme                | User Stories                   |
| ----------------- | -------------------- | ------------------------------ |
| **P1 — MVP**      | Get in & stay in     | US0101                         |
| **P2 — Recovery** | Don't get locked out | US0102, US0103, US0104, US0105 |
| **P3 — Hardening**| Resist abuse         | US0106, US0107, US0108, US0109 |
| **P4 — Advanced** | Extra assurance      | US0110, US0111, US0112         |

## User Stories

> One User Story per feature. Each US file holds its requirements and its Technical
> Stories (frontend and backend kept as **separate** TS — one TS never spans both sides).

| ID     | Phase | User Story                      | Covers                                                                    | Status |
| ------ | ----- | ------------------------------- | ------------------------------------------------------------------------- | ------ |
| US0101 | P1    | Login & Session                 | login, session restore, silent refresh, logout, route protection — [file](./US0101-login_and_session.md) | Done   |
| US0102 | P2    | Change password                 | logged-in user changes own password — [file](./US0102-change_password.md) | Conception |
| US0103 | P2    | Forgot / reset password         | request reset email, set new password via token — [file](./US0103-forgot_password_reset.md) | Conception |
| US0104 | P2    | Forced password change          | `mustChangePassword` → change on next login — [file](./US0104-forced_password_change.md) | Conception |
| US0105 | P2    | Password policy                 | enforce min length / strength on set/change/reset — [file](./US0105-password_policy.md) | Conception |
| US0106 | P3    | Failed-login tracking + backoff | track `LoginAttempt`, progressive delay (no lock) — [file](./US0106-failed_login_tracking.md) | Conception |
| US0107 | P3    | Rate limiting                   | throttle auth endpoints per IP/account — [file](./US0107-rate_limiting.md) | Conception |
| US0108 | P3    | Audit log                       | record significant auth actions, viewable by admins — [file](./US0108-audit_log.md) | Conception |
| US0109 | P3    | Login history                   | last login + recent activity for user/admin — [file](./US0109-login_history.md) | Conception |
| US0110 | P4    | MFA (email OTP)                 | email-OTP second factor behind `FEATURE_MFA` — [file](./US0110-mfa_email_otp.md) | Conception |
| US0111 | P4    | Session management              | list active sessions, revoke / log out everywhere — [file](./US0111-session_management.md) | Conception |
| US0112 | P4    | Remember-me / trusted device    | opt-in longer session on a trusted device — [file](./US0112-remember_me.md) | Conception |

> **Out of scope → future Users epic:** account creation (admin-provisioned & student
> self-registration), email verification, enable/disable, profile editing, and RBAC
> (roles & permissions). E01 covers **authentication only**.

## Progress

- **📝 Conception:** US0102, US0103, US0104, US0105, US0106, US0107, US0108, US0109, US0110, US0111, US0112
- **🔎 To validate:** —
- **⏸️ Standby:** —
- **🟥 To Do:** —
- **🟨 In Progress:** —
- **🟩 Done:** US0101
