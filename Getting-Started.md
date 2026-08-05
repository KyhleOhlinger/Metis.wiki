# Getting Started

## Prerequisites

- [Node.js](https://nodejs.org/) 20+
- [Rust](https://www.rust-lang.org/tools/install) (stable toolchain, 1.77+)
- [Tauri prerequisites](https://tauri.app/start/prerequisites/) for your OS (on macOS: Xcode Command Line Tools; on Linux: `webkit2gtk` and related packages)

## Development

```bash
# Install frontend dependencies
npm install

# Start development server (Tauri + Vite hot-reload)
npm run dev
```

The `dev` script launches the Tauri desktop shell with Vite's dev server providing hot module replacement for the React frontend.

## Building for Production

```bash
npm run build
```

This runs `tauri build`, which type-checks TypeScript (`tsc`) and produces a native application bundle for your platform.

## Other Scripts

| Script | Purpose |
|--------|---------|
| `npm run dev` | Full Tauri + Vite dev mode |
| `npm run build` | Production build (native bundle) |
| `npm run preview` | Preview the Vite build output in a browser |
| `npm run vite:dev` | Vite dev server only (no Tauri shell) |
| `npm run vite:build` | Import path verify + TypeScript check + Vite production build (no Tauri packaging) |
| `npm run verify:imports` | Resolve every relative/`@/` import under `src/` (runs before `vite:build`) |

## Project Layout

| Directory | Purpose |
|-----------|---------|
| `src/` | React/TypeScript frontend |
| `src/components/` | UI components (Editor, Sidebar, `commandCenter/`, `settings/SettingsModal`, SearchPanel, etc.) |
| `src/planner/` | Planner persistence (`plannerStorage.ts`, `plannerFieldHeights.ts`) |
| `src/constants/` | Shared constants (`vaultSpaces.ts` pinned spaces) |
| `src/store/` | Zustand state stores (`useStore`, `usePersonaStore`) |
| `src/services/` | AI service layer (`llmService`, `providerRegistry`, `contextBuilder`) |
| `src/types/` | TypeScript type definitions (`Persona`, `Settings`, `QuickAction`, etc.) |
| `src/utils/` | Shared helpers (`paths`, `markdownHtml`, `vaultNavigation`, `stickyNotes`, `vaultImages`, …) |
| `src/hooks/` | React hooks (native menu event bridge) |
| `src-tauri/src/` | `lib.rs` + modules (`vault_fs/`, `settings`, `search`, `watcher`, …); `main.rs` is thin entry |
| `public/` | Static assets served by Vite (help documentation) |
| `specs/` | Changelog and in-repo specifications (Metis app repo) |

Wiki documentation lives in the separate **`Metis.wiki`** Git repository (GitHub Wiki source for this documentation set).

## Next steps

- [Architecture Overview](Architecture-Overview) — three-pane layout and key components
- [Command Center](Command-Center) and [Settings and Preferences](Settings-And-Preferences) — current UX
- [Glossary](Glossary) — vault, persona, sticky, planner terms
- [Contributing](Contributing) — docs sync and PR expectations
