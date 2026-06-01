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

## Release Checklist

1. Verify `specs/CHANGELOG.md` is updated in the app repo.
2. Verify **`Metis.wiki`** pages reflect architecture changes (especially [Metis-Architecture](Metis-Architecture) and [Planner-Module](Planner-Module) when relevant).
3. Validate provider connectivity and holiday import in packaged build.
4. Smoke-test core workflows:
   - vault open/create/convert
   - editor save and preview
   - AI run + tool write
   - planner tabs/templates/tracker import
5. Confirm no unexpected CSP/capability host changes.

## Packaging Notes

- macOS, Windows, and Linux outputs differ by target; verify bundle artifacts per platform.
- If network features are added, update both CSP `connect-src` and HTTP capability allowlists.
