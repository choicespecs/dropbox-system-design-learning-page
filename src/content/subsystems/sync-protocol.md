---
navLabel: "Sync Protocol"
title: Sync Protocol — Detecting, Uploading & Propagating Changes
teaser: How does a client notice a file changed on disk, get its blocks to the server, and get every other device the user owns to converge on the same state?
category: data-flow
order: 2
techChoices: ["Filesystem Watcher (inotify/FSEvents)", "Local Index", "Commit Protocol", "Two-Way Sync", "Journal / Change Log"]
---

## Overview

Chunking (see Chunking, Hashing & Deduplication) answers "how does a
changed file become a set of blocks." This subsystem answers the question
one layer up: **how does the client know a file changed at all, how does
it get those blocks and the fact that they changed durably onto the
server, and how does every other device the user owns end up with the same
file tree?** This is the actual "sync" in "file sync" — a continuous loop
of detect → diff → upload → commit → propagate → download, running on
every device, all the time, converging toward one consistent state without
a human ever pressing "sync."

## Detecting a Change

A client needs to know a file changed without re-scanning the entire
filesystem on a timer — that doesn't scale past a few thousand files and
adds seconds of latency to every edit.

- **Polling** — periodically walk the whole directory tree, compare
  modification times and sizes against a stored local index. Works
  everywhere, no OS dependency, but it's slow (a full walk of a large
  Dropbox folder takes real time) and has real latency (a change isn't
  noticed until the next poll).
- **OS-level filesystem watchers** — `inotify` on Linux, `FSEvents` on
  macOS, `ReadDirectoryChangesW` on Windows. The OS itself emits an event
  the instant a file is created, modified, or deleted, so the client reacts
  in milliseconds instead of waiting on a poll interval. This is what every
  production sync client actually uses; polling is reserved as a fallback
  for filesystems or platforms where a watcher isn't available (some
  network drives) or as a periodic reconciliation pass to catch anything a
  watcher missed (watchers can drop events under very high change volume).

```
OS filesystem event ──▶ Client's Local Index (path, mtime, size, last-known hash) ──▶ Changed? ──▶ Enqueue for chunking & upload
```

The **local index** is the client's own small database (SQLite, in
Dropbox's case) mapping every synced path to what the client last knew
about it — this is what lets the client answer "did this actually change"
cheaply, without re-hashing every file on every event.

## API Design

```
POST /files/{file_id}/versions
  Body: { block_hashes: [hash, ...], parent_version_id }
  -> 201 { version_id }  |  409 Conflict   (stale parent_version_id — see Conflict Resolution)

GET /changes?cursor={cursor}
  -> 200 { changes: [...], cursor }

GET /files/{file_id}/versions/{version_id}/blocks
  -> 200 [hash, ...]
```

`POST .../versions` atomically creates a new file version pointing at an
ordered block list, but only if `parent_version_id` still matches the
server's current version. `GET /changes` is the read path (download),
pulling everything that changed since the last time this device checked
in. `GET .../blocks` fetches which blocks a given version needs, so a
device can download only what it's missing. Every device calls the commit
endpoint and the changes endpoint continuously — commit is the write path
(upload), changes is the read path (download).

## Basic Approach — Full Poll, Full Re-upload

### How it works

Every device polls the server on an interval, downloads the full current
file tree metadata, and compares it against its own local index to figure
out what to fetch. On the upload side, any locally changed file is
re-uploaded in full.

```
Device ──▶ (interval) ──▶ GET /tree ──▶ diff against local index ──▶ download changed files in full
```

### Tradeoffs

- **Pro**: Dead simple — no persistent connection, no event stream to
  manage, easy to reason about and debug.
- **Con**: Latency is capped by the poll interval — a change made on one
  laptop won't show up on the phone until the next poll fires.
- **Con**: Every poll pulls the entire tree's metadata even when nothing
  changed, and every changed file is uploaded/downloaded whole — no reuse
  of Chunking's block-level dedup on the wire.

## Scaled Approach — Watchers + Block-Level Diff + Change Cursor

