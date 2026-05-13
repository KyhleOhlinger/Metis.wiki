# Performance and IPC

Concise reference for **React render cost**, **markdown preview**, and **Tauri IPC** patterns used in Metis.

## Zustand

- Subscribe with **single-field selectors** or **`useShallow`** from `zustand/react/shallow` when reading multiple fields. Avoid `useStore()` / `usePersonaStore()` with **no arguments** — that re-renders on every slice change.
- Use **`useStore.getState()`** inside callbacks and effects when you do not need a reactive subscription.

## Visual preview (`MarkdownPreview`)

- Heavy work (**`marked` + DOMPurify + path rewrites**) runs on **`useDeferredValue(content)`** so fast typing stays on the main interactive path; React may serve a slightly stale preview while deferred work catches up.

## Vault metadata enrichment (`enrichNoteIndex`)

- After opening a vault, the app enriches sidebar/search fields by reading each note’s YAML frontmatter.
- **`get_file_contents_batch`** (Rust) reads up to **100** `.md` paths in **one IPC call**, returning a `string[]` parallel to the request (empty strings for unreadable / out-of-vault paths — same semantics as `get_file_content` failures on the JS side).
- If the batch command is unavailable or returns an unexpected shape, the client **falls back** to per-file `get_file_content` calls for that slice.

Related single-file read: **`get_file_content`**. Different use case: **`get_files_content`** concatenates selected files into one **AI context string** (5 MiB cap) — not used for index enrichment.

## Build

- Vite **`build.target: es2022`** matches modern WebView2 / WKWebView runtimes and avoids unnecessary downlevel transforms.

## Fuzzy search (`CommandPalette`)

- **Fuse.js** builds its index in **`useMemo`** when `noteIndex` changes. Keeping search in the renderer is usually sufficient; a **Web Worker** is an optional future optimization for very large vaults (not implemented).

## Rust-side search

- Vault-wide grep lives in **`search_vault`** — distinct from palette fuzzy search.
