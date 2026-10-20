# Release Notes

High-level product and architecture changes. Detailed file-level history lives in `Metis/specs/CHANGELOG.md`.

## v0.15.12 (2026-10-20)

- **Supernote:** Nested folders copy the notebook named in that folder. A listing `uri` that points at a different note is not saved under the later name. Companion notes embed the vault-relative path, and a bare `![[name.note]]` resolves to the sibling in that folder.
- **Planner:** Reads and writes use the vault planner only (`planner_load_files` / `planner_save_files`), and only for the vault open in this window.
- **Backup:** GitHub backup uses the open vault as the Git repository. The v0.14 note below described an earlier shared-planner checkbox; that choice is gone.

## v0.15.0 (2026-10-19)

- **Planner:** Only the vault planner remains. Shared planner, mirrors, mode switching, and the setup/restore prompts are removed. An empty planner in a vault that was not already using vault mode is filled once from the old app-data planner when that data exists.

## v0.14.0 (2026-10-19)

- **Backup sync:** Settings → Backup pushes selected Spaces and the Files section to a Git repo and GitHub remote. If the remote is ahead, sync stops without pulling or pushing. Planner scope followed in v0.15 and is included only while the Planner plugin is on.

## v0.13.6 (2026-10-01)

- **Supernote:** After sync, an open notebook re-rasters in place (no need to leave the note).

## v0.13.5 (2026-10-01)

- **Supernote:** Sync re-downloads a notebook when the Nomad file size changed; markdown notes around it are unchanged.

## v0.13.4 (2026-10-01)

- **PDF export:** Fixed Vite/esbuild crash from an unterminated CSS template string.

## v0.13.3 (2026-10-01)

- **PDF export:** Stops hanging on “Colour is not supported” (html2canvas vs modern CSS colors). Notebook pages are rasterized into the PDF.

## v0.13.2 (2026-10-01)

- **Supernote:** Sidebar lists only the markdown note (`.note` stays on disk, hidden). Page embed is larger. Sync icon is on the **Supernote** folder.

## v0.13.1 (2026-10-01)

- **Supernote:** Clicking a `.note` opens a sibling markdown file with `![[notebook.note]]` so you can write around a paged raster embed (Source and Visual).

## v0.13.0 (2026-10-01)

- **Supernote:** Click a `.note` in the vault to view rasterized pages (prev/next) in the editor. Sync remains Nomad → `handwritten/Supernote/`.

## v0.12.0 (2026-10-01)

- **Supernote:** Core plugin (off by default) copies Nomad Browse & Access files into `handwritten/Supernote/`. Set the device IP on the handwritten Space; interval in Settings → Plugins.

## v0.11.0 (2026-10-01)

- **Plugins:** Settings → Plugins — per-vault core feature toggles and community packages (Restricted Mode). Community plugins may inject sanitised CSS only; `main.js` is never executed. Catalog is `community-plugins.json` on GitHub.

## v0.10.2 (2026-08-20)

- **AI scope:** **No Selection** (prompt only) is available for all generic persona runs
- **Quick actions:** Highlight actions default to No Selection so leftover File/Folder/Vault notes are not sent; optional **Persona scope** keeps the AI tab picker

## v0.10.1 (2026-08-20)

- **Search:** Vault search overlays the file tree instead of replacing it; Esc / back / search icon dismiss. Collapsed sidebar includes search.
- **Command palette:** `>` commands for search, new note/folder, daily note, Command Center AI/Info, Settings sections, open/create vault

## v0.10.0 (2026-08-20)

- **Planner:** Segment tabs; markdown toolbar only while a cell is editing; Daily Log 1/2/4-week span, Today jump, upcoming chips, click-to-edit
- **Planner navigation:** Week headers ↔ Weekly Review, monthly labels ↔ Weekly, weekly rows ↔ Daily Log; command palette planner jumps
- **Monthly Review:** One sticky header, current-month highlight, **Mark complete** (content edits no longer auto-stamp `date_completed`)
- **PTO & Events:** Remaining meter, Coming up / Complete / All, date sort, confirm delete, row focus from Daily Log
- **Goals / Templates / Reviews:** Goal reorder, target date, archive; Templates Plan vs Layout; confirmed removes
- **Export:** Week or month as markdown via date nav or `> Export planner week/month`
- **Chrome:** Click sync status → Command Center Info → Planner; planner spellcheck follows Settings

## v0.9.27 (2026-08-17)

- **Docs:** Wiki sync — App theme, navigation (pinned/recent/backlinks), architecture map, metadata index, glossary, release notes through v0.9.26

## v0.9.26 (2026-08-17)

- **Navigation:** Pinned and Recent sidebar dropdowns start collapsed; Recent shows up to **5** notes

## v0.9.25 (2026-08-17)

- **Navigation:** Sidebar **Pinned** and **Recent** notes (`vaultNoteNavigation`); pin from context menu or footer; **backlinks** with live index updates; richer empty states

## v0.9.24 (2026-08-17)

- **App theme:** In-app **colour wheel** for custom themes (replaces native block colour picker); live preview

## v0.9.23 (2026-08-17)

- **App theme:** Fix custom colour picker on Tauri/WebKit (programmatic native input trigger)

## v0.9.22 (2026-08-17)

- **App theme:** Theme picker on all main views; **custom hex** with auto-derived syntax, accents, and planner headers

## v0.9.21 (2026-08-17)

- **App theme:** Rename to **App theme**; full-shell presets; planner headers harmonize on light themes (pink, cream, white)
- **AI:** All provider presets use explicit chat/message APIs; stream errors surfaced in UI
- **Agent Run Log:** Clearer context egress label, file path in summary, explicit token/cost empty states

## v0.9.20 (2026-08-17)

- **Command Center · Info:** About icon scales with panel layout instead of floating in a flex spacer

## v0.9.19 (2026-08-17)

- **App theme:** Preset colours wrap sidebar, editor, and Command Center (`editor-theme` on app root)

## v0.9.14 (2026-08-10)