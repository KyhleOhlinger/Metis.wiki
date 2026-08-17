# Command Center

The **Command Center** is the right-hand panel in Metis. It hosts vault info, AI personas, and a focused AI settings tab.

## Layout

```
┌──────────────────────────────────────┐
│  Info  │  AI ✦  │  ⚙               │
├──────────────────────────────────────┤
│  (active tab content)                │
└──────────────────────────────────────┘
```

The panel collapses to a narrow strip (32px) like the sidebar. Shell: `src/components/commandCenter/CommandCenterShell.tsx`.

## Tabs

### Info

- Vault path, note counts, save status
- **Export** — Jekyll blog status + link to Settings → Export
- Planner storage path (`get_planner_storage_dir`) — planner data is **not** in the vault
- No settings link (use **Settings…** ⌘, for app preferences)

`src/components/commandCenter/info/InfoTab.tsx`

### AI ✦

- **System personas:** Librarian (orphan scan), Task Manager (todo aggregation/sync), Handwriting OCR
- **Custom personas:** user-defined prompts and models
- Scope picker: current file, specific file, folder, full vault
- Streaming responses, agent file tools (write/append/create with review step)
- Egress transparency banner for folder, vault, current file, and specific file scopes
- Pending file-change cards with apply confirm and success toast
- Agent run log with loading state, filter-aware empty state, clear-log toasts
- Drag file/folder onto persona chip → scope toast (“press ⌘↵ to run”)
- **Run log ↗** — opens the persistent Agent Run Log in the main editor view (runtime, tokens, est. cost, persona, model, scope)

Hooks: `useAgentRun.ts`, `useSystemPersonaRuns.ts`. System UI panels: `src/systemPersonas/`. Full log UI: `src/components/agentHistory/AgentRunHistoryPage.tsx`.

### ⚙ (Settings)

Subset of app settings for AI workflows — see [Settings and Preferences](Settings-And-Preferences#command-center--tab-ai-subset).

`src/components/commandCenter/settings/SettingsTab.tsx`

## App-wide settings (separate)

**Metis → Settings…** (⌘,) opens `SettingsModal` for General, **App theme**, Sticky notes, Hotkeys, and full AI/Personas/About sections. Same `settings.json` as the ⚙ tab.

## Selection toolbar integration

Highlighting text in the editor shows the floating **SelectionToolbar** with quick AI actions. Actions are configured in the ⚙ tab (or Settings → AI). Selecting an action can open the Command Center and pre-fill the AI tab.

## Related pages

- [Settings and Preferences](Settings-And-Preferences)
- [AI Subsystem](AI-Subsystem)
- [Architecture Overview](Architecture-Overview)
