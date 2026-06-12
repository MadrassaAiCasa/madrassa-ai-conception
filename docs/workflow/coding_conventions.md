# Coding Conventions

> **Convention doc — how to write code.** Naming, presentation/logic split, error
> handling, layer responsibilities. For *where code lives* (folders, routing), see
> [project_structure_and_routing.md](./project_structure_and_routing.md).
>
> **Audience:** the Claude agent working on the project. Read **Common** always, then
> **Frontend** _or_ **Backend** depending on the active repo.

---

## 0. How the agent works (read first)

- Always consult the **`docs/`** folder before and during work (see [docs_guide.md](../docs_guide.md)):
    - **`workflow/`** — how we work: this file, structure & routing, git flow.
    - **`conception/`** — Epics, User Stories, and Technical Stories (what we need and how);
      `common/` holds shared API contracts, entities, and schemas.
    - **`implementation/`** — what was actually built, mirroring the conception Epic folders.
- Follow the **rules and structure** strictly. Implementation details are free as long as the rules are respected.
- Keep the current Epic's **Progress board** up to date — the checkpoint so work resumes cleanly after a pause.
- Formatting and linting are enforced by tooling (formatter + linter + pre-commit hook); a commit won't pass with issues. Still follow the conventions up front to avoid friction.

---

## 1. Common (frontend + backend)

### Naming

- **camelCase** for variables and functions.
- **PascalCase** for components and classes.
- (Largely covered by the linter, but follow it anyway.)

### Tests

- **High coverage is expected** — tests are cheap to generate, so aim high.
- Tests sit **alongside the code** they cover (see [structure](./project_structure_and_routing.md#1-common)).
- **Validate inputs** before processing, on both sides.

### Comments

- **JSDoc only for complex functions.**
- Brief comments for non-obvious / "weird" variables.
- Keep otherwise-clear code comment-free.

### Documentation

- Code-level docs follow the comment rules above.
- Feature/task documentation lives in **`docs/conception/`** and **`docs/implementation/`** — not scattered in code.

---

## 2. Frontend

### Presentation vs logic

- **Components = presentation only** (UI + style).
- **Hooks = logic and data.** Keep presentation separated from logic — no
  container/wrapper components needed.

### Error handling

- **Error boundaries** to catch React component errors.
- **try/catch** for async operations and complex logic.
- Show **friendly, specific** user-facing messages (avoid a generic "something went
  wrong" when a clearer message is safe); log detailed errors for debugging.

### Performance

- Avoid unnecessary re-renders.
- Lazy-load components where it helps.
- Keep bundle size in mind.

---

## 3. Backend

### Layer responsibilities

- **Controllers** — receive HTTP requests, return responses; **no business logic**.
- **Services** — business logic; orchestrate repositories and utilities.
- **Repositories** — database access only (MongoDB / future Redis).
- **Utilities** — shared helpers (shared folder if used everywhere, feature folder if local).

### Error handling

- **try/catch** around async work and data access; never let raw errors leak to the client.
- Return **consistent, typed error responses**; log details server-side, expose only what's safe.
- **Validate and sanitize inputs** at the controller boundary before they reach services.

---

## 4. Git workflow

> Branching strategy is in [git_flow_and_branching.md](./git_flow_and_branching.md);
> the phase-based process and validation gate are in [CLAUDE.md](../../CLAUDE.md).

### Per-task loop

For each task (User Story / Technical Story) inside the feature branch:

1. Implement the task.
2. **Write tests and run them.**
3. If tests pass, **ask the user to validate** (manual test).
4. **User validates** → stage files and **commit**, then move on.
   **User requests changes** → adjust and repeat.

### Commit message format

Conventional Commits `<type>(<ref>): <subject>` — `<ref>` is the `US`/`TS` reference.

```
feat(TS010105): add login form

Add the login UI and data wiring. Presentation only;
logic handled by the useAuth hook. Includes unit tests.
```

---

## 5. Quick checklist

- [ ] Read `docs/docs_guide.md` and the relevant Epic/User Story under `docs/conception/`.
- [ ] Follow **Common** + the active repo's section (**Frontend** or **Backend**).
- [ ] Keep presentation and logic separated (frontend) / respect layers (backend).
- [ ] Write tests alongside the code; aim for high coverage.
- [ ] Update the Epic file's Progress board.
- [ ] Per task: code → test → ask to validate → commit on approval, else adjust.
- [ ] End of feature: validate, fix commits if needed, push, open PR to `develop`.
