# Troubleshooting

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

1. Validate provider/API key in Settings.
2. Confirm host allowlists include your provider gateway.
3. For enterprise TLS chains, confirm OS trust store includes required CA certs (`native-tls` is used).

## Planner Button or Mode Issues

Symptoms:

- Planner does not open as expected.

Checks:

1. Use the sidebar Planner button (bottom of left panel).
2. Confirm store/editor state is not blocked by stale overlays.
3. Verify color picker is closed when switching modes/files (latest behavior should auto-close).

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
