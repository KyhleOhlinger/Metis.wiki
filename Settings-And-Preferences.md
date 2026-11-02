# Settings and Preferences

Metis has **two** settings surfaces. They read and write the same `settings.json` file in the OS app-data directory (outside the vault, shared across vaults).

## Settings modal (app-wide)

**Open:** menu **Metis → Settings…** or **⌘,** (macOS) / **Ctrl+,** (Windows/Linux).

| Section | What you configure |
|---------|-------------------|
| **General** | Spellcheck on/off, dictionary language (`en_US`, `en_GB`) |
| **Planner** | Vault folder `.metis/planner/`; **AI context** per-tab exclusions (`plannerAiExcludedSections`) |
| **App theme** | Colour preset for the full shell (sidebar, editor, Command Center, planner). Settings and the header picker write the same `editorBgPresetId` / `editorBgCustomColor` fields. Custom hex derives the other shades |
| **Sticky notes** | Default `float`, `width`, `color`; optional `:::stickywrap` on insert (`includeWrapBlock`) |
| **Hotkeys** | Keyboard shortcut bindings (custom rebinding); overrides sync to the native menu bar |
| **Plugins** | Per-vault core feature toggles and community packages (Restricted Mode; CSS only — no plugin JS). **Supernote** interval/port; Nomad IP is set on the Supernote folder |
| **AI** | Provider profiles (name, base URL, API key, default model), connection test. OpenAI-compatible and LiteLLM profiles accept any `https` base URL. OpenAI, Gemini, and Anthropic stay on their shipped hosts |
| **Personas** | Create, edit, enable/disable custom personas; system personas are read-only |
| **Backup** | Optional GitHub backup of this vault, and only while the Backup plugin is on. Sync from the Info tab, File → Sync Backup, or ⌘⇧B. A schedule can push every 15 or 30 minutes, hourly, every 6 hours, or daily. The planner scope appears only while the Planner plugin is on |
| **About** | App version (`get_app_version` / `CARGO_PKG_VERSION`); **source update check** vs GitHub `package.json` (on launch, once per day while open, and when the window regains focus after 24h+ idle; banner + Check now; never downloads installers) |

Implementation: `src/components/settings/SettingsModal.tsx`, navigation in `settingsNav.ts`, schema in `src/types/persona.ts`.

## Command Center ⚙ tab (AI subset)

**Open:** right panel → **⚙** tab.

Focused on day-to-day AI configuration without leaving the Command Center:

- Provider profiles and API keys (same data as Settings → AI)
- Quick actions for the selection toolbar (`QuickActionsSettings.tsx`), including **Selection action scope** (`quickActionScopeDefault`: No Selection vs current persona scope)
- AI privacy: `storeAiHistory`, `aiHistoryMaxResponseChars`
- Persona enable/disable toggles

Implementation: `src/components/commandCenter/settings/SettingsTab.tsx` reuses `SettingsPanel.tsx` sections.

## Info tab (not settings)

The **Info** tab shows vault and planner statistics only. It does **not** link to settings (v0.8.1+).

## Persistence

| File | Location | Contents |
|------|----------|----------|
| `settings.json` | OS app-data dir | All `Settings` fields below |
| `personas.json` | Same directory | Persona definitions |
| `backup-sync.json` | Same directory | Per-vault backup on/off, GitHub choice, remote, and scope checkboxes (not inside the vault) |

**Debug vs release:** debug builds use `<AppData>/com.metis.desktop/dev/settings.json`; release uses `<AppData>/com.metis.desktop/settings.json` so dev API keys never appear in production builds. The Nomad IP is in that file, so you must set it again in the packaged app.

### `settings.json` fields (summary)

| Field | Purpose |
|-------|---------|
| `providerProfiles` | AI endpoint profiles (presets + custom) |
| `defaultProviderProfileId` | Default when creating a persona |
| `allowedAiHosts` | Hostnames derived from profile URLs (display/preflight) |
| `quickActions` | Selection toolbar actions |
| `quickActionScopeDefault` | `none` (default) or `persona` — vault notes attached when a highlight quick action runs |
| `storeAiHistory` | In-memory session history (last 50) and persistent Agent Run Log (index + full-text sidecars) |
| `plannerAiExcludedSections` | Planner tabs omitted from AI context (empty = send every tab) |
| `aiHistoryMaxResponseChars` | Cap per history entry (default 32_000) |
| `spellcheckEnabled` | Editor spellcheck on/off |
| `spellcheckLanguage` | Hunspell dictionary id |
| `editorBgPresetId` | App theme: built-in preset id or `custom` |
| `editorBgCustomColor` | Background hex when preset is `custom` (surfaces, text, accents derived automatically) |
| `vaultNoteNavigation` | Per-vault `{ pinned, recent }` note path lists (absolute paths) |
| `stickyDefaults` | Default sticky note attributes |
| `keybindingOverrides` | Per-command hotkey overrides (`KeyChord` or `null` to disable); synced to native menu where applicable |

Legacy `providers: { openai, gemini, … }` and old `localStorage` spellcheck (`metis_spellcheck`) migrate on load via `src/utils/providerProfiles.ts`.

### Hotkeys

- Defaults live in `src/config/keybindingRegistry.ts`; runtime resolution in `src/services/keybindingRuntime.ts`.
- App shortcuts: `src/hooks/useGlobalKeybindings.ts` (registered on `document`).
- Editor shortcuts: `src/components/editor/editorKeymaps.ts` in a CM6 `Compartment` (reconfigured when overrides change).
- Native menu accelerators: `src/services/menuAcceleratorSync.ts` → Rust `sync_menu_accelerators` on settings load/save.
- UI: `src/components/settings/HotkeysSettingsSection.tsx` (click to record, Esc cancel, Backspace disable, conflict warnings).

## Toolbar spellcheck toggle

The formatting toolbar spellcheck button toggles `spellcheckEnabled` in `settings.json` (same as Settings → General). It does **not** use a separate `localStorage` key after migration.

## Pinned and recent notes

Stored in `vaultNoteNavigation` keyed by vault absolute path:

| List | Behavior |
|------|----------|
| **pinned** | User-curated; max 24 paths; pin/unpin from file tree context menu or sidebar footer when a note is open |
| **recent** | Auto-updated on note open; max 12 stored; sidebar dropdown shows **5** most recent (excluding pinned) |

Sidebar sections use **collapsible dropdowns** (collapsed by default). Stale paths are removed when the vault index is enriched.

Implementation: `src/utils/noteNavigation.ts` (`splitQuickNotes`). The sidebar and the empty editor both use that. Opening a note goes through `openVaultNotePath`. `createEditorSlice.ts` records a note as recent when it opens.

## Related pages

- [Command Center](Command-Center) — Info / AI / ⚙ tabs
- [AI Subsystem](AI-Subsystem) — provider profiles, context, agent tools
- [Editor Extensions](Editor-Extensions) — spellcheck implementation, sticky defaults
- [Data Model and Vault Contract](Data-Model-And-Vault) — what is vault-local vs app-global
- [Security Model](Security-Model) — API key storage and file permissions
