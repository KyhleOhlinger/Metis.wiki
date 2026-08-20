# Release Notes

High-level product and architecture changes. Detailed file-level history lives in `Metis/specs/CHANGELOG.md`.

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