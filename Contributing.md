# Contributing

## Expectations

- Keep changes local-first and vault-safe.
- Follow existing architecture patterns unless the PR explicitly refactors them.
- Do not hardcode credentials, API keys, or secrets.

## Required Documentation Sync

For structural or behavior changes, update:

- **`Metis.wiki/`** — relevant topic pages first; add a [Release Notes](Release-Notes) bullet for user-visible changes
- **`Metis.wiki/.order`** — when adding a new wiki page (hyphenated filename, slug without `.md`)
- **`Metis/specs/CHANGELOG.md`** in the app repo (new top entry)
- **[Metis-Architecture](Metis-Architecture)** — hub only; update topic pages, not a monolithic duplicate
- **[Extension Guide](Extension-Guide)** — when adding providers, personas, commands, or CM6 extensions
- **[Feature Inventory](Feature-Inventory)** — when shipping user-visible capabilities

Do **not** create a `wiki/` directory inside the Metis app repo. The canonical wiki is this **`Metis.wiki`** repository (see [README](README)).

## Coding Guidelines

- Frontend: TypeScript + React, prefer narrow Zustand selectors for frequently rendered components.
- Backend: enforce vault boundary and canonical path checks for file operations.
- Security: validate input aggressively and fail closed on boundary checks.

## Testing and Validation

Current repository emphasizes manual smoke testing:

1. Open/create/convert vault flows
2. Editor source/visual modes and autosave
3. AI run and tool write paths
4. Planner daily/weekly/monthly/templates/tracker behaviors
5. Search and replace (editor + vault-wide)

When adding logic-heavy functionality, include or propose targeted automated tests where feasible.

## Pull Request Quality Bar

- Small, reviewable changesets with clear rationale.
- Explicit mention of security impact for filesystem/network changes.
- Docs updated in same PR when behavior changes.
