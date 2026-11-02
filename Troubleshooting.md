# Troubleshooting

## Source update check fails or never appears

Symptoms:

- Settings → About says it couldn’t reach GitHub.
- No “Update available” banner after you push a newer `package.json` version.

Checks:

1. The GitHub repo **`KyhleOhlinger/Metis`** must be **public** (the check is unauthenticated).
2. `package.json` `"version"` on `main` (or `master`) must be a higher semver than this build (`get_app_version`).
3. Confirm **Settings → About → Check GitHub for updates** is enabled, or run **Check now** / command palette **Check for source updates**.
4. Metis never downloads installers — pull the source and rebuild locally.

## External links do not open

Symptoms:

- Clicking `https://…` in Visual or Source does nothing, or the URL is stripped in preview.

Checks:

1. URL must start with `http://` or `https://`, or be a bare domain (`example.com`) — resolved via `resolveExternalHref`.
2. Visual / Planner preview: plain click on external links opens the OS browser; internal links jump to Source (Visual) or follow vault paths.
3. Visual preview: confirm href survives sanitization ([Editor Extensions](Editor-Extensions) — `markdownHtml.ts` allowlist).
4. Packaged app: Rust `open_url` only allows `http://` and `https://` schemes.
5. **Cmd/Ctrl+click** collapsed link tokens or wikilinks in Source to follow; plain click places the caret for editing.

## Wikilinks or vault paths fail

Symptoms:

- `[[Note]]` or relative paths do not navigate.

Checks:

1. Target note exists in the vault (wikilinks resolve names and aliases).
2. Use Source mode and **Cmd/Ctrl+click** `[[Note]]` to open; plain click places the caret for editing.
3. For assets, use vault-local paths; see [Data Model and Vault Contract](Data-Model-And-Vault).

## Sticky notes — wrap or layout wrong

Symptoms:

- Text does not appear beside the sticky, or too much content wraps unexpectedly.

Checks:

1. Use an explicit **`:::stickywrap`** block immediately after the sticky (not unmarked lines below `:::`).
2. Sticky needs `float="left"` or `float="right"` — `float="none"` stacks wrap content below.
3. Legacy `wrap="true"` on `:::sticky` is ignored; migrate to `:::stickywrap`.
4. Toolbar / Settings: enable **Insert `:::stickywrap` block** when inserting new stickies.

See [Editor Extensions — Sticky Notes](Editor-Extensions#sticky-notes).

## Settings not saving

Symptoms:

- API keys, spellcheck, or sticky defaults reset after restart.

Checks:

1. Confirm writes to OS app-data `settings.json` (not the vault). See [Settings and Preferences](Settings-And-Preferences).
2. Debug builds use `…/com.metis.desktop/dev/settings.json`; release uses `…/com.metis.desktop/settings.json`.
3. Spellcheck: use toolbar or Settings → **General** — not legacy `localStorage` keys.

## Supernote sync works in `tauri dev` but not the packaged app

Symptoms:

- Sync from the **Supernote** folder works in the dev build and fails (timeout, “could not reach”, or asks for the IP) in the `.app` / DMG.

Checks:

1. **Device IP is not shared.** Release settings are a different file than `tauri dev`. Open the sync icon on `handwritten/Supernote` in the packaged app and enter the Nomad IPv4 again (no port).
2. **macOS Local Network.** The switch can show **Metis** on and still block an **unsigned** `.app` (`No route to host`). Release builds are ad-hoc signed (`signingIdentity: "-"`). After installing a new build, quit Metis and turn that switch **off and on** once so the grant matches this signature. `tauri dev` works because it runs inside Cursor, which is already allowed.
3. Enable Browse & Access on the Nomad and confirm the device popup.
4. Address must be RFC1918 or Tailscale (`100.64.0.0/10`), port 8089 unless you changed it in Settings → Plugins.

## Holiday Import Fails

Symptoms:

- `Import failed: TypeError: Load failed`

Checks:

1. Confirm `date.nager.at` is reachable from your network.
2. Confirm host is present in:
   - `src-tauri/capabilities/default.json`
   - `src-tauri/tauri.conf.json` (`connect-src`)
3. Confirm selected country/region/year values are valid.

## AI Request Connectivity Errors

Symptoms:

- Connection or DNS errors when sending provider requests.

Checks:

1. Validate provider profile and API key in **Settings…** (⌘,) or Command Center **⚙**.
2. Use an OpenAI-compatible or LiteLLM profile for your own gateway. Remote base URLs must be `https`. A host with no path is treated as that host’s `/v1` root. A gateway on this computer uses `http://127.0.0.1` or `localhost`. OpenAI, Gemini, and Anthropic profiles stay on their shipped hosts. Restart the desktop app after upgrading so the HTTP client reloads. A 401 whose text is `Invalid IAP credentials: Unable to parse JWT` means the gateway key was sent in `Authorization` and IAP tried to read it as a JWT. Metis retries that request with the key in `x-litellm-api-key`. Any other 401 includes the gateway’s own text.
3. For enterprise TLS chains, confirm OS trust store includes required CA certs (`native-tls` is used).
4. Run connection test in Settings → AI.

## Agent says it cannot view images

Symptoms:

- Persona replies that it cannot see images, or asks you to describe screenshots that are already in the note.

Checks:

1. Check **Include images** on the AI tab Scope card (off by default).
2. The note must embed a **vault-local** raster image (`![[photo.png]]` or `![](assets/photo.png)`). Remote `https:` images are not attached.
3. The persona model must be **vision-capable** (e.g. `gpt-4o`, `gemini-2.0-flash`, Claude Sonnet). Text-only models (many Groq Llama IDs) cannot receive image parts.
4. At most **8** images are attached per run; SVG is skipped. Oversized files (>15 MB) are skipped.
5. Confirm the egress banner mentions referenced vault images before you send.

## Planner Button or Mode Issues

Symptoms:

- Planner does not open as expected.

Checks:

1. Use the sidebar Planner button (bottom of left panel).
2. Confirm store/editor state is not blocked by stale overlays.
3. Verify color picker is closed when switching modes/files (latest behavior should auto-close).
4. Planner data is JSON under the vault’s `.metis/planner/`. See [Planner Module](Planner-Module).

## Duplicate Holiday Entries

Expected behavior:

- Import merges by date.
- Existing date rows are not overwritten; import details append to notes.

If duplicates still appear, inspect date formats and ensure all rows use `YYYY-MM-DD`.

## Task Sync Mismatches

Symptoms:

- `summaries/todo.md` checkbox state and source tasks diverge.

Checks:

1. Ensure tasks use markdown checkbox format (`- [ ]`, `- [x]`, etc.).
2. Run Vault Task Sync (bi-directional) from Task Manager.
3. Confirm source links and due-date markers remain in expected inline format.
