<!-- berrywiki
id: 0197a1c0-0000-7000-8000-000000000008
parent: null
position: 60
kind: page
tags:
  - planning
archived: false
-->

# Roadmap

Work is organised as packages in `docs/execution/work-packages.adoc`. This is
the summary; that file is authoritative.

## Built

- **The engine.** Metadata round-tripping, hierarchy, backlinks, diagnostics,
  deterministic sidebar generation.
- **The store.** Atomic writes, path validation, stale-write guard, sidebar
  regenerated inside every mutation.
- **Out-of-clone app state** and the draft store.
- **The reader.** Zero-JavaScript three-pane explorer with search and
  diagnostics.
- **The editor.** Source editing with preview, page create and delete, explicit
  Save and Save-draft, two-layer stale guard.
- **The git engine and sync layer.** One store mutation becomes one atomic
  logical commit.
- **A GitHub mirror**, read-only.

## Next

- **Conflict handling** — classifying a conflict and presenting it per page.
  The engine can already produce one; the experience of resolving it is
  missing.
- **Subtree move** — validate, compute every descendant rename, rewrite inbound
  links, regenerate the sidebar, all as one commit that never half-applies.
- **A repository lock.** Long-running write access now exists, which is exactly
  the trigger the design named for needing one.
- **The live GitHub spikes** — see [Compatibility and Limits](Compatibility-and-Limits).
  Until these run, the compatibility report stays a hypothesis list.

## Later

Tags and history views, attachments, an accessibility pass, backup and export;
then CherryTree and Zim import, packaging, and the SPARK proof work on the
invariants.

## Deliberately parked

A richer client-side experience — inline autocomplete, drag-and-drop
reordering, live preview — is gated on an unruled decision about whether
*generated* client script may ever ship (ADR-0007). Nothing is being built
against either answer until it is ruled.
