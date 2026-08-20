# Search and Replace

Metis provides two levels of search: **in-editor** (single file) and **vault-wide** (all `.md` files).

## In-Editor Find & Replace

Custom React-based find bar (`EditorFindBar.tsx`) that communicates with CodeMirror 6's `@codemirror/search` extension programmatically. Replaces the built-in CM6 search panel to avoid focus/input issues and provide a better UX.

| Shortcut | Action |
|----------|--------|
| `Cmd/Ctrl+F` | Open find bar (find-only mode) |
| `Cmd/Ctrl+R` | Open find bar with replace visible |
| `Enter` (in find field) | Next match |
| `Shift+Enter` (in find field) | Previous match |
| `Enter` (in replace field) | Replace current match |
| `Shift+Enter` (in replace field) | Replace all |
| `Cmd/Ctrl+F` or `Cmd/Ctrl+R` (while find bar focused) | Close find bar |
| `Escape` | Close find bar |

### Features

- **Toggle behavior**: Press `Cmd+F`/`Cmd+R` to open; press again while editor focused to re-focus the find bar; press while the find bar is focused to close it
- **Find-only mode**: `Cmd+F` opens just the find input; click the replace toggle to reveal the replace row
- **Replace mode**: `Cmd+R` opens with both find and replace rows
- **Match counter**: Shows "N of M" (current match index and total) or "No results"
- **Case-sensitive toggle** (Aa icon)
- **Regex toggle** (.* icon)
- **Pre-fill**: If text is selected when opening, the find input is pre-filled with the selection
- **Keyboard-driven navigation**: Enter/Shift+Enter navigate matches without leaving the keyboard

### Technical Details

The find bar dispatches `setSearchQuery` effects to the CM6 editor view, which triggers the `@codemirror/search` extension to highlight matches in the document. Navigation uses CM6's `findNext`, `findPrevious`, `replaceNext`, and `replaceAll` commands.

Match counting uses `SearchCursor` (plain text) or `RegExpCursor` (regex) from `@codemirror/search`.

### Context-Aware Cmd+F

`Cmd+F` is context-aware based on which pane the user last interacted with:
- **Sidebar was last clicked** → opens vault-wide search in the sidebar
- **Editor was last clicked** → opens the in-editor find bar

`Cmd+Shift+F` always opens vault-wide search regardless of context.

## Vault-Wide Search & Replace

Full-text search across every `.md` file in the active vault, including file names.

### Opening

- Click the **search icon** in the sidebar header
- Press `Cmd/Ctrl+Shift+F` (opens sidebar if collapsed, overlays search on the file tree)
- Press `Cmd/Ctrl+F` while the sidebar is the last-interacted pane
- Command palette (`>`) → **Search vault**

The file tree stays mounted underneath; **Esc**, the back arrow, or the search icon again dismisses the overlay.

### UI (SearchPanel.tsx)

- **Search input** with 300ms debounce — results update as you type
- **Case-sensitive toggle** (Aa icon)
- **Regex toggle** (.* icon)
- **Replace toggle** — expands a replace input with "Replace All" button
- **Results** grouped by file, each match shows line number and content with the match highlighted
- **Filename matches** are highlighted in the file header row with an accent ring; files that match only by name open on click
- **Click a content result** to open the file and jump to the matching line

### Backend Commands (Rust)

**`search_vault`**
- Parameters: `query`, `case_sensitive`, `regex_mode`
- Walks all `.md` files recursively (skips hidden directories)
- Matches against both file names (stem without `.md`) and file contents
- Returns up to 1,000 `SearchMatch` records: `file_path`, `file_name`, `line_number`, `line_content`, `match_start`, `match_end`
- Filename matches use `line_number: 0` as a sentinel value to distinguish them from content matches
- Vault-boundary enforced per-window

**`replace_in_vault`**
- Parameters: `query`, `replacement`, `case_sensitive`, `regex_mode`
- Reads each `.md` file, performs replacements, writes back only if changed
- Returns `Vec<ReplaceSummary>`: `file_path`, `file_name`, `replacements` count
- Uses the `regex` crate for both literal and pattern matching

### Store Integration

`sidebarView` state in `useStore` toggles between `"files"` (file tree) and `"search"` (SearchPanel). Set via `setSidebarView()`.
