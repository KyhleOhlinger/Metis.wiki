# AI Subsystem

## Provider Architecture

All AI calls go through `src/services/aiService.ts` using the OpenAI-compatible SDK. Supported providers:

| Provider | Base URL |
|----------|---------|
| OpenAI | `https://api.openai.com/v1` |
| Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` |
| Groq | `https://api.groq.com/openai/v1` |
| Perplexity | `https://api.perplexity.ai` |

### Gemini Native Fallback

`src/services/geminiNative.ts` provides a direct Gemini REST API client (`generateContent` / `streamGenerateContent`) as a fallback for when the OpenAI-compatible endpoint is unreliable (e.g. empty-body HTTP 429 on chat + tools). The native client:

- Uses `X-goog-api-key` header authentication
- Leverages `@tauri-apps/plugin-http` (`tauriFetch`) in production for CORS-free requests
- Falls back to browser `fetch` (with a Vite dev proxy) during development
- Automatically activates when the configured base URL points to the official Google API host

## Personas

Each persona has a name, icon, system prompt, provider, and model. Two system personas ship by default:

- **The Librarian** — scans the vault for orphaned notes (no incoming/outgoing wikilinks) and suggests connections
- **Task Manager** — supports two actions:
  - **Vault Task Scan**: aggregates incomplete markdown tasks (`- [ ]`, `* [ ]`, `+ [ ]`, `1. [ ]`) across all notes into `summaries/todo.md`, with source-note wikilinks
  - **Vault Task Sync**: bi-directionally syncs checkbox state between `summaries/todo.md` and source notes, then rebuilds `summaries/todo.md` from current vault task state
- Task items can include an optional inline due date marker: `(due: YYYY-MM-DD)`.

Custom personas are fully user-configurable. Personas can be individually enabled/disabled — disabled personas are hidden from the AI tab chip bar but remain in the store.

## Model Picker

`ModelPicker.tsx` is a combobox for selecting AI models:

- Shows up to 5 curated suggestions per provider on focus (organised by tier: small, medium, large, reasoning)
- Filters from the full fetched model list as the user types (max 8 results)
- Refresh button triggers a background `models.list()` API call to fetch the latest available models
- Free-text input always available — users can type any model name manually
- Curated defaults in `PROVIDER_PREFERRED_MODELS` (in `aiService.ts`) serve as fallback when the provider's model list endpoint returns 404

## Context Builder

`src/services/contextBuilder.ts` uses a three-tier strategy:

1. **Direct** — all files fit within the token budget; send everything
2. **TF-IDF** — score files against the query; send only top-ranked files
3. **Scout** — for very large vaults; pre-filter with TF-IDF, then ask the LLM to pick which files it needs from summaries

Model context limits are maintained in a lookup table. Unknown models currently fall back to 32k tokens. The budget reserves 25% for response and system-prompt overhead.

## Quick Actions (Selection Toolbar)

The floating `SelectionToolbar` shows customisable quick actions when text is highlighted. Default actions:

- **Improve** — rewrite for clarity and flow
- **Summarise** — condense into key points
- **Expand** — elaborate with more detail
- **Explain** — explain in plain language
- **Actions** — extract action items as a bullet list
- **Ask…** — free-text prompt input

`QuickActionsSettings.tsx` (in the Settings tab) lets users:
- Drag to reorder actions
- Edit label and prompt template for any action
- Pin a specific persona to an action (overrides the active persona)
- Create new custom actions
- Delete any action except the built-in "Ask…" fallback

Quick actions are persisted in `settings.json` via the `quickActions` field in the `Settings` type.

## Thinking Indicator

When a request is submitted and the LLM has not yet returned its first token, a spinning loading indicator with "{Persona name} is thinking…" is displayed in the response area.

## Agent File Tools

The AI can propose file changes via five tools: `write_to_current_file`, `append_to_current_file`, `prepend_to_current_file`, `insert_at_cursor`, `create_new_note`. All changes go through a pending-review step before being applied (except Task Manager's `todo.md` auto-write).

For `append`/`prepend`/`insert_at_cursor`, the agent sends only the new chunk — the frontend handles merging with existing content, reducing token cost.

## Settings

The `Settings` type (`src/types/persona.ts`) includes:

| Field | Purpose |
|-------|---------|
| `providers` | Per-provider API keys and configuration |
| `defaultProvider` | Provider selected by default for new personas |
| `quickActions` | Customised selection-toolbar actions |
| `storeAiHistory` | Toggle for appending new AI runs to history |
| `aiHistoryMaxResponseChars` | Per-entry cap on stored response text (default 32,000; 0 = no limit) |

Settings are persisted to `settings.json` in the OS app-data directory, shared across all vaults.
