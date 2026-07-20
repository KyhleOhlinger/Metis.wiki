# Metis Wiki

Welcome to the Metis developer wiki. Metis is a local-first, AI-augmented personal knowledge ecosystem built with Tauri v2 (Rust) and React/TypeScript.

**Current version:** v0.9.0 — see [Release Notes](Release-Notes).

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
- [Extension Guide](Extension-Guide) — add providers, personas, IPC, extensions
- [Contributing](Contributing)

### Features and UX

- [Glossary](Glossary) — vault, persona, sticky, planner terms
- [Command Center](Command-Center) — Info / AI / ⚙ tabs
- [Settings and Preferences](Settings-And-Preferences) — modal (⌘,) vs Command Center ⚙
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
| AI SDK | openai (OpenAI-compatible) + native Gemini REST fallback |

## Project Structure

```
Metis/
├── src/                              # React/TypeScript frontend
│   ├── components/
│   │   ├── Editor.tsx                # CodeMirror host, header bar, theme picker
│   │   ├── editorExtensions.ts       # Barrel → editor/extensions/*
│   │   ├── editor/extensions/        # highlightStyles.ts, editorPlugins.ts
│   │   ├── editor/bgPresets.ts       # Background colour presets
│   │   ├── settings/                 # SettingsModal, settingsNav
│   │   ├── commandCenter/            # Right panel (Info / AI / ⚙)
│   │   ├── planner/                  # PlannerMarkdownCell, PlannerCodeMirrorField
│   │   ├── Toolbar.tsx               # Formatting toolbar
│   │   ├── toolbarActions.ts         # toggleInline, insertCallout (HMR-safe)
│   │   ├── spellcheck.ts             # CM6 lint-based spellcheck
│   │   ├── MarkdownPreview.tsx       # Visual preview tab
│   │   ├── Sidebar.tsx               # File tree, drag-and-drop
│   │   ├── EditorFindBar.tsx         # In-editor find & replace
│   │   ├── SearchPanel.tsx           # Vault-wide search & replace
│   │   ├── DailyTaskGrid.tsx         # Planner UI host
│   │   └── …
│   ├── planner/
│   │   ├── plannerStorage.ts         # Planner persistence + manifest
│   │   └── plannerFieldHeights.ts
│   ├── systemPersonas/               # System persona registry + panels
│   ├── services/                     # llmService, providerRegistry, contextBuilder, …
│   ├── store/                        # useStore, usePersonaStore
│   ├── types/persona.ts              # Persona, Settings types
│   └── utils/                        # paths, markdownHtml, vaultNavigation,
│                                       vaultImages, stickyNotes, resolveWikilinkAsset, …
├── src-tauri/                        # Tauri/Rust backend (lib.rs + modules)
├── public/                           # help.html, help.js
├── specs/                            # CHANGELOG (app repo)
└── package.json

Wiki documentation lives in the separate Metis.wiki repository (this repo), not inside Metis/.
```
