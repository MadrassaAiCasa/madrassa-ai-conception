# US0110 — MFA (email OTP) — Conception

> Phase: **P4 — Advanced** · Implementation: [US0110-mfa_email_otp-imp.md](../../implementation/E01-authentication/US0110-mfa_email_otp-imp.md)
> Flag: **`FEATURE_MFA`** (off by default).

## User story

- **As a** security-conscious user (when the school enables it),
- **I need** a second step at login — a one-time code emailed to me,
- **so that** a stolen password alone can't get into my account.

## Description

- After a correct password, if MFA is on, login is **not complete** until the user enters a
  **one-time code (OTP) sent by email**. Only then are tokens issued.
- **Email OTP only** — no authenticator apps in this US.

## Why

- Passwords leak; a second factor sharply reduces account takeover.
- Email OTP needs no extra hardware/app — lowest friction for school students and staff.

## How it should work

- Flag-gated on **both** sides (`FEATURE_MFA`); when off, login behaves exactly as today.
- New entity **`OtpChallenge`** ( `id, userId, codeHash, expiresAt, attempts, consumedAt` ).
- Flow:
  1. `POST /auth/login` with valid password + MFA on → respond `200` with
     `{ mfaRequired: true, challengeId }` (no tokens yet) and **email a 6-digit code**.
  2. `POST /auth/mfa/verify` `{ challengeId, code }` → on match (unexpired, attempts left)
     issue access token + refresh cookie exactly like a normal login; audit.
- Code is short-lived (~5–10 min), **limited attempts**, single-use; resend is rate-limited
  ([US0107](./US0107-rate_limiting.md)).

## What should be done (rules)

- Tokens are issued **only after** OTP verification — never on the password step when MFA is on.
- Store only the **code hash**; enforce expiry + max attempts; consume on success.
- Backend is the gate for `FEATURE_MFA`; the frontend just renders the extra step when asked.
- No enumeration — a wrong code and an expired challenge return indistinguishable errors.

## Technical Stories

| ID       | Side     | Technical Story          | What to do                                                                                                      | Status     |
| -------- | -------- | ------------------------ | --------------------------------------------------------------------------------------------------------------- | ---------- |
| TS011001 | Backend  | OTP challenge + verify     | Behind `FEATURE_MFA`: split login into password-step (issue `OtpChallenge`, email code, return `mfaRequired`) + `POST /auth/mfa/verify` (validate code, issue tokens, audit). Resend endpoint, rate-limited. | Conception |
| TS011002 | Frontend | Two-step login UI         | Extend login hook/flow: when `mfaRequired`, show an `OtpForm` (6-digit code, resend, countdown) calling `authApi.verifyMfa()`; complete session on success. Render only when challenged. | Conception |
| TS011003 | Frontend | Mock + tests             | MSW handlers simulating the challenge/verify pair (with a mock flag) in mockStore; tests for happy path, wrong/expired code, attempt limits, and flag-off bypass. | Conception |
