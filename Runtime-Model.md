# Runtime Model

Metis runs as a Tauri desktop app with a React frontend and a Rust backend. This page describes what executes where and how state moves across boundaries.

## Process Boundaries

- Frontend (`src/`): React UI, CodeMirror editor, planner UI, AI orchestration.
- Backend (`src-tauri/src/lib.rs` + modules): filesystem commands (`vault_fs/`), watcher, OS dialogs, secure path validation, persistence helpers (`settings.rs`).
- Network egress:
  - Webview `fetch` (CSP-controlled)
  - `tauri-plugin-http` (capability allowlist-controlled)

## Window Model

- Each Tauri window has isolated backend state keyed by window label:
  - `CurrentVault`: active vault path for that window
  - `WatcherState`: active filesystem watcher for that window
- Opening another vault can create a new window (`open_vault_window`) using `?vault=` bootstrap.

## Vault Lifecycle

1. User selects folder (`pick_folder`).
2. Frontend invokes `open_vault`.
3. Backend validates path, ensures required folders, builds file tree, records `CurrentVault`.
4. Frontend hydrates store and starts watcher via `set_vault_watch`.
5. `vault-changed` events trigger debounced refresh in frontend.

## Editor and Save Lifecycle

1. User edits note in CodeMirror.
2. Frontend updates `activeFileContent` and metadata-derived indexes.
3. Debounced save invokes `save_note`.
4. Backend enforces vault boundary and writes to disk.

## AI Run Lifecycle

1. User runs persona with a scope.
2. Frontend builds context (direct / TF-IDF / scout) and streams response.
3. Tool calls route through validated write paths (`agent_write_note` or guarded local merges + save).
4. Responses/history are persisted per current settings.

## Planner Runtime Notes

- Planner data is **global across vaults** — persisted in webview `localStorage` keys (see [Planner Module](Planner-Module) and [Data Model and Vault Contract](Data-Model-And-Vault)).
- `DailyTaskGrid.tsx` hydrates React state on mount; `planner/plannerStorage.ts` owns manifest types and `localStorage` read/write helpers; debounced saves persist planner data.
- Tracker sync applies date-based overrides/banners in Daily Log views (tracker is source-of-truth for tracked dates).
- Country/region holiday imports call `date.nager.at` and merge by date (requires CSP/capability allowlist).
- Planner does not invoke vault-bound Rust commands for its core read/write path.

## Operational Guardrails

- Prefer backend command boundaries for all filesystem mutations.
- Keep network domains synchronized between:
  - `src-tauri/capabilities/default.json`
  - `src-tauri/tauri.conf.json` (`connect-src`)
- Treat frontend state as untrusted input to backend commands.
