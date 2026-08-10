# Metis Architecture

Canonical wiki source lives in **`Metis.wiki`** — do not duplicate under `Metis/wiki/` in the application repo.

**Version:** v0.9.14 · **Role of this page:** orientation hub. Deep reference lives in linked topic pages below.

---

## Latest release highlights

See [Release Notes](Release-Notes) for full history.

- **Hotkeys** — custom keybindings in Settings → Hotkeys; overrides apply app-wide and sync native menu accelerators (File / View / Settings…) via `menuAcceleratorSync` + `sync_menu_accelerators` IPC → [Settings and Preferences](Settings-And-Preferences)
- **Editor / Sidebar modularization** — `useCodeMirrorEditor`, `EditorHeaderBar`, `EditorMainContent`; `useSidebarDragDrop`, `SidebarFileTreePanel` → [Architecture Overview](Architecture-Overview), [Editor Extensions](Editor-Extensions)
- **Product / UX polish** — planner sync/setup/restore feedback, export toasts and image warnings, AI run log and egress transparency, vault onboarding CTAs, search replace confirm → [Command Center](Command-Center), [Planner Module](Planner-Module)
- **Code modularization** — planner storage/hooks/chrome, sidebar, settings sections, store vault slices, toolbar dropdowns; Rust `planner/` module → [Planner Module](Planner-Module), [Architecture Overview](Architecture-Overview)
- **Planner reliability** — shared-mode mirror registry respects per-vault mode; serialized save/flush pipeline; mode switch via `switchPlannerVaultMode()` → [Planner Module](Planner-Module)
- **AI integration (Vercel AI SDK)** — `llmService.ts` + provider registry; LiteLLM escape hatch → [AI Subsystem](AI-Subsystem#planned-ai-integration-migration)

- **Planner links** — external URLs in planner cells (preview and Cmd/Ctrl+click in edit mode) open in the OS browser via `previewLinkHandlers.ts` + `open_url`; bare domains (`example.com`) supported via `resolveExternalHref` → [Planner Module](Planner-Module#external-links)
- **Source caret** — collapsed links, wikilinks, and list prefixes use atomic arrow-key skips; plain click edits, Cmd/Ctrl+click follows → [Editor Extensions](Editor-Extensions)
- **Visual preview** — task toggles, link edit/follow parity, find bar lifecycle → [Editor Extensions](Editor-Extensions)
- **Toolbar calendar** — day / week / month → Planner views from note editor or planner toolbar → [Planner Module](Planner-Module#markdown-toolbar-in-planner)
- **Settings modal (⌘,)** — all prefs; Command Center **⚙** = AI subset → [Settings and Preferences](Settings-And-Preferences)
- **Sticky notes** — `:::sticky` + optional `:::stickywrap` → [Editor Extensions](Editor-Extensions#sticky-notes)
- **Links** — external URLs open in the OS browser via `vaultNavigation.ts` + `previewLinkHandlers.ts` (Visual, Planner preview, Source/Planner edit) → [Editor Extensions](Editor-Extensions)
- **Visual code blocks** — fenced languages highlighted via `markedHighlight.ts` + highlight.js
- **PDF export (Visual)** — File menu **Export PDF…** or sidebar context menu. Renders stickies, tables, code highlighting, and inlined vault images via `buildNotePreviewHtml` + `pdfExportService` → [Editor Extensions](Editor-Extensions#pdf-export)
- **Jekyll export (Chirpy)** — Sidebar **Convert to Jekyll…** on notes. Deterministic converter + preview modal; writes `_posts/` and copies images to `assets/img/` → [Editor Extensions](Editor-Extensions#jekyll-export-chirpy)
- **Agent Run Log** — persistent AI run history (runtime, tokens, est. cost, persona, model, scope) in main view; link from Command Center AI tab → [AI Subsystem](AI-Subsystem#agent-run-log)
- **Command Center** — Info / AI ✦ / ⚙ → [Command Center](Command-Center)

---

## Documentation map

| If you need… | Read |
|--------------|------|
| First-time setup | [Getting Started](Getting-Started) |
| Terms (vault, persona, wrap zone…) | [Glossary](Glossary) |
| Three-pane layout & components | [Architecture Overview](Architecture-Overview) |
| Command Center & settings | [Command Center](Command-Center), [Settings and Preferences](Settings-And-Preferences) |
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
2. **App-global preferences** — `settings.json`, `personas.json`, and **shared** planner JSON (app data) live outside the vault. **Vault planner** mode stores JSON under `<vault>/.metis/planner/`.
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
| Context assembly | `services/contextBuilder.ts` |

### Key backend boundaries

| Area | Location |
|------|----------|
| Command registration | `lib.rs` |
| Vault CRUD & tree | `vault_fs/commands.rs`, `vault_fs/meta.rs` |
| Settings on disk | `settings.rs` |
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
