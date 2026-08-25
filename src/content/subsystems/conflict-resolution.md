---
navLabel: "Conflict Resolution"
title: Conflict Resolution & Versioning
teaser: Two devices edit the same file while offline — how do you reconcile that without silently losing either person's work?
category: auxiliary
order: 1
techChoices: ["Optimistic Concurrency Control", "Conflicted Copy", "Version Chain", "Soft Delete", "Garbage Collection"]
---

## Overview

Every subsystem so far assumes one device makes a change and it flows
cleanly to the server. Real usage breaks that assumption constantly: a
laptop edits a file offline on a plane, a desktop edits the same file at
the same time, both reconnect within seconds of each other. This
subsystem is about what happens at that exact moment — how the system
detects two writes raced, and what it does instead of either silently
dropping one person's edit or corrupting the file.

## Detecting a Conflict

The mechanism is **optimistic concurrency control**, using the
`parent_version_id` already introduced in Sync Protocol's
`POST /files/{file_id}/versions`: every commit names the version it's
building on top of. A commit only succeeds if the server's current
version for that file still matches the client's stated parent — if
another device already committed a newer version in the meantime, the
parent no longer matches, and the server rejects the commit rather than
silently overwriting.

```
Device A: POST .../versions {blocks_A, parent_version=17} ──▶ server current version is still 17 ──▶ 201, becomes version 18
Device B: POST .../versions {blocks_B, parent_version=17} ──▶ server current version is now 18 ──▶ 409 Conflict (stale parent)
```

This is the same pattern as an optimistic-lock `WHERE version = ?` update
in a normal database — cheap, no locks held during the edit itself, and it
correctly identifies *that* a conflict happened. What to do once it's
detected is the actual design decision.

## API Design

```
POST /files/{file_id}/versions
  Body: { block_hashes: [hash, ...], parent_version_id }
  -> 201 { version_id }  |  409 Conflict

POST /files
  Body: { path: "<name> (conflicted copy).<ext>", block_hashes: [hash, ...] }
  -> 201 { file_id, version_id }          -- uploads the losing version as a new file, on 409

GET /files/{file_id}/versions
  -> 200 [{ version_id, created_at, size }, ...]

POST /files/{file_id}/restore
  Body: { version_id }
  -> 200 { new_version_id }                -- makes an old version current again, as a new version
```

## Basic Approach — Last-Write-Wins

### How it works

On a rejected commit, the client simply retries with the *current* server
version as the new parent, overwriting whatever the other device wrote,
based on whichever commit happens to land second.

```
Device B: commit rejected (stale parent) ──▶ retry with parent=18 ──▶ overwrites Device A's version 18 ──▶ becomes version 19
```

### Tradeoffs

- **Pro**: Trivial to implement — no new concept beyond "just retry with
  the latest parent."
- **Con**: Silently destroys one user's edit with zero indication anything
  was lost. For a file sync product, this is close to the worst possible
  failure mode — users trust the system specifically to never lose their
  work.

## Scaled Approach — Conflicted Copy

### How it works

On a rejected commit, instead of overwriting, the client keeps *both*
versions: the server's current version stays as the file at its original
path, and the client's local (losing) version is saved alongside it under
a new name — e.g. `report.docx` and `report (Bob's conflicted copy
2026-08-21).docx`. Both are visible to the user, who resolves it manually
by comparing and merging or deleting one.

```
Device B: commit rejected ──▶ keep server's version at original path
                           ──▶ upload local version as a new file: "<name> (conflicted copy).<ext>"
```

### Tradeoffs

- **Pro**: Never silently loses data — this is the actual production
  behavior in Dropbox and Google Drive, and it's the answer that should be
  named directly when this question comes up in an interview.
- **Pro**: No merge logic needed on the server side at all — resolution is
  punted to the human, who has full context on which version actually
  matters.
- **Con**: Creates visible clutter for users who conflict often (e.g., a
  shared spreadsheet edited by many people at once generates a pile of
  conflicted copies) — annoying, but a strictly safer failure mode than
  silent data loss.
- **Con**: Doesn't attempt any automatic merge even when one would be
  trivial and safe (e.g., two edits to completely different parts of a
  large text file) — it treats every conflict identically regardless of
  whether the underlying changes actually overlap.

## Advanced Approach — Version Chains, Soft Delete & Garbage Collection

### How it works

Two extensions that make conflicted-copy handling sustainable long-term
rather than just correct in the moment:

- **Full version chain with restore**: every commit — not just conflicts —
  creates a new `file_version` row linked via `parent_version_id`, forming
  a full history. `GET .../versions` and `POST .../restore` (from the API above) let a
  user browse and roll back to any prior point, which is also what makes
  "restore this file to before the conflict" a first-class recovery path,
  not just a manual re-download of the conflicted copy.
- **Soft delete + reference-counted garbage collection**: deleting a file
  (or an old version) doesn't immediately reclaim its blocks — it marks
  the `file_versions` row `deleted_at` and keeps it (and the "restore from
  trash" UI) available for a retention window (e.g., 30 days). Only once a
  version passes that window does a background job decrement the
  `refcount` (from Chunking) on each of its blocks, physically deleting
  any block whose refcount hits zero. This is what prevents both premature
  data loss on accidental delete and unbounded storage growth from every
  version of every file being kept forever.

```
delete/old version ──▶ mark deleted_at, keep row ──▶ (30 days pass) ──▶ GC job decrements block refcounts ──▶ refcount=0 blocks physically removed
```

### Tradeoffs

- **Pro**: Version history and trash recovery become the same underlying
  mechanism as conflict handling — one system, not three bolted together.
- **Pro**: Storage cost is bounded by the retention window instead of
  growing forever, while still giving users a real safety net.
- **Con**: The GC job itself is now a piece of infrastructure that must be
  correct — a bug that decrements a refcount for a block still referenced
  elsewhere would physically delete data a different file version still
  needs. It has to be conservative and auditable, not just "run on a
  timer."
- **Con**: Retention windows cost real storage at scale — every version of
  every file, kept for 30 days, multiplied across hundreds of millions of
  users, is a deliberate cost/safety tradeoff worth naming explicitly
  rather than assuming storage is free.

## Tech Choices

- **Optimistic concurrency control (`parent_version_id`)** — cheap
  conflict *detection* with no locks held during an edit, the same pattern
  as a version-column optimistic update in any relational database.
- **Conflicted copy** — the actual production resolution strategy in both
  Dropbox and Google Drive; correctness (never silently lose data) is
  prioritized over convenience.
- **Version chain (`parent_version_id` linking)** — the same field used
  for conflict detection doubles as the backbone of version history.
- **Reference-counted GC with a retention window** — bounds storage growth
  from keeping full version history and trash, without immediately
  destroying data on delete.

## How to Vocalize This in an Interview

Lead with the detection mechanism before the resolution policy — say
"every commit names its parent version, so the server can tell when two
writes raced" — since that's the reusable, precise piece. Then present
last-write-wins only as the naive baseline you're explicitly rejecting,
and land on conflicted-copy as the real answer, stating directly *why*:
"for a product whose entire value proposition is never losing a user's
file, silent overwrite is the wrong failure mode even though it's simpler
to build." If asked about storage cost, connect version history and
garbage collection back to the refcounting from Chunking — showing that
"keep every version" and "eventually reclaim space" are the same
mechanism, not two separate systems, is what signals a coherent design
rather than a list of disconnected features.
