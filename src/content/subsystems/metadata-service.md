---
navLabel: "Metadata Service"
title: Metadata Service & the File/Folder Namespace
teaser: How do you store a mutable directory tree with billions of files in a database, and keep it fast once one user's namespace won't fit on one machine?
category: scaling
order: 1
techChoices: ["Materialized Path", "Namespace Sharding", "Consistent Hashing", "Internal RPC (gRPC)", "Two-Phase Commit", "Read Replicas"]
---

## Overview

Blocks (see Chunking, Hashing & Deduplication) are anonymous — a block
store has no idea a hash means "page 3 of Sarah's résumé." The **metadata
service** is what gives blocks meaning: it owns the directory tree, the
mapping from a human path like `/Photos/2024/beach.jpg` to a file, and the
mapping from a file to its current (and past) ordered list of block
hashes. Every operation a user actually thinks of — "rename this folder,"
"see who this file is shared with," "what did this look like yesterday" —
is a metadata operation, not a block operation. This is also, in practice,
the part of the system under the most write pressure: block storage is
mostly append-only, but the metadata tree is edited constantly.

## Modeling a Directory Tree in a Database

A filesystem tree is a natural fit for a database schema, but "natural"
and "fast at scale" pull in different directions once folders can be
deeply nested and moved around.

- **Adjacency list** — each row stores just its direct `parent_id`.
  Trivial to insert or move a node (update one `parent_id`), but listing
  everything under a folder (`/Photos` and all its descendants) requires a
  recursive query walking the tree level by level — expensive at depth.
- **Materialized path** — each row stores its full path as a string or
  array (`/Photos/2024/beach.jpg`), or an ancestor list. Listing a
  subtree becomes a fast indexed prefix query (`WHERE path LIKE
  '/Photos/2024/%'`) instead of a recursive walk. The cost lands on
  *moves*: renaming `/Photos` to `/Pictures` means rewriting the path on
  every descendant row, not just one row.
- **Nested set model** — each row stores a `(left, right)` interval such
  that a node's descendants are exactly the rows whose interval falls
  inside its own. Extremely fast subtree reads (a single range condition),
  but every insert or move touches the interval values of many sibling
  rows, making writes expensive — a poor fit for a tree that's edited this
  often.

The practical choice for a sync product is **materialized path**, because
reads (`list this folder`, `does this path exist`) vastly outnumber moves,
and a move — while more expensive than an adjacency-list update — is still
a bounded, single-transaction operation, unlike nested-set's write cost.

## API Design

```
GET /metadata?path={path}
  -> 200 { file_id, type, current_version_id, ... }

GET /folders?path={path}
  -> 200 [entries, ...]                   -- prefix query over materialized path

POST /files/{file_id}/versions
  -> same endpoint Sync Protocol commits new versions through — see that subsystem

POST /files/move
  Body: { path, new_path }
  -> 200                                   -- rewrites the materialized path prefix

DELETE /files?path={path}
  -> 200                                   -- soft delete; see Conflict Resolution & Versioning
```

## Database Schema

```sql
CREATE TABLE files (
  file_id       BIGINT PRIMARY KEY,
  namespace_id  BIGINT NOT NULL,       -- which sharding unit this file belongs to (see below)
  path          TEXT NOT NULL,         -- materialized path, e.g. /Photos/2024/beach.jpg
  type          TEXT NOT NULL,         -- 'file' | 'folder'
  current_version_id BIGINT,
  deleted_at    TIMESTAMPTZ,
  UNIQUE (namespace_id, path)
);
CREATE INDEX idx_files_path_prefix ON files (namespace_id, path text_pattern_ops);

CREATE TABLE file_versions (
  version_id    BIGINT PRIMARY KEY,
  file_id       BIGINT NOT NULL REFERENCES files(file_id),
  parent_version_id BIGINT,            -- forms the version history chain
  created_at    TIMESTAMPTZ NOT NULL,
  size_bytes    BIGINT NOT NULL
  -- block list itself lives in file_blocks, keyed by version_id (see Chunking)
);
```

## Basic Approach — Single Database, One Table Per Object Type

### How it works

One `files` table, one `file_versions` table, all users' data in the same
database on one machine, path lookups via the materialized-path index
above.

```
Client ──▶ Metadata API ──▶ Single Postgres instance (files + file_versions)
```

### Tradeoffs

- **Pro**: Simple, strongly consistent — a move or rename is one ACID
  transaction with no cross-machine coordination.
