# Glossary

Terms used across Metis documentation. For implementation detail, follow the linked pages.

| Term | Meaning |
|------|---------|
| **Vault** | A folder on disk holding `.md` notes, assets, and `.metis/vault.json`. All note content is plain markdown files you own. |
| **Space** | A pinned sidebar **folder** section (`daily`, `meetings`, `summaries`, `assets`, `handwritten`, …). Created by vault setup; not the same as pinning individual notes. |
| **Pinned note** | A user-marked note path in `vaultNoteNavigation.pinned` — appears in the sidebar **Pinned** dropdown. |
| **Recent note** | Recently opened note paths in `vaultNoteNavigation.recent` — sidebar **Recent** dropdown (5 shown). |
| **Backlink** | Another note that links to the current note via `[[wikilink]]` — shown in metadata (Source) and Visual backlinks bar. |
| **App theme** | Full-shell colour preset (`editorBgPresetId`) — sidebar, editor, Command Center, planner; optional custom hex (`editorBgCustomColor`). |
| **Source mode** | Raw markdown in CodeMirror — full syntax, toolbar, spellcheck, collapsed link/table/sticky previews; click a collapsed block to edit raw fences. |
| **Visual mode** | HTML preview overlay (`marked` + DOMPurify). Wikilinks, external URLs, task checkboxes, and sticky wrap layout render here. |
| **Wikilink** | `[[Note Title]]` or `[[path/note]]` — navigates to another vault note; aliases resolve via frontmatter. |
| **Sticky note** | `:::sticky {…} … :::` — floated card. See [Editor Extensions](Editor-Extensions#sticky-notes). |
| **Sticky wrap** | `:::stickywrap … :::` — optional explicit block whose markdown flows beside the sticky when floated. Does not consume arbitrary lines below the sticky. |
| **Command Center** | Right panel: **Info**, **AI ✦**, **⚙**. See [Command Center](Command-Center). |
| **Persona** | AI assistant profile (system prompt, model, provider). System personas (Librarian, Task Manager, Planner, Handwriting OCR) ship with the app. |
| **Provider profile** | AI API endpoint config (name, base URL, API key, model). Unlimited custom profiles; personas bind via `providerProfileId`. |
| **Planner** | Task planner UI from the sidebar — **JSON on disk** (shared app data or `<vault>/.metis/planner/`). Mode chosen per vault. AI receives every tab unless excluded in Settings → Planner. |
| **settings.json** | App preferences and API keys in the OS app-data directory (outside the vault). See [Settings and Preferences](Settings-And-Preferences). |
| **Plugin** | Per-vault core toggle or community package under `.metis/`. See [Plugins](Plugins). |
| **Supernote / Browse & Access** | Nomad LAN file listing (typically port 8089). Metis copies files into `handwritten/Supernote/`. The sidebar shows markdown notes with embedded pages; `.note` binaries stay on disk. Sync icon is on the **Supernote** folder. Pagers show Nomad date, last vault pull, and last time the page was shown. |
| **personas.json** | Persona definitions in the same app-data directory as `settings.json`. |
| **IPC** | Tauri `invoke` calls from the React frontend to Rust commands (`save_note`, `check_spelling`, …). |
| **Scope** | AI context range: no selection (prompt only), current file, specific file, folder, full vault, or **planner** (active calendar slice). Larger note scopes and planner runs show an egress estimate before run. |