### How it works

Replace polling with OS filesystem watchers on the detect side. On the
upload side, use the local index plus Chunking's block hashing to send
only changed blocks. On the download side, replace "pull the whole tree"
with a **change cursor**: each device remembers the last change it
processed, and asks the server for only what happened since then.

```
FS event ──▶ Local Index diff ──▶ Chunker (changed blocks only) ──▶ POST /files/{file_id}/versions
Server change log ──▶ GET /changes?cursor=... ──▶ apply deltas locally ──▶ advance cursor
```

### Tradeoffs

- **Pro**: Latency drops from "next poll interval" to "milliseconds after
  the OS event fires."
- **Pro**: Both directions are now incremental — upload sends only changed
  blocks (Chunking), download pulls only changes since the last cursor, not
  the whole tree.
- **Con**: The client still has to *learn* that something changed on the
  server somehow — a cursor-based pull still needs a trigger to know when
  to pull. Left as pure polling of `GET /changes`, this reintroduces the
  same latency-vs-server-load tradeoff polling always has. That trigger is
  exactly what the Notification Service subsystem solves — a lightweight
  push telling a device "something changed, go call `GET /changes` now,"
  rather than the device guessing when to ask.

## Advanced Approach — Streaming, Two-Way Sync With a Journal

### How it works

Model every change — local or remote — as an entry in an ordered,
append-only **journal** (a per-user or per-namespace change log), rather
than as a diff against a snapshot. A device's sync state becomes just "the
last journal sequence number I've applied," and syncing is "replay journal
entries after that point, in order." Uploads append to the journal;
downloads replay from it. This is a genuinely two-way, continuously
streaming version of the same detect → diff → upload/download loop above,
with the journal as the single source of ordering truth that both
directions read from.

```
Local change ──▶ append to Journal (server) ──┐
                                               ├──▶ Journal is the ordered log
Remote change (other device) ──▶ append ───────┘         │
                                                           ▼
                                        Every device replays journal entries > its own cursor
```

### Tradeoffs

- **Pro**: Ordering is unambiguous — every device applies the same
  sequence of changes in the same order, which is what makes multi-device
  convergence actually provable rather than "usually works," and what
  conflict resolution (see Conflict Resolution & Versioning) builds on.
- **Pro**: A device that's been offline for days just replays from its old
  cursor — no special "long time offline" code path, it's the same
  mechanism as being offline for ten seconds.
- **Con**: The journal itself becomes a piece of critical, always-available
  infrastructure — if it's unavailable, no device can tell what changed,
  which is a stronger dependency than the basic approach's "server has a
  snapshot" model.
- **Con**: Journals grow forever in principle; need a compaction or
  truncation policy (e.g., once every active device's cursor is past a
  point, older entries can be dropped) so it doesn't grow unbounded.

## Tech Choices

- **inotify / FSEvents / ReadDirectoryChangesW** — OS-native filesystem
  watchers, the standard way to detect changes without polling.
- **Local SQLite index** — a small embedded database per client mapping
  path → last-known state, used to distinguish a real change from a no-op
  (e.g., a file just touched but not edited).
- **Change cursor** — an opaque, monotonically advancing pointer a device
  holds, letting it ask for "everything since X" instead of re-diffing a
  full snapshot.
- **Append-only journal** — the production pattern for giving multiple
  writers (devices) a single, unambiguous order of events to converge on.

## How to Vocalize This in an Interview

Frame this subsystem as the thing that turns "chunking" and "a database"
into an actual sync product: name the loop explicitly — detect, diff,
upload, propagate, download — and say which piece of infrastructure each
step depends on (OS watcher for detect, Chunking for diff/upload, the
journal for propagate, the change cursor for download). When asked "how do
you know when to check for updates," don't answer with a polling interval
as the final answer — name it as the basic version, then hand off cleanly
to the Notification Service subsystem as the actual trigger, which is the
detail that shows you're thinking about the system as a set of
cooperating pieces rather than one monolithic sync loop.
