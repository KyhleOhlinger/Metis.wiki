# Extension Guide

How to extend Metis safely — providers, personas, IPC, editor plugins, vault plugins, and vault layout.

## Adding an AI provider profile

1. Users add profiles in **Settings → AI** or Command Center **⚙** (name, base URL, API key, optional default model).
2. Optional: add a shipped preset in `src/utils/providerProfiles.ts`.
3. OpenAI, Gemini, and Anthropic profiles stay on the shipped HTTPS host list. OpenAI-compatible and LiteLLM profiles accept any `https` base URL (`assertSafeCustomGatewayUrl`). `assertProfileHost` still rejects a request whose host differs from that profile. Local gateways use `http://127.0.0.1` or `localhost`.
4. Add model context hints in `contextBuilder.ts` (`MODEL_CONTEXT_TOKENS` / `inferContextTokens`) for novel model ids.
5. Personas bind via `providerProfileId`; `llmService.ts` routes via `providerRegistry.ts` (`@ai-sdk/*` or openai-compatible URL).
6. Agent chat attaches vault images **when Include images is checked** via `agentVisionContext.ts` + `streamResponse(…, images)`. New vision paths must reuse `read_vault_image_base64` (do not add a parallel image-read IPC).

→ [AI Subsystem](AI-Subsystem), [Settings and Preferences](Settings-And-Preferences)

## Adding a system persona

1. Add constant ID + persona object to `DEFAULT_PERSONAS` in `src/types/persona.ts`.
2. Register ID in `SYSTEM_PERSONA_IDS` (`src/systemPersonas/registry.ts`).
3. Add panel UI in `src/systemPersonas/SystemPersonaPanels.tsx`.
4. Wire run handlers in `commandCenter/ai/hooks/useSystemPersonaRuns.ts` and `AITab.tsx`.

## Adding a Tauri command

1. Implement `#[tauri::command]` in the appropriate module (`vault_fs/commands.rs`, `settings.rs`, …).
2. Register in `generate_handler![…]` in `lib.rs`.
3. Call `invoke("command_name", { params })` from TypeScript.
4. For file I/O: enforce vault boundary against `CurrentVault` + canonical paths.

→ [Tauri Backend](Tauri-Backend), [Security Model](Security-Model)

## Adding agent file tools

1. Add tool definition to `agentFileTools` in `src/services/llmService.ts`.
2. Handle `toolCall.name` in `useAgentRun.ts` (or `AITab.tsx` `onDone` path).

## Adding CodeMirror extensions

1. Export from `editor/extensions/editorPlugins.ts` (re-export via `editorExtensions.ts` if public).
2. Add to the `extensions` array in `Editor.tsx`.
3. Use `Compartment` for hot-swappable config (same pattern as `bgCompartment`, `spellcheckCompartment`).

→ [Editor Extensions](Editor-Extensions#adding-new-extensions)

## Adding a vault plugin (community CSS)

See [Plugins](Plugins). Official catalog entries live in `community-plugins.json` plus `community-plugins/<id>/` in the Metis repo. Do not add a JS plugin loader.

## Extending pinned Spaces

1. Add folder name to `PINNED_SPACE_NAMES` in `src/constants/vaultSpaces.ts`.
2. Add same name to `DEFAULT_VAULT_DIRS` in `src-tauri/src/vault_fs/meta.rs` (keep TS and Rust in sync).
3. Sidebar uses `isPinnedSpaceName()` — no duplicate list in `Sidebar.tsx`.

## Adding YAML frontmatter fields

To add a dedicated `MetadataPanel` control:

1. Add key to `SMART_KEYS` (avoids duplicate generic field row).
2. Add `PropRow` in the Properties section.
3. For inline-array YAML, add key to `LIST_KEYS`.
4. Update `parseNoteMeta` in `useStore.ts` if the field should appear in `noteIndex`.

→ [Metadata and Note Index](Metadata-And-Note-Index)

## Documentation when you ship

- Topic wiki page if behavior is user-visible or architectural
- [Release Notes](Release-Notes) bullet
- `Metis/specs/CHANGELOG.md` entry
- [Contributing](Contributing) checklist
