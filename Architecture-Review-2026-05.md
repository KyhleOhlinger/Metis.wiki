# Architecture Review — May 2026

This page captures the latest full frontend/backend architecture review and documents the highest-priority follow-ups.

## Scope

- Frontend: `src/` (React, CodeMirror, Zustand, planner, AI UX)
- Backend: `src-tauri/` (Tauri commands, vault boundaries, watcher, capabilities/CSP)
- Documentation: **`Metis.wiki/`** (this repo), `Metis/specs/` in the app repo

## Strengths

- Strong local-first model with plain markdown notes and explicit vault boundaries.
- Good security baseline in Rust commands (`safe_resolve`, `canon_vault`, extension allowlists, regex guards).
- AI provider calls are centralized in `src/services/aiService.ts`.
- Planner and Task Manager flows are documented and integrated with user-facing workflows.

## Findings (Ordered by Severity)

### High

1. `src-tauri/src/main.rs` — `convert_vault_to_metis` currently trusts IPC-supplied `vault_path` more than the window-bound `CurrentVault` model used by other file commands.
   - Risk: broader-than-intended write surface if renderer input is compromised.
   - Recommendation: align to the same fail-closed vault-state pattern as `save_note`/`delete_path`, or isolate this command behind explicit one-time conversion state.

### Medium

2. `src/components/CommandCenter.tsx` and `src/components/DailyTaskGrid.tsx` are large monoliths (high coupling, harder review/testing blast radius).
   - Recommendation: split by feature seams (AI run orchestration, system persona tools, planner templates, tracker sync, import API).

3. `src/components/Editor.tsx` and related consumers use broad store subscriptions in places.
   - Recommendation: prefer narrow Zustand selectors for high-frequency surfaces.

4. Planner import and async flows in `src/components/DailyTaskGrid.tsx` can be improved with cancellation and stricter async purity in updater paths.
   - Recommendation: use `AbortController` and avoid nested state updates during transactional updater logic.

### Low

5. `src-tauri/tauri.conf.json` asset protocol scope remains very broad (`"**"`).
   - Recommendation: document strict invariants and tighten scope as implementation allows.

6. Test coverage remains limited for critical path utilities and command boundary logic.
   - Recommendation: add focused unit tests for path normalization/boundary helpers and planner recurrence/date behavior.

## Documentation Actions Completed

- Added runtime model, data model, build/release, operations, troubleshooting, and contributing wiki pages.
- Reorganized **`Metis.wiki/.order`** for GitHub wiki readability (foundation -> platform -> features -> operations).
- Updated `Home.md` with direct links to architecture and operations docs.

## Follow-Up Backlog

- Harden `convert_vault_to_metis` to match vault-bound trust model.
- Define and enforce async/error handling conventions for frontend `invoke` and external fetches.
- Add baseline automated tests for Rust boundary helpers and planner recurrence/date logic.
