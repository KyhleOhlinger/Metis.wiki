# Metis.wiki

Canonical **public** architecture and developer documentation for [Metis](https://github.com/KyhleOhlinger/Metis) — a local-first, AI-augmented personal knowledge app (Tauri v2 + React).

## What lives here

| Artifact | Purpose |
|----------|---------|
| `*.md` pages | GitHub Wiki–style topics (hyphenated filenames) |
| `.order` | Sidebar order (one slug per line, no `.md`) |
| `Metis-Architecture.md` | Documentation hub (links to topic pages) |
| `Feature-Inventory.md` | User-facing capability map |
| `Extension-Guide.md` | How to extend providers, IPC, editor |
| `Metadata-And-Note-Index.md` | `noteIndex` and frontmatter pipeline |

## What does **not** live here

- **App changelog:** `Metis/specs/CHANGELOG.md` (timestamped dev log in the application repo)
- **End-user help:** `Metis/public/help.html` (in-app help window)
- **No duplicate `wiki/` folder** inside the Metis app repo — edit pages only in this repository

## Editing workflow

1. Add or edit a hyphenated page (e.g. `Feature-Name.md`).
2. Add the slug to `.order` if it should appear in the sidebar.
3. Link from [Home](Home) and related topic pages.
4. For behavior changes, append `Metis/specs/CHANGELOG.md` in the app repo in the same PR/session.
5. Keep [Metis-Architecture](Metis-Architecture) in sync for cross-cutting changes, or prefer focused topic pages to avoid drift.

## Audience

- **Contributors / maintainers** — architecture, IPC, security, build
- **Curious users** — [Glossary](Glossary), [Settings and Preferences](Settings-And-Preferences), [Editor Extensions](Editor-Extensions) (sticky syntax, links), in-app help

Current application version: **v0.9.14** (see [Release Notes](Release-Notes)).
