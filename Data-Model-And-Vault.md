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

Planner data is local-storage backed (device-local):

- `metis_daily_task_view_v1` — planner manifest data (daily logs, weekly reviews, monthly review state, tracker)
- `metis_daily_task_templates_v1` — cadence templates for auto-population
- `metis_planner_layout_templates_v1` — editable block labels/prompts/layout defaults

Important:

- Planner state does not automatically follow vault files unless exported/backed up separately.
- Historical entries are preserved when template structure changes; new template rules apply from current date onward.

## Personas and Settings Persistence

- Stored in OS app-data directory (outside vault):
  - `personas.json`
  - `settings.json`
- Shared across vaults for the same app profile.

## Asset Handling

- Clipboard-pasted images are written via `save_asset` into `assets/`.
- Markdown/preview asset rendering validates vault-local path containment.
