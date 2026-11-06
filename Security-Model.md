# Security Model

## Path Traversal Prevention

- **`safe_resolve()`** — canonicalizes existing paths (resolving symlinks + `..`); for non-existing paths with an existing parent, canonicalizes the parent and joins the filename; otherwise falls back to logical `normalize_path()`
- **`canon_vault()`** — canonicalizes the vault path to handle OS-level aliasing (e.g. `/var` vs `/private/var` on macOS) before every `starts_with` boundary check
- **`sanitize_name()`** — blocks `/`, `\`, `\0`, `.`, `..`, Windows reserved names (CON, NUL, COM1–9, LPT1–9), and names over 255 chars in all user-supplied file/folder names
- **`normalize_path()`** — resolves `.` and `..` path components without requiring the file to exist; any `..` that would escape the root returns an error before the vault-boundary check
- **Image src validation** — `MarkdownPreview.tsx` normalises image `src` attributes and validates they remain within the vault before calling `convertFileSrc()`. Absolute paths and `../` traversal that would escape the vault are replaced with an empty string
- **Wikilink asset path normalisation** — `resolveWikilinkAssetPath()` normalises `..` segments and resolves to a vault-contained asset path; unresolved/unsafe candidates fall back to a vault-local basename path

## Vault Boundary Enforcement (Fail-Closed)

Vault-bound file I/O commands (`save_note`, `get_file_content`, `get_file_contents_batch`, `create_note`, `create_folder`, `delete_path`, `rename_path`, `move_path`, `search_vault`, `replace_in_vault`, `agent_write_note`, `save_asset`, `get_file_summaries`, `get_files_content`, `set_vault_watch`, `reveal_in_finder`, `convert_vault_to_metis`, plugin install/uninstall under `.metis/plugins/`) **require** a registered `CurrentVault` entry for the calling window. If no vault is registered, these commands return an error immediately and do not trust frontend path state.

All target paths are first resolved via `safe_resolve()` and then validated against the canonicalized vault root via `canon_vault()` in **server-side state** — the frontend cannot manipulate it. File I/O operations use the resolved canonical path, not the raw user-supplied path, which also mitigates TOCTOU symlink-swap attacks. `agent_write_note` and `save_asset` create missing directories only after each existing ancestor canonicalizes inside the vault, so a symlinked parent cannot mkdir outside the vault. Full-vault AI summaries skip names that start with `.`, the same rule as the file tree.

**Symlink traversal** — `build_file_tree`, `collect_md_files` (via `collect_md_paths`), and conversion frontmatter writes only touch canonical paths inside `canon_vault(root)`.

**Help window** — `metis-help` uses `capabilities/help.json` (`core:default` only). `reject_untrusted_webview()` blocks sensitive IPC from that label, including vault file commands, `create_vault`, `open_url`, settings, personas, the agent run log, spelling checks, `list_dictionaries`, and menu accelerator or enablement changes.

## Per-Window State Isolation

`CurrentVault` and `WatcherState` are `Mutex<HashMap<String, …>>` keyed by Tauri window label. Each vault window has completely isolated state; one window cannot influence another's vault boundary. Opening a vault whose canonical path is already registered focuses that window. Menu actions are emitted to the focused window. Settings and persona changes are patched under a lock and broadcast as `settings-changed`. Recent and pinned notes are stored in `vault-navigation.json`, separate from `settings.json`.

## Extension Allowlists

| Command | Allowed extensions |
|---------|--------------------|
| `save_note` / `get_file_content` / `get_files_content` | `.md` only. `save_note` checks the extension again after symlink resolution |
| Vault tree / `delete_path` | Includes `.note` (delete). Sidebar hides `.note`; markdown companions use `render_supernote_page`, not `get_file_content` |
| `render_supernote_page` | `.note` only; vault-bound; 50 MB / 200 pages / 4096px caps |
| `get_supernote_sync_meta` | `.note` under `handwritten/Supernote/` only |
| `save_asset` | `png`, `jpg`, `jpeg`, `gif`, `webp`, `avif`, `bmp` — **no SVG** (scriptable content); max ~50 MB |
| `delete_path` | Applies `ALLOWED_FILE_EXTS` for file deletions |

Vault root protection: `delete_path` refuses to delete the vault root directory itself.

## Injection Prevention

| Vector | Mitigation |
|--------|-----------|
| **URL injection** | `open_url` accepts **http(s) only** before calling `open::that()`; preview `ALLOWED_URI_REGEXP` preserves full `http(s)://` hrefs while blocking `javascript:` / `data:` schemes |
| **Provider URL / SSRF** | `assertSafeProviderUrl` allows only packaged HTTPS hosts or loopback; blocks URL credentials, metadata hosts, and LAN HTTP. `assertProfileHost()` pins each request to the profile hostname |
| **Asset URLs** | `safeConvertFileSrc()` checks vault containment before `convertFileSrc()` |
| **Preview images** | Remote `https:` / `data:` image URLs are not loaded in Visual preview (vault-local only) |
| **AppleScript injection** | `reveal_in_finder` (macOS) passes the path as an `osascript` argument. The script text does not contain the path |
| **HTML injection** | Preview HTML is sanitised with DOMPurify before `dangerouslySetInnerHTML`. Task lists may include `input` only when `type="checkbox"`. `svg` and `image` are removed, as are `background` and `style` values that use `url(` for anything other than a CSS variable. Local images: `asset://` URLs are stashed in `data-src` during sanitisation and moved to `src` afterwards after **`resolveImageSrc`** enforces the vault boundary |
| **JSON payload validation** | `save_personas` / `save_settings` / agent-run index validate JSON, cap size at 2 MB, and write with mode `0600` on Unix. Agent-run **transcripts** use the same owner-only write with an 8 MB cap. Transcript filenames are restricted to `[A-Za-z0-9_-]` run ids (no path traversal). Community plugin CSS is size-capped and rejected if it contains `@import`, `javascript:`, `expression(`, or style-tag breakouts. The check strips comments and whitespace and decodes CSS escapes first, so a hex escape such as `\40import` is still `@import`. `main.js` is never copied from install-from-folder; leftover script files already on disk are ignored at runtime. |
| **Regex complexity limits (ReDoS)** | `search_vault` and `replace_in_vault` reject every query longer than 1 000 characters (literal and regex) and set a 1 MiB compiled NFA size limit to prevent catastrophic backtracking. Replacement text is capped at 4 000 characters |
| **Export writes** | `write_export_bytes` accepts only a one-shot path from `pick_save_path` for that window, or a file that resolves strictly inside a folder granted by `pick_export_directory`. One-shot grants expire after five minutes and are cleared when a new save dialog opens, including cancel. The written extension must match the dialog. Folder grants allow only `md`, `markdown`, images, `yml`, `yaml`, `pdf`, and `html`, and reject hidden path segments. Home, its parents, `Library`, `.ssh`, and `.gnupg` cannot be grant roots. Grants are stored in app-data `export-grants.json` (mode `0600`, max 32). Drive roots are rejected. A path typed into settings is not a grant |
| **Backup sync** | Git runs as an argument array with `GIT_TERMINAL_PROMPT=0`, and only after GitHub is selected and the Backup plugin is on. Planner files are staged only when that scope is selected and the Planner plugin is on. Choosing GitHub initializes the open vault as a Git repository. `.git` must be a real directory, and a `commondir` file is refused so Git cannot load config from another folder. Git is also pinned to that directory with `GIT_DIR` and `GIT_COMMON_DIR`. Remotes are GitHub `https` or SSH with no URL credentials. Sync stages only the selected Spaces, Files entries, and vault planner. It does not delete vault files. A default `.gitignore` is written when the repository is created, and only if that file is absent. `settings.json`, personas, and the agent run log are outside the vault and are not staged. Planner commands refuse the call when the Planner plugin is off |

