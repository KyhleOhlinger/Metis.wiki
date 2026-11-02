# Feature Inventory

What Metis ships today — organized by area. Implementation detail is linked, not duplicated here.

## Plugins

| Capability | Detail |
|------------|--------|
| **Core plugins** | Toggle built-in features per vault (`.metis/core-plugins.json`); file explorer and command palette required |
| **Community plugins** | Restricted Mode by default; install official catalog or a local `manifest.json` folder into `.metis/plugins/<id>/` |
| **No plugin JS** | `main.js` is never executed; enabled packages may inject sanitised `styles.css` |
| **Supernote** | Core plugin (off by default): Browse & Access pull into `handwritten/Supernote/`, including nested folders; each file is copied from the folder being listed. Re-download on size or newer device date. Companion embed is the vault-relative path. Pager caption shows Nomad / last sync / last shown |

→ [Plugins](Plugins)

## Vault & files

| Capability | Detail |
|------------|--------|
| Create / open / convert vaults | `.metis/vault.json`, default Spaces, optional frontmatter back-fill. Conversion stops if a note cannot be read |
| Multi-window vaults | `open_vault_window` + `?vault=` bootstrap |
| File tree | Pinned Spaces, status-coloured icons, drag-and-drop, context menu (pin note, export, …) |
| Pinned / Recent | Collapsible sidebar dropdowns; per-vault lists in `vaultNoteNavigation` |
| Backlinks | Incoming `[[wikilinks]]` index; metadata panel (Source) + strip (Visual) |
| Auto-save | 1 s debounce → `save_note` |
| FS watcher | Structural changes only; 300 ms debounced refresh |
| Daily note shortcut | `daily/YYYY-MM-DD.md` via calendar / menu |
| `.note` files | Kept on disk for rasterizing; hidden in the sidebar. Companion `.md` (`![[name.note]]`) is the editable note |
| Asset paste | Clipboard image → `assets/` via `save_asset` |

→ [Data Model and Vault Contract](Data-Model-And-Vault), [Runtime Model](Runtime-Model)

## Editor

| Capability | Detail |
|------------|--------|
| Source / Visual modes | CodeMirror + `MarkdownPreview` overlay |
| GFM | Tables, tasks, callouts, fenced code, frontmatter panel |
| Toolbar & slash menu | Headings, lists, stickies, tables, HR, **calendar** (Planner navigation), **calculator** (expression + insert) |
| Sticky notes | `:::sticky {float width color wrap}` |
| Links | Collapsed markdown links, wikilinks, external `http(s)://` |
| Spellcheck | Hunspell via Tauri; `settings.json` |
| Find / replace | In-editor (`Cmd+F` / `Cmd+R`) and vault-wide (`Cmd+Shift+F`); defaults customizable in Settings → Hotkeys |
| App theme | Full-shell presets (sidebar, editor, CC, planner) + custom hex colour wheel; `editorBgPresetId`, `editorBgCustomColor` |
| Backlinks | Live index while editing; outgoing links + incoming backlinks in metadata; Visual backlinks bar |
| Custom hotkeys | Settings → Hotkeys; overrides in `keybindingOverrides`; editor + app scopes; native menu sync |

→ [Editor Extensions](Editor-Extensions), [Search and Replace](Search-and-Replace), [Settings and Preferences](Settings-And-Preferences)

## Command Center & AI

| Capability | Detail |
|------------|--------|
| System personas | Librarian, Task Manager (Apply for todo.md), Planner, Handwriting OCR |
| Custom personas | Provider profile + model + system prompt |
| Scopes | No Selection (prompt only), current file, specific file, folder, full vault, **planner** (all tabs of this vault’s planner; optional Settings exclusions) |
| Context tiers | Direct → TF-IDF → Scout |
| Note image vision | Optional Scope checkbox — vault rasters referenced in scoped notes attached to agent chat (max 8) |
| Egress transparency | Estimate for No Selection / folder / vault / current / specific-file / **planner** (planner always confirms; PTO/trips may be included) |
| Toasts / confirms | In-app `toastSuccess` / `toastError` / `appConfirm` — no native dialogs |
| Source updates | Compares local version to GitHub `package.json` (`KyhleOhlinger/Metis`); top banner + Settings → About; pull/rebuild only — no installer download |
| Export hub | PDF (file/folder/vault) + Jekyll; success toasts, image embed warnings |
| Agent tools | Write, append, prepend, insert at cursor, create note |
| Selection toolbar | Quick actions on highlighted text; default prompt-only scope (optional: keep AI-tab scope) |
| Agent run log | Persistent run history (runtime, tokens, est. cost) plus click-to-load full request/response sidecars |
| Handwriting OCR | System persona — vision transcription of vault images in `handwritten/` |

