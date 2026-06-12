# US0001 — Tech Stack — Conception

> Reference doc: the libraries each side is built on and **why** each was chosen.
> This is an adoption/decision record — there is no separate implementation file.
>
> **Scope:** the **frontend** stack (`madrassa-ai-app`, `US0001-FE`) and the
> **backend** stack (`madrassa-ai-back`, `US0001-BE`). A **third code project — the
> AI API** (`madrassa-ai-ai-api`, name TBD) — is planned to isolate all talk with
> external AI providers; its stack is sketched at the end (not built yet).

## User story

- **As a** developer (or agent) joining the project,
- **I need** a clear list of the stack and the reason behind each choice,
- **so that** I build with the right tools and don't introduce redundant ones.

## Why we need it

- Keep the stack **consistent** — everyone reaches for the same library for the same job.
- Avoid **duplication** (e.g. two state or HTTP libraries).
- Make **onboarding** fast and **upgrades** deliberate.

## The stack (frontend)

### Language & build

- **TypeScript** — typed JS; catches errors early, better DX.
- **Vite** — fast dev server + build (`@vitejs/plugin-react`).

### UI

- **React 18** — component UI library.
- **MUI (`@mui/material`)** — ready-made, accessible component system.
- **Emotion (`@emotion/react`, `@emotion/styled`)** — styling engine MUI uses.

### State

- **Redux Toolkit (`@reduxjs/toolkit`)** — predictable global state (auth, etc.).
- **React-Redux** — React bindings for the store.

### Data / networking

- **axios** — HTTP client (interceptors for auth/refresh).

### Routing

- **react-router-dom v7** — client-side routing, guards, navigation.

### Testing

- **Vitest** — test runner (Vite-native).
- **@testing-library/react** + **jest-dom** — component testing.
- **jsdom** — DOM environment for tests.
- **MSW** — network-level mock backend (see [US0003](./US0003-mock_backend_msw.md)).

### Code quality

- **ESLint** (flat config) + **Prettier** + **Husky** + **lint-staged**
  — see [US0002](./US0002-code_formatting_and_linting.md).

## The stack (backend)

The API behind `madrassa-ai-app`: auth, user management, and the curriculum/content
data. It owns its own data and calls the **AI API** for anything model-related.

### Language & runtime

- **TypeScript** — same typed language as the frontend; shared mental model and tooling.
- **Node.js** — runtime.
- **Express** — minimal, well-understood HTTP framework (matches the existing dev stub).
- **tsx** (dev, watch) + **tsc** (build) — run TypeScript directly in dev, compile for prod.

### Database

- **MongoDB** — primary datastore (document model fits users, content, audit, sessions).
- **Mongoose** — ODM: schemas, validation, and typed models over MongoDB.
- **Redis** — _later_, optional: token/session store and rate-limit counters when we
  outgrow in-memory (see [E01 / US0107](../E01-authentication/US0107-rate_limiting.md)).

### Auth & security

- **jsonwebtoken** — signs/verifies short-lived JWT access tokens.
- **bcrypt** — password hashing (per the auth password policy).
- **cookie-parser** — reads the httpOnly, rotated refresh-token cookie.
- **helmet** — secure HTTP headers.
- **cors** — explicit allowed origin with credentials.
- **express-rate-limit** — throttles auth endpoints (E01 rate limiting / failed-login backoff).

### Validation & config

- **Zod** — runtime schema validation at the controller boundary; inferred TS types.
- **dotenv** — environment configuration (secrets, DB URL, feature flags).

### Email & networking

- **Nodemailer** — sends email (MFA email-OTP, password-reset links — E01).
- **axios** — HTTP client used to call the **AI API** service.

### Logging

- **pino** + **pino-http** — fast structured JSON logging and request logs.

### Testing & code quality

- **Vitest** — same runner as the frontend (consistency, one mental model).
- **supertest** — HTTP-level integration tests against the Express app.
- **ESLint + Prettier + Husky + lint-staged** — same tooling as the frontend
  (see [US0002](./US0002-code_formatting_and_linting.md)).

## The stack (ai)

> **🟥 TO DO** — planned third code project `madrassa-ai-ai-api` (name TBD). Not built
> or fully designed yet; the stack below is the intended direction, to be finalized in
> its own Epic.

A **separate service** that is the **single gateway to external AI providers**
(OpenAI, Anthropic, …). It encapsulates prompts, provider selection, retries, and
usage/cost tracking, and exposes our own stable endpoints for generating
curriculum-aligned **courses, exercises, and exams** (which a teacher then validates —
see [project_overview.md](../project_overview.md)).

**Why a third project (not part of the backend):**

- **Isolation** — provider API keys, billing, and rate limits stay in one place.
- **Swappable providers** — the backend depends on our API, not on any vendor SDK.
- **Independent scaling** — heavy generation workloads scale separately from the core API.

**Planned stack:** **TypeScript + Node + Express** (same base as the backend), the
provider SDKs (**`@anthropic-ai/sdk`**, **`openai`**), **Zod** for I/O contracts, and
the shared **ESLint/Prettier/Husky** tooling. A job queue (e.g. BullMQ + Redis) may be
added later for long-running generations. _Details to be designed in its own Epic._

## What should be done (rules)

- **One library per job** — don't add a second state/HTTP/routing/styling lib.
- **New dependencies are a decision** — justify the need and add it here.
- **Prefer the stack's idioms** (RTK slices, MUI `sx`, RTL queries) over ad-hoc patterns.
- **Pin via the lockfile**; upgrade major versions deliberately, not incidentally.

## Technical Stories

_None — this User Story is documentation only (the stack is adopted, not built).
Versions are tracked in `package.json`._