## Content Security Policy (CSP)

- `script-src 'self'` — prevents inline script execution and external script injection
- `connect-src` lists shipped AI hosts, Azure OpenAI, `date.nager.at`, GitHub raw, and localhost. There is no blanket `https:`. A custom provider host is added to the http plugin when that profile is saved. `unsafe-headers` remains so an AI call can send an empty Origin and move a non-JWT key on a gateway 401
- `img-src` is `'self'`, `asset:`, `data:`, and `blob:`. Markdown preview drops remote image URLs, `srcset`, and media tags. Plugin CSS may use `url(data:image/…)` only
- `style-src 'unsafe-inline'` — limited to styles (no script execution risk)

## Capabilities Scope

`capabilities/default.json` covers `main` and `vault_*` (HTTP plugin, dialogs, full IPC). `capabilities/help.json` covers `metis-help` with `core:default` only.

HTTP capability rules allow loopback, the shipped HTTPS hosts, and any other HTTPS URL so an OpenAI-compatible or LiteLLM profile can use the gateway the user typed. `assertSafeProviderUrl` still rejects unknown hosts for holiday import and the source-update check. AI requests for OpenAI, Gemini, and Anthropic stay on the shipped host list. OpenAI-compatible requests accept any HTTPS host the user types, so a private gateway hostname is not shipped in the allowlist. Those requests reject URLs with embedded credentials, reject cloud-metadata hosts, and allow plain HTTP only on localhost / 127.0.0.1. Each AI request is pinned to that profile’s host. A non-JWT gateway key stays in `Authorization` unless Google IAP rejects it as a JWT; that one retry sends the key in `x-litellm-api-key` to the same host. **Residual risk:** the HTTP plugin can reach any HTTPS server, so a compromised webview is not limited to the shipped list. API keys stay in the app-data settings file.

