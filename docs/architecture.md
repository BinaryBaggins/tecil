# Architecture proposal

The [product goals](vision.md) guide the design. The components below describe
responsibilities within one desktop application. They can start as modules.

## Editing and storage

The editor owns the active edit session, selection and undo history. The core
owns project structure, stable document IDs, revisions and references.
Renaming or reordering a chapter must preserve its links.

A proposed save flow:

1. Submit a document snapshot with the revision it was based on.
2. Serialise writes per document. Check the expected revision before replacing
   anything. On conflict, preserve the pending edit for recovery.
3. Write a temporary file alongside the target and replace the target atomically
   where supported. Report success only after the replacement succeeds.
4. Refresh derived indexes. A failed index update must be recoverable from
   project files alone.

Per-file replacement cannot guarantee consistency across multiple files.
Define recovery for interrupted multi-file edits before supporting them.

## Analysis and extensions

A diagnostic identifies its source, rule, document revision, passage and
supporting evidence. Stale results need revalidation before display.
The first feature can use a built-in rule and explicit references.

Keep manuscript access, editing and network access separate. A plugin with
unrestricted native access could bypass these controls. Defer third-party
execution until the host can enforce the permissions it offers.

## Candidates to evaluate

- Tauri 2 and Rust for desktop integration, Svelte, TypeScript and Vite for UI.
- Tiptap with ProseMirror for rich text and annotations.
- Documented, versioned JSON files for documents and metadata, ordinary files
  for assets, and an optional rebuildable SQLite search index.

Use the [prototype checks](roadmap.md) to assess platform behaviour and
document fidelity before committing to a runtime or persistent format.
