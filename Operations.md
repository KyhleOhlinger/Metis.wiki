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

- Back up vault folders (`.md`, assets, `.metis/` marker) using normal filesystem backups.
- Back up OS app-data if you need personas/settings portability.
- Planner local-storage data is **global across vaults** on the same app install; include webview storage export in backup strategy if needed (see [Planner Module](Planner-Module)).

## Network Operations

- AI and calendar imports require outbound HTTPS to allowlisted hosts.
- To add a host:
  1. Update `src-tauri/capabilities/default.json` (`http:allow-fetch`)
  2. Update `src-tauri/tauri.conf.json` (`security.csp.connect-src`)
  3. Update security/docs pages

## Observability and Support

- Prefer actionable user-facing errors for command failures instead of only `console.error`.
- Keep help/docs aligned with latest planner/task-manager behavior.
