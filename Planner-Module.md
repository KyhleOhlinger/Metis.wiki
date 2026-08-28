# Planner Module

The Planner is a first-class workspace in Metis, opened from the dedicated button at the bottom of the left files sidebar. It does **not** require an open note.

## Global scope (cross-vault) vs vault planner

Planner data is stored as **versioned JSON files** on disk (not webview `localStorage`).

| Mode | Source of truth | Vault backup |
|------|----------------|--------------|
| **Shared planner** | App data `planner/` (profile-wide) | One-way mirror → `<vault>/.metis/planner/` on each save (`mirror-state.json` marks read-only backup) |
| **Vault planner** | `<vault>/.metis/planner/` only | Included in vault folder backups |

New or converted Metis vaults prompt for planner mode on first Planner open (`VaultMeta.planner_setup_required`). Change mode or run manual copies in **Command Center → Info → Planner** or **Settings → Planner** (confirm before overwrite). Live sync status appears in the planner header and Info tab while saving or mirroring backups.

| Behavior | Detail |
|----------|--------|
| **Shared mode** | Same planner in every vault that uses shared mode |
| **Vault mode** | Independent per vault; does not alter shared unless user confirms **Vault → shared** |
| **Auto-backup (shared)** | On save, vault open, and app close → mirrors only to vaults still in **shared** planner mode (registry pruned on each mirror) |
| **Restore** | If shared is empty but vault mirror exists, Metis offers restore on vault open |
| **Not in sidebar `.md` files** | Structured JSON under `.metis/planner/` (hidden from file tree) |
| **Rust IPC** | `planner_load_file` / `planner_save_file` enforce vault boundary |

By contrast, **notes**, **canvases**, and **Task Manager `summaries/todo.md`** are vault-scoped markdown on disk. See [Data Model and Vault Contract](Data-Model-And-Vault) for the split between vault files and app-global state.

## AI (active planner only)

Agents see the planner through a dedicated slice, not the note scanner (planner JSON is not `.md`).

- **Scope card → Planner** — every tab of the active planner; optional current note. Confirm before send.
- **Exclusions** — Settings → Planner, “Exclude … from AI” checkboxes (`plannerAiExcludedSections`). Default: none.
- **Planner system persona** — Brief this week / draft weekly or monthly review (paste-ready; no auto-write into planner JSON).
- **Task Manager** — appends PTO & Events so todos can respect the calendar.
- Storage mode follows this vault: shared if `planner_mode` is shared, vault if isolated. The inactive store is never sent.

