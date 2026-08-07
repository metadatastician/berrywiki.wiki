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
berrywiki check my-wiki            # tree + diagnostics; exit 1 on any error
berrywiki sidebar my-wiki --write  # regenerate _Sidebar.md
berrywiki serve --github OWNER/REPO  # mirror a GitHub wiki (read-only)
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

## Publishing your changes

BerryWiki writes to your working copy. Committing and pushing is still yours to
do:

```sh
cd my-wiki
git add -A && git commit -m "Notes from today" && git push
```

In-app commit and push exist in the sync engine but the conflict experience is
not finished — see [Roadmap](Roadmap).
