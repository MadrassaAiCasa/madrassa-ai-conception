# E00 — Project setup

**Goal:** put in place everything needed before/around feature work — tech stack,
formatting & linting, and the mock backend — across the two code repos
(`madrassa-ai-app` for the frontend, `madrassa-ai-back` for the backend).

> **Project structure & routing** is a convention, not a buildable task, so it lives
> in [workflow/project_structure_and_routing.md](../../workflow/project_structure_and_routing.md).

> **FE/BE tasks:** when a setup task is **the same work done in both repos** (e.g.
> formatting/linting tooling), it appears as a pair sharing one ID with `-FE` /
> `-BE` suffixes. When the frontend and backend work differs, they stay as
> distinct tasks with their own IDs. See [docs_guide.md](../../docs_guide.md).

## User Stories

| ID     | User Story                | Covers                                                                                                                          | Status             |
| ------ | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| US0001 | Tech stack                | FE: React, Redux Toolkit, MUI, axios, react-router, Vite, Vitest — [US0001-tech_stack.md](./US0001-tech_stack.md)             | FE Done · BE To Do |
| US0002 | Code formatting & linting | Prettier + ESLint + Husky + lint-staged — same setup in both repos — [US0002-code_formatting_and_linting.md](./US0002-code_formatting_and_linting.md) | FE Done · BE To Do |
| US0003 | Mock backend (MSW)        | MSW handlers + test setup (frontend only) — [US0003-mock_backend_msw.md](./US0003-mock_backend_msw.md)                         | FE Done            |

## Progress

- **📝 Conception:** —
- **🔎 To validate:** —
- **⏸️ Standby:** —
- **🟥 To Do:** US0001-BE, TS000201-BE, TS000202-BE, TS000203-BE
- **🟨 In Progress:** —
- **🟩 Done:** US0001-FE, US0002 (FE side), US0003
