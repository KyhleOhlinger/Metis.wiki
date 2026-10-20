# Performance and IPC

Concise reference for **React render cost**, **markdown preview**, and **Tauri IPC** patterns used in Metis.

## Zustand

- Subscribe with **single-field selectors** or **`useShallow`** from `zustand/react/shallow` when reading multiple fields. Avoid `useStore()` / `usePersonaStore()` with **no arguments** — that re-renders on every slice change.
- Use **`useStore.getState()`** inside callbacks and effects when you do not need a reactive subscription.

## Visual preview (`MarkdownPreview`)

- Heavy work (**`marked` + DOMPurify + path rewrites**) runs on **`useDeferredValue(content)`** so fast typing stays on the main interactive path; React may serve a slightly stale preview while deferred work catches up.

## Vault metadata enrichment (`enrichNoteIndex`)

- After opening a vault, the app enriches sidebar/search fields by reading each note’s YAML frontmatter.
- **`loadVaultFiles`** (`src/utils/vaultRead.ts`) reads up to **100** `.md` paths per call through **`get_file_contents_batch`**. A failed batch comes back as empty strings so one IPC error does not stop the scan.

Related single-file read: **`loadVaultFile`** → **`get_file_content`**. Different use case: **`get_files_content`** concatenates selected files into one **AI context string** (5 MiB cap) — not used for index enrichment.

## Build

- Vite **`build.target: es2022`** matches modern WebView2 / WKWebView runtimes and avoids unnecessary downlevel transforms.

## Fuzzy search (`CommandPalette`)

- **Fuse.js** builds its index in **`useMemo`** when `noteIndex` changes. Keeping search in the renderer is usually sufficient; a **Web Worker** is an optional future optimization for very large vaults (not implemented).

## Rust-side search

- Vault-wide grep lives in **`search_vault`** — distinct from palette fuzzy search.
