# Metadata and Note Index

How Metis indexes note metadata for the sidebar, palette, wikilinks, backlinks, and AI — without a separate database.

## NoteMetadata shape

```typescript
interface NoteMetadata {
  name: string;         // Filename without extension
  path: string;         // Absolute path
  aliases?: string[];   // From `aliases:` frontmatter
  status?: string;      // draft | in-progress | review | done | archived
  date?: string;        // ISO date from `date:` frontmatter
  parent?: string;      // Containing folder (derived from path)
}
```

Defined in the frontend store; populated from YAML frontmatter via `parseNoteMeta()`.

## Enrichment pipeline

1. **On vault open** — `flattenNotes()` fills `name` + `path` from the file tree (no IPC).
2. **Background** — `enrichNoteIndex()` batch-reads `.md` files via `get_file_contents_batch` (up to 100 paths per invoke), updates frontmatter fields, and builds **`backlinkIndex`** via `buildBacklinkIndex()` in `linkGraph.ts`.
3. **On file open** — `setActiveFile()` parses frontmatter immediately for the active note; records path in **Recent** (`vaultNoteNavigation`).
4. **On edit** — `setActiveFileContent()` re-parses on every change so status colours and alias autocomplete match unsaved content; **backlinks** for the active file are patched debounced via `patchBacklinkIndexForSource()`.
5. **On save** — `markSaved()` applies a final backlink patch for the active note.

Fallback: if batch read fails, per-file `get_file_content` is used for that slice.

→ [Performance and IPC](Performance-and-IPC)

## Backlink index

```typescript
backlinkIndex: Record<string, string[]>  // target path → source paths that link to it
```

- Built from `[[wikilinks]]` in note bodies (image embeds excluded).
- Resolution uses the same rules as navigation (`findNoteByWikilinkName` in `vaultNavigation.ts`).
- Stored in `useStore`; not persisted separately (rebuilt on vault open enrich).
- UI: [Editor Extensions — Backlinks](Editor-Extensions#backlinks)

## Pinned and recent notes

Per-vault navigation lists live in **`settings.json`** as `vaultNoteNavigation`:

```typescript
vaultNoteNavigation?: Record<vaultPath, { pinned: string[]; recent: string[] }>
```

- **Recent** — updated when a `.md` note is opened (max 12 stored; sidebar dropdown shows 5).
- **Pinned** — user-curated via file context menu **Pin note** or sidebar footer button (max 24).
- Stale paths are pruned when `enrichNoteIndex()` completes.

→ [Settings and Preferences](Settings-And-Preferences)

## Consumers

| Consumer | Uses |
|----------|------|
| Sidebar `FileTreeNode` | `status` → icon tint |
| `SidebarQuickNotes` | `vaultNoteNavigation` pinned/recent |
| `CommandPalette` | `status` filter chips; `aliases` in Fuse.js keys |
| Wikilink autocomplete | `name` + `aliases` |
| `MetadataPanel` | Frontmatter fields; **backlinks** from `backlinkIndex` |
| `NoteBacklinksBar` | Visual-mode backlinks from `backlinkIndex` |
| AI context / Librarian | Note list + link relationships |

## Metadata panel

Editable in the editor pane below the note (Source mode):

- **Properties:** status, date, parent (read-only), aliases
- **Tags:** `tags:` frontmatter chips
- **Generic fields:** additional key/value pairs
- **Links:** read-only outgoing `[[wikilinks]]` from body
- **Backlinks:** incoming links (always visible; empty-state hint when none)

All edits flow through `onContentChange` so undo and auto-save stay consistent.

## Related

- [Data Model and Vault Contract](Data-Model-And-Vault) — on-disk note format
- [Extension Guide](Extension-Guide#adding-yaml-frontmatter-fields) — adding indexed fields
- [Feature Inventory — Navigation](Feature-Inventory#navigation--quick-access)
