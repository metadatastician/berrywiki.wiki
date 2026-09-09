<!-- berrywiki
id: 0197a1c0-0000-7000-8000-000000000002
parent: null
position: 10
kind: page
tags:
  - guide
archived: false
-->

# Getting Started

## Install

You need Rust 1.85 or newer. Nothing else — no Node, no database, no container
runtime.

```sh
git clone https://github.com/metadatastician/berrywiki.git
cd berrywiki
cargo build --release
```

The binary lands at `target/release/berrywiki`.

## Point it at a wiki

A GitHub wiki is an ordinary git repository. Clone yours:

```sh
git clone https://github.com/OWNER/REPO.wiki.git my-wiki
berrywiki serve my-wiki
```

Open <http://127.0.0.1:8080>. You get three panes: the page tree, the page
itself, and an outline with backlinks.

To try it without touching a real wiki, the repository ships a fixture
notebook:

```sh
cargo run -p berrywiki-cli -- serve fixtures/test-wiki
```

## The other commands

```sh
berrywiki check my-wiki              # tree + diagnostics; exit 1 on any error
berrywiki sidebar my-wiki --write    # regenerate _Sidebar.md
berrywiki serve --github OWNER/REPO  # mirror a GitHub wiki (read-only)
berrywiki backup my-wiki ./backups   # recoverable copy: bundle + drafts + journal
berrywiki restore ./backups my-wiki  # rebuild a wiki from that copy
berrywiki import notes.ctd my-wiki   # CherryTree notebook; reports, writes nothing
```

`check` is the one to run in anger. It reports broken links, missing parents,
cycles and duplicate ids, and exits non-zero if any of them are errors — so it
works as a pre-commit hook or a CI step on your wiki repo.

For a private wiki, supply a token through the environment, never as an
argument:

```sh
BERRYWIKI_GITHUB_TOKEN=ghp_… berrywiki serve --github OWNER/REPO
```

Passing it as a flag would leave it in your shell history and in the process
list, so BerryWiki does not accept one.

## Backing up, and getting it back

```sh
berrywiki backup my-wiki ./backups-2026-09-09
berrywiki restore ./backups-2026-09-09 my-new-wiki
```

A backup is a directory holding three things: a git bundle of all committed
history, your drafts, and the operation journal. Two refusals are deliberate
and worth knowing before you script this:

- **`backup` refuses a dirty working tree.** A bundle carries committed history
  only, so backing up over uncommitted edits would silently omit them. Commit
  first, or accept that the backup is of the last commit.
- **`restore` refuses a folder that already has contents.** It rebuilds into a
  new folder, sets the remote from the recorded origin, and puts the drafts
  back under the new folder's own app state — remember drafts are keyed by the
  wiki's path, so this step is what stops a restore losing them.

The search index is not archived. It is derived data and is rebuilt on demand.

## Importing a CherryTree notebook

```sh
berrywiki import notes.ctd my-wiki           # report only
berrywiki import notes.ctd my-wiki --json    # the same report, machine-readable
berrywiki import notes.ctd my-wiki --apply   # actually write it
```

Without `--apply` nothing is written at all — the command tells you what the
notebook *would* become and stops. With `--apply` it still refuses rather than
overwrite: two siblings sharing a title, a page that already exists and did not
come from this same node, or a target folder that is not a git working tree
each stop the run **before the first write**, not partway through. An applied
import is one commit.

Re-running an import that already succeeded writes nothing, because every
imported page records the node it came from.

Only the plain `.ctd` format is read. `.ctb`, `.ctz` and `.ctx` are refused by
name rather than half-parsed — see [Decisions](Decisions) for why that line is
drawn where it is.

## Publishing your changes

BerryWiki writes to your working copy. Committing and pushing is still yours to
do:

```sh
cd my-wiki
git add -A && git commit -m "Notes from today" && git push
```

In-app commit and push exist in the sync engine but the conflict experience is
not finished — see [Roadmap](Roadmap).
