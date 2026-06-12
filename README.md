# madrassa-ai-conception

**The documentation repo for Madrassa AI.** It holds the plan and the conventions;
the code lives in two sibling repos.

| Repo                       | Holds                                            |
| -------------------------- | ------------------------------------------------ |
| **madrassa-ai-conception** | All docs (this repo)                             |
| **madrassa-ai-app**        | Frontend code (React)                            |
| **madrassa-ai-back**       | Backend code (Node/Express + MongoDB)            |
| **madrassa-ai-ai-api** 🟥  | AI API — gateway to AI providers (planned, TBD)  |

## Layout

- **[CLAUDE.md](CLAUDE.md)** — how we work together (entry point: read it first).
- **[docs/docs_guide.md](docs/docs_guide.md)** — source of truth for how the docs are organized.
- **[docs/workflow/](docs/workflow/)** — process & conventions (git flow, coding conventions).
- **[docs/conception/](docs/conception/)** — Epics → User Stories → Technical Stories (the plan).
- **[docs/implementation/](docs/implementation/)** — what was actually built, mirroring conception.

Start with [docs/conception/project_overview.md](docs/conception/project_overview.md)
for the product vision, then [docs/conception/index.md](docs/conception/index.md)
for the Epic list.
