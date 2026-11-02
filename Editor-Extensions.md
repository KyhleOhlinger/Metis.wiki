# Editor Extensions

## For note authors

| Feature | Quick reference |
|---------|-----------------|
| **Modes** | **Source** — edit raw markdown. **Visual** — rendered preview; switch from the editor header. |
| **Code blocks** | Fenced blocks with a language tag (e.g. ` ```python `) get syntax highlighting in **Visual** via highlight.js (`markedHighlight.ts`), matching Source colours. |
| **Links** | `[label](url)` and `[[wikilink]]` — **external URLs** open in the OS browser (Visual/Planner preview: plain click; Source/Planner edit: **Cmd/Ctrl+click**). **Internal** links: plain click jumps to Source (Visual) or places the caret (Source); **Cmd/Ctrl+click** follows/opens. |
| **Stickies** | `:::sticky {float width color}` … `:::` — toolbar colour dropdown, `/Sticky Note`, or `/Sticky + Wrap`. Defaults: **Settings → Sticky notes**. |
| **Wrap zone** | Optional `:::stickywrap` … `:::` immediately after a sticky — only that block flows beside the card in Visual/Source preview. Content below stays full width. |
| **Spellcheck** | Toolbar toggle or **Settings → General**; dictionary `en_US` / `en_GB`. |
| **App theme** | **Settings → App theme** or header picker — presets + custom colour wheel; colours sidebar, editor, Command Center, planner. |
| **Backlinks** | Notes linking *to* the open file — metadata panel (Source, always shown) and strip above Visual preview. |
| **Tasks** | `- [ ]` / `- [x]` — click the checkbox in **Source** or **Visual** (Visual writes back to markdown). Optional `(due: YYYY-MM-DD)`. |
| **Supernote embed** | Vault-relative `![[handwritten/Supernote/…/notebook.note]]` — large paged raster in Source and Visual. `.note` files are hidden in the tree; the markdown note is what you open. A bare file name resolves to the sibling in that folder. Both modes resolve the embed through `resolveWikilinkEmbed` (vault check, then `asset://`). |

Developer implementation detail follows. CodeMirror 6 extensions live in `src/components/editor/extensions/` and are re-exported through `src/components/editorExtensions.ts`. `Editor.tsx` is a thin orchestrator; CM6 lifecycle is in `hooks/useCodeMirrorEditor.ts`; layout in `editor/EditorHeaderBar.tsx` and `editor/EditorMainContent.tsx`. App theme presets: `src/components/editor/bgPresets.ts`, `src/utils/themeColors.ts`.

## Shared Utilities

Cross-cutting helpers live under `src/utils/`:

| Module | Role |
|--------|------|
| `paths.ts` | POSIX path normalization, vault containment checks, path equality |
| `markdownHtml.ts` | marked + DOMPurify pipeline, heading slugs, preview scroll helpers |
| `previewSourceOffsets.ts` | Task/link source offsets for Visual preview click → Source navigation |
| `markedHighlight.ts` | marked renderer hook + highlight.js for Visual/planner fenced code |
| `vaultNavigation.ts` | Wikilink resolution, vault href following, reveal-in-finder toasts, `resolveExternalHref` |
| `linkGraph.ts` | Wikilink target extraction, `buildBacklinkIndex`, `patchBacklinkIndexForSource` |
| `noteNavigation.ts` | Pinned/recent note path lists (`vaultNoteNavigation`) |
| `themeColors.ts` | Custom App theme hex → surfaces, text, accents, dark/light syntax mode |
| `calculatorExpr.ts` | Safe toolbar calculator parser (no `eval`) |
| `clipboard.ts` | `copyTextToClipboard` — shared clipboard helper with toast feedback |
| `previewLinkHandlers.ts` | Shared capture-phase anchor handlers for Visual + Planner markdown previews |
| `vaultImages.ts` | Vault-local markdown image path + `asset://` URL resolution |
| `resolveWikilinkAsset.ts` | Obsidian-style `![[asset]]` path lookup |
| `noteImages.ts` | Collect image paths from note markdown |

## Extension Inventory

| Export | Source | Purpose |
|--------|--------|---------|
| `metisHighlightStyleDark` | `editor/extensions/highlightStyles.ts` | GFM syntax highlighting (dark themes) |
| `metisHighlightStyleLight` | `editor/extensions/highlightStyles.ts` | GFM syntax highlighting (light themes) |
| `metisHighlightStyle` | barrel | Re-export — alias for the dark variant (backward compat) |
| `metisLineNumbers` | `editor/extensions/editorPlugins.ts` | Custom gutter line numbers styled to match active theme |
| `codeBlockPlugin` | `editor/extensions/editorPlugins.ts` | Background + left-border decoration on fenced code blocks |
| `copyButtonPlugin` | `editor/extensions/editorPlugins.ts` | Language badge + hover Copy button on code fence opening line |
| `calloutPlugin` | `editor/extensions/editorPlugins.ts` | Obsidian-style `> [!TYPE]` callout blocks with coloured left borders |
| `wikilinkExtensions` | `editor/extensions/editorPlugins.ts` | `[[` autocomplete (names + aliases), `/` slash menu, decorations, click handler (resolves aliases via `findNoteByWikilinkName`) |
| `markdownLinkCollapseExtension` | `editor/extensions/editorPlugins.ts` | Collapses `[Display](url)` to a display-name token with `data-md-link-href`; auto-expands on cursor entry for editing |
| `markdownCaretAtomicExtension` | `editor/extensions/editorPlugins.ts` | Arrow keys skip collapsed links and list prefixes unless the caret is editing inside them |
| `taskListClickExtension` | `editor/extensions/editorPlugins.ts` | Decorates task markers and toggles `[ ]` / `[x]` on click in source mode |
| `listContinuationKeymap` | `editor/extensions/editorPlugins.ts` | Enter continues bullet/task/ordered lists; empty indented item outdents, empty root item exits |
| `makeInlinePreviewExtension` | `editor/extensions/editorPlugins.ts` | Inline `<img>` + `.note` pager widgets; reveal-in-Finder menu for local paths; GFM pipe tables collapse to HTML preview when the caret leaves the table (click preview to edit); **Cmd/Ctrl+click** follows raw markdown links |
| `smartPasteExtension` | `editor/extensions/editorPlugins.ts` | Clipboard image → `save_asset` + `![](assets/...)`; URL over selection → Markdown link |
| `markdownAutoComplete` | `editor/extensions/editorPlugins.ts` | Auto-close pairs: ` ``` `, `**`, `_`, `` ` ``, `[]()` |
| `hideFrontmatterField` | `editor/extensions/editorPlugins.ts` | Decorates YAML frontmatter fields for MetadataPanel integration |
| `createVisualModePlugin` | `editor/extensions/editorPlugins.ts` | Factory function for the visual mode ViewPlugin (handles preview overlay coordination) |
| `search()` | @codemirror/search | Provides match highlighting state; the built-in panel is replaced by `EditorFindBar.tsx` (Cmd+F / Cmd+R, Source mode only) |
| `buildEditorKeymaps` | `editor/editorKeymaps.ts` | App + editor shortcuts; compartment hot-swaps when `keybindingOverrides` change |
| `editorSelectionMotion` | `editor/editorSelectionMotion.ts` | Document-line vertical/horizontal motion with frontmatter clamping |

## Keybindings

Custom shortcuts are configured in **Settings → Hotkeys** (⌘,). Overrides persist in `settings.json` as `keybindingOverrides`.

| Layer | Implementation |
|-------|----------------|
| Registry | `src/config/keybindingRegistry.ts` — command ids, default chords, categories |
| Runtime | `src/services/keybindingRuntime.ts` — resolve overrides, conflict detection, CM key strings |
| Chord utils | `src/utils/keyChord.ts` — encode/decode, display, `chordToMenuAccelerator` for native menu |
| App scope | `src/hooks/useGlobalKeybindings.ts` — save, quick switcher, vault search, panel toggles |
| Editor scope | `editorKeymaps.ts` in a CM6 `Compartment` — find, formatting, line motion, select line (`Mod-L`) |
| Native menu | `menuAcceleratorSync.ts` → `sync_menu_accelerators` — File / View / Settings items on load and save |

**Selection motion (v0.9.11+):** Vertical Shift+Arrow and Cmd+Shift+Arrow use document-line steps with frontmatter boundary clamping (`frontmatterUtils.ts`, `editorSelectionMotion.ts`) instead of CodeMirror visual-line motion (which misbehaves with hidden YAML and inline preview widgets). Horizontal Cmd+Arrow / Shift+Cmd+Arrow move to document line start/end.

## Dynamic Theming (App theme)

**App theme** (formerly “editor background”) applies to the **entire shell**: sidebar, editor column, Command Center, and planner. The active preset is stored as `editorBgPresetId` in `settings.json` (built-in id or `custom` + `editorBgCustomColor`).

| Piece | Role |
|-------|------|
| `bgPresets.ts` | Built-in presets; `editorPaneThemeVars()` → CSS custom properties on app root |
| `themeColors.ts` | Derives readable text, surfaces, accents from a custom background hex |
| `AppThemeWheelPicker.tsx` | In-app hue wheel + brightness slider (`@uiw/react-color-wheel`) |
| `EditorBgPicker.tsx` | Header dropdown: presets + custom wheel |
| `index.css` | `.editor-theme` overrides Tailwind `surface-*`, `text-*`, planner headers |

CodeMirror uses a separate `bgCompartment` + `highlightCompartment` for editor surface colours and `metisHighlightStyleDark` / `metisHighlightStyleLight` syntax highlighting — hot-swapped without destroying the editor (cursor, undo, scroll preserved). Light presets (pink, cream, white) use softened planner grid headers via `--planner-header-bg` instead of hardcoded purple.

Picker is available from the editor header on: empty state, open notes, Planner, and Agent Run Log.

## Backlinks

Incoming backlinks (notes that link to the current file via `[[wikilinks]]`) are indexed in Zustand as `backlinkIndex: Record<targetPath, sourcePaths[]>`.

1. **Vault enrich** — `enrichNoteIndex()` batch-reads notes and runs `buildBacklinkIndex()` (`linkGraph.ts`).
2. **While editing** — `patchBacklinkIndexForSource()` updates the index when the active note changes (debounced) and on save.
3. **UI** — **Source:** `MetadataPanel` always shows a Backlinks row (empty hint when none). **Visual:** `NoteBacklinksBar` above the preview when backlinks exist.

Outgoing wikilinks in the note body appear under **Links** in the metadata panel (unchanged).

## Spellcheck

Spellcheck is implemented using `@codemirror/lint` with a Tauri backend powered by `spellbook` (a pure Rust Hunspell-compatible library from the Helix editor team). It is toggled via `spellcheckCompartment` in `Editor.tsx`. The toolbar button and **Settings → General** both update `spellcheckEnabled` in `settings.json` (legacy `localStorage` key `metis_spellcheck` migrates on first load).

**Architecture:**
- `src/components/spellcheck.ts` exports `spellcheckLinter(language)` — a CM6 async linter
- The linter extracts prose words from the document, using the CM6 syntax tree to skip code blocks, frontmatter, inline code, URLs, and other non-prose nodes
- Unique words are sent in a batch to the Rust `check_spelling` Tauri command with the selected language code
- The Rust backend loads Hunspell `.aff` + `.dic` dictionary files from `resources/dictionaries/<lang>/` using the `spellbook` crate, which performs full morphological analysis (plurals, verb conjugations, contractions, compound words, etc.)
- Dictionaries are loaded lazily and cached in a `Mutex<HashMap<String, Dictionary>>` for the process lifetime
- Results are cached on the client side (`knownGood` / `knownBad` sets) to minimize IPC; cache resets when the language changes
- Misspelled words are shown with wavy yellow underlines via CSS overrides on `.cm-lintRange-warning`
- The linter uses a 500ms debounce to avoid excessive checks while typing

**Spelling suggestions:**
- After identifying misspelled words, the linter fetches suggestions in a single batch call to the Rust `suggest_spelling` Tauri command (up to 5 suggestions per word, max 50 words per call)
- Each `Diagnostic` includes `actions` — clickable buttons rendered inside the CM6 lint tooltip
- Hovering a misspelled word shows a styled tooltip with the message (including up to 3 inline suggestions) and action buttons for all available suggestions
- Clicking a suggestion replaces the misspelled word with case-preserving logic (matches uppercase, title case, or lowercase)
- Suggestions are cached per-language in a `suggestionCache` map on the client side; the cache resets when the dictionary language changes

**Dictionary selection:**
- Users choose their dictionary in **Settings → General** (`en_US` or `en_GB`)
- Persisted in `settings.json` as `spellcheckLanguage`; on/off as `spellcheckEnabled`
- Dictionaries ship as bundled Tauri resources in `src-tauri/resources/dictionaries/`
- The `list_dictionaries` Tauri command scans available dictionary directories. The help window cannot call it.

## Source Mode vs. Visual Mode

- **Source mode** — CodeMirror is visible; `Toolbar` and `SelectionToolbar` are active; `makeInlinePreviewExtension` renders `<img>` elements as block widgets below image markdown lines. Widgets remasure after load/resize so click-to-caret stays aligned with the visible layout.
- **Visual mode** — CodeMirror is hidden (`display: none`) but remains mounted so state is preserved; `MarkdownPreview` is overlaid. Plain click on **external** links opens the OS browser; plain click on internal links/tasks/images/stickies jumps to Source (or toggles tasks in place); **Cmd/Ctrl+click** follows wikilinks and vault paths. Task, link, and wikilink offsets are taken from the note source, including `[[wikilinks]]` inside a sticky or sticky-wrap body. A click on the sticky card itself still jumps to the fence. Spacer lines and sticky HTML are preview-only and do not shift those offsets.

## List Indent/Outdent Behavior

Tab and Shift+Tab have custom handlers in `Editor.tsx` that override CodeMirror's defaults for Markdown list editing:

### Tab Key
- **List item (single cursor):** Inserts 4 spaces at the line start so the bullet marker and text shift together. CM6 auto-maps the cursor forward.
- **Plain text (single cursor):** Inserts 4 spaces at the cursor position with an explicit selection update.
- **Multi-line selection:** Indents all touched lines by 4 spaces at line start.

### Shift+Tab Key
- **Indented list item (indent > 0):** Removes up to 4 leading spaces from the current line **and** all contiguous child lines (lines immediately following with strictly greater indentation). Children move with the parent to preserve hierarchy. Blank lines within a child block are skipped but included in the range.
- **Root-level list item, cursor at column 0:** Removes the bullet marker (`- `, `* `, `+ `, `1. `, `- [ ] `, etc.) entirely, converting to plain text.
- **Root-level list item, cursor past column 0 with content:** Consumes the keypress but does nothing (already at minimum indent). If the line is empty (just the marker with no content after it), the marker is still removed regardless of cursor position.
- **Non-list line:** Removes up to 4 leading spaces from all touched lines (generic outdent).

### Enter Key (`listContinuationKeymap` in `editor/extensions/editorPlugins.ts`)
- **List item:** Continues the list prefix on the new line (bullet, task checkbox, or incremented ordered number). If the item is empty (only the marker): outdents by one level if indented; removes the marker entirely at root level.
- **Non-list line:** Default CodeMirror Enter behavior (newline + indent inheritance).

### Task Due Date Convention
- Task items support an optional due date marker in plain markdown text: `(due: YYYY-MM-DD)`.
- Slash menu includes `Task List (with Due Date)` to insert a task scaffold quickly.

### Task Marker Click (`taskListClickExtension` in `editor/extensions/editorPlugins.ts`)
- Task markers are decorated with a `data-task-checkbox` attribute in the visible viewport.
- Clicking a marker toggles the checkbox character in-place (`[ ]` ↔ `[x]`) using a single CodeMirror transaction.
- Works for both unordered (`-`, `*`, `+`) and ordered (`1.`) Markdown list prefixes.

### Collapsed Markdown Links (`markdownLinkCollapseExtension` in `editor/extensions/editorPlugins.ts`)
- Standard markdown links (`[Display Name](URL)`) are rendered as a compact token that shows only `Display Name`.
- The rendered token is styled with a single blue underline.
- The URL and markdown brackets are hidden only at render time; underlying source text is unchanged.
- **Cmd/Ctrl+click** on the collapsed token follows the link via `followVaultHref` (external URLs, vault paths, wikilink names, and aliases). Plain click places the caret for editing.
- When the cursor/selection enters the link range (inclusive start, exclusive end — same rule as collapsed tables), collapse is disabled so the full markdown syntax appears for manual edits.
- Image markdown (`![alt](src)`) is excluded from this collapse behavior.

### Toolbar List Toggles (`Toolbar.tsx`)
- **Bullet / Ordered / Task list icons:** Use prefix-only `ChangeSpec` operations (insert or delete at line start) rather than full-line replacements. This ensures `ChangeSet.mapPos` correctly positions the cursor after the new prefix. `dispatchListChanges` uses `mapPos(pos, 1)` (forward association) so the cursor lands after the marker, not at position 0.

## Sticky Notes

Floating sticky cards embedded in vault `.md` notes — same dual-render pattern as GFM tables and inline images.

### Syntax (stored in the note file)

```markdown
:::sticky {float="right" width="12rem" color="amber"}
Follow up with Alex before Friday.
:::

:::stickywrap
**Context:** Only this block sits beside the sticky in preview.
- Budget check
:::

## Next section

Everything below the wrap block is normal full-width flow.
```

| Fence | Purpose |
|-------|---------|
| `:::sticky {…}` | Sticky card body (handwriting font, colour, float) |
| `:::stickywrap` | Optional — explicit markdown that flows beside the sticky when `float` is `left` or `right` |

| Sticky attribute | Values | Default |
|------------------|--------|---------|
| `float` | `left`, `right`, `none` | `right` |
| `width` | CSS length (e.g. `12rem`, `200px`) | `12rem` |
| `color` | `amber`, `yellow`, `pink`, `blue`, `green`, `purple`, `slate` | `amber` |

Legacy `wrap="true|false"` on `:::sticky` is **ignored** — use `:::stickywrap` instead.

**Wrap behaviour:** When a `:::stickywrap` block immediately follows a sticky (one optional blank line allowed), Visual floats the wrap HTML beside the card. Source always shows raw fences. Notes after the wrap block are unaffected. With `float="none"`, wrap content renders below the sticky (full width).

### Insertion

| Method | Location |
|--------|----------|
| Toolbar sticky dropdown | `Toolbar.tsx` `StickyNoteDropdown` — pick a colour (amber, yellow, pink, blue, green, purple, slate); **click** to insert or **drag** a swatch into the editor |
| Slash menu | `/Sticky Note` in `editorPlugins.ts` `SLASH_ITEMS` (default amber) |
| Drag MIME | `application/x-metis-sticky` (`src/utils/stickyNotes.ts`) |

Default placeholder body: `Jot something down…` (selected on insert). Sticky text uses a system handwriting font stack and a slight rotation in `index.css`.

Toolbar **drag** uses **pointer events** (`useStickyToolbarDrag` — same pattern as Sidebar file-tree drag) because WKWebView does not reliably fire HTML5 `dragstart` from toolbar buttons. Press a colour swatch, move past a 5px threshold, release over the CodeMirror editor to insert at that position. **Click** still inserts at the current line.

### Source mode

- Sticky + optional `:::stickywrap` collapse to a rendered preview (same dual-render pattern as GFM tables) when the caret is outside the block. Click the sticky card to edit the sticky fence; click the wrap zone to edit `:::stickywrap`.
- Implementation: `CollapsedStickyPreviewWidget` + `makeStickyCollapseField()` in `inlinePreviewPlugin.ts`; HTML via `buildStickyBlockPreviewHtml()` from `stickyNotes.ts`.
- Sticky **drag-and-drop** insert: `makeStickyDropHandler()` in `makeInlinePreviewExtension()`.

### Visual mode

- `MarkdownPreview.tsx` calls `preserveBlankLinesBeforeRenderedBlocks()` then `preprocessStickyBlocksForPreview()` before `marked.parse`.
- Source blank lines immediately above stickies, GFM pipe tables, or image lines become `&nbsp;` markdown paragraphs (one spacer ≈ one source blank line; must stay markdown — HTML spacers break GFM table/image parsing).
- Sticky fences become `<aside class="metis-sticky …">` HTML; DOMPurify allowlists `aside` + `class`/`style` via `sanitizeMarkdownHtml({ stickyNotes: true })`.
- CSS in `index.css`: width/font/padding use shared `--metis-sticky-width` + `--metis-editor-text-size` (15px on `.cm-content` and `.preview-prose`). Source collapsed widgets use **flex** (`align-items: flex-start`) so `:::stickywrap` aligns to the top beside the card — CM line boxes baseline-align floats, which pinned wrap text to the bottom. Visual keeps float layout. `.preview-prose::after` clearfix for Visual.

### Shared utilities

`src/utils/stickyNotes.ts` — parse blocks, build markdown, render preview HTML, drag payload helpers.

`src/utils/previewMarkdown.ts` — Visual blank-line spacers before rendered blocks.

### PDF export (Visual)

- **File → Export PDF…** opens a modal with three scopes: **File** (active `.md` note), **Folder** (pick a vault subfolder), **Full Vault** (every `.md` note).
- Sidebar: **Export PDF…** on notes; **Export Folder PDF…** on folders.
- Pipeline: `buildNotePreviewHtml` → inline vault images / rasterized `.note` pages → DOM mount with `data-color-scheme` + editor bg preset → flatten CSS colors for html2canvas (`color-mix` / `color()` / `oklch` are rewritten to rgb) → `html2pdf.js` (per-note merge via `pdf-lib` for folder/vault) → Rust `pick_save_path` + `write_export_bytes` (native save dialog each time).
- Matches Visual appearance: uses loaded `index.css` `.preview-prose` rules and the active **Background** preset from the editor toolbar / Settings.
- Unsaved edits in the active note are included when exporting that note or the full vault.

### Jekyll export (Chirpy)

- Sidebar: **Convert to Jekyll…** on markdown notes (next to **Export PDF…**).
- Deterministic converter (`src/utils/jekyllConverter.ts`) — no LLM on the body:
  - Replaces Metis frontmatter with Chirpy YAML (`title`, `author`, `date`, `categories`, `description`, optional `image`)
  - Maps `tags:` → `categories:`
  - Rewrites `[[wikilinks]]` to `https://…/posts/slug/` using `jekyllSiteUrl` + note index
  - Rewrites `![[image]]` and vault-relative `![](…)` to `/assets/img/<subfolder>/…`
  - Strips `:::sticky` / `:::stickywrap` fences (keeps inner content)
- Preview modal (`ConvertToJekyllModal.tsx`) — edit title, slug, date, categories; pick blog repo; preview output.
- Export (`jekyllExportService.ts`) — `copy_files_to_folder` for images, `write_export_bytes` for `_posts/YYYY-MM-DD-slug.markdown`. The blog folder must be chosen with Browse (`pick_export_directory`); a typed path is not a write grant.
- Defaults persisted in `settings.json`: `jekyllBlogRoot`, `jekyllAuthor`, `jekyllDefaultCategories`, `jekyllImageSubfolder`, `jekyllSiteUrl`, `jekyllDescription`. Editable in **Settings → Export** (⌘,). **No shipped defaults** — fields start empty until the user configures them. PDF and other save-dialog exports do not use a persisted folder.

### UI feedback & navigation

- **Toasts** — success/error/info banners (bottom-right) replace native `alert()` for sidebar actions.
- **Confirm dialogs** — in-app modals for delete, unsaved switch, AI egress confirm.
- **Editor header** — save state indicator.
- **Backlinks** — MetadataPanel shows notes that link to the open file (`backlinkIndex` from vault enrichment).
- **Export hub** — unified modal for PDF scopes + Jekyll (sidebar **Export…**, palette `> export`).
- **Command palette** — type `>` for actions (search, new note/daily note, planner, Command Center AI/Info, run log, settings sections, export, vaults, source/visual).

## Adding New Extensions

1. Export from `editor/extensions/editorPlugins.ts` (re-export via `editorExtensions.ts` if the symbol is part of the public barrel)
2. Include in the `extensions` array in `Editor.tsx`
3. Use the `Compartment` pattern for any extension that needs hot-swappable configuration
