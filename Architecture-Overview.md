# Architecture Overview

Metis is a three-pane desktop application built on Tauri v2. The frontend is a React SPA and all data lives as plain `.md` files on the user's local filesystem.

Related pages:

- [Runtime Model](Runtime-Model)
- [Data Model and Vault Contract](Data-Model-And-Vault)
- [Security Model](Security-Model)

## Layout

```
┌──────────┬──────────────────────────┬──────────────┐
│ Sidebar  │         Editor           │   Command    │
│ (files / │   CodeMirror 6 host      │   Center     │
│  search) │   Source / Visual        │  Info/AI/    │
│          │                          │  Info/AI/⚙   │
└──────────┴──────────────────────────┴──────────────┘
```

- **Sidebar** — File tree (pinned **Spaces** folders), **Pinned / Recent** note dropdowns, vault-wide search panel, drag-and-drop, context menu.
- **Editor** — CodeMirror 6 with markdown extensions, formatting toolbar, metadata panel (links + backlinks), in-editor find/replace.
- **App theme** — Header **App theme** picker on empty state, notes, planner, and agent run log; wraps full 3-pane shell via `editor-theme` CSS vars on the app root.
- **Command Center** — **Info** (vault/planner stats), **AI ✦** (personas, scope, streaming, agent tools), **⚙** (AI-focused settings subset). App-wide **Settings…** (⌘,) opens `SettingsModal` separately — see [Command Center](Command-Center) and [Settings and Preferences](Settings-And-Preferences).
- **Planner mode** — opened from the Planner button at the bottom of the left sidebar. Planner data is **JSON on disk** (shared app data or per-vault `.metis/planner/`); see [Planner Module](Planner-Module).

## State Management

Two Zustand stores:

- **`useStore`** — Zustand slices: `createVaultSlice`, `createEditorSlice`, `createPlannerUiSlice` (composed in `metisState.ts`); vault path, file tree, active file, editor state, note/asset indexes, sidebar view, planner UI flags.
- **`usePersonaStore`** — AI personas, provider API keys, conversation history, quick actions configuration, cross-component signals (`pendingScope`, `selectionQuery`).

## Key Components

| Component | Responsibility |
|-----------|---------------|
| `Editor.tsx` | Orchestrator: hooks (`useCodeMirrorEditor`, `useEditorPaneMode`), empty state |
| `editor/EditorHeaderBar.tsx` | File name, save indicator, App theme picker, source/visual toggle |
| `editor/EditorMainContent.tsx` | Toolbar, metadata, CM host, preview, planner, agent log |
| `sidebar/SidebarQuickNotes.tsx` | Pinned / Recent collapsible dropdowns |
| `sidebar/QuickNoteList.tsx` | Shared dropdown list UI for quick notes |
| `editor/NoteBacklinksBar.tsx` | Visual-mode incoming backlinks strip |
| `utils/linkGraph.ts` | Wikilink extraction, `buildBacklinkIndex`, live `patchBacklinkIndexForSource` |
| `utils/noteNavigation.ts` | Pinned/recent lists, `vaultNoteNavigation` helpers |
| `utils/themeColors.ts` | Custom App theme colour derivation |
| `hooks/useCodeMirrorEditor.ts` | CM6 create/destroy, external content sync, compartment hot-swap |
| `Sidebar.tsx` | Vault tree orchestrator; menu actions; collapsed strip |
| `sidebar/SidebarFileTreePanel.tsx` | Pinned Spaces + file tree, empty vault CTAs |
| `hooks/useSidebarDragDrop.ts` | Pointer-based file move + persona scope drops |
| `editorExtensions.ts` | Barrel re-exporting `editor/extensions/*` |
| `AITab.tsx` + `commandCenter/ai/*` | Persona bar, scope, response panel, input, history |
| `Toolbar.tsx` | Formatting toolbar + `toolbar/toolbarBlockFormat`, `toolbarListFormat` |
| `spellcheck.ts` | Lint-based spellcheck extension and suggestion actions |
| `SearchPanel.tsx` | Vault-wide full-text search & replace |
| `commandCenter/` | Right panel shell + Info / AI / ⚙ tabs (`useAgentRun`, `useSystemPersonaRuns`) |
| `hooks/useGlobalKeybindings.ts` | App-wide shortcuts from `keybindingOverrides` |
| `config/keybindingRegistry.ts` | Default chord map + command metadata |
| `services/keybindingRuntime.ts` | Resolve overrides, conflicts, CM keys |
| `services/menuAcceleratorSync.ts` | Native menu accelerator sync on settings load/save |
| `settings/SettingsModal.tsx` | App-wide settings modal (⌘,) — General, App theme, Sticky, Hotkeys, AI, Personas, Export, About |
| `DailyTaskGrid.tsx` | Planner orchestrator; tab UIs in `components/planner/Planner*Tab.tsx`; persistence via `planner/plannerPersistence.ts` |
| `planner/plannerStorage.ts` | Planner types, manifest helpers, template engine |
| `planner/plannerPersistence.ts` | Disk I/O, shared/vault mode, mirror sync |
| `PersonaCreator.tsx` | Modal for creating/editing personas |
| `ModelPicker.tsx` | Combobox for selecting AI models (curated suggestions + free-text) |
| `QuickActionsSettings.tsx` | Drag-to-reorder, edit, and create selection toolbar actions |
| `ConvertVaultModal.tsx` | Converts a foreign folder into a Metis vault (marker + default folders + optional frontmatter back-fill) |
| `SelectionToolbar.tsx` | Floating AI toolbar on text selection |
| `CommandPalette.tsx` | Cmd+P fuzzy note switcher |
| `MetadataPanel.tsx` | YAML frontmatter editor (status, date, parent, aliases, tags) |
| `PlannerCodeMirrorField.tsx` | Compact CodeMirror markdown hosts for planner text fields; registers with the shared `Toolbar` via ref on focus |
| `MarkdownPreview.tsx` | HTML visual preview tab (scroll anchors to bottom when content renders) |

## Services

| Service | Responsibility |
|---------|---------------|
| `llmService.ts` | Vercel AI SDK gateway — streaming, tools, agent vision, OCR, connection tests, model lists |
| `agentVisionContext.ts` | Resolve + load vault images referenced in agent note context |
| `providerRegistry.ts` | Maps provider profiles → `@ai-sdk/*` factories |
| `metisFetch.ts` | Tauri fetch + host pinning for all provider HTTP |
| `menuAcceleratorSync.ts` | Build accelerator map → `sync_menu_accelerators` IPC |
| `keybindingRuntime.ts` | Hotkey override resolution for app + editor |
| `contextBuilder.ts` | Three-tier context assembly (Direct → TF-IDF → Scout) |

## Backend (Rust)

IPC commands are registered in `src-tauri/src/lib.rs` and implemented across modules (`vault_fs/`, `settings.rs`, `search.rs`, etc.); `main.rs` is a thin entry. Key responsibilities:

- Vault lifecycle (open, create, convert foreign vaults)
- File CRUD (save, read, create, delete, rename, move)
- Smart context for AI (file summaries, batch content reads)
- Vault-wide search and replace
- File-system watcher (structural changes only)
- Persona/settings persistence (OS app-data directory)
- Native folder picker dialog (async, deadlock-safe)

Two managed state structs, keyed by Tauri window label for multi-window isolation:
- `CurrentVault` — vault path per window (used for boundary enforcement)
- `WatcherState` — holds each window's FS watcher

See [Metis Architecture](Metis-Architecture) for the documentation hub and links to all topic pages.