- **Con**: One machine's write throughput and storage caps the entire
  product's file count and edit rate. Billions of files and constant
  concurrent edits from millions of users will not fit.

## Scaled Approach — Shard by Namespace

### How it works

Split the metadata database across many machines, sharded by
**namespace** — a namespace being one user's personal storage, or one
shared folder. Route every request by `namespace_id` through consistent
hashing. Crucially, sharding by namespace (not by individual file) means
an entire directory tree — and every operation that touches multiple
files in it, like a folder move — stays on one shard.

The client still only ever sees the one public REST call (`GET
/metadata`, `POST /files/move`, etc.) — the router-to-shard hop is
**internal RPC**, not a second public HTTP round trip:

```
Client ──▶ [public REST] ──▶ Router (hash namespace_id) ──▶ [internal RPC] ──▶ Shard owning that namespace ──▶ files + file_versions for that namespace only
```

### Tradeoffs

- **Pro**: Write throughput and storage now scale with shard count instead
  of being capped by one machine.
- **Pro**: Because a namespace's entire tree lives on one shard, a folder
  move or rename stays a single-shard transaction — no distributed
  transaction needed for the common case.
- **Con**: A shared folder with a huge number of members, or one user with
  an enormous personal namespace, still concentrates all its load onto one
  shard — namespace-level sharding trades "even by file count" for "even
  by namespace," which isn't the same thing when namespace sizes are
  wildly uneven (a hot celebrity's shared folder vs. a typical user).
- **Con**: An operation that spans two namespaces — moving a file *out* of
  a shared folder into personal storage — now needs cross-shard
  coordination.

## Advanced Approach — Cross-Shard Moves, Journal Integration, Read Replicas

### How it works

Three refinements on top of namespace sharding:

- **Two-phase commit for cross-namespace moves**: when a file moves
  between namespaces (different shards), coordinate the delete-from-source
  and insert-into-destination as a two-phase commit, so a crash mid-move
  can't leave the file existing in neither namespace (lost) or both
  (duplicated).
- **Per-shard journal integration**: every metadata write also appends to
  that namespace's change journal (from Sync Protocol) in the same
  transaction, so "the write succeeded" and "the write is visible to
  other devices via `GET /changes`" can never disagree.
- **Read replicas per shard**: `GET /folders` and `GET /metadata` reads vastly
  outnumber writes; route reads to asynchronously-replicated followers of
  each shard, keeping writes on the primary, to scale read throughput
  independently of write throughput.

```
Write ──▶ Shard Primary (files/file_versions write + journal append, one transaction) ──▶ replicates to
Read  ──▶ Shard Read Replica (GET /folders / GET /metadata)
```

### Tradeoffs

- **Pro**: Cross-namespace moves become safe instead of best-effort.
- **Pro**: Coupling the metadata write to the journal append in one
  transaction removes an entire class of "metadata says X but no device
  ever heard about it" bugs.
- **Pro**: Read replicas absorb the read-heavy `GET /folders`/`GET /metadata`
  traffic without adding load to the shard doing all the writes.
- **Con**: Reads from a replica are asynchronously replicated, so a client
  can briefly see stale metadata right after its own write if routed to a
  lagging replica — usually solved by routing a client's own
  read-after-write back to the primary for a short window.

## Tech Choices

- **Materialized path** — the schema shape that makes subtree listing a
  fast prefix query, accepting a bounded-cost rewrite on move as the
  tradeoff, since reads dominate writes.
- **Namespace-based consistent hashing** — sharding unit chosen to match
  the unit that operations (folder moves, tree listings) actually operate
  over, not an arbitrary hash of file ID.
- **Internal RPC (gRPC)** — the router-to-shard hop is a service-to-service
  call, not a second public HTTP round trip; the client only ever sees
  one REST call regardless of how many internal hops it took to serve it.
- **Two-phase commit** — the standard mechanism for a write that must
  atomically span two shards.
- **Read replicas** — the standard way to scale a read-heavy workload
  without adding write-path latency.

## How to Vocalize This in an Interview

Start from the schema question directly — "how do I store a mutable tree in
a table" — and walk through adjacency list, materialized path, and nested
set as three real options with different read/write tradeoffs, landing
explicitly on materialized path because reads dominate. Then move to
sharding, and make the *unit* of sharding a deliberate choice you name out
loud: "I shard by namespace, not by individual file, because the
operations that matter — listing a folder, moving a subtree — need to stay
on one machine." That's the sentence that shows you're not just repeating
"shard the database" as a reflex, but reasoning about what has to stay
co-located for this specific access pattern.
