# Tauri Backend

All backend logic lives in `src-tauri/src/main.rs`. The Rust backend handles file system operations, vault lifecycle, search, and persistence.

## Rust Crates

| Crate | Purpose |
|-------|---------|
| `tauri` v2 | Desktop shell + IPC |
| `tauri-plugin-dialog` | Native file/folder picker dialogs |
| `tauri-plugin-http` | CORS-free HTTP fetch for native Gemini API calls in production builds |
| `serde` + `serde_json` | JSON serialisation for IPC + payload validation before writes |
| `notify` v6 | Cross-platform recursive FS event watcher |
| `regex` | Pattern matching for vault-wide search and replace |
| `base64` | Clipboard image decode for `save_asset` |
| `spellbook` | Hunspell-compatible dictionary engine for spellcheck commands |
| `open` | Open URLs/paths in OS default apps |

## Command Categories

### Vault & File Tree
- `open_vault` — validate path, create missing default folders, walk directory tree, record vault in `CurrentVault`, return `FileNode` tree
- `create_vault` — create vault folder + default subfolders, record in `CurrentVault`, return initial tree
- `convert_vault_to_metis` — write `.metis/vault.json` marker to a foreign folder, create default subfolders, optionally back-fill minimal YAML frontmatter to existing `.md` files; emits `convert-vault-progress` events for live progress tracking

### File CRUD
`save_note`, `get_file_content`, **`get_file_contents_batch`** (read up to 100 vault `.md` paths in one call — used for frontmatter index enrichment; empty string per failed path), `create_note`, `create_folder`, `delete_path`, `rename_path`, `move_path`

### Smart Context (AI)
`get_file_summaries`, `get_files_content`, `get_folder_md_contents`

### Vault-Wide Search
`search_vault`, `replace_in_vault`

### Agent Writes
`agent_write_note` — create or overwrite a note at a vault-relative or absolute path; enforces `.md` extension; creates parent directories; path-traversal safe via `normalize_path`

### Assets & System
- `save_asset` — decode base-64 image, write to `assets/`, return vault-relative path
- `check_spelling` — batch spellcheck words against bundled Hunspell dictionaries
- `suggest_spelling` — return up to 5 suggestions per misspelled word
- `list_dictionaries` — list available bundled dictionary language codes
- `open_url` — open `https://` URL in OS default browser (scheme-validated)
- `reveal_in_finder` — reveal item in Finder / Explorer / xdg-open (injection-safe)
- `open_vault_window` — spawn a new Metis window pre-loaded with a vault via `?vault=` URL query param
- `set_vault_watch` — start recursive FS watcher; emits `vault-changed` Tauri events
- `pick_folder` — async native folder picker dialog (uses `mpsc::channel` + `spawn_blocking` to avoid macOS main-thread deadlock)

### Persistence
`load_personas`, `save_personas`, `load_settings`, `save_settings` — read/write JSON files in the OS app-data directory

## Tauri Events

| Event | Emitter | Payload | Consumer |
|-------|---------|---------|----------|
| `vault-changed` | `set_vault_watch` (FS watcher) | None | `App.tsx` — debounced `refreshVault()` |
| `convert-vault-progress` | `convert_vault_to_metis` | `ConvertProgress { step, current, total }` | `ConvertVaultModal.tsx` — live progress bar |

## Per-Window State

Two managed state structs keyed by Tauri window label:
- **`CurrentVault`** — tracks the vault path per window for boundary enforcement; file-operation commands look up their window's entry so the frontend cannot manipulate the trusted path
- **`WatcherState`** — holds each window's active FS watcher, indexed by window label; dropped when a new vault is opened in the same window

## Boundary Notes

- Most file I/O commands are vault-bound via `CurrentVault` + canonical path checks.
- Some commands are intentionally outside strict vault-bound file I/O enforcement (for OS/UI integration), such as `pick_folder` and `open_vault_window`.
- `reveal_in_finder` and `set_vault_watch` are now constrained to the active vault for the calling window.
- Spellcheck commands (`check_spelling`, `suggest_spelling`, `list_dictionaries`) operate on bundled dictionary resources rather than vault files.
- `convert_vault_to_metis` is now constrained to the active vault for the calling window and rejects path mismatch via canonical path comparison.

## Network Allowlist Notes

- Tauri HTTP permissions are allowlist-based in `src-tauri/capabilities/default.json`.
- CSP `connect-src` is allowlist-based in `src-tauri/tauri.conf.json`.
- Current allowlist includes:
  - AI providers (`api.openai.com`, `generativelanguage.googleapis.com`, `api.groq.com`, `api.perplexity.ai`)
  - Public holiday import feed (`date.nager.at`)
  - Optional custom provider or enterprise gateway hostnames when added to capabilities/CSP in a fork or private deployment
