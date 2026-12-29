# Reference projects

Use the section closest to the task. These examples inform [Tecil's architecture](architecture.md).
They are not dependencies or requirements. The checks below are proposed
experiments for Tecil. Use synthetic data and implement independently.
Verify applicable terms before considering any third-party code or assets.

## Safe saves and extension boundaries

[Novalist](https://github.com/Novalist-Project/novalist-official) · [MIT](https://github.com/Novalist-Project/novalist-official/blob/main/LICENSE) · Electron, React, .NET 10

The [file service](https://github.com/Novalist-Project/novalist-official/blob/main/Novalist.Core/Services/FileService.cs)
writes a temporary file beside its destination before replacing it.
Test a failed write and verify the previous draft still opens. A successful
single-file replacement alone says nothing about recovery across files.

The [extension guide](https://github.com/Novalist-Project/novalist-official/blob/main/docs/extension-guide.md)
describes trusted in-process .NET extensions. Before allowing external plugins,
test whether a tool granted one paragraph can read another scene or access
the network without permission.

## Offline continuity checks

[Tinta](https://github.com/WhiteAlyan/Tinta) · [MIT](https://github.com/WhiteAlyan/Tinta/blob/main/LICENSE) · JavaScript PWA, IndexedDB

The [continuity report](https://github.com/WhiteAlyan/Tinta/blob/main/js/store-reports.js)
compares timeline intervals with references and viewpoint metadata.
The [tests](https://github.com/WhiteAlyan/Tinta/blob/main/js/tier3.smoketest.mjs)
cover a restriction being lifted. For Tecil, use three scenes with the same
character. Allow a mention during an absence, flag a confirmed appearance
during that absence and allow an appearance after the return. Run offline.

## Stale edits and optional AI context

[Manuscript](https://github.com/DoktorDaveJoos/manuscript) · [PolyForm Noncommercial 1.0.0](https://github.com/DoktorDaveJoos/manuscript/blob/main/LICENSE) · NativePHP, Laravel, React, Tiptap, SQLite

The [scene controller](https://github.com/DoktorDaveJoos/manuscript/blob/main/app/Http/Controllers/SceneController.php)
checks versions on save. Delay an autosave, restore an earlier revision and
then deliver the delayed save. Both drafts should remain recoverable.

The [context tool](https://github.com/DoktorDaveJoos/manuscript/blob/main/app/Ai/Tools/RetrieveManuscriptContext.php)
assembles chapter text and related material. Treat retrieval and permission
to share as separate decisions. With only a paragraph approved for feedback,
verify that a mock provider receives no neighbouring prose or private notes.

## Desktop shell and audience preview

[Phoenix Code Desktop](https://github.com/phcode-dev/phoenix-desktop) · [AGPL-3.0](https://github.com/phcode-dev/phoenix-desktop/blob/main/LICENSE) · Tauri shell, web editor

The [desktop README](https://github.com/phcode-dev/phoenix-desktop/blob/main/README.md)
describes separate shell and editor development. Phoenix also supports
[previewing a development server](https://docs.phcode.dev/app-links/live-preview-settings/).
Tecil's [audience window](architecture.md#architectural-reference-phoenix-code-and-live-preview)
is a proposed adaptation. Capture the reader window and open private notes
in the editor. The audience should keep seeing only the selected scene.
