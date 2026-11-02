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

**OpenAI preset:** `@ai-sdk/openai` v4 defaults to the Responses API; Metis routes `preset-openai` through **Chat Completions** (`createOpenAI().chat(modelId)`). Base URLs on `api.openai.com` without `/v1` are normalized automatically.

**All presets:** Each `providerKind` uses the SDK’s chat/message surface explicitly — `google.chat`, `anthropic.messages`, `openai-compatible.chatModel` — so streaming + agent tools stay on the same API as model listing. Base URLs are normalized per host (`api.openai.com`, `api.anthropic.com`, Groq, Perplexity, Gemini native). Browser-only Vite dev proxies cover OpenAI, Anthropic, Groq, Gemini, and Perplexity (`metisFetch.ts` + `vite.config.ts`). Custom gateway calls omit the webview `Origin` header, and a base URL with no path is sent as that host’s `/v1` root. The API key is sent as `Authorization: Bearer`. If Google IAP rejects that value because it is not a JWT, Metis retries once with the key in `x-litellm-api-key` and no `Authorization` header. A value that already is a JWT stays in `Authorization`.

### Network / CSP

- **Tauri HTTP plugin:** `capabilities/default.json` allows loopback HTTP, the shipped HTTPS hosts, and any other HTTPS URL (`https://*` and `https://*:*/*`, including a non-default port). Holiday import and the GitHub source check still use their own host checks in application code.
- **Webview CSP:** `connect-src` lists the same hosts (no blanket `https:`).
- **Preflight:** `assertSafeProviderUrl` (`providerUrlSafety.ts`) rejects credentials, metadata hosts, non-loopback HTTP, and hosts outside the packaged list. `assertProfileHost` still pins each request to the profile hostname.
- **Custom gateways:** LiteLLM and any other OpenAI-compatible profile accept the base URL the user types. Remote gateways use `https`. A gateway on this computer uses `http://127.0.0.1` or `localhost`. OpenAI, Gemini, and Anthropic profiles stay on their shipped hosts. Each request is still pinned to that profile’s host.

### Dev browser

`npm run vite:dev` (browser-only) proxies preset hosts via `metisFetch.ts`; custom URLs require `tauri dev` or the packaged app.

## Personas

Each persona has a name, icon, system prompt, **provider profile**, and model. System personas ship by default:

- **The Librarian** — scans the vault for orphaned notes (no incoming/outgoing wikilinks) and suggests connections
- **Task Manager** — vault task scan drafts `summaries/todo.md` (Apply required); Vault Task Sync confirms before writing. Also appends upcoming planner PTO/trips when present
- **Planner** — briefing and weekly/monthly review drafts from the **active** planner (all tabs by default; confirm before send)
- **Handwriting OCR** — transcribes `handwritten/` images to markdown notes

Custom personas are fully user-configurable. Personas can be individually enabled/disabled — disabled personas are hidden from the AI tab chip bar but remain in the store.

## Execution scopes

The AI tab Scope card applies to every persona that uses the generic Ask/Run box (system scans keep their own hardcoded vault/folder ranges):

| Scope | What is sent |
|-------|----------------|
| **No Selection** | Prompt / user message only — no vault notes and no note images |
| **File** | The active note, or a specific note picked from the dropdown |
| **Folder** | Notes under a chosen folder (tiered Direct → TF-IDF → Scout) |
| **Vault** | All vault notes (same tiers) |
| **Planner** | Every tab of this vault’s planner (Daily Log, weekly/monthly reviews, Reviews, Goals, Templates, PTO & Events). Optional **Also attach current note**. Confirm before send. Exclude tabs in **Settings → Planner**. |

## Model Picker

`ModelPicker.tsx` is a combobox keyed by **profile id**:

- Curated suggestions per preset (`curatedModelsForProfile` in `llmService.ts`); generic list for custom profiles
- Refresh calls `fetchModelsForProfile` → provider list API (Google native or OpenAI-compat `/models`)
- Free-text input always available

## Context Builder

`src/services/contextBuilder.ts` uses a three-tier strategy (**No Selection** skips retrieval and sends the prompt only):

1. **Direct** — all files fit within the token budget; send everything
2. **TF-IDF** — score files against the query; send only top-ranked files
3. **Scout** — for very large vaults; pre-filter with TF-IDF, then ask the LLM to pick which files it needs from summaries

Scout uses `curatedSmallModelId(profile)` for cost control. The egress estimate and the notes that are actually sent share `pickScopedNotes` (same direct / TF-IDF / scout rules, including the Gemini scout skip). Task Manager reads note bodies with `get_file_contents_batch` (100 paths per call) instead of one read per file.

## Note images (vision context)

Agent runs previously sent markdown only, so models treated `![[photo.png]]` as text and replied that they could not view images.

`useAgentRun` collects vault-local raster embeds from the scoped context (`src/services/agentVisionContext.ts`) and `streamResponse` sends them as multimodal user parts (same `{ type: "image" }` shape as handwriting OCR) **only when Include images is checked** on the Scope card (off by default).

| Guard | Value |
|------|--------|
| Opt-in | **Include images** checkbox on the Scope card (off by default) |
| Source | Images **referenced in scoped notes only** — not the whole `assets/` folder |
| Formats | png, jpeg, gif, webp, bmp, avif via `read_vault_image_base64` (SVG excluded) |
| Cap | 8 images per request; 15 MB per file (Rust) |
| Models | Requires a vision-capable persona model |