## Spellcheck Command Hardening

- `check_spelling`, `suggest_spelling`, and `list_dictionaries` reject the help window. `check_spelling` and `suggest_spelling` validate `language` against discovered bundled dictionary codes before loading files.
- Non-alphanumeric language path characters are rejected.
- `check_spelling` also enforces batch-size and word-length limits to reduce resource abuse risk.

## Dialog Deadlock Prevention

`pick_folder` uses the async callback API (`DialogExt::pick_folder`) with `mpsc::channel` + `spawn_blocking` to avoid the macOS main-thread deadlock that `blocking_pick_folder` causes inside synchronous Tauri commands.

## TLS Certificate Verification

`tauri-plugin-http` is configured with the **`native-tls`** feature instead of the default `rustls-tls`. This means the underlying `reqwest` HTTP client uses the **OS certificate store**:

| Platform | Certificate store |
|----------|-------------------|
| macOS    | Keychain (SecureTransport) |
| Windows  | SChannel (Windows Certificate Store) |
| Linux    | OpenSSL (system CA bundle) |

Internal/corporate CA certificates installed at the OS level (e.g. via MDM, Group Policy, or `update-ca-certificates`) are trusted automatically. No per-provider bypass flags are required.

## API Key Storage

- Keys are **not** embedded in the production JS bundle via `import.meta.env.VITE_*` or similar; they are loaded at runtime from user settings persisted under the app data directory.
- Keys are stored in `settings.json` under the app data directory, with owner-only permissions on macOS and Linux. Metis does not read or write the OS keychain for API keys
- **Debug/release isolation:** debug builds write to `<AppData>/com.metis.desktop/dev/settings.json`; release builds use `<AppData>/com.metis.desktop/settings.json` — dev credentials never appear in production
- `dangerouslyAllowBrowser: true` is required in the Tauri webview context where keys are user-owned and stored locally
- Console errors are scrubbed before they are logged (`utils/scrubSecrets.ts`): prefixed provider keys, Bearer tokens, `apiKey` assignments, and a standalone 32-character hex token (the shape of an Azure key). Keys are sent only to the user's chosen AI provider.
- Future migration path: `tauri-plugin-stronghold`

## Data Minimisation