Implementation: `src/systemPersonas/plannerContext.ts`. See [AI Subsystem](AI-Subsystem#planner-context).

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  Sidebar "Planner" button  →  useStore.editorTab = "planner"    │
└───────────────────────────────┬─────────────────────────────────┘
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│  Editor.tsx (planner branch)  →  DailyTaskGrid.tsx (orchestrator) │
│    • Segment tabs, toolbar only while a cell is editing, date nav with period + week-span + export
│    • plannerScrollRef — scroll region for tab content            │
└───────────────────────────────┬─────────────────────────────────┘
                                ▼
   PlannerDailyTab   PlannerWeeklyTab   PlannerMonthlyTab
   PlannerReviewsTab PlannerGoalsTab    PlannerTemplatesTab
   PlannerTrackerTab (PTO & Events)
        │                       │
        └─ plannerStorage (barrel modules) + usePlanner* hooks ─ debounced disk via plannerPersistence.ts ─┘
```

**Primary implementation files** (in the Metis app repo):

| File | Role |
|------|------|
| `src/components/DailyTaskGrid.tsx` | Planner orchestrator: wires hooks, chrome, tab panels, week/month markdown export |
| `src/components/planner/PlannerChrome.tsx` | Title/subtitle, segment tabs, date nav, toolbar-on-edit, clickable sync |
| `src/components/planner/PlannerTabBar.tsx` | Command Center–style segment tabs |
| `src/components/planner/PlannerDateNav.tsx` | Period nav, Daily 1/2/4-week span, Export markdown |
| `src/components/planner/PlannerDailyTab.tsx` | Daily Log grid (1–4 week columns, today highlight, week-header jump) |
| `src/components/planner/PlannerWeeklyTab.tsx` | Weekly review rows for the visible month |
| `src/components/planner/PlannerMonthlyTab.tsx` | Monthly review + achievements grid |
| `src/components/planner/PlannerTemplatesTab.tsx` | Cadence templates + layout block labels |
| `src/components/planner/PlannerGoalsTab.tsx` | Goal sections editor |
| `src/components/planner/PlannerReviewsTab.tsx` | Performance reviews grid wrapper |
| `src/components/planner/PlannerTrackerTab.tsx` | PTO & Events tracker tab UI and holiday import controls |
| `src/planner/usePlanTemplates.ts` | Plan-template state, persistence, and manifest auto-fill effects |
| `src/planner/usePlannerBootstrap.ts` | Vault open, mode switch, restore modal, initial hydrate |
| `src/planner/usePlannerManifest.ts` | Manifest state, debounced save, month navigation data |
| `src/planner/usePlannerTracker.ts` | Tracker rows + daily-log sync engine |
| `src/planner/usePlannerGoals.ts` | Goals tab state + persistence |
| `src/planner/usePlannerReviews.ts` | Reviews tab state + persistence |
| `src/planner/useDailyGridLayout.ts` | Field heights + resizable cell layout |
| `src/planner/usePlannerNavigation.ts` | Cross-tab date/target navigation from store |
| `src/planner/holidayImport.ts` | Public holiday fetch + merge into tracker |
| `src/planner/plannerStorage.ts` | Barrel re-export for planner types, manifest IO, templates, tracker sync |
| `src/planner/plannerTypes.ts` | Shared planner TypeScript types |
| `src/planner/plannerDates.ts` | Local calendar helpers, including PTO total vs taken day-count |
| `src/planner/plannerManifestIO.ts` | Load/save JSON files via Tauri IPC |
| `src/planner/plannerManifestOps.ts` | Manifest mutations, migrations, month helpers |
| `src/planner/plannerTemplatesEngine.ts` | Template apply + layout block helpers |
| `src/planner/plannerTrackerSync.ts` | Tracker → daily cell banner/status sync |
| `src/planner/plannerGoalsReviews.ts` | Goals/reviews load-save helpers |
| `src/planner/plannerUpcoming.ts` | Next-7-days PTO/holiday/trip chips for Daily Log |
| `src/planner/plannerExportMarkdown.ts` | Week/month markdown export helpers |
| `src/planner/dailyWeekSpan.ts` | Persist Daily Log column count (`metis_planner_daily_week_span_v1`) |
| `src/components/planner/PlannerMarkdownCell.tsx` | Click-to-edit markdown cells with idle preview |
| `src/components/planner/PlannerCodeMirrorField.tsx` | Compact CodeMirror hosts; optional `resizable` mode |
| `src/components/planner/PlannerResizableEditorShell.tsx` | Drag handle + height persistence for active cells |
| `src/components/planner/PlannerSyncIndicator.tsx` | Save/sync status label (planner header + Info tab) |
| `src/components/commandCenter/info/PlannerInfoSection.tsx` | Command Center Info: mode dropdown, manual sync, status |
| `src/components/settings/PlannerSettingsSection.tsx` | Settings: mode switch, manual copy/sync, mirror status |
| `src/components/Editor.tsx` | Hosts planner when `editorTab === "planner"` |

**Runtime flow:** React state in `DailyTaskGrid` hydrates via `plannerStorage.ts` on mount. User edits dispatch `setState` + debounced persistence. Active markdown cells (daily planned/did, weekly, monthly, templates, goals, reviews) can be **vertically resized**; heights persist in `metis_planner_field_heights_v1`. Tracker rows drive a **sync engine** that patches Daily Log cell status/banners by local calendar date (`YYYY-MM-DD` parsed as local midnight — no UTC drift).

## Persistence (JSON files)

Files live under the **active** planner directory (shared app data or `<vault>/.metis/planner/`). All filenames are versioned for forward-compatible migrations on load.

| File | Contents |
|------|----------|
| `manifest.json` | Main **manifest**: nested year → month → daily logs, weekly reviews, monthly review, plus top-level `tracker` |
| `templates.json` | Recurring plan templates |
| `layout-templates.json` | Editable block labels, weekly/monthly default copy, monthly prompt list |
| `goals.json` | Goals tab sections |
| `reviews.json` | Reviews tab grid |
| `field-heights.json` | Per-field pixel heights for resizable editors |
| `mirror-state.json` | (Shared mode only, in vault) Last backup sync metadata — not edited by the app UI |

Legacy webview `localStorage` keys are migrated once into shared planner on first load.

### Manifest shape (`manifest.json`)

```json
{
  "tracker": {
    "public_holidays": [],
    "pto": [],
    "conferences": [],
    "office_trips": [],
    "pto_stats": { "total_allocation": 0 }
  },
  "2026": {
    "January": {
      "daily_logs": {
        "week_06_10": {
          "Monday": { "status": "work", "planned": "…", "did": "…" }
        }
      },
      "weekly_reviews": {
        "week_06_10": { "content": "…" }
      },
      "monthly_review": {
        "content": "…",
        "achievements": "…",
        "date_completed": "2026-01-31"
      }
    }
  }
}
```

- **`week_*_*` keys** — Monday/Friday day-of-month pair identifying a work week row (see `weekKey()` in `DailyTaskGrid.tsx`).
- **Weekly Review UI** — lists Mondays inside the navigated **calendar month** (not the Daily Log’s rolling week window). Current week is highlighted; left column opens Daily Log for that week.
- **Monthly Review UI** — single scrollable year view with one sticky header; opens scrolled to the **current month** when viewing the current year. **Mark complete** sets `date_completed` (content edits no longer auto-stamp). Month name opens Weekly Review.

### Backup and portability

- **Vault planner mode:** back up the vault folder — `.metis/planner/` is included.
- **Shared mode:** profile data lives in app data; vault mirror under `.metis/planner/` is updated on save (backup copy, not source of truth).
- Use **Settings → Planner** for explicit Shared ↔ Vault copies (with confirmation).

## Visual theming

- Planner visuals inherit the active **App theme** preset (`editorBgPresetId` → `editorPaneThemeVars()` on the app root).
- Surface colours, borders, text, accent highlights, and grid column headers adapt per preset — light themes (pink, cream, white) use softened header bands instead of the default purple grid headers.

## Tabs

- **Daily Log** — Monday-Friday grid (1, 2, or 4 week columns, persisted). Upcoming strip (next 7 days of tracker events). Week headers open Weekly Review. Empty cells show **Click to edit**. **Today** jumps and scrolls to the current day.
- **Weekly Review** — week-sorted retrospective notes; current week highlighted; template vs written copy is visually distinct.
- **Monthly Review** — year grid with one sticky header, current-month highlight, **Mark complete**.
- **Reviews** — CSS grid aligned with Daily Log defaults (`110px` row-label track + `minmax(210px,1fr)` content tracks, `gap-1.5`, `min-w-[980px]`): five theme-aware **`planner-grid-header`** editable column titles, matching row headers for each cycle (`textarea`), four markdown **work cells** (`PlannerCodeMirrorField` in `rounded-md border … bg-surface-overlay/30 p-2`), **Remove** column (confirms first). Implemented in `ReviewsPlannerGrid.tsx`.
- **Goals** — named sections with optional target date, drag/up-down reorder, archive, and confirmed remove.
- **Templates** — **Plan templates** vs **Layout** sub-panes (cadence fill vs block labels).
- **PTO & Events** — tracker tables with PTO remaining meter, Coming up / Complete / All filter, date sort, confirmed delete, row focus from Daily Log.

## Daily Log Behavior

- Uses week columns (1 / 2 / 4, stored in `localStorage`) and weekday rows (Monday-Friday).
- An **Upcoming** chip strip lists tracker holidays, PTO, conferences, and trips overlapping the next 7 days; click opens PTO & Events on that row.
- Workdays expose:
  - Primary block label (default: `What do I want to do`)
  - Optional secondary block label (default: `What did I do`)
- Daily block labels and secondary-block visibility are template-editable.
- Template changes apply from the current date onward; historical entries remain unchanged.
- **Work-day cells (any date):** collapsed cells match the usual compact layout; empty preview shows **Click to edit**. When you activate a **work** cell, the Daily Log switches to a **weighted CSS grid**: that cell’s **week column** uses `4fr` vs `1fr` on the others, and its **weekday row** uses `3fr` vs `1fr` on the others. The markdown **toolbar appears only while a cell is editing**. Week column headers open Weekly Review for that Monday. **Today** sets the anchor week and scrolls to `[data-daily-today]`.
- Special-day statuses disable work-entry behavior and display centered labels.
- Office Trips are non-destructive and render as top-of-cell banners (they do not replace the block).
- Date navigation controls are context-aware:
  - Daily Log: Previous Week / **Today** / Next Week, plus **1w / 2w / 4w** and **Export markdown**
  - Weekly Review: Previous Month / This Month / Next Month
  - Monthly Review: Previous Year / This Year / Next Year
- Templates, Reviews, Goals, and PTO & Events intentionally hide date-navigation controls.

## Reviews

- Persisted in `reviews.json` under the active planner directory (`headers`: five strings; `rows`: review cycle + four markdown areas + actions column).
- **Grid model:** Six columns so each **header row** and **data row** has six cells (avoids placement bugs): five titled columns (review cycle + four markdown areas) plus an actions column. Column template matches Daily Log’s non-expanded spacing: **`110px`**, then **`repeat(4, minmax(210px, 1fr))`**, then a narrow **Remove** column (`ReviewsPlannerGrid.tsx`).
- First column: purple day-strip–style block with centered **white** textarea for `cycleLabel` (plain text). Columns 2–5: `PlannerCodeMirrorField` in work-style cards; `fontSizePx` 10.

## Goals

- Persisted in `goals.json` (array of sections with `id`, `title`, `content`, optional `targetDate`, `archived`).
- Default sections on first load: **Business related** and **Self-Improvement** (empty bodies).
- Users may add, reorder (drag or Up/Down), archive, or remove sections (remove confirms). Each section has an editable title, optional target date, and a markdown editor (`PlannerCodeMirrorField`).
- Clearing all sections persists an empty array; the next launch with **no** saved key still seeds the two defaults (fresh profile).

## Template Engine

- Templates can be created, edited, enabled/disabled, and deleted.
- Supported cadences:
  - `daily`
  - `weekly` (with recurrence day)
  - `monthly` (with recurrence day)
  - `interval` (N days, with recurrence day)
- Auto-population rules:
  - fills only empty planning cells
  - never overwrites existing user-entered text
  - seeds future workdays (1-year horizon)
- Disable/Delete flow supports a **Final Day** cutoff:
  - occurrences after that date are removed for that template
  - manual edits remain untouched
- The Templates tab splits **Plan templates** vs **Layout**:
  - Daily Log block labels + optional secondary block toggle
  - Weekly Review header labels + default body template
  - Monthly Review header labels + prompt list
- Weekly/monthly template updates apply from current week/month onward by date boundary, while past periods keep prior defaults.

## PTO & Events Tracker

### Public Holidays

- Fields: name, date, status, notes.
- Includes user-selected country + province/state import (external public holiday feed).
- Import is date-deduplicated: existing holiday dates are not duplicated.
- For existing dates, import metadata is appended into the row notes instead of creating another row.
- Built app requirement: holiday import endpoint (`date.nager.at`) must be present in Tauri CSP/capability allowlists.
- Long weekend is auto-derived:
  - if holiday falls on Monday or Friday, a `Long Weekend` chip is shown.

### Personal PTO

- Fields: description, start date, end date, days total, days taken, status, notes.
- **Day(s) Total** is the full time-off span: every calendar day from start to end (weekends + PTO + public holidays). Read-only.
- **Days Taken** is actual PTO used: Monday–Friday in that range, excluding public-holiday dates. Read-only; auto-filled from the same start/end dates.
- Remaining PTO subtracts **Days Taken** (not Day(s) Total) from yearly allocation.
- Sync: weekdays in the inclusive range are marked as `PTO` on the Daily Log (weekends have no Daily Log columns).

### Conferences

- Fields: event name, start date, end date, location, activity, status, notes.
- Sync: weekdays in the inclusive range are marked as `Off-site / Conference`.

### Office Trips

- Fields: trip name, start date, end date, location, activity, status, notes.
- Sync: weekdays in the inclusive range receive an office-trip banner.

## PTO Counter

- `Total Allocation` is editable.
- `PTO Remaining` is computed (`total_allocation − sum of Days Taken`) and shown as a meter. Remaining can go **negative** when actual PTO exceeds allocation; the counter uses the same red warning treatment as other Metis errors (`text-red-400`, `bg-red-500/10`).
- Tables default to **Coming up** (Coming Up + Pending); **Complete** and **All** filters; display-sorted by date. Delete confirms first.

## Sync Engine Notes

- Tracker data is treated as source-of-truth for tracked dates.
- Tracker-controlled cells include an `Edit Event` jump back to the relevant tracker row.
- Date-only values (`YYYY-MM-DD`) are parsed as **local** dates to avoid timezone weekday drift.

## Markdown Toolbar in Planner

- The formatting toolbar appears **only while a planner cell is editing** (Daily Log expanded cell or another tab’s focused field). Spellcheck uses the same Settings toggle as the note editor.
- Daily Log work cells use **`PlannerCodeMirrorField`** (CodeMirror markdown) for planned/did text so toolbar actions apply; special-day cells have no markdown editor.
- Toolbar actions apply to whichever `PlannerCodeMirrorField` last received focus (shared `EditorView` ref).
- Click the **sync status** in the planner header to open **Command Center → Info → Planner**.
- **Export markdown** on Daily / Weekly / Monthly writes the current week or month via the native save dialog (`plannerExportMarkdown.ts`).
- Command palette (`>`): Planner this week, Weekly/Monthly/PTO/Goals/Templates/Reviews, Export planner week/month.
- **Calendar** (toolbar): click a day → **Daily Log** (expands that weekday when Mon–Fri); click the **Wk** column → **Weekly Review** for that week; click the **month title** → **Monthly Review** for that month. Uses `plannerNavigateTo` in `useStore` (same control from the note editor toolbar — switches to Planner automatically).

## External links

- External URLs in planner cells open in the **OS default browser** via Rust `open_url`.
- **Preview mode** (idle rendered markdown): plain click on any external link opens the browser — handled by `bindPreviewAnchorHandlers` in `previewLinkHandlers.ts` (shared with Visual preview).
- **Edit mode** (CodeMirror): **Cmd/Ctrl+click** opens external links in the browser (`plannerLinkClickHandler`); plain click places the caret for editing.
- Bare domains (`example.com`, `www.example.com/path`) are normalized to `https://` via `resolveExternalHref`.
- In-app webview navigation to http(s) URLs is blocked by Tauri `on_navigation` (`allow_in_app_webview_navigation` in `shell.rs`) as a defense-in-depth guard.

## Monthly Review Layout

- Monthly reviews are shown on one consolidated page per year (all 12 months visible together).
- Each month uses three columns: month label (opens Weekly Review) · **Issues Encountered** · **Monthly Achievements**, under one sticky header. **Mark complete** sets `date_completed` to today (toggle to clear). Editing content no longer auto-stamps completion.
- Stored per month: `monthly_review.content`, `monthly_review.achievements`, and optional `monthly_review.date_completed` metadata.
- Prompt template changes influence current/future months that have not been manually edited.

### Earlier Monthly Layout Notes

- Older builds exposed a read-only “Last Friday of the month” panel beside the reflection field; that duplicate panel was removed in favour of the editable columns above.
- Older builds duplicated template prompts as a non-editable bullet list above **Issues Encountered**; prompts now seed only the editable markdown field.