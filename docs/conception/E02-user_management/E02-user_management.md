# E02 — User management

> **Status: seed / draft.** This Epic was split out of [E01 Authentication](../E01-authentication/E01-authentication.md)
> so auth stays focused. The notes below are captured for later — the Epic still needs its own
> **Discovery → Requirements → Design** pass before any build. Nothing here is final.

## Goal

- Manage **who exists** in the system and the state of their accounts — separate from
  **authentication** (proving identity), which lives in E01.
- Cover the full **account lifecycle**: how accounts are created, verified, edited, and deactivated.

## Who uses it (personas)

> See [project_overview.md](../project_overview.md) for the product personas.

- **Superadmin** — creates any account; bootstraps the system.
- **Admin** — creates and manages accounts once they exist.
- **Teacher** — managed by admins (no self-service account creation).
- **Student** — primary user; provisioned by staff at first, self-registers in a later phase.

## Why we need it

- Auth can verify a credential, but **someone has to create and govern the accounts** behind it.
- Offboarding, profile accuracy, and (later) role-based access all need a home that isn't auth.

## Account-creation model (the key decision to capture)

1. **Phase 1 — staff-provisioned.**
   - **Superadmin** creates accounts (students, teachers, admins) and **communicates the
     credentials** to them (e.g. a temporary password).
   - Once **Admins** exist, they can create accounts too.
   - New accounts start with a **temporary password → forced change on first login**
     (the auth side is already covered by [E01 / US0104](../E01-authentication/US0104-forced_password_change.md)).
2. **Phase 2 — student self-registration.**
   - **Students** can sign up themselves, gated behind a feature flag (off by default), and must
     **verify their email** before use. Default role is the lowest-privilege.
   - **Teachers stay admin-managed** — no self-registration for teachers.

## Candidate User Stories (to refine)

> Drafts moved here from E01. IDs are provisional; flesh each into its own file during this
> Epic's Requirements/Design pass.

| ID     | User Story                  | Covers                                                                                  | Status     |
| ------ | --------------------------- | --------------------------------------------------------------------------------------- | ---------- |
| US0201 | Account provisioning        | superadmin/admin create accounts + temp password + `mustChangePassword`, communicate credentials | Conception |
| US0202 | Student self-registration   | public sign-up behind a feature flag (off by default), lowest-privilege, requires verification    | Conception |
| US0203 | Email verification          | confirm email ownership on register / email change (single-use, expiring token)         | Conception |
| US0204 | Enable / disable account    | admin deactivates/reactivates (`isActive`); revoke sessions on disable; soft, reversible | Conception |
| US0205 | Profile editing             | user edits own display name; email change with re-verification                          | Conception |
| US0206 | Roles & permissions (RBAC)  | assign roles, gate actions by permission — **may split into its own Epic**              | Conception |

## Notes & links

- Shares the data model in [entities.md](../common/entities.md) (`User`, `Role`, `Permission`,
  `UserRole`, `RolePermission`) — already sketched there.
- Password-setting flows here **reuse the auth password policy** ([E01 / US0105](../E01-authentication/US0105-password_policy.md)).
- Account-lifecycle actions should be **audited into the same `AuditLog`** as auth
  ([E01 / US0108](../E01-authentication/US0108-audit_log.md)), via the shared `audit()` helper.
- Feature flag for self-registration (name TBD, e.g. `FEATURE_SELF_REGISTER`) is **off by default**.

## Progress

- **📝 Conception:** US0201, US0202, US0203, US0204, US0205, US0206
- **🔎 To validate:** —
- **⏸️ Standby:** —
- **🟥 To Do:** —
- **🟨 In Progress:** —
- **🟩 Done:** —
