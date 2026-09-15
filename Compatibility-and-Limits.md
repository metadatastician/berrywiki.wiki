<!-- berrywiki
id: 0197a1c0-0000-7000-8000-000000000007
parent: null
position: 50
kind: page
tags:
  - honesty
  - reference
archived: false
-->

# Compatibility and Limits

Read this before trusting BerryWiki with a wiki you care about.

## The GitHub behaviours it assumes are not yet verified

BerryWiki's design rests on several things being true of GitHub.com Wikis:

- HTML comments are stripped from rendered wiki output, so the metadata block
  is invisible to a normal reader;
- `_Sidebar.md` is rendered as navigation on every page;
- wiki filenames map to page titles the way the flat `--` scheme assumes;
- a fine-grained personal access token can clone and push `<repo>.wiki.git`.

**None of these has been tested against a live GitHub wiki.** They are recorded
in `docs/compatibility/github-wiki.adoc` as a hypothesis list, and the spikes
that would confirm them are credential-gated work that has not been done.

This page exists because that is worth saying plainly rather than burying. The
design may be right — it is not yet *shown* to be right.

## What is not implemented

| | |
|---|---|
| In-app conflict *resolution* of bodies and metadata | Conflicts *are* detected, classified into seven kinds and presented per page with ancestor, ours and theirs. A sidebar-only clash is concluded in-app by regeneration. But BerryWiki will not merge two page bodies or two metadata blocks for you — those you finish in git. Commit, fetch, fast-forward and push all work in-app. See [Syncing and Conflicts](Syncing-and-Conflicts). |
| Editing a `--github` mirror | Read-only. The editor works against a local folder. |
| Zim import | Not started. CherryTree `.ctd` import works; `.ctb`, `.ctz` and `.ctx` are refused by name rather than half-handled. |
| Packaging, proofs | Not started. There are **no proofs** despite the intent to have them. |

## Concurrency

There **is** now a lock between processes: one clone has at most one BerryWiki
writer at a time, enforced by an OS advisory lock held by `serve` for its
lifetime and by a CLI mutation for its duration. A second writer is refused and
told who holds the wiki. The operating system releases the lock however the
holder exits, so there is no stale lock to clear.

What it does **not** cover is anything that is not BerryWiki. Your own editor,
a script, or a `git` command writing into the same clone is not a participant
in the lock, and the stale-write guard narrows that window without closing it.

## The stale-write blind spot

File change detection uses modification time plus length. An edit that changes
neither would not be noticed. In practice this needs an edit of exactly equal
length within the same filesystem tick, but it is a real hole and is documented
rather than hidden.

## What it does guarantee

Set against the above, these are tested rather than hoped for:

- A page file is never left half-written; a crash mid-move leaves both copies,
  never neither.
- A refused save never discards your text.
- Re-saving an unchanged page produces no diff.
- Malformed metadata produces a diagnostic, never a panic and never a
  destroyed page.
- No `<script>` is ever served.
- Deleting BerryWiki's metadata block leaves a perfectly ordinary wiki.
