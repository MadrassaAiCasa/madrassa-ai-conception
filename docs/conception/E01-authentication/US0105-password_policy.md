# US0105 — Password policy — Conception

> Phase: **P2 — Recovery** · Implementation: [US0105-password_policy-imp.md](../../implementation/E01-authentication/US0105-password_policy-imp.md)

## User story

- **As a** school admin responsible for security,
- **I need** every password to meet minimum strength rules wherever it is set,
- **so that** weak, easily-guessed passwords never protect sensitive school data.

## Description

- A **single, shared** password policy applied everywhere a password is created or changed:
  login is unaffected, but change, reset, and forced-change all enforce it (and so will account
  creation / registration in the future **Users epic**, reusing this same policy).
- Policy is **configurable** (min length, character classes) with sensible defaults.

## Why

- Without one shared rule set, each feature would drift and leave **weak spots**.
- Front and back must agree, but the **backend is the authority**.

## How it should work

- Define the rule set once (e.g. min length 8, at least one letter + one digit; optional
  symbol/upper rules). Defaults live in config; could be overridable by env later.
- **Backend** validates on every password-setting endpoint and returns structured errors.
- **Frontend** mirrors the same rules for **instant feedback** (strength meter / checklist),
  but treats the backend result as final.

## What should be done (rules)

- **One source of truth** for the rules, reused by all password-setting features
  (US0102, US0103, US0104 — and account creation / registration in the future Users epic).
- Backend **must** re-validate — frontend checks are UX only, never trusted.
- Error messages list **which rule failed**, not just "invalid password".

## Technical Stories

| ID       | Side     | Technical Story        | What to do                                                                                                    | Status     |
| -------- | -------- | ---------------------- | ------------------------------------------------------------------------------------------------------------- | ---------- |
| TS010501 | Backend  | Policy validator        | A reusable `validatePassword(value): { ok, failed[] }` module + config (min length, classes); wire it into every password-setting handler; return structured field errors. | Conception |
| TS010502 | Frontend | Shared rules + indicator | A frontend `passwordPolicy` util (mirrors backend rules) + a reusable `PasswordStrength`/checklist component used by all password forms; live validation as the user types. | Conception |