Librarian / Task Manager / Planner runs stay text-only (Planner is calendar markdown, not note images). Handwriting OCR is unchanged (one image per `generateVisionCompletion` call).

## Quick Actions (Selection Toolbar)

The floating `SelectionToolbar` shows customisable quick actions when text is highlighted. Actions pre-fill the AI tab via `usePersonaStore.selectionQuery` and optionally auto-run. By default they use the **active persona’s prompt/model** with the **default API provider**; you can pin a specific persona (and its provider) per action in settings.

**Selection action scope** (`settings.quickActionScopeDefault`, default **No Selection**):

- **No Selection** — the run is prompt-only (the highlighted text in the template). The AI tab switches to **No Selection** so leftover File/Folder/Vault context is not attached.
- **Persona scope** — keep whatever the AI tab currently has selected (No Selection, File, Folder, Vault, or Planner).

`QuickActionsSettings.tsx` (Command Center **⚙** tab or Settings modal) manages that default, plus labels, prompt templates, persona overrides, and ordering. Persisted in `settings.json`. See [Settings and Preferences](Settings-And-Preferences).

Changing the **default provider** prompts whether to repoint all personas to that profile (`changeDefaultProviderWithPrompt`).

## Thinking Indicator

When a request is submitted and the LLM has not yet returned its first token, a spinning loading indicator with "{Persona name} is thinking…" is displayed in the response area.

## Planner context

Agents read this vault’s planner from `.metis/planner/`.

| Piece | Detail |
|-------|--------|
| Context | `src/systemPersonas/plannerContext.ts` — `planner_load_files` after `flushPlannerSaves`; full calendar + tracker + goals + reviews + templates as markdown |
| Default | All tabs and all dated entries |
| Exclusions | Optional per-tab list in Settings → Planner (`plannerAiExcludedSections`). Empty = send everything. |
| Generic Ask | Scope card **Planner**. Optional **Also attach current note**. Confirm before send. |
| System persona | `persona-planner` — **Brief this week**, **Draft weekly review**, **Draft monthly review** (paste-ready; no auto-write) |
| Task Manager | Appends full PTO & Events (unless that tab is excluded) so `todo.md` can flag calendar conflicts |

Selecting the Planner agent chip (or command palette `>` **Planner briefing**) opens Command Center AI on the Planner persona with Scope set to **Planner**.

## Handwriting OCR

- **Space:** `handwritten/` — created with new/existing vaults; pinned under **Spaces** in the sidebar.
- **Persona:** `persona-handwriting-ocr` (**Handwriting OCR**) — uses a **vision-capable** model on the persona’s provider profile.
- **Flow:** Drop images (png, jpg, webp, …) into `handwritten/` as **direct children** → Command Center → select Handwriting OCR → **Transcribe new** (images without a matching `.md`) or **Re-transcribe all**. Confirms before writing; max 25 images per run. Nested folders such as `handwritten/Supernote/` are not OCR’d.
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

## Agent Run Log

Persistent audit log of AI agent runs — separate from the in-memory Command Center **History** accordion (session replay).

| Field | Source |
|-------|--------|
| Runtime | `llmService` duration (`startedAt` / `endedAt`) |
| Tokens | Vercel AI SDK `usage` (prompt / completion / total) |
| Est. cost | `modelPricing.ts` static per-1M-token rates |
| Agent type | `generic`, `librarian`, `task-scan`, `task-sync`, `planner`, `handwriting-ocr`, … |
| Persona / model / provider | Run snapshot at completion |
| Scope / file | Summary row shows vault-relative **file path**; expanded **Context** row shows egress size + retrieval method (`contextEgressLabel`) |
| Tokens / cost | Explicit empty labels (`No usage recorded`, `No cost (no usage)`) instead of bare dashes |
| Full request / response | Sidecar JSON loaded on click from `agent-run-transcripts/{id}.json` (system prompt, context, user message, reply, tool args) |

- **Storage:** `agent-run-log.json` index in app data (metadata + short previews, max 1000 entries) plus `agent-run-transcripts/{id}.json` sidecars for the full request (system prompt, retrieved context, user message) and response (reply, errors, tool-call args). Image pixels are not stored. Rust: `load_agent_run_log` / `append_agent_run_log` / `load_agent_run_transcript` / `clear_agent_run_log`. Dropped index rows delete matching sidecars.
- **UI:** Main view page (`editorTab: agent-history`) — same pattern as Planner; open via **Run log ↗** in the AI tab header or History section. Expand a run and click **Show full request** / **Show full response** to lazy-load the sidecar (Copy available). Runs from before this feature have no sidecar.
- **Filters:** Search with scope — **Title only** (persona, agent type, scope, file), **My messages**, **AI responses**, or **All content**; **date range** (from/to); status and agent-type dropdowns. Running totals (runs, messages, tokens, est. cost) reflect the filtered set. Search uses the index previews, not sidecar bodies.
- **Export:** **Export CSV** / **Export JSON** for the current filtered runs (index fields, including previews) — native save dialog via `saveTextViaDialog` (`pick_save_path` + `write_export_bytes`).
- **Code:** `src/services/agentRunLogService.ts`, `src/utils/agentRunLogFilters.ts`, `src/components/agentHistory/AgentRunHistoryPage.tsx`, `RunTranscriptActions.tsx`, instrumentation in `useAgentRun.ts` and `useSystemPersonaRuns.ts`.
- **Privacy:** Respects `settings.storeAiHistory` — when off, new runs are not appended to the log or transcript directory.
