# Tauri Backend

Backend logic lives under `src-tauri/src/`. `main.rs` is a thin binary entry (`metis::run()`); commands are registered in `lib.rs` and implemented in feature modules.

## Module Layout

| Module | Responsibility |
|--------|----------------|
| `lib.rs` | Tauri builder, plugin setup, `generate_handler![…]` |
| `vault_fs/meta.rs` | `DEFAULT_VAULT_DIRS`, `ensure_default_vault_dirs()`, frontmatter helpers |
| `vault_fs/commands/` | Vault open/create, file CRUD, tree walk, assets, `agent_write_note` (`sanitize`, `vault_open`, `read`, `write`, `tree_ops` modules) |
| `plugins.rs` | Vault-scoped core/community plugin config under `.metis/` |
| `ai_context.rs` | `get_file_summaries`, `get_files_content`, folder MD reads |
| `search.rs` | Vault-wide search and replace |
| `spellcheck.rs` | Hunspell via `spellbook` (`check_spelling`, `suggest_spelling`, `list_dictionaries`) |
| `security.rs` | Path normalization, vault canonicalization, trusted webview checks |
| `shell.rs` | Folder picker, reveal in Finder, URLs, multi-window spawn |
| `watcher.rs` | Recursive FS watcher → `vault-changed` events |
| `conversion.rs` | Foreign vault → Metis conversion + progress events |
| `menu.rs` | Native menu + `menu-event` bridge; `sync_menu_accelerators` updates accelerator labels from hotkey overrides |
| `types.rs` | Serde DTOs shared with the frontend |
| `state.rs` | `CurrentVault`, `WatcherState` per-window maps |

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
- `convert_vault_to_metis` — write `.metis/vault.json` marker to the active vault, create default subfolders, optionally back-fill minimal YAML frontmatter. A note that cannot be read, or a frontmatter write that fails, stops the conversion. Emits `convert-vault-progress` for live progress.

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
- `read_vault_image_base64` — read a vault-local raster image as base-64 for vision OCR and agent image context (png/jpeg/gif/webp/avif/bmp; max 15 MB; vault-bounded)
- `check_spelling` — batch spellcheck words against bundled Hunspell dictionaries
- `suggest_spelling` — return up to 5 suggestions per misspelled word
- `list_dictionaries` — list available bundled dictionary language codes. Rejects the help window.
- `open_url` — open `http://` or `https://` URL in OS default browser (scheme-validated)
- `allow_in_app_webview_navigation` — Tauri `on_navigation` hook; blocks http(s) in-webview navigation and opens externally instead
- `reveal_in_finder` — reveal item in Finder / Explorer / xdg-open (injection-safe)
- `open_vault_window` — spawn a new Metis window pre-loaded with a vault via `?vault=` URL query param
- `set_vault_watch` — start recursive FS watcher; emits `vault-changed` Tauri events
- `pick_folder` — async native folder picker dialog (uses `mpsc::channel` + `spawn_blocking` to avoid macOS main-thread deadlock)
- `sync_menu_accelerators` — apply frontend-built accelerator map to native menu items (`open_settings`, `new_note`, `save`, `toggle_sidebar`, etc.)

### Persistence
`load_personas`, `save_personas`, `load_settings`, `save_settings` — read/write JSON files in the OS app-data directory

`load_vault_plugins`, `set_core_plugin_enabled`, `set_plugin_restricted_mode`, `set_community_plugin_enabled`, `install_plugin_from_folder`, `install_community_plugin_files`, `uninstall_community_plugin`, `read_community_plugin_styles` — vault `.metis/` plugin config (see [Plugins](Plugins))

`ensure_supernote_folder`, `sync_supernote_browse_access`, `get_supernote_sync_meta` — create `handwritten/Supernote/` and pull Browse & Access listings over LAN IPv4 with **reqwest** (`spawn_blocking`) on every OS, including packaged macOS. Destination IP must be RFC1918 or Tailscale CGNAT. Pull metadata is `.metis/supernote-sync.json` (vault-bound `.note` paths only).

`render_supernote_page` — vault-bound `.note` → PNG page (Ratta RLE / PNG layers). Caps: 50 MB, 200 pages, 4096px.

`load_agent_run_log`, `append_agent_run_log`, `load_agent_run_transcript`, `clear_agent_run_log` — AI run index (`agent-run-log.json`, max 1000 entries) plus full-text sidecars in `agent-run-transcripts/{id}.json` (8 MB cap, `0600` on Unix). Run ids are filename-safe (`[A-Za-z0-9_-]`). Clearing the log deletes the transcript directory.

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
- Spellcheck commands (`check_spelling`, `suggest_spelling`, `list_dictionaries`) operate on bundled dictionary resources rather than vault files. All three reject the help window.
- `convert_vault_to_metis` is constrained to the active vault for the calling window and rejects a path mismatch via canonical path comparison. A note that cannot be read fails the conversion. A frontmatter write failure fails it as well.

## Network policy

- **AI providers (packaged app):** capabilities and CSP allow loopback plus a fixed HTTPS host list (`providerUrlSafety.ts`). `assertSafeProviderUrl` rejects unknown hosts; `assertProfileHost` blocks cross-host redirects. Custom public HTTPS gateways need a rebuild to add the host.
- **`allowedAiHosts`:** derived from profile base URLs in `settings.json` for display. OpenAI-compatible and LiteLLM profiles are not limited to the shipped host list.
- **Dev browser (`npm run vite:dev`):** only preset hosts are proxied; use `tauri dev` for arbitrary provider URLs.
- **Supernote Browse & Access:** reqwest to `http://<lan-ipv4>:<port>` on every OS (dev and packaged). Not granted via `http:allow-fetch`. Packaged macOS still needs `NSLocalNetworkUsageDescription` so the app can be allowed under Local Network; that permission is per app, separate from Cursor.

→ [Operations](Operations), [Security Model](Security-Model)
