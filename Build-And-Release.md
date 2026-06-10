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

When releasing a new version (e.g. v0.8.1):

| File | Field |
|------|--------|
| `package.json` | `"version"` |
| `src-tauri/Cargo.toml` | `version` |
| `src-tauri/tauri.conf.json` | `version` (if present) |

Native About and Settings → About read `CARGO_PKG_VERSION` via `get_app_version`.

## Release Checklist

1. Bump version in the files above.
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
- If network features are added, update both CSP `connect-src` and HTTP capability allowlists.