→ [Command Center](Command-Center), [AI Subsystem](AI-Subsystem), [Settings and Preferences](Settings-And-Preferences)

## Planner

| Capability | Detail |
|------------|--------|
| Tabs | Daily Log, Weekly/Monthly Review, Reviews, Goals, Templates, PTO & Events |
| Persistence | Versioned JSON in `<vault>/.metis/planner/`; see [Planner Module](Planner-Module) |
| Daily Log | 1/2/4-week span, Today jump, upcoming chips, click-to-edit |
| Templates | Cadence-based plan seeding vs layout labels (sub-toggle) |
| Tracker | Holidays import, PTO meter (negative remaining), auto total vs taken day counts from dates, filters, conferences, office trips |
| Goals | Reorder, target date, archive |
| Export | Week/month markdown via save dialog or command palette |
| AI | Scope **Planner** (all tabs; optional Settings exclusions) + system persona briefing/review drafts; Task Manager sees PTO & Events (Apply for todo.md) |
| Shared toolbar | Same markdown toolbar as note editor (shown while editing); spellcheck from settings |

→ [Planner Module](Planner-Module)

## Navigation & quick access

| Capability | Detail |
|------------|--------|
| **Pinned notes** | Per-vault list in `settings.json` (`vaultNoteNavigation`); pin from file context menu or sidebar footer |
| **Recent notes** | Last opened notes (max 12 stored; **5** shown in sidebar dropdown); excludes pinned |
| **Sidebar dropdowns** | Pinned and Recent sections collapse by default; click header to expand |
| **Backlinks** | `backlinkIndex` built on vault enrich; patched while editing; shown in metadata + Visual bar |
| **Empty states** | Editor no-note view shows pinned/recent quick list; sidebar hints when vault has no files |

→ [Metadata and Note Index](Metadata-And-Note-Index), [Settings and Preferences](Settings-And-Preferences)

## Navigation & search

Default shortcuts below; all are rebindable in **Settings → Hotkeys** (⌘,).

| Shortcut (default) | Action |
|----------|--------|
| `Cmd+P` | Fuzzy note switcher (names + aliases, status filters); type `>` for commands (search, notes, planner, Command Center, settings, export) |
| `Cmd+Shift+F` | Vault-wide search panel |
| `Cmd+F` / `Cmd+R` | In-editor find / replace |
| Wikilinks | Click in Source or Visual |

→ [Search and Replace](Search-and-Replace)

## Export

| Scope | How |
|-------|-----|
| **File** | File → Export PDF… (active note), or note context menu **Export PDF…** |
| **Folder** | Folder context menu **Export Folder PDF…** |
| **Full vault** | File → Export PDF… → **Full Vault** |

Uses the Visual preview pipeline (`buildNotePreviewHtml.ts`); multi-note exports combine chapters with page breaks. Images and Supernote pages are inlined as data URLs. html2canvas colors are flattened to rgb so `color-mix` / `color()` do not freeze the export.

→ [Editor Extensions](Editor-Extensions#pdf-export)

### Jekyll export (Chirpy)

| Scope | How |
|-------|-----|
| **File** | Note context menu **Convert to Jekyll…** or **Export…** hub |

Deterministic markdown converter writes Chirpy posts to `_posts/` and copies referenced images into `assets/img/`. Configure defaults in **Settings → Export** (⌘,).

→ [Editor Extensions](Editor-Extensions#jekyll-export-chirpy)

### Export hub

| Scope | How |
|-------|-----|
| **PDF / Jekyll** | Sidebar **Export…** on notes, or command palette `> export` |
| **Planner week/month** | Planner date nav **Export markdown**, or `> Export planner week` / `> Export planner month` |

→ [Editor Extensions](Editor-Extensions#ui-feedback--navigation)

## Native shell

- Menu bar: New note/folder, open vault, save, **export PDF**, daily note, reveal in Finder — accelerators sync with Settings → Hotkeys
- View toggles: sidebar, Command Center, Source/Visual
- Help window: `public/help.html` — in-app docs (App theme, navigation, backlinks, Agent Run Log, shortcuts); capability-restricted `metis-help` window

→ [Tauri Backend](Tauri-Backend)
