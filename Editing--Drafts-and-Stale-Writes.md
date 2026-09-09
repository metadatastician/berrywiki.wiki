<!-- berrywiki
id: 0197a1c0-0000-7000-8000-000000000005
parent: 0197a1c0-0000-7000-8000-000000000004
position: 10
kind: page
tags:
  - editor
  - safety
archived: false
-->

# Drafts and Stale Writes

BerryWiki would rather refuse a save than overwrite something it did not know
about. This page explains what you will see when that happens, and why nothing
you typed is ever thrown away.

## Why a save gets refused

Two separate things are checked, and both are needed.

**Someone changed the file on disk.** You opened the editor, then edited the
same page in a text editor, or `git pull` brought in a change. BerryWiki
fingerprints every file when it loads and refuses to write over a file whose
fingerprint no longer matches.

**Someone changed the page since your editor was opened.** This is the subtler
one. After any save, BerryWiki reloads and re-fingerprints — so if you had two
editor tabs open and saved the first, the disk fingerprint would now look
perfectly current to the second tab, and saving it would silently discard the
first save. Each editor therefore carries a hash of the page as it was when
that tab was opened, and a save whose hash no longer matches is refused.

## What you see

The editor comes back with a conflict banner, and:

- **your text is still in the textarea**, exactly as you typed it;
- **your text has also been saved as a draft**, so even closing the tab loses
  nothing;
- a **Reload the wiki from disk** button.

Reload, and the editor reopens on your draft over the refreshed page, so you
can merge the two by hand and save. There is no automatic merge — deciding
which version wins is a judgement BerryWiki will not make for you.

This is not autosave sneaking in through the back door. You pressed Save; that
is an explicit action, and keeping its payload when the write is refused is the
no-data-loss rule, not a silent background write.

## Drafts

A draft is the pending source for one page: opaque text in, opaque text out.
It is created by **Save draft**, or by a refused Save as above. It is cleared
by a successful Save, by **Discard draft**, or by deleting the page.

Drafts are stored under `$XDG_STATE_HOME/berrywiki/<repo-id>/drafts/`, where
`<repo-id>` is a stable hash of the wiki's path. Consequences worth knowing:

- Drafts are **per-machine**. They do not sync, and they are not in git.
- Moving your wiki folder changes the repo id, so its drafts will not be found.
- If the state directory cannot be resolved, the editor still works and says
  so — Save-draft is simply unavailable rather than silently broken.

## Known limits

The disk fingerprint is modification time plus length. An edit that changes
neither — the same number of bytes written within the same filesystem tick —
would slip past it. This is documented rather than hidden; upgrading to a
content hash is on the list.

A second `berrywiki serve` against the same wiki is no longer a hazard: the
writer lock refuses it and names the process holding the wiki. The fingerprint
above is what still guards against a writer the lock cannot see — your own
editor, a script, or `git` writing into the clone directly.
