# Plugins

Metis plugins are **per vault**, like Obsidian. Opening another folder loads that folder’s lists. They are not tied to an OS account.

## Where it lives

| File | Role |
|------|------|
| `.metis/core-plugins.json` | Built-in feature on/off (`plugins` map). Missing keys default **on**, except **Supernote** (`defaultEnabled: false`). Until that file has loaded for the open vault, only required plugins (file explorer, command palette) are treated as on. |
| `.metis/community-plugins.json` | `{ "restrictedMode": true, "enabled": ["id"] }` |
| `.metis/plugins/<id>/` | Installed community package (`manifest.json`, optional `styles.css`) |

Plugin **code and enablement** travel with the vault (git, copy, shared folder). **Secrets stay in** `settings.json` (OS app data), never in plugin folders.

## Settings → Plugins

Open **⌘,** → **Plugins**. Requires an open vault.

### Core plugins

First-party features (search, daily notes, planner, calculator, AI tab, **Supernote**, …). File explorer and command palette stay required. Disabling hides UI in **this vault** only.

**Supernote** (off by default) pulls files from a Nomad over **Browse & Access** (same LAN / Tailscale; port 8089) into `handwritten/Supernote/`. Set the device IPv4 on the **Supernote** folder sync icon (no port). Interval and port live in Settings → Plugins (interval default 15 minutes; `0` = manual). Device IP/port/interval are in app `settings.json`, not the vault. Each notebook is a markdown note whose embed is the vault-relative path (`![[handwritten/Supernote/…/notebook.note]]`), so two folders can use the same file name. `.note` binaries stay on disk and are hidden in the sidebar. Sync is Nomad → vault: a file is downloaded from the folder being listed, and an existing `.note` is replaced when Browse & Access `fileList` **size** differs or listing **date** is newer than `.metis/supernote-sync.json`. A later sync only rewrites a companion’s `![[name.note]]` when that link is still a bare file name. Each pager shows **Nomad** date, **Last sync**, and **Last shown** above the raster. Open pagers refresh after a pull. Source and Visual render a large paged raster via `render_supernote_page` — not `get_file_content`. HTTP for sync stays in Rust against RFC1918 or Tailscale CGNAT only.

### Community plugins

**Restricted Mode** is on by default: community packages are not loaded.

Turn it off (confirm) to:

- **Browse** the official catalog (`community-plugins.json` on GitHub `KyhleOhlinger/Metis`)
- **Install from folder** (must contain `manifest.json`)
- Enable/disable and uninstall per vault

Catalog installs only fetch `manifest.json` and `styles.css` from that same Metis repo (`community-plugins/<id>/`). Arbitrary GitHub repos are not downloaded (HTTP allowlist).

## Runtime (security)

Metis **does not execute** community `main.js`. If a package includes it, the UI warns and ignores it.

When Restricted Mode is off and a plugin is enabled, `styles.css` may be injected after Rust rejects `@import`, `javascript:`, `expression(`, and similar. Comments, whitespace, and CSS hex escapes are decoded before that check.

Install from folder copies only `manifest.json`, `styles.css`, and optional `README.md`.

Plugin ids: lowercase kebab-case, 2–64 chars, must not contain `metis`.

## Adding an official catalog plugin

1. Add a folder `community-plugins/<id>/` in the Metis app repo with `manifest.json` (`id`, `name`, `version`, `author`, `description`) and optional `styles.css`.
2. Append `{ "id", "name", "author", "description", "repo": "KyhleOhlinger/Metis" }` to root `community-plugins.json`.
3. Do not ship executable plugin JS.

## Adding a core plugin

1. Add an id to `CORE_PLUGINS` in `src/plugins/corePlugins.ts` **and** the matching `CORE_PLUGIN_IDS` list in `src-tauri/src/plugins.rs`.
2. Gate UI with `useCorePluginEnabled("id")` / `isCorePluginEnabled("id")`.
3. Persist happens automatically via `set_core_plugin_enabled` (unknown ids and disabling required plugins are rejected in Rust).
4. For a feature that must not run while off, call `require_core_plugin` from its Tauri commands. Planner and Backup do this. Other core plugins are UI-gated only.

**Backup** is a core plugin (on when the vault has no `backup` key). Settings → Backup, Info → Backup, File → Sync Backup, ⌘⇧B, and the schedule run only while it is on. The vault planner scope is included only while the Planner plugin is also on.

**Supernote** stays off until the vault turns it on. Creating `handwritten/Supernote/` and pulling from the Nomad refuse the call while it is off. Opening a notebook that is already in the vault still renders.

IPC: `load_vault_plugins`, `set_core_plugin_enabled`, `set_plugin_restricted_mode`, `set_community_plugin_enabled`, `install_plugin_from_folder`, `install_community_plugin_files`, `uninstall_community_plugin`, `read_community_plugin_styles` (`src-tauri/src/plugins.rs`).

Supernote: `ensure_supernote_folder`, `sync_supernote_browse_access`, `get_supernote_sync_meta` (`src-tauri/src/supernote.rs`), `render_supernote_page` (`src-tauri/src/supernote_render.rs`).

→ [Settings and Preferences](Settings-And-Preferences), [Data Model and Vault Contract](Data-Model-And-Vault), [Security Model](Security-Model)
