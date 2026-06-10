# Release Notes

High-level product and architecture changes. Detailed file-level history lives in `Metis/specs/CHANGELOG.md`.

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
