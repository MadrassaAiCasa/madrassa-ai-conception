# Docs Guide

The **single source of truth** for how our docs work. Anyone — human or AI agent —
should read this and know where things live, how to write them, and how each phase
feeds the next.

---

## Repos

The project is split across separate Git repositories:

| Repo                       | Holds                                                            |
| -------------------------- | --------------------------------------------------------------- |
| **madrassa-ai-conception** | **All docs** (this repo): workflow, conception, implementation. |
| **madrassa-ai-app**        | **Frontend** code (React).                                      |
| **madrassa-ai-back**       | **Backend** code (Node/Express + MongoDB).                      |
| **madrassa-ai-ai-api** 🟥  | **AI API** — gateway to external AI providers. _Planned (name TBD), not created yet._ |

Docs live **separately** from the code they describe. When an implementation doc
points at real files, those files live in a code repo (`app` / `back` / `ai-api`), not here.

---

## The 4 Phases

| Phase                      | View                    | Produces                | Relation                                    |
| -------------------------- | ----------------------- | ----------------------- | ------------------------------------------- |
| **Discovery**              | Product idea            | **Epics**               | 1 Epic → many User Stories                  |
| **Requirements**           | End-user view           | **User Stories**        | 1 User Story → many Technical Stories       |
| **Design**                 | Technical view          | **Technical Stories**   | written inside the User Story file          |
| **Build / Implementation** | What was actually built | **Implementation docs** | one doc per User Story, organized by its TS |

Chain: **Epic → User Story → Technical Story → Build.**

---

## Folder Layout

Docs are organized into **three top-level folders**:

```
docs/
├── docs_guide.md            ← this file
│
├── workflow/                ← theory & process — NOT built, no epics/progress
│   ├── README.md            ← index of the process docs
│   ├── git_flow_and_branching.md
│   ├── coding_conventions.md
│   └── project_structure_and_routing.md
│
├── conception/              ← the plan (what we need + how)
│   ├── index.md             ← master Epic list
│   ├── project_overview.md  ← north-star vision
│   ├── common/              ← shared API contracts (entities, endpoints, openapi)
│   │
│   ├── E00-project_setup/                  ← one folder per Epic: E<NN>-snake_name
│   │   ├── E00-project_setup.md            ← Epic main file (same name as folder)
│   │   └── US0001-tech_stack.md
│   ├── E01-authentication/
│   │   ├── E01-authentication.md
│   │   └── US0101-login_and_session.md     ← a User Story file (+ its TS table)
│   └── E02-user_management/
│
└── implementation/          ← what got built, mirrors conception Epic folders
    └── E01-authentication/
        └── US0101-login_and_session-imp.md ← one file per US, organized by TS
```

- **`workflow/`** — how we work: process, git flow, coding conventions. Reference
  docs, not features. No Epic/US numbering, no progress board, no implementation.
- **`conception/`** — Epics → User Stories → Technical Stories. The plan.
- **`implementation/`** — mirrors `conception/` (same Epic folders), one `-imp`
  file per User Story, documenting what was actually built.

---

## Naming & references

- **Epic** — `E<NN>` (e.g. `E01`). Folder `E<NN>-snake_name`; its **main file has the
  same name as the folder**. Epic numbers: `E00` setup, `E01` authentication,
  `E02` user management.
- **User Story** — `US<EE><NN>` (Epic + 2 digits, e.g. `US0101`). File
  `US<EE><NN>-snake_title.md`.
- **Technical Story** — `TS<EE><NN><TT>` (US ref + 2 digits, e.g. `TS010101`).
  Defined **inside** the User Story's conception file (TS table).
- **Implementation file** — same US ref + `-imp` suffix (e.g.
  `US0101-login_and_session-imp.md`).

References travel across phases: point to `US0101` / `TS010101`, not a long title.

### Frontend / backend tasks (`-FE` / `-BE`)

A single task that is **the same work done in both code repos** (e.g. setting up
Prettier/ESLint) is written as **a pair sharing one ID** with `-FE`
(`madrassa-ai-app`) and `-BE` (`madrassa-ai-back`) suffixes — e.g. `TS000301-FE`
and `TS000301-BE`.

When the frontend and backend work is **genuinely different** (e.g. a login UI vs a
login endpoint), they are **separate tasks with their own IDs** — no suffix. One
task never spans both sides.

> This applies in **conception** (and progress boards). Implementation docs do not
> use the `-FE`/`-BE` split for now.

---

## What goes in each file

### Epic main file (`E<NN>-name.md`)

- **Goal**, **personas**, **why we need it**, **use cases**, security/contract notes.
- A **User Stories table** (ID · story · covers · status).
- A **Progress board** (lifecycle order: **Conception → To validate → Standby → To Do → In Progress → Done**).
  This is the dashboard — there is no central progress file; status lives per Epic.

### User Story file — conception (`US<EE><NN>-title.md`)

- The **user story** (`As a … I need … so that …`).
- **Description**, **Why**, **How it should work**, **What should be done (rules)**.
- A **Technical Stories table** (ID · TS · what to do · status), splitting `-FE`/`-BE`
  only where the same task runs in both repos.
- Link to its implementation file.

### User Story file — implementation (`…-imp.md`)

- **One file per User Story**, organized into a **section per Technical Story**.
- Documents what was actually built: real file paths (in `app`/`back`), key patterns,
  decisions, tests. Link back to the conception file.

---

## Rules

- `conception/index.md` is the master list of Epics — each row links to the Epic main file.
- Each Epic is a **folder**; the file named like the folder is its main file.
- Each User Story is **its own file** and contains its Technical Stories.
- `implementation/` mirrors `conception/` (same Epic folders), one `-imp` file per User Story.
- Process/convention docs live in `workflow/` — they are not Epics and have no progress board.
- Keep each Epic's **Progress board** current — that is where status is tracked.
