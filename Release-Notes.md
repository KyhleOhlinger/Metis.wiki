# Release Notes

High-level product and architecture changes. Detailed file-level history lives in `Metis/specs/CHANGELOG.md`.

## v0.9.4 (2026-08-05)

- **Planner modularization:** `DailyTaskGrid` split into per-tab components (`PlannerDailyTab`, `PlannerWeeklyTab`, `PlannerMonthlyTab`, `PlannerTemplatesTab`, `PlannerGoalsTab`, `PlannerReviewsTab`, `PlannerTrackerTab`) and `usePlanTemplates` hook

## v0.9.3 (2026-08-05)

- **UX polish:** User-facing error toasts across vault, editor, search, menu, planner, and settings flows (`formatError` helper)
- **Confirm dialogs:** All destructive actions use in-app `appConfirm` (no native `window.confirm`)
- **Code health:** Split `editorPlugins` into focused modules; extracted `noteIndexUtils`, `holidayImport`, `PlannerTrackerTab`
- **Wiki:** Full sync for planner JSON persistence and v0.9.3 version references

## v0.9.0 (2026-07-20)

- **AI (Vercel AI SDK):** `llmService.ts` + provider registry; presets for Anthropic, LiteLLM; agent run instrumentation
- **Agent Run Log:** persistent history (runtime, tokens, est. cost, persona, model, scope) in main view
- **Jekyll export (Chirpy):** sidebar **Convert to Jekyll…** with preview modal and asset copy
- **PDF export:** File menu and sidebar context menus; multi-note merge via `pdf-lib`
- **UI polish:** in-app toasts/confirms, save state in editor header, backlinks panel, export hub modal, command palette commands
- **Toolbar:** calendar popover (day/week/month → planner views), calculator popover
- **Editor:** Source/Visual caret and link parity; Visual task toggles; planner external links open in OS browser
- **Versioning:** `npm run version:bump:*` + `version:sync` scripts; `package.json` is canonical

## v0.8.1 (2026-06-02)

- **Settings modal:** **Settings…** (⌘,) — General, Editor, Sticky notes, Hotkeys, AI, Personas, About
- **Command Center ⚙ tab:** AI-focused subset (providers, quick actions, privacy); Info tab no longer links to settings
- **Sticky notes:** `:::sticky {float width color wrap}` — Visual wrap zone beside float; Source shows sticky card only; defaults in Settings → Sticky notes
- **External links:** `http(s)://` preserved in Visual preview; plain-click and Cmd/Ctrl+click follow links in Source and Visual
- **Link navigation:** Shared `vaultNavigation.ts`; wikilink alias/`#heading` normalization
- **Spellcheck:** `spellcheckEnabled` + `spellcheckLanguage` in `settings.json` (migrates legacy `localStorage`)
- **Fast Refresh:** Toolbar helpers moved to `toolbarActions.ts`

## v0.8.0 era (2026-06-01)

- Monolithic split: `commandCenter/`, `editor/extensions/`, Rust modules, `planner/plannerStorage.ts`
- Flexible AI **provider profiles** (unlimited custom endpoints; `https://**` CSP)
- Handwriting OCR persona + `handwritten/` space
- Security hardening: symlink-safe vault ops, help-window capability split, DOMPurify/preview hardening
- Egress transparency before folder/vault AI runs
- `@/` import alias + `npm run verify:imports`
- Pinned Spaces SSOT (`vaultSpaces.ts` + Rust `DEFAULT_VAULT_DIRS`)

## Earlier highlights (2026-05)

- Planner polish: shared toolbar, `PlannerMarkdownCell`, theme bridge, resizable fields
- Visual preview interactivity: wikilinks, task checkboxes, image reveal
- Weekly review month scoping fix
- Live page sync after AI disk writes (`syncUiAfterDiskWrites`)
- Wiki expanded for GitHub public docs (this repository)

For older entries, see git history of `Metis/specs/CHANGELOG.md` and [Metis-Architecture](Metis-Architecture) commit history.
