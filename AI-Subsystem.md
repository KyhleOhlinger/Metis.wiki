# AI Subsystem

## Planned: AI integration migration

**Status:** Implemented (2026-07-03) · **Spec:** `Metis/specs/AI-Vercel-SDK-Spec.md`

All LLM calls go through **`src/services/llmService.ts`** (Vercel AI SDK) + **`providerRegistry.ts`**. No native provider REST in Metis. Custom **base URLs** remain editable per profile.

| Tier | Mechanism | When |
|------|-----------|------|
| **A** | `@ai-sdk/openai`, `@ai-sdk/google`, `@ai-sdk/anthropic`, … | Shipped presets |
| **B** | `@ai-sdk/openai-compatible` + user `baseUrl` | Groq, Ollama, custom gateways |
| **C (escape hatch)** | `preset-litellm` → local LiteLLM (`docs/litellm.example.yaml`) | Provider quirks upstream |

**Optional later:** Rust LLM transport (`specs/AI-Gateway-Spec.md`) — keys out of webview; same `llmService` facade.

---

## Provider Architecture

All AI calls go through `src/services/llmService.ts` (Vercel AI SDK). User-defined **provider profiles** (configured in **Settings…** ⌘, or Command Center **⚙** tab) supply:

| Field | Purpose |
|-------|---------|
| `name` | Display label (e.g. "Anthropic", "Work Azure") |
| `baseUrl` | API root (e.g. `https://api.openai.com/v1`, `http://localhost:11434/v1`) |
| `apiKey` | Secret for the endpoint |
| `defaultModel` | Optional — used when creating new personas |
| `providerKind` | `openai`, `google`, `anthropic`, or `openai-compatible` (inferred from preset id) |

Shipped preset profile IDs: `preset-openai`, `preset-gemini`, `preset-groq`, `preset-perplexity`, `preset-anthropic`, `preset-litellm`. Users can add unlimited custom profiles (`openai-compatible` by default).

Personas reference a profile via `providerProfileId` (not a fixed provider enum). Legacy `settings.json` with `providers: { openai, gemini, … }` or `adapter: "gemini-native"` migrates on load (`src/utils/providerProfiles.ts`).

### Network / CSP

- **Tauri:** `capabilities/default.json` allows `https://**`, `http://127.0.0.1:**`, and `http://localhost:**` so new provider URLs work without rebuilding the app.
- **Webview CSP:** `connect-src` includes `https:` and localhost patterns in `tauri.conf.json`.
- **Preflight:** `assertProfileHost` in `metisFetch.ts` ensures requests stay on the profile’s resolved hostname (blocks stray redirects).

### Dev browser

`npm run vite:dev` (browser-only) proxies preset hosts via `metisFetch.ts`; custom URLs require `tauri dev` or the packaged app.

## Personas

Each persona has a name, icon, system prompt, **provider profile**, and model. Two system personas ship by default:

- **The Librarian** — scans the vault for orphaned notes (no incoming/outgoing wikilinks) and suggests connections
- **Task Manager** — vault task scan/sync into `summaries/todo.md`

Custom personas are fully user-configurable. Personas can be individually enabled/disabled — disabled personas are hidden from the AI tab chip bar but remain in the store.

## Model Picker

`ModelPicker.tsx` is a combobox keyed by **profile id**:

- Curated suggestions per preset (`curatedModelsForProfile` in `llmService.ts`); generic list for custom profiles
- Refresh calls `fetchModelsForProfile` → provider list API (Google native or OpenAI-compat `/models`)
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
- **Code:** `src/services/ocrService.ts`, `src/utils/handwriting.ts`, Tauri `read_vault_image_base64`, vision via `llmService.generateVisionCompletion`.

## Agent File Tools

Tool definitions live in `llmService.ts` (`agentFileTools`). For folder/vault scopes the model may call:

| Tool | Behaviour |
|------|-----------|
| `write_to_current_file` | Full overwrite of active note |
| `append_to_current_file` | Append section at end |
| `prepend_to_current_file` | Insert after YAML frontmatter |
| `insert_at_cursor` | Insert at editor cursor |
| `create_new_note` | New `.md` at vault-relative path |

Append/prepend/insert send **only the new chunk** — the frontend merges with existing content. Writes go through `agent_write_note` (vault boundary on Rust side). Only scoped context is sent to the cloud; the full vault is never uploaded in one payload.

→ [Extension Guide](Extension-Guide#adding-agent-file-tools)
