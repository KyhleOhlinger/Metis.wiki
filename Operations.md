# Operations

## Daily Maintenance

- Keep **`Metis.wiki/`** (this repository) and **`Metis/specs/CHANGELOG.md`** in sync after structural changes.
- Record changes in `specs/CHANGELOG.md` (newest-first with timestamp).
- Review `src-tauri/capabilities/default.json` and CSP when adding/removing external services.

## Vault Operations

- Create vault: initialize folder with Metis defaults.
- Convert vault: writes `.metis/vault.json`, ensures folders, optionally back-fills frontmatter.
- Multi-window mode supports separate vault windows with isolated runtime state.

## Backup Guidance

- Back up vault folders (`.md`, assets, `.metis/` including `planner/` when using vault mode).
- Back up OS app-data if you need personas/settings/run-log portability (`settings.json`, `agent-run-log.json`, `agent-run-transcripts/`, shared planner JSON under app data).
- For **shared planner** mode, vault `.metis/planner/` mirrors are updated on save — include vault folders in backups for redundancy.

## Network Operations

- **AI providers:** packaged builds allow `https://**` and localhost in capabilities/CSP so custom profile URLs work without per-host rebuilds. `allowedAiHosts` in `settings.json` is derived from profile base URLs for display and preflight (`assertProfileHost`).
- **Calendar import:** requires `date.nager.at` (and any other fixed hosts) in capabilities + CSP.
- **Source updates:** GET of public `package.json` from `raw.githubusercontent.com/KyhleOhlinger/Metis/{main|master}/package.json` (pinned in `sourceUpdateCheck.ts`). No installer download. The GitHub repo must be **public** for unauthenticated checks.
- When adding a **fixed** third-party host (not covered by `https://**`):
  1. Update `src-tauri/capabilities/default.json` (`http:allow-fetch`)
  2. Update `src-tauri/tauri.conf.json` (`security.csp.connect-src`)
  3. Update [Security Model](Security-Model) and [Troubleshooting](Troubleshooting)

## Observability and Support

- Prefer actionable user-facing errors for command failures instead of only `console.error`.
- Keep help/docs aligned with latest planner/task-manager behavior.
