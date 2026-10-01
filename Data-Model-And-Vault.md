# Data Model and Vault Contract

This page documents on-disk contracts and app-level persisted data used by Metis.

## Vault Layout

A Metis vault is a local folder containing markdown notes and optional assets.

Default folders:

- `daily/`
- `meetings/`
- `summaries/`
- `handwritten/` (optional `handwritten/Supernote/` when the Supernote plugin is enabled)
- `assets/`

Vault marker:

- `.metis/vault.json` indicates a converted/initialized Metis vault.

## Note Format

- Notes are stored as `.md` files.
- `.note` binaries from Supernote sync stay on disk under `handwritten/Supernote/` but are hidden in the file tree. The editable note is a sibling `.md` (`type: supernote`, `source_note`) with `![[file.note]]`. Pull timestamps live in `.metis/supernote-sync.json` (not in the markdown), so an open editor is not overwritten.
- YAML frontmatter is optional and used for indexed metadata.

Common indexed keys:

- `status` (draft, in-progress, review, done, archived)
- `aliases` (string array)
- `date` (ISO date string)

## Task Aggregation Contract

- Task Manager drafts aggregated tasks to `summaries/todo.md`; the user must Apply before the file is written.
- Only incomplete markdown tasks are included in scan output.
- Source-note wikilinks are included per task line.
- Optional due dates are supported inline: `(due: YYYY-MM-DD)`.
- Vault Task Sync confirms, then applies checkbox changes bidirectionally between `summaries/todo.md` and source notes.

## Planner Persistence Contract

Planner data is stored as **versioned JSON on disk**, not in vault markdown files. Choose **Shared** (app data, same across vaults using shared mode) or **Vault** (`.metis/planner/` inside the vault). See [Planner Module](Planner-Module).

| File (under active planner dir) | Purpose |
|-----|---------|
| `manifest.json` | Daily logs, weekly/monthly reviews, tracker |
| `templates.json` | Recurring plan templates |
| `layout-templates.json` | Block labels and default review copy |
| `goals.json` | Goals tab sections |
| `reviews.json` | Performance Reviews grid |
| `field-heights.json` | Resizable editor heights |
| `mirror-state.json` | Vault backup metadata (shared mode only) |

Important:

- **Vault planner** mode travels with vault folder backups.
- **Shared planner** mirrors to `<vault>/.metis/planner/` on save for registered vaults still in shared mode.
- Legacy webview `localStorage` keys migrate once into shared planner on first load.
- Full planner architecture: **[Planner Module](Planner-Module)**.

## App-Global vs Vault-Scoped Data

| Data | Storage | Scoped to vault? |
|------|---------|------------------|
| Notes (`.md`), assets, canvases | Vault folder on disk | Yes |
| Task Manager `summaries/todo.md` | Vault folder | Yes |
| Planner JSON (shared mode) | OS app-data `planner/` | **No — profile-wide** |
| Planner JSON (vault mode) | `<vault>/.metis/planner/` | **Yes** |
| Core / community plugins | `<vault>/.metis/core-plugins.json`, `community-plugins.json`, `plugins/<id>/` | **Yes** |
| Supernote pull metadata | `<vault>/.metis/supernote-sync.json` | **Yes** (device date + last pull; last *shown* is localStorage) |
| Personas, AI settings, API keys | OS app-data directory | **No — global** |
| Agent run log | OS app-data `agent-run-log.json` + `agent-run-transcripts/` | **No — global** |
| Pinned / recent note lists | `settings.json` → `vaultNoteNavigation[vaultPath]` | Per-vault paths inside global settings file |
| Supernote device IP / port / interval | `settings.json` (`supernoteDeviceIp`, `supernoteDevicePort`, `supernoteSyncIntervalMinutes`) | App-global; not stored in the vault |
| Backlink index | Zustand (rebuilt on enrich) | Per open vault session |
| Last opened vault path | `localStorage` (`metis_last_vault_path`) | Hint only; each window has its own `CurrentVault` |

## Personas and Settings Persistence

- Stored in OS app-data directory (outside vault):
  - `personas.json`
  - `settings.json` — includes global UI prefs (`editorBgPresetId`, `editorBgCustomColor`, hotkeys, …) and per-vault **`vaultNoteNavigation`** (`pinned` + `recent` note paths keyed by vault root path)
  - `agent-run-log.json` — run index (previews + metadata, max 1000)
  - `agent-run-transcripts/{id}.json` — full request/response bodies, loaded on demand
- Shared across vaults for the same app profile.

**Runtime indexes (not persisted):** Zustand `noteIndex` (frontmatter metadata) and `backlinkIndex` (incoming wikilink map) are rebuilt on vault open via `enrichNoteIndex()` and patched while editing. See [Metadata and Note Index](Metadata-And-Note-Index).

## Asset Handling

- Clipboard-pasted images are written via `save_asset` into `assets/`.
- Markdown/preview asset rendering validates vault-local path containment.
