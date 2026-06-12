# Structure & Routing

> **Convention doc — where code lives.** How we lay out folders and wire routing.
> For *how to write* the code (naming, presentation/logic, error handling, layers),
> see [coding_conventions.md](./coding_conventions.md).
>
> Read **Common** always, then **Frontend** (`madrassa-ai-app`) or **Backend**
> (`madrassa-ai-back`) for the active repo.

---

## 1. Common

Applies to both repos:

- **Feature-based.** Code is organized by feature, each feature **self-contained**
  so it can be deleted, moved, or onboarded on its own.
- **Public API via `index.ts`.** A feature exposes what it offers through a single
  `index.ts`; other code imports from there, not from inner files.
- **Tests are co-located** with the code they cover (never a separate top-level test
  folder).
- **Shared vs feature code.** Code used across features lives in a shared folder
  (`shared/` on the frontend, `common/` on the backend); code used by a single
  feature stays inside that feature.

---

## 2. Frontend (`madrassa-ai-app`)

### Feature-based folder structure

```
src/
  features/
    products/
    users/
  shared/
    ui/          → design system primitives (Button, Input, Card)
    hooks/       → cross-feature hooks
    components/  → cross-feature shared components
```

### Per-feature internal structure

```
features/
  products/
    components/
    api/          → data fetching for the feature
    hooks/        → logic & data handling
    pages/        → route-level pages
    types/
    utils/
    constants/
    index.ts      → public exports
```

### Per-component folder (co-located)

Each component has its own folder with co-located styles and tests:

```
UserCard/
  UserCard.tsx
  UserCard.module.css
  UserCard.test.tsx
  index.ts
```

### Route config

```
pages/ → route view components (thin, connect routing to children)
routes/
  index.tsx         → all Routes defined here
  paths.ts          → path constants (Home: '/', Products: '/products', …)
  RouteGuard.tsx    → optional route guard wrapper
```

- `pages/` for route views only — no routing logic.
- `routes/` for routing config only; `paths.ts` centralizes all path strings.
- A **route guard** wraps routes that need a condition checked before rendering
  (e.g. redirect when some requirement isn't met).

### Logic placement

Logic is extracted into **hooks** — no container/wrapper components:

```
hooks/useUsers.ts → all data/logic (fetch, state, filtering)
UserList.tsx      → just presentation, calls useUsers()
```

---

## 3. Backend (`madrassa-ai-back`)

### Feature-based + layered structure

```
src/
  features/
    <feature>/
      controllers/   → handle HTTP requests & responses
      services/      → business logic
      repositories/  → database queries / data access
      utils/         → feature-specific helpers (only if not shared)
      # tests live alongside the files above
  common/            → shared code, middleware, utilities, db connections
```

Each feature is self-contained; the same delete/move/onboard property as the
frontend. Cross-cutting code (middleware, db connection, shared utilities) lives in
`common/`. The behavior of each layer is defined in
[coding_conventions.md](./coding_conventions.md#3-backend).
