<!--
this page — what our version numbers mean, and when each part moves.

Written because "why 0.2.0 and not 0.1.1?" came up while tagging the retro build,
and the answer is a convention rather than a preference. Short on purpose: the
rules fit on one screen, and a versioning policy nobody can hold in their head is
a policy nobody follows.
-->

# Versions

We use **semantic versioning** — `MAJOR.MINOR.PATCH`, as in `v0.2.0`.

## What the three parts are for

Three numbers instead of one because they answer a question a single counter
cannot: **what breaks if I upgrade?**

| Part | Moves when | What it promises |
|---|---|---|
| **PATCH** — `0.2.`**`1`** | bug fixes only | nothing changes except the bug |
| **MINOR** — `0.`**`3`**`.0` | new features, backwards compatible | what you already use still works |
| **MAJOR** — **`1`**`.0.0` | breaking changes | something you depended on is gone or different |

"v47" tells you a build is newer. It does not tell you whether upgrading costs you
an afternoon. That is the whole reason for the extra two numbers.

When a release contains several kinds of change, **the highest one wins**: a
release with new features and bug fixes is a MINOR bump, not both.

:::{admonition} A worked example from this repo
:class: tip
`v0.2.0` covered 30 commits: the WT901 and NFC agents, QoS 1 end to end, the
coach's release and unlink controls, `ea-reset`, `ea-rotate`, and a pile of fixes.

It was tagged MINOR rather than PATCH because it **added** things — new endpoints,
new commands. Nothing was removed or reshaped, so it was not MAJOR either. The
count of commits had nothing to do with it; thirty bug fixes would still have been
a PATCH.
:::

## Why we are still on `0.x`

The leading zero is itself a statement: **the shape may still change under you.**
Under semantic versioning, `0.x` is explicitly the unstable phase — even a
breaking change only moves the MINOR number while the major is zero.

We stay on `0.x` until the minimum viable product is finished (see `1.0.0` below).
Until then, each release adds a piece of it, and anything already built may still be
reshaped.

## One version line, and what "compatible" means

This repository carries **one** version line. The gym box and the hosted version are
the same code ({doc}`../../journal/core/remote/deployments`), so they are released together under the
same number. The line continues from `v0.2.0`, which this repository's history already
contains; starting again at `v0.1.0` would put two different releases under one name.

**The release number does not decide whether two installations can work together —
the database schema does.** Copying a program between a gym box and the hosted service
requires both to be on the same schema ({doc}`../../journal/core/remote/databases`), which is the
newest migration in `django/event_handler/migrations/`. Two installations on the same
schema are compatible even if their release numbers differ.

So every release tag names its schema, in its message:

```
Schema: migration 0022
```

## What `1.0.0` means

**`1.0.0` is the first complete minimum viable product**: the first version a school
that is not ours can run day to day, from setting up its racks to its coaches' reports,
with its data backed up.

Which specs make up the MVP is decided spec by spec, and listed in the specs index
(`specs/README.md`). When the last of them is released, the release candidates below
start, and they end in `1.0.0`.

It is also a **promise of stability**, and the promise is the expensive part: after it,
breaking anything costs a MAJOR bump and every school has to care. Specs after the MVP
add to it as `1.x` releases.

While the first school tries the finished MVP, its releases are `v1.0.0-rc.1`,
`-rc.2` and so on (pre-releases, below), and the one they settle on is tagged `v1.0.0`.

## What gets a tag

**Only releases.** A version tag marks a commit on `main`, the code schools actually run.
Work on a feature branch, a pull request into `SprintBranch`, and a spec
that is only planned never get a version number.

- Starting with Spec 13, use the numbered spec for the **MINOR** and start the
  **PATCH** at zero: Spec 13 is `v0.13.0`, Spec 14 is `v0.14.0`. Internal build
  phases do not each get a release tag.
- Lettered add-ons and fixes increment the **PATCH** on that spec's line: 13b is
  `v0.13.1`; the next released add-on or fix on that line is `v0.13.2`. Newer add-ons
  are numbered to match: spec 20.4 is `v0.20.4`.
- **After `1.0.0`, spec numbers start again at 1.1**, and the number is the version:
  spec 1.1 is `v1.1.0`, spec 1.2 is `v1.2.0`. Fixes on that line move the **PATCH**, as before.
