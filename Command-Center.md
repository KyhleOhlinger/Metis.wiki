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

- **Active note** — file, save status, and word/line/char stats (when a note is open)
- **Vault** — name, full path, default image folder
- **Export** — two cards: save-dialog formats (PDF, agent run CSV/JSON) and Jekyll `_posts/` destination; link to Settings → Export
- **Planner** — storage mode, sync status, paths (`#cc-info-planner`; also opened from the planner header sync label)
- **About** — app icon and tagline

`src/components/commandCenter/info/InfoTab.tsx`, `InfoExportSection.tsx`, `PlannerInfoSection.tsx`

### AI ✦

- **Agents card** — **Run log ↗** (top right), system/custom chips (wraps to show all), **+ New persona**, **AI settings**
- **Scope card** — No Selection / File / Folder / Vault / **Planner** segments; Planner sends all tabs (exclusions in Settings → Planner) plus optional current note; **Include images** checkbox (custom personas, hidden on No Selection and Planner-only)
- **Data sent to AI** — compact egress estimate banner (scrolls if the summary is long; scoped `.md` content; images only if Include images is checked)
- **System personas:** Librarian (orphan scan), Task Manager (todo draft + Apply; vault task sync with confirm), **Planner** (selecting the chip sets Scope to Planner; briefing + review drafts), Handwriting OCR
- **Custom personas:** user-defined prompts and models; check **Include images** to send scoped note embeds as vision context (vision-capable model, max 8)
- Streaming responses, agent file tools (write/append/create with review step)
- Pending file-change cards with apply confirm and success toast
- Collapsible **session history** (last 50 runs); full log opens in main view
- Drag file/folder onto persona chip → scope toast (“press ⌘↵ to run”)

Hooks: `useAgentRun.ts`, `useSystemPersonaRuns.ts`. System UI panels: `src/systemPersonas/`. Full log UI: `src/components/agentHistory/AgentRunHistoryPage.tsx`.

**Open run log:** **Run log ↗** in the Agents card (AI tab, top right), **`Cmd+Shift+L`** (Settings → Hotkeys), or **`Cmd+P`** → `>` → **Open Agent Run Log**. Expand a run and click **Show full request** / **Show full response** to load the sidecar transcript.

### ⚙ (Settings)

Card-style collapsible sections for **Personas**, **Quick Actions**, **AI & privacy**, and **API Providers**. Header links to full app settings (⌘,) for theme, export, hotkeys, etc.

Subset of app settings for AI workflows — see [Settings and Preferences](Settings-And-Preferences#command-center--tab-ai-subset).

`src/components/commandCenter/settings/SettingsTab.tsx`

## App-wide settings (separate)

**Metis → Settings…** (⌘,) opens `SettingsModal` for General, **App theme**, Sticky notes, Hotkeys, and full AI/Personas/About sections. Same `settings.json` as the ⚙ tab.

## Selection toolbar integration

Highlighting text in the editor shows the floating **SelectionToolbar** with quick AI actions. Actions are configured in the ⚙ tab (or Settings → AI). By default they run with **No Selection** (prompt only); a Quick Actions setting can keep the AI tab’s current File/Folder/Vault/None scope instead. Selecting an action can open the Command Center and pre-fill the AI tab. Command palette (`>`) **Focus Command Center AI** / **Info** opens the matching tab.

## Related pages

- [Settings and Preferences](Settings-And-Preferences)
- [AI Subsystem](AI-Subsystem)
- [Architecture Overview](Architecture-Overview)
