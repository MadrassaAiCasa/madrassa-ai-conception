# Code Formatting & Linting — Conception

> Implementation: [US0002-code_formatting_and_linting-imp.md](../../implementation/E00-project_setup/US0002-code_formatting_and_linting-imp.md)

## Why we need it

Code style and quality must stay **consistent across everyone** (humans and the
agent) without relying on manual discipline. Issues should be caught **before
they enter the repo**, not in review.

## How it should work

- **Prettier** owns formatting (whitespace, quotes, semicolons).
- **ESLint** owns code quality (unused vars, hook deps, accessibility).
- A **pre-commit hook** runs these automatically on every commit, so bad code
  can't be committed.

## What should be done (rules)

- **Tooling enforces it, not people:** formatter + linter + a Git pre-commit hook.
- **Check staged files only** on commit, for speed.
- **Fail the commit** if any staged file fails formatting or linting.
- **Provide manual scripts** (format, lint, fix) so issues can be resolved before
  committing.
- The agent should still follow the conventions up front to avoid friction.

## Technical Stories

> This is the **same setup done in both repos**, so each task is a pair sharing one
> ID with `-FE` (`madrassa-ai-app`) and `-BE` (`madrassa-ai-back`) suffixes. The FE
> side is already done; the BE side is pending on the new backend repo.

| ID          | Technical Story            | What to do                                                                                                                                              | Status |
| ----------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| TS000201-FE | Prettier setup (frontend)  | Add Prettier with the project's formatting rules (`.prettierrc`) and `format` / `format:check` scripts.                                                 | Done   |
| TS000201-BE | Prettier setup (backend)   | Same Prettier rules and scripts in `madrassa-ai-back`.                                                                                                  | To Do  |
| TS000202-FE | ESLint setup (frontend)    | Configure ESLint (flat config) with TypeScript, React, React-Hooks and jsx-a11y plugins, plus per-file-type overrides and `lint` / `lint:fix` scripts. | Done   |
| TS000202-BE | ESLint setup (backend)     | Configure ESLint (flat config) with TypeScript for Node (no React/jsx-a11y plugins) plus `lint` / `lint:fix` scripts.                                   | To Do  |
| TS000203-FE | Pre-commit (frontend)      | Wire Husky + lint-staged so ESLint and Prettier run on staged files on every commit and abort it on failure.                                            | Done   |
| TS000203-BE | Pre-commit (backend)       | Same Husky + lint-staged pre-commit enforcement in `madrassa-ai-back`.                                                                                  | To Do  |
