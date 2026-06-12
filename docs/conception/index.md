# Conception — Epic Index

> **Start here:** [project_overview.md](./project_overview.md) — the north-star vision
> (what Madrassa AI is, who it's for, and why). Every Epic traces back to it.

Master list of all Epics. Each row links to the Epic's main file, which holds
its description and User Stories. See
[docs_guide.md](../docs_guide.md) for how the docs are organized.

> **Workflow & conventions** (how we work — phases, git flow, coding conventions) are
> not Epics; they live in [../workflow/](../workflow/).

| ID  | Epic                | Goal                                                                | Main file                                                                       |
| --- | ------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| E00 | Project setup       | Structure, stack, formatting/linting, mock backend (FE + BE)        | [E00-project_setup.md](./E00-project_setup/E00-project_setup.md)                |
| E01 | Authentication      | Secure access — login, sessions, credentials, MFA, audit            | [E01-authentication.md](./E01-authentication/E01-authentication.md)             |
| E02 | User management     | Account lifecycle — provisioning, self-registration, profiles, RBAC | [E02-user_management.md](./E02-user_management/E02-user_management.md)           |

> **E02 is a seed/draft** — split out of E01 so authentication stays focused. It still needs its
> own Discovery → Requirements → Design pass before any build.
