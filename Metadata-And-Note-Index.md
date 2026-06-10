# Metadata and Note Index

How Metis indexes note metadata for the sidebar, palette, wikilinks, and AI — without a separate database.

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
2. **Background** — `enrichNoteIndex()` batch-reads `.md` files via `get_file_contents_batch` (up to 100 paths per invoke) and updates `aliases`, `status`, `date`.
3. **On file open** — `setActiveFile()` parses frontmatter immediately for the active note.
4. **On edit** — `setActiveFileContent()` re-parses on every change so status colours and alias autocomplete match unsaved content.

Fallback: if batch read fails, per-file `get_file_content` is used for that slice.

→ [Performance and IPC](Performance-and-IPC)

## Consumers

| Consumer | Uses |
|----------|------|
| Sidebar `FileTreeNode` | `status` → icon tint |
| `CommandPalette` | `status` filter chips; `aliases` in Fuse.js keys |
| Wikilink autocomplete | `name` + `aliases` |
| `MetadataPanel` | Reads/writes frontmatter fields |

## Metadata panel

Editable in the editor pane below the note:

- **Properties:** status, date, parent (read-only), aliases
- **Tags:** `tags:` frontmatter chips
- **Generic fields:** additional key/value pairs
- **Links:** read-only `[[wikilinks]]` list from body

All edits flow through `onContentChange` so undo and auto-save stay consistent.

## Related

- [Data Model and Vault Contract](Data-Model-And-Vault) — on-disk note format
- [Extension Guide](Extension-Guide#adding-yaml-frontmatter-fields) — adding indexed fields