- Specs that hadn't shipped were renumbered on 2026-12-26 to follow this rule. Commits and code
  comments from before that date use the old numbers.
- A change that only reorganizes code, with no change anyone can see, never gets a
  version of its own. It goes out with the next release.

Earlier tags keep their original numbers.

## Every version says what's new

After an update, the app tells each person what changed for them. Those words are in one file,
`django/event_handler/whats_new.toml`, written before the tag:

- **Every version needs an entry**: its date and its news, or `nothing = true` when there is nothing to tell.
  A release without one stops (`scripts/check-whats-new.py`). The check reads the file as it is at the tag, so a
  later commit can't mend it, and no newer version goes out either: delete that tag, write the entry, and tag the next number.
- Each piece of news says who gets it (`coach`, `administrator`, `athlete`) and where (`online`, `gym box`).
- After an update, What's new opens by itself once, with a card for each version that person hasn't seen. A version
  with only `small = true` pieces doesn't open it; they are read with the next one that does.
- `dot` puts a white dot on the new thing itself, until that person has opened it. Take it out of the file once the
  thing is no longer new.

## Pre-releases: the `-rc.N` suffix

A suffix marks a version as **not the real thing yet**, and it sorts *below* the
release it precedes:

```
v0.1.0-rc.1  <  v0.1.0-rc.6  <  v0.1.0
```

Useful for "this is what we intend to ship, try it" without claiming it shipped.

:::{admonition} They are invisible to tooling that wants a stable version
:class: warning
Read the Docs builds its `stable` version from the highest **non-pre-release**
tag. With only `v0.1.0-rc.1` … `rc.6` in the repo, it had nothing to build from and
`stable` did not exist — the docs site had no released version at all until a plain
`v0.1.0` was tagged.

That behaviour is correct and not specific to Read the Docs. Package managers do
the same. If a tool seems to be ignoring your newest tag, check whether it is a
pre-release.
:::

## Known issue: signed out soon after signing in

**Fixed in `v0.20.5`.** In some earlier versions, a page that was closed or left open from an earlier
login could sign out the person who signed in after it, on the same device, within about a minute.
Nothing was lost and nobody got in who shouldn't have: people only had to sign in again.

| Version | What can happen |
|---|---|
| `v0.18.2` to `v0.20.4` | Coaches, athletes and rack tablets can be signed out, on a device where a coach was signed in before. A second tab with an older login can do it too |
| `v0.17.0` to `v0.18.1` | Milder: an athlete or a rack tablet can be signed out, in a tab where a coach signed out |
| `v0.15.1` to `v0.16.2` | Not tested. The page code behind it is the same, so expect the milder form |

**To avoid it on one of these versions:** after switching logins on a device, load the page again, and
close any other tabs of the app. After updating to `v0.20.5`, load each open page once.

## Tagging a release

```bash
git tag -a v0.3.0 -m "what changed, and what is knowingly incomplete"
git push origin v0.3.0
```

**A tag deploys once its commit is on `main`.** `release.yml` then builds that version's images
and moves every school on the remote server to it, the demo school first (a school on hold is
skipped). A tag on a commit that isn't on `main` yet waits. `main` moves forward by itself every
third day, or sooner by hand.

Annotated (`-a`), not lightweight, so the tag carries a message, an author and a
date of its own.

Three things worth putting in that message, from experience rather than principle:

**The schema version** — the newest migration, as above.

**What is knowingly incomplete.** `v0.2.0` records that the WT901 agent publishes
no reps without an opt-in flag, and that clearing a rack discards buffered reps.
Both are deliberate. Written down, they are decisions; left out, they read as bugs
somebody missed.

**Nothing that is only true today.** A tag is read months later, by someone who was
not in the room.

:::{admonition} Tags are not backups
:class: warning
A tag is a label on a commit, not a copy of it. If the commit stops being reachable
from any branch, the tag is the only thing keeping it alive — and deleting the tag
orphans it.

This repo had fifteen `p*-complete` tags in exactly that state: the merge phases
had been rebased, so those commits were on no branch at all. They were safe to
delete only because every one had a byte-identical tree already on `main`. That was
worth checking before deleting rather than after.
:::