Only the specific note content required for the AI task is sent to the cloud. **No Selection** scope sends the prompt only (no vault notes). The full vault is never transmitted in a single call. The three-tier context strategy (`DIRECT → TF-IDF → SCOUT`) further limits what is sent. Bulk reads are capped at 100 paths per `get_files_content` call, which returns `{ path, content }` pairs rather than a joined string. Notes under a vault's never-send folders (Settings → AI, stored in app data) are omitted from summaries and those reads. Folder and full-vault agent runs do not receive write tools. Full run transcripts are stored only for personas that opt in, are scrubbed, expire after 30 days, and stay within a 32 MiB folder. Directory listing does not follow directory symlinks. A vault that was not created in Metis does not receive the legacy planner until the user agrees, and a browser planner is copied only into a vault this user created or approved. Supernote sync stays off until app data records approval for that vault, even when the vault's own plugin file turns it on. Approvals, backup options, and never-send folders stay with the folder first opened at that path. A different folder later placed at the same path is a new vault. Jekyll export links only to notes already exported, quotes front matter, and wraps the body so Liquid does not run unless the user opts in. Shipped AI presets stay on their own hosts. Sticky-note width accepts only a length token and is applied with a CSS variable, not an inline style. The window status bar keeps the last save, backup, and sync result for the open vault. Librarian and Task Manager scans confirm egress before reading the vault. Raster images **referenced in that scoped markdown** (not the whole assets folder) are sent as vision parts **only when Include images is checked** — max 8 per run, via `read_vault_image_base64` (vault boundary + 15 MB cap; SVG excluded). **Planner** scope sends markdown for every tab of this vault’s planner (all dates). Tabs listed in Settings → Planner (`plannerAiExcludedSections`) are omitted. Planner runs always confirm egress.

## Structured audit notes (2026-05-12)

Cross-check of preview sanitisation, IPC surface, secrets handling, dependencies, and fuzzy search. Intended as a snapshot; re-run `npm audit` and review Tauri capabilities when dependencies or commands change.

| Area | Assessment |
|------|------------|
| **Preview (XSS)** | Pipeline: `marked.parse` → replace `img` `src` with vetted URL in `data-src` (see `MarkdownPreview.tsx`) → `DOMPurify.sanitize` → restore `src` in `useEffect`. Malicious `<script>` / `<iframe>` markup is not in the allowlist and is removed by DOMPurify defaults. **Caveat:** the `img` rewrite regex only matches **double-quoted** `src="..."`; odd quoting may skip the pre-pass but content still passes through sanitisation and **`resolveImageSrc`** for final URLs. |
| **Tauri IPC** | `capabilities/default.json` grants `core:default`, dialog, and **`http:allow-fetch`** for shipped hosts. Wildcard `https://*` is not granted. A saved custom provider host is allowed at runtime. Vault I/O remains on **`invoke`** commands in Rust with `canon_vault()` checks. **`assetProtocol.scope`** starts empty. Each vault opened in this session is allowed, and switching away does not revoke it, because a revoked path cannot be allowed again. Opening a vault requires a folder the native picker granted, a vault Metis created, or the first reopen of an existing Metis vault. `/`, the home directory, and system folders are refused. |
| **Secrets** | Provider keys live in Zustand after `loadFromDisk` / `save_settings`; they are user-owned secrets on disk, not static bundle literals. |
| **Dependencies** | `npm audit fix` on 2026-11-02 updated the lockfile (including Zod 4.6.7 and Vite 6.4.5). `npm audit` then reported 0 vulnerabilities. Re-run `npm audit` after the next dependency change. |
| **Fuse.js (Command Palette)** | Fuse fuzzy search over a prebuilt index does not share the **regex** `search_vault` pipeline; catastrophic-regex **ReDoS** is a lower concern here. Optional hardening: cap palette query length if abuse becomes observable. |

## Current Review Follow-Ups

- Keep external host allowlists minimal and periodically remove unused domains from both capabilities and CSP config.
- Asset protocol scope in Tauri config is intentionally broad for current functionality and should be narrowed when implementation permits.

See [Metis Architecture](Metis-Architecture) for the documentation hub; [Tauri Backend](Tauri-Backend) for IPC command boundaries.
