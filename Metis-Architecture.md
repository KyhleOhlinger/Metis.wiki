# Metis Architecture

Canonical wiki source lives in **`Metis.wiki`** — do not duplicate under `Metis/wiki/` in the application repo.

**Version:** v0.15.38 · **Role of this page:** orientation hub. Deep reference lives in linked topic pages below.

---

## Latest release highlights

See [Release Notes](Release-Notes) for full history.

- **Vault boundary** — `.metis` must be a real directory inside the vault. A vault opens only after a native folder grant, and the asset protocol serves that vault. Backup git accepts only a small config allowlist and refuses a `.git` file, a link, or a `commondir` pointer. A new vault stays in Restricted Mode unless navigation already lists that same folder → [Security Model](Security-Model)
- **Vault planner only** — Planner JSON lives in `<vault>/.metis/planner/`. The profile-wide shared planner, its mirror, and the setup/restore prompts are removed. An empty planner in a vault that was not already in vault mode is filled once from the old app-data planner, if that folder still has files → [Planner Module](Planner-Module)
- **Backup sync** — A core plugin. Settings → Backup, Command Center → Info, File → Sync Backup, or ⌘⇧B run only while Backup is on. GitHub makes this vault a Git repository and can push on a schedule. The planner scope is included only while Planner is on → [Settings and Preferences](Settings-And-Preferences)
- **Plugins** — Per-vault core feature toggles and community packages (Restricted Mode; CSS only) → [Plugins](Plugins)
- **Planner AI** — Scope card **Planner** sends every tab of this vault’s planner; exclude tabs in Settings → Planner. Planner persona for briefing/review drafts. Task Manager includes PTO & Events; scan writes require Apply → [AI Subsystem](AI-Subsystem#planner-context), [Planner Module](Planner-Module#ai-active-planner-only)
- **Source updates** — Compares this build to GitHub `package.json` and shows an in-app banner (no installer download) → [Settings and Preferences](Settings-And-Preferences)
- **Quick actions / No Selection scope** — AI tab includes **No Selection** (prompt only). Highlight actions default to that scope so leftover File/Folder/Vault context is not sent; optional **Persona scope** keeps the current picker → [AI Subsystem](AI-Subsystem#execution-scopes)
- **Planner (v0.10.0)** — Segment tabs, 1/2/4-week Daily Log, cross-tab jumps, monthly Mark complete, tracker filters/meter, week/month markdown export → [Planner Module](Planner-Module)
- **Agent Run Log** — Full request/response stored as app-data sidecars; expand a run and click **Show full request** / **Show full response** → [AI Subsystem](AI-Subsystem#agent-run-log)
- **Agent vision (v0.9.45)** — Optional **Include images** on the AI Scope card attaches scoped note embeds as multimodal input → [AI Subsystem](AI-Subsystem#note-images-vision-context)
- **Navigation (v0.9.25–26)** — Collapsible **Pinned** / **Recent** sidebar dropdowns (5 recent max); pinned and recent notes in app-data `vault-navigation.json`; **backlinks** index with live updates; pin from tree context menu or sidebar footer → [Metadata and Note Index](Metadata-And-Note-Index), [Feature Inventory](Feature-Inventory#navigation--quick-access)
- **App theme (v0.9.19–24)** — Full-shell colour presets + **custom hex** via in-app colour wheel; auto syntax mode, accents, planner headers on light themes; wheel colours derive **multi-tone panel shades**; **adaptive markdown syntax** hues stay readable on chromatic backgrounds → [Settings and Preferences](Settings-And-Preferences)
- **AI & run log (v0.9.21)** — Explicit chat/message APIs per provider preset; Agent Run Log egress labels, file path, token/cost clarity → [AI Subsystem](AI-Subsystem)
- **Hotkeys (v0.9.12–13)** — Settings → Hotkeys; native menu accelerator sync → [Settings and Preferences](Settings-And-Preferences#hotkeys)

---

## Documentation map

| If you need… | Read |
|--------------|------|
| First-time setup | [Getting Started](Getting-Started) |
| Terms (vault, persona, wrap zone…) | [Glossary](Glossary) |
| Three-pane layout & components | [Architecture Overview](Architecture-Overview) |
| Command Center & settings | [Command Center](Command-Center), [Settings and Preferences](Settings-And-Preferences), [Plugins](Plugins) |
| Editor, stickies, links, spellcheck | [Editor Extensions](Editor-Extensions) |
| What Metis can do (feature list) | [Feature Inventory](Feature-Inventory) |
| AI providers, personas, tools | [AI Subsystem](AI-Subsystem) |
| Planner tabs & JSON persistence | [Planner Module](Planner-Module) |
| Vault files vs app-global data | [Data Model and Vault Contract](Data-Model-And-Vault) |
| `noteIndex` & frontmatter | [Metadata and Note Index](Metadata-And-Note-Index) |
| Lifecycles (vault, save, AI run) | [Runtime Model](Runtime-Model) |
| Rust modules & IPC commands | [Tauri Backend](Tauri-Backend) |
| Performance & batch reads | [Performance and IPC](Performance-and-IPC) |
| Security controls | [Security Model](Security-Model) |
| Search & replace | [Search and Replace](Search-and-Replace) |
| Adding providers, personas, extensions | [Extension Guide](Extension-Guide) |
| Build, release, ops | [Build and Release](Build-And-Release), [Operations](Operations) |
| Common issues | [Troubleshooting](Troubleshooting) |
| PR & wiki sync | [Contributing](Contributing) |

---

## System overview

Metis is a **local-first, AI-augmented personal knowledge base** (Tauri v2 + React). Notes are plain `.md` files on disk — no proprietary format, no required cloud sync.

```
┌──────────────────────────────────────────────────────────────────────┐
│                        Tauri Desktop Shell                           │
│  ┌──────────┐   ┌──────────────────────────────┐   ┌─────────────┐  │
│  │ Sidebar  │   │  Editor (Source / Visual)    │   │  Command    │  │
│  │  tree    │   │  Toolbar · MetadataPanel     │   │  Center     │  │
│  │  search  │   │  CodeMirror 6 + preview    │   │  Info/AI/⚙  │  │
│  └──────────┘   └──────────────────────────────┘   └─────────────┘  │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Rust: vault_fs · search · settings · spellcheck · watcher …   │  │
│  └────────────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Cloud AI (user provider profiles) — scoped context only       │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

Settings modal **(⌘,)** is a global overlay — not drawn in the diagram above.

### Technology stack

| Layer | Technology |
|-------|-----------|
| UI | React 18 + TypeScript, Tailwind 3, Vite 6 |
| Editor | CodeMirror 6 |
| State | Zustand 5 |
| Desktop | Tauri v2 (Rust) |
| Preview | `marked` + DOMPurify |
| Search | Fuse.js (palette), Rust `search_vault` (vault-wide) |
| AI | Vercel AI SDK (`llmService.ts`, `providerRegistry.ts`) |

---

## Core design principles

1. **Vault-local notes** — all user content in a folder they control (`.md`, assets, `.metis/vault.json`).
2. **App-global preferences** — `settings.json`, `personas.json`, and the agent run log live outside the vault. Planner JSON lives in `<vault>/.metis/planner/`.
3. **Fail-closed filesystem** — Rust commands enforce vault boundary via per-window `CurrentVault` + canonical paths ([Security Model](Security-Model)).
4. **Minimal AI egress** — only scoped note content is sent; tiered context (Direct → TF-IDF → Scout) limits folder/vault runs ([AI Subsystem](AI-Subsystem)).
5. **Topic pages over monoliths** — this file links outward; implementation detail stays in focused wiki pages.

---

## Repository layout (summary)

```
Metis/
├── src/
│   ├── components/     Editor, Sidebar, commandCenter/, settings/, planner/, …
│   ├── components/editor/extensions/  editorPluginsCore, wikilinkPlugins, inlinePreviewPlugin, …
│   ├── planner/        plannerStorage (barrel), plannerPersistence, hooks (usePlanner*), holidayImport
│   ├── services/       llmService, providerRegistry, metisFetch, contextBuilder, ocrService
│   ├── components/commandCenter/ai/  AITab + subcomponents, useAgentRun hooks
│   ├── components/toolbar/           toolbarBlockFormat, toolbarListFormat, dropdowns
│   ├── components/editor/            EditorHeaderBar, EditorMainContent, EditorEmptyState, editorKeymaps
│   ├── hooks/          useCodeMirrorEditor, useEditorPaneMode, useSidebarDragDrop, useDebouncedSave
│   ├── components/sidebar/           SidebarFileTreePanel, SidebarExpandedHeader, FileTreeNode
│   ├── store/          useStore, metisState, create*Slice, vaultTypes, vaultSync
│   ├── systemPersonas/ registry, SystemPersonaPanels
│   └── utils/          paths, markdownHtml, vaultNavigation, clipboard, formatError, …
├── src-tauri/src/      lib.rs + vault_fs/commands/, planner/, settings, search, …
├── public/             help.html
└── specs/              CHANGELOG (app repo)

Metis.wiki/             This documentation set
```

Full tree with file comments: [Home — Project Structure](Home#project-structure).

### Key frontend boundaries

| Area | Location |
|------|----------|
| Three-pane shell | `App.tsx` |
| Vault + editor state | `useStore.ts` |
| Personas + settings | `usePersonaStore.ts` |
| CM6 extensions | `editor/extensions/` via `editorExtensions.ts` |
| AI gateway | `services/llmService.ts` (+ `providerRegistry.ts`, `metisFetch.ts`) |
| Egress confirm | `components/egressConfirm.ts` — estimate, then confirm; a failed estimate aborts |
| Secret scrubbing | `utils/scrubSecrets.ts` — logs and provider error text |
| Local calendar day | `utils/localDate.ts` (`toIsoDate` / `todayIsoDate`). Planner re-exports `toIsoDate` |
| Context assembly | `services/contextBuilder.ts` |

### Key backend boundaries

| Area | Location |
|------|----------|
| Command registration | `lib.rs` |
| Vault CRUD & tree | `vault_fs/commands.rs`, `vault_fs/meta.rs` |
| Settings on disk | `settings.rs` (`app_data_dir_for_build` is also the agent-run log directory) |
| Registered vault | `security.rs` `registered_vault` / `registered_vault_raw` — every vault command uses this lookup |
| Watcher | `watcher.rs` → `vault-changed` |

---

## State at a glance

**`useStore`** — vault path, file tree, active file/content, `noteIndex` / `assetIndex`, UI chrome (sidebar, dirty flag, cursor for agent insert).

**`usePersonaStore`** — personas, `settings`, in-memory AI history, cross-component signals (`pendingScope`, `selectionQuery`).

Persistence: vault files on disk; `personas.json` + `settings.json` in OS app-data dir via Tauri `load_*` / `save_*`. Details: [Data Model and Vault Contract](Data-Model-And-Vault), [Metadata and Note Index](Metadata-And-Note-Index).

---

## Maintaining this wiki

After structural or behavior changes:

1. Update the **relevant topic page** (not a long duplicate here).
2. Add a bullet to [Release Notes](Release-Notes) for user-visible changes.
3. Append `Metis/specs/CHANGELOG.md` in the app repo.
4. Update `.order` when adding pages.

See [Contributing](Contributing) and [README](README).
