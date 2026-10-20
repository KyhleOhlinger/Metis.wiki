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

### Open vault (sequence)

```
User → pick_folder (async dialog)
     → open_vault(path)
         Rust: CurrentVault[window], build_file_tree → VaultData
     → useStore.setVault → noteIndex (names/paths), enrichNoteIndex (background: frontmatter + backlinkIndex)
     → usePluginStore.loadForVault (`.metis/` core + community plugin lists)
     → set_vault_watch → vault-changed on structural FS events

Multi-window: File › Open Vault → open_vault_window → new window ?vault=…
```

Last vault path hint: `localStorage` `metis_last_vault_path` (per-window `CurrentVault` is authoritative).

## Editor and Save Lifecycle

1. User edits note in CodeMirror.
2. Frontend updates `activeFileContent` and metadata-derived indexes.
3. Debounced save invokes `save_note`.
4. Backend enforces vault boundary and writes to disk.

```
CodeMirror update → setActiveFileContent → isDirty, noteIndex refresh
                 → 1 s debounce → save_note → markSaved
```

Watcher ignores `Modify(Data)` so auto-save does not refresh the sidebar tree.

## Settings and hotkeys lifecycle

1. Frontend loads `settings.json` via `load_settings` (`usePersonaStore.loadFromDisk`).
2. `syncMenuAccelerators(settings)` pushes hotkey overrides to the native menu bar (`sync_menu_accelerators` IPC).
3. `useGlobalKeybindings` and the editor keymap compartment apply overrides on the next render / reconfigure.
4. On `save_settings` (any `updateSettings` patch), accelerators sync again after disk write.

→ [Settings and Preferences](Settings-And-Preferences)

## AI Run Lifecycle

1. User runs persona with a scope (**No Selection** skips note retrieval; **Planner** loads the active planner, minus any Settings exclusions).
2. Frontend builds context (direct / TF-IDF / scout) and streams response.
3. Tool calls route through validated write paths (`agent_write_note` or guarded local merges + save).
4. Responses/history are persisted per current settings.

```
Run → buildSmartContext (summaries → tier pick → get_files_content)
    → loadAgentVisionImages (if Include images is checked; referenced vault rasters, max 8)
    → streamResponse (text + optional image parts) → onChunk / onDone
    → toolCalls? → agent_write_note or merge + save_note
    → syncUiAfterDiskWrites when active file touched
    → addHistory (if storeAiHistory)
```

Folder/vault scopes: `estimateContextEgress` + confirm before run. **Planner** scope always confirms (PTO/trips may be included). See [AI Subsystem](AI-Subsystem).

## Planner Runtime Notes

- Planner JSON lives in `<vault>/.metis/planner/`. See [Planner Module](Planner-Module) and [Data Model and Vault Contract](Data-Model-And-Vault).
- `DailyTaskGrid.tsx` hydrates React state on mount. `planner/plannerStorage.ts` and `planner/plannerPersistence.ts` own types and debounced disk saves.
- Reads and writes go through `planner_load_files` and `planner_save_files`. Those commands accept only the vault registered for this window.
- Tracker sync applies date-based overrides/banners in Daily Log views (tracker is source-of-truth for tracked dates).
- Country/region holiday imports call `date.nager.at` and merge by date (requires CSP/capability allowlist).

## Drag-and-drop move

```
pointer drag on tree node → ghost follows cursor (DOM, no React re-render)
drop on folder → move_path → refreshVault
drop on persona chip → setPendingScope → Command Center AI run
```

## Operational Guardrails

- Prefer backend command boundaries for all filesystem mutations.
- Keep network domains synchronized between:
  - `src/utils/providerUrlSafety.ts` (`PACKAGED_HTTPS_HOSTS`)
  - `src-tauri/capabilities/default.json`
  - `src-tauri/tauri.conf.json` (`connect-src`)
- Treat frontend state as untrusted input to backend commands.
