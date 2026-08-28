# Build and Release

## Local Development

```bash
npm install
npm run dev
```

## Production Build

```bash
npm run build
```

This runs `tauri build` and produces platform bundles under `src-tauri/target/release/bundle/`.

## Build Inputs to Review

- `src-tauri/tauri.conf.json` (bundle metadata, CSP, asset scope)
- `src-tauri/capabilities/default.json` (window permissions and HTTP allowlist)
- `src-tauri/Cargo.toml` (Rust dependencies and TLS backend features)

## Minimal Compile Repository

To compile Metis, documentation folders are optional.  
You can exclude `specs/` and the separate **`Metis.wiki`** checkout and still build successfully as long as source/config/runtime assets are present.

## Version bump locations

**Canonical source:** `package.json` `"version"`.

Sync to all manifests:

```bash
npm run version:sync
```

Bump (updates `package.json`, syncs manifests, refreshes `package-lock.json`):

```bash
npm run version:bump:patch   # 0.9.0 → 0.9.1
npm run version:bump:minor   # 0.9.0 → 0.10.0
npm run version:bump:major   # 0.9.0 → 1.0.0
```

**Automatic bump** (recommended): `npm run version:auto` runs on:

- `npm run build` (`prebuild`)
- `npm run finalize` (agent session end)
- **git pre-commit** (installs via `npm install` → `prepare`)

It only bumps when the top `specs/CHANGELOG.md` heading is new vs `specs/.version-state.json`. Optional bump hint on the heading line:

```markdown
## [2026-07-20 17:00] minor
```

Defaults to **patch**. Skip once with `METIS_SKIP_VERSION_AUTO=1`.

| File | Field | How updated |
|------|--------|-------------|
| `package.json` | `"version"` | Edit directly or via `version:bump:*` |
| `src-tauri/Cargo.toml` | `version` | `npm run version:sync` |
| `src-tauri/tauri.conf.json` | `version` | `npm run version:sync` |
| `src-tauri/Cargo.lock` | `metis` package `version` | `npm run version:sync` |

Do **not** hand-edit version strings in the Tauri/Rust files — change `package.json` and sync.

Native About and Settings → About read `CARGO_PKG_VERSION` via `get_app_version`.

## Release Checklist

1. Bump version: `npm run version:bump:patch` (or `minor` / `major` as appropriate).
2. Verify `specs/CHANGELOG.md` is updated in the app repo.
3. Update **`Metis.wiki`**: [Release Notes](Release-Notes), [Home](Home) version line, relevant topic pages, and [Feature Inventory](Feature-Inventory) if user-visible capabilities changed.
4. Validate provider connectivity and holiday import in packaged build.
5. Smoke-test core workflows:
   - vault open/create/convert
   - editor save and preview (Source/Visual, links, stickies)
   - Settings modal (⌘,) and Command Center ⚙
   - AI run + tool write
   - planner tabs/templates/tracker import
6. Confirm no unexpected CSP/capability host changes.

## Packaging Notes

- macOS, Windows, and Linux outputs differ by target; verify bundle artifacts per platform.
- If network features are added, update `PACKAGED_HTTPS_HOSTS` in `src/utils/providerUrlSafety.ts`, CSP `connect-src`, and HTTP capability allowlists together.
