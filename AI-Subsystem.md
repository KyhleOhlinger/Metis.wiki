# AI Subsystem

## Provider Architecture

All AI calls go through `src/services/aiService.ts`. Most endpoints use the **OpenAI-compatible SDK** (`openai` npm package). User-defined **provider profiles** (configured in **Settings…** ⌘, or Command Center **⚙** tab) supply:

| Field | Purpose |
|-------|---------|
| `name` | Display label (e.g. "Anthropic", "Work Azure") |
| `baseUrl` | API root (e.g. `https://api.anthropic.com/v1`, `http://localhost:11434/v1`) |
| `apiKey` | Secret for the endpoint |
| `defaultModel` | Optional — used when creating new personas |
| `adapter` | `openai-compat` (default) or `gemini-native` for official Google host |

Shipped preset profile IDs: `preset-openai`, `preset-gemini`, `preset-groq`, `preset-perplexity`. Users can add unlimited custom profiles.

Personas reference a profile via `providerProfileId` (not a fixed provider enum). Legacy `settings.json` with `providers: { openai, gemini, … }` migrates on load (`src/utils/providerProfiles.ts`).

### Network / CSP

- **Tauri:** `capabilities/default.json` allows `https://**`, `http://127.0.0.1:**`, and `http://localhost:**` so new provider URLs work without rebuilding the app.
- **Webview CSP:** `connect-src` includes `https:` and localhost patterns in `tauri.conf.json`.
- **Preflight:** `assertProfileHost` on the custom fetch wrapper ensures requests stay on the profile’s hostname (blocks stray redirects).

### Gemini Native

`src/services/geminiNative.ts` provides a direct Gemini REST client when the profile uses adapter `gemini-native` (official `generativelanguage.googleapis.com` host). Uses `X-goog-api-key` and `@tauri-apps/plugin-http` in the desktop app.

### Dev browser

`npm run vite:dev` (browser-only) still proxies a few preset hosts; custom URLs require `tauri dev` or the packaged app.

## Personas

Each persona has a name, icon, system prompt, **provider profile**, and model. Two system personas ship by default:

- **The Librarian** — scans the vault for orphaned notes (no incoming/outgoing wikilinks) and suggests connections
- **Task Manager** — vault task scan/sync into `summaries/todo.md`

Custom personas are fully user-configurable. Personas can be individually enabled/disabled — disabled personas are hidden from the AI tab chip bar but remain in the store.

## Model Picker

`ModelPicker.tsx` is a combobox keyed by **profile id**:

- Curated suggestions per preset (`curatedModelsForProfile` in `aiService.ts`); generic list for custom profiles
- Refresh calls `fetchModelsForProfile` → OpenAI `models.list()` or Gemini native list
- Free-text input always available

## Context Builder

`src/services/contextBuilder.ts` uses a three-tier strategy:

1. **Direct** — all files fit within the token budget; send everything
2. **TF-IDF** — score files against the query; send only top-ranked files
3. **Scout** — for very large vaults; pre-filter with TF-IDF, then ask the LLM to pick which files it needs from summaries

Scout uses `curatedSmallModelId(profile)` for cost control.

## Quick Actions (Selection Toolbar)

The floating `SelectionToolbar` shows customisable quick actions when text is highlighted. Actions pre-fill the AI tab via `usePersonaStore.selectionQuery` and optionally auto-run.

`QuickActionsSettings.tsx` (Command Center **⚙** tab or Settings modal) manages labels, prompt templates, persona overrides, and ordering. Persisted in `settings.json`. See [Settings and Preferences](Settings-And-Preferences).

## Thinking Indicator

When a request is submitted and the LLM has not yet returned its first token, a spinning loading indicator with "{Persona name} is thinking…" is displayed in the response area.

## Handwriting OCR

- **Space:** `handwritten/` — created with new/existing vaults; pinned under **Spaces** in the sidebar.
- **Persona:** `persona-handwriting-ocr` (**Handwriting OCR**) — uses a **vision-capable** model on the persona’s provider profile.
- **Flow:** Drop images (png, jpg, webp, …) into `handwritten/` → Command Center → select Handwriting OCR → **Transcribe new** (images without a matching `.md`) or **Re-transcribe all**. Confirms before writing; max 25 images per run.
- **Output:** `handwritten/scan.jpg` → `handwritten/scan.md` with frontmatter (`source_image`, `transcribed_at`, `type: handwriting`), image embed, and `## Transcription` body.
- **Code:** `src/services/ocrService.ts`, `src/utils/handwriting.ts`, Tauri `read_vault_image_base64`, Gemini `geminiNativeTranscribeImage` for native Google profiles.

## Agent File Tools

Tool definitions live in `aiService.ts` (`AGENT_FILE_TOOLS`). For folder/vault scopes the model may call:

| Tool | Behaviour |
|------|-----------|
| `write_to_current_file` | Full overwrite of active note |
| `append_to_current_file` | Append section at end |
| `prepend_to_current_file` | Insert after YAML frontmatter |
| `insert_at_cursor` | Insert at editor cursor |
| `create_new_note` | New `.md` at vault-relative path |

Append/prepend/insert send **only the new chunk** — the frontend merges with existing content. Writes go through `agent_write_note` (vault boundary on Rust side). Only scoped context is sent to the cloud; the full vault is never uploaded in one payload.

→ [Extension Guide](Extension-Guide#adding-agent-file-tools)
