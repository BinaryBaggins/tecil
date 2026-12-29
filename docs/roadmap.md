# Roadmap

Work in small pull requests. Each milestone describes evidence needed to
move forward. No dates or release commitments are implied.

## 1. Desktop and editor prototype

- Start with a minimal desktop window. Document reproducible setup and build
  commands, then add CI checks for Windows, Linux and macOS.
- Add a single rich-text document. Exercise selection, copy and paste, undo,
  redo, accented characters and keyboard shortcuts on each target platform.
- Compare a short chapter with a synthetic 100,000-word manuscript. Record
  opening time and typing responsiveness with the test environment.
- Record actual results separately from build success. Leave untested
  platforms marked as such.

## 2. Reliable offline drafts

- Save, close and reopen a formatted document offline. Compare text and
  formatting. Verify that a failed save leaves the prior copy readable.
- Simulate a stale autosave after restoring a revision. Preserve both the
  restored text and the pending edit for the author to resolve.

## 3. Linked documents

- Link a passage to an entity, then rename and reorder the containing
  chapter. Verify navigation in both directions after reopening the project.
- Switch profiles and verify that hidden tool data survives the round trip.

## 4. First offline diagnostic

- Mark a character as absent for a time interval. Flag an explicit appearance
  during that interval, allow a mere mention and show the evidence.
- Change the event date and verify that the obsolete warning disappears.

## Later work

Consider third-party extensions and optional AI after validating the
[permission boundaries](architecture.md). Keep the offline checks above
as regression tests.
