<!-- berrywiki
id: 0197a1c0-0000-7000-8000-000000000006
parent: null
position: 40
kind: page
tags:
  - reference
archived: false
-->

# Architecture

Eleven crates, layered so that the parts which must be provably correct have no
I/O to be wrong about.

```
                 berrywiki-cli
                       │
        ┌──────────────┴───────────────┐
   berrywiki-serve                berrywiki-sync
   (+ -render, -draft)                  │
        │                          berrywiki-git
        └──────────┬───────────────────┘
             berrywiki-store ── berrywiki-appstate
                   │                 (out-of-clone state)
             berrywiki-core
             (no I/O; the rules)
```

## Where the truth lives

| Layer | Rebuildable? |
|---|---|
| Markdown files in `.wiki.git` | **No — this is the data.** |
| `_Sidebar.md` | Yes, deterministically. |
| Page graph, backlinks, diagnostics | Yes, from the files alone. |
| Drafts, journal, search index | Yes; losing it costs at most unsaved drafts. |

## The crates

**`berrywiki-core`** holds every rule and touches no filesystem: metadata
parsing and serialisation, heading and link extraction, hierarchy, backlinks,
diagnostics, sidebar generation. Because it has no I/O, all of that is testable
in-process.

**`berrywiki-store`** is the only layer that writes wiki content. Writes are
atomic — a temp file renamed into place, so no reader ever sees half a page.
Paths are validated component-wise against traversal and against names that
break Windows checkouts. A move writes and verifies the new file *before*
removing the old, so a crash leaves both files — a visible duplicate-id
diagnostic — never neither.

**`berrywiki-appstate`** and **`berrywiki-draft`** keep BerryWiki's own state
under the XDG state home, outside the clone.

**`berrywiki-git`** wraps a deliberately closed set of git operations. No
force-push, no `reset --hard`, no blanket working-tree discard, and fetch
before push. **`berrywiki-sync`** turns each completed store mutation into one
atomic logical commit. **`berrywiki-github`** mirrors a `.wiki.git` working
copy, read-only.

**`berrywiki-git-compat`** is not a feature — it is evidence. It reproduces
remote-change, non-fast-forward and merge-conflict situations and asserts that
no data is lost, so the safety claims above are tested rather than asserted.

**`berrywiki-render`** converts Markdown to HTML with comrak, escaping raw HTML
and neutralising dangerous URL schemes. **`berrywiki-serve`** is the three-pane
explorer and editor, with **no third-party dependencies at all**: a hand-rolled
blocking `std::net` server, no async runtime, no web framework.

## Deliberate absences

- **No JavaScript or TypeScript**, hand-written or generated. Whether
  *generated* client script may ever ship is an open decision (ADR-0007), and
  until it is ruled nothing in the codebase assumes an answer.
- **No async runtime and no web framework** in the server. It is a single-user
  localhost tool; the HTTP surface is the seam to swap later if that changes.
- **No database.** The file tree is the database.

## Reading further

Design reasoning lives in `docs/decisions/` as ADRs. Package-by-package state
is in `docs/execution/work-packages.adoc`, and known debt — including the
absence of the proofs the project intends to have — is in
`docs/execution/debt-register.adoc`.
