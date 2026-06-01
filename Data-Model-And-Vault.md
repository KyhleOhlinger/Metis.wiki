# Data Model and Vault Contract

This page documents on-disk contracts and app-level persisted data used by Metis.

## Vault Layout

A Metis vault is a local folder containing markdown notes and optional assets.

Default folders:

- `daily/`
- `meetings/`
- `summaries/`
- `assets/`

Vault marker:

- `.metis/vault.json` indicates a converted/initialized Metis vault.

## Note Format

- Notes are stored as `.md` files.
- YAML frontmatter is optional and used for indexed metadata.

Common indexed keys:

- `status` (draft, in-progress, review, done, archived)
- `aliases` (string array)
- `date` (ISO date string)

## Task Aggregation Contract

- Task Manager writes aggregated tasks to `summaries/todo.md`.
- Only incomplete markdown tasks are included in scan output.
- Source-note wikilinks are included per task line.
- Optional due dates are supported inline: `(due: YYYY-MM-DD)`.
- Vault Task Sync applies checkbox changes bidirectionally between `summaries/todo.md` and source notes.

## Planner Persistence Contract

Planner data is **app-global** (cross-vault): it is stored in the Tauri webview’s **`localStorage`**, not in vault markdown files. Switching vaults or opening a second vault window on the same machine shows the **same** planner state.

| Key | Purpose |
|-----|---------|
| `metis_daily_task_view_v1` | Manifest: daily logs, weekly reviews, monthly review, tracker (`DailyTaskGrid.tsx`) |
| `metis_daily_task_templates_v1` | Recurring plan templates |
| `metis_planner_layout_templates_v1` | Editable block labels and default review copy |
| `metis_planner_goals_v1` | Goals tab sections |
| `metis_planner_reviews_v1` | Performance Reviews grid |

Important:

- Planner state does **not** travel with vault backups unless you separately export webview storage.
- Historical entries are preserved when template structure changes; new template rules apply from the current date onward.
- Full planner architecture: **[Planner Module](Planner-Module)**.

## App-Global vs Vault-Scoped Data

| Data | Storage | Scoped to vault? |
|------|---------|------------------|
| Notes (`.md`), assets, canvases | Vault folder on disk | Yes |
| Task Manager `summaries/todo.md` | Vault folder | Yes |
| Planner manifest, templates, goals, reviews | `localStorage` | **No — global** |
| Personas, AI settings, API keys | OS app-data directory | **No — global** |
| Last opened vault path | `localStorage` (`metis_last_vault_path`) | Hint only; each window has its own `CurrentVault` |

## Personas and Settings Persistence

- Stored in OS app-data directory (outside vault):
  - `personas.json`
  - `settings.json`
- Shared across vaults for the same app profile.

## Asset Handling

- Clipboard-pasted images are written via `save_asset` into `assets/`.
- Markdown/preview asset rendering validates vault-local path containment.
