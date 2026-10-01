# Metis Wiki

Welcome to the Metis developer wiki. Metis is a local-first, AI-augmented personal knowledge ecosystem built with Tauri v2 (Rust) and React/TypeScript.

**Current version:** v0.13.6 — see [Release Notes](Release-Notes).

## Quick Links

### For contributors

- [Getting Started](Getting-Started)
- [Architecture Overview](Architecture-Overview)
- [Metis Architecture](Metis-Architecture) — documentation hub
- [Feature Inventory](Feature-Inventory) — what Metis can do
- [Runtime Model](Runtime-Model)
- [Data Model and Vault Contract](Data-Model-And-Vault)
- [Tauri Backend](Tauri-Backend)
- [Performance and IPC](Performance-and-IPC)
- [Security Model](Security-Model)
- [Build and Release](Build-And-Release)
- [Operations](Operations)
- [Extension Guide](Extension-Guide) — add providers, personas, IPC, extensions, plugins
- [Contributing](Contributing)

### Features and UX

- [Glossary](Glossary) — vault, persona, sticky, planner terms
- [Command Center](Command-Center) — Info / AI / ⚙ tabs
- [Settings and Preferences](Settings-And-Preferences) — modal (⌘,) vs Command Center ⚙
- [Plugins](Plugins) — per-vault core and community plugins
- [Editor Extensions](Editor-Extensions) — links, stickies, spellcheck, Source/Visual
- [AI Subsystem](AI-Subsystem)
- [Planner Module](Planner-Module)
- [Search and Replace](Search-and-Replace)
- [Troubleshooting](Troubleshooting)

## Audience

| Audience | Where to start |
|----------|----------------|
| **End users** | In-app help (`public/help.html` in the Metis app repo) |
| **Authors** | [Editor Extensions](Editor-Extensions) (sticky syntax, links), [Settings and Preferences](Settings-And-Preferences) |
| **Contributors** | [Getting Started](Getting-Started), [Architecture Overview](Architecture-Overview), [Contributing](Contributing) |

## Documentation Repositories

| Location | Contents |
|----------|----------|
| **`Metis.wiki`** (this repo) | Canonical architecture wiki — sidebar order in `.order`; see [README](README) |
| **`Metis/specs/`** | Timestamped `CHANGELOG.md` and in-repo specs (optional for builds) |

Planner, personas, and AI settings are **app-global** (not vault files). See [Planner Module](Planner-Module) and [Data Model and Vault Contract](Data-Model-And-Vault).

## Tech Stack

| Layer | Technology |
|-------|-----------|
| UI framework | React 18 + TypeScript |
| Build tool | Vite 6 |
| Styling | Tailwind CSS 3 |
| Editor | CodeMirror 6 |
| State | Zustand 5 |
| Desktop shell | Tauri v2 (Rust) |
| Preview | `marked` + DOMPurify |
| Fuzzy search | Fuse.js |
| Icons | lucide-react |
| AI SDK | Vercel AI SDK (`@ai-sdk/*`) via `llmService.ts`; OpenAI-compatible profile URLs |

## Project Structure

```
Metis/
├── src/                              # React/TypeScript frontend
│   ├── components/
│   │   ├── Editor.tsx                # Orchestrator — hooks + header + main content
│   │   ├── editor/
│   │   │   ├── EditorHeaderBar.tsx   # File name, save indicator, App theme picker, mode toggle
│   │   │   ├── EditorMainContent.tsx # Toolbar, metadata, preview, planner, agent log
│   │   │   ├── EditorEmptyState.tsx  # No-note CTAs + quick pinned/recent
│   │   │   ├── AppThemeWheelPicker.tsx # Custom theme colour wheel
│   │   │   ├── NoteBacklinksBar.tsx  # Visual-mode backlinks strip
│   │   │   └── extensions/         # highlightStyles, editorPlugins*, wikilinkPlugins
│   │   ├── sidebar/
│   │   │   ├── SidebarQuickNotes.tsx # Pinned / Recent dropdowns
│   │   │   ├── QuickNoteList.tsx     # Collapsible note list UI
│   │   │   ├── FileTreeNode.tsx      # Context menu (pin, export, …)
│   │   │   └── SidebarFileTreePanel.tsx
│   │   ├── editorExtensions.ts       # Barrel → editor/extensions/*
│   │   ├── settings/                 # SettingsModal, settingsNav, PlannerSettingsSection
│   │   ├── commandCenter/            # Right panel (Info / AI / ⚙); ai/* tab modules
│   │   ├── planner/                  # Planner*Tab, PlannerChrome, PlannerMarkdownCell
│   │   ├── Sidebar.tsx               # Vault tree orchestrator
│   │   ├── SearchPanel.tsx           # Vault-wide search & replace
│   │   ├── DailyTaskGrid.tsx         # Planner UI host
│   │   └── …
│   ├── hooks/
│   │   ├── useCodeMirrorEditor.ts    # CM6 lifecycle + compartment hot-swap
│   │   ├── useEditorPaneMode.ts      # Visual scroll anchor, bg preset
│   │   ├── useSidebarDragDrop.ts     # File-tree + persona drag-drop
│   │   ├── useDebouncedSave.ts
│   │   ├── useGlobalKeybindings.ts   # App-wide shortcuts from settings
│   │   └── useMenuEvents.ts          # Native menu → invoke bridge
│   ├── config/
│   │   └── keybindingRegistry.ts     # Default shortcuts + command ids
│   ├── planner/
│   │   ├── plannerStorage.ts         # Types, manifest, templates (barrel)
│   │   ├── plannerPersistence.ts     # Disk I/O, shared/vault mode, mirror sync
│   │   └── usePlanner*.ts            # Bootstrap, manifest, tracker, navigation hooks
│   ├── store/
│   │   ├── metisState.ts             # Combined Zustand state type
│   │   ├── createVaultSlice.ts       # Vault + file tree slice
│   │   ├── createEditorSlice.ts      # Editor tab + navigation slice
│   │   └── createPlannerUiSlice.ts   # Planner UI slice
│   ├── services/                     # llmService, keybindingRuntime, menuAcceleratorSync, …
│   ├── utils/                        # linkGraph, noteNavigation, themeColors, vaultNavigation, …
├── src-tauri/src/
│   ├── vault_fs/commands/            # sanitize, vault_open, read, write, tree_ops
│   └── planner/                      # types, storage, ipc
├── public/                           # help.html, help.js
├── specs/                            # CHANGELOG (app repo)
└── package.json

Wiki documentation lives in the separate Metis.wiki repository (this repo), not inside Metis/.
```
