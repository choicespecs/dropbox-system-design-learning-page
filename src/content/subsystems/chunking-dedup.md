---
navLabel: "Chunking & Dedup"
title: Chunking, Hashing & Deduplication
teaser: How do you turn a file on disk into a set of blocks that can be uploaded incrementally, and deduplicated across every user in the system?
category: data-flow
order: 1
techChoices: ["SHA-256", "Content-Addressable Storage", "Fixed-Size Blocks", "Content-Defined Chunking", "Rolling Hash", "Refcounting"]
---

## Overview

The one idea underneath everything else in this design: **a file is not the
unit of storage — a block is.** Split every file into fixed-size chunks,
hash each chunk's contents, and store chunks in a **content-addressable**
blob store keyed by that hash. A file becomes nothing more than an ordered
list of hashes. This single choice is what makes the rest of the system
possible: uploading a 2GB file that changed by one paragraph means
re-uploading a handful of blocks instead of 2GB, two users who both drop
the same PDF into their Dropbox only pay for the block storage once, and
version history becomes cheap because an old version is just a different
ordered list of hashes, most of which are still shared with the new one.

## From File to Block List

Assume a client already has a file on disk and a way to detect it changed
(the sync subsystem's job — see Sync Protocol). The question this
subsystem exists to answer is: **how does that file's bytes become a list
of `(hash, blob)` pairs the client uploads, and how are those pairs kept
deduplicated across the entire system, not just across versions of one
user's one file?**

- **Whole-file hashing** — hash the entire file, store it as one blob keyed
  by that hash. Trivial to implement, but a single byte changing anywhere
  in the file produces a completely different hash, so the whole file has
  to be re-uploaded and re-stored — no incremental sync, no dedup below the
  file level.
- **Fixed-size chunking** — split the file into blocks of a fixed size
  (e.g., 4MB) at fixed byte offsets, hash each block independently. Cheap
  to compute and easy to reason about, but has one sharp edge covered
  below: inserting or deleting even one byte near the start of the file
  shifts every subsequent block's contents by one byte, so every block
  after the edit gets a new hash even though almost all of the underlying
  bytes are unchanged.
- **Content-defined chunking (CDC)** — instead of cutting blocks at fixed
  offsets, slide a rolling hash (Rabin fingerprint or Buzhash) across the
  byte stream and declare a block boundary wherever the rolling hash
  matches some pattern (e.g., its low N bits are all zero). Boundaries are
  a function of local content, not absolute position, so an insertion
  shifts only the one or two blocks around the edit — every block before
  and after that region still hashes identically to before.

```
File bytes ──▶ Chunker (fixed-offset or content-defined) ──▶ [hash_1, hash_2, ..., hash_n] ──▶ Upload blocks not already in the store
```

Everything below is about which of these three a real system picks, and
why the answer is more specific than "always use CDC."

## API Design

Chunking itself (`Chunker.split`) is entirely client-local — nothing to
call over the network for it. Everything past that point is a small,
plain REST surface over the block store, called directly by the client:

```
POST /blocks/check
  Body: { hashes: [hash, ...] }
  -> 200 { missing: [hash, ...] }

PUT /blocks/{hash}
  Body: raw block bytes
  -> 201 Created | 200 OK   (idempotent — a duplicate PUT just bumps refcount)

GET /blocks/{hash}
  -> 200, raw block bytes
```

`POST /blocks/check` is the call that makes deduplication actually pay
off across the network, not just on disk — a client sends the hashes for
every block in a file and gets back only the ones the server doesn't
already have, *before* uploading anything, so a file identical to one
already stored anywhere in the system (by any user) uploads zero bytes.

Other backend services need blocks too, but never through this public
surface — a pre-signed download URL (Sharing, Permissions & Public
Links) and the garbage collector (Conflict Resolution & Versioning) both
read and delete blocks via **internal RPC** straight to the block store,
not over this REST API:

```
BlockStore.Get(hash) -> blob        -- used internally to mint a pre-signed URL
BlockStore.DecrRef(hash) -> void    -- used internally by the GC job once a version is purged
```

## Database Schema

```sql
-- content-addressable block store — one row per unique block, ever
CREATE TABLE blocks (
  hash        CHAR(64) PRIMARY KEY,   -- SHA-256 of the block's bytes
  size_bytes  INT NOT NULL,
  storage_key TEXT NOT NULL,          -- pointer into the blob store (see Block Storage & Replication)
  refcount    INT NOT NULL DEFAULT 0, -- how many file versions currently reference this block
  created_at  TIMESTAMPTZ NOT NULL
);

-- a file version is just an ordered list of block hashes
CREATE TABLE file_blocks (
  file_version_id BIGINT NOT NULL,
  block_hash      CHAR(64) NOT NULL REFERENCES blocks(hash),
  block_index     INT NOT NULL,       -- this block's position within the file
  PRIMARY KEY (file_version_id, block_index)
);
```

`refcount` is what makes garbage collection possible later: a block is only
safe to physically delete once no `file_blocks` row anywhere references it
(covered in Block Storage & Replication).

## Basic Approach — Whole-File, Content-Addressed

### How it works

Hash the entire file with SHA-256. If a blob with that hash already exists
in the store, skip the upload entirely and just point the new file version
at the existing blob; otherwise upload the whole file as one blob.

```
File ──▶ SHA-256(whole file) ──▶ exists in store? ──▶ yes: link, no: upload whole blob
```

### Tradeoffs

- **Pro**: Simplest possible implementation — one hash, one blob, done.
  Already gets you file-level dedup (two users with the exact same file pay
  for storage once).
- **Con**: No incremental sync. Any change anywhere in a 2GB file means
  re-uploading and re-storing the full 2GB.
- **Con**: No dedup below the whole-file level — two files that are 99%
  identical (a document with one edited paragraph) are stored as two
  completely unrelated blobs.

## Scaled Approach — Fixed-Size Blocks

### How it works

Split every file into fixed-size blocks (Dropbox uses 4MB in production —
see below) at fixed byte offsets: bytes `[0, 4MB)`, `[4MB, 8MB)`, and so
on. Hash each block independently and dedup at the block level via
`POST /blocks/check`.

```
File ──▶ split at fixed 4MB offsets ──▶ hash each block ──▶ exists? skip : upload
```

### Tradeoffs

- **Pro**: A large file only needs its *changed* blocks re-uploaded and
  re-stored — editing one paragraph near the end of a 2GB video file
  re-uploads one 4MB block, not the whole file.
- **Pro**: Trivially parallelizable — blocks are independent, so a client
  can hash and upload many at once.
- **Con — the boundary-shift problem**: fixed offsets are anchored to
  absolute byte position. Inserting a single byte at offset 100 shifts
  every byte after it by one position, so every block boundary after that
  point now falls in a different place — blocks 2 through N all hash
  differently from before, even though almost all of their bytes are
  literally unchanged. An append-only edit (adding to the end of a log
  file) is fine; an insertion near the beginning defeats dedup almost
  entirely.

## Advanced Approach — Content-Defined Chunking

### How it works

Replace fixed offsets with a **rolling hash** (Rabin fingerprint or
Buzhash) computed over a sliding window as the chunker scans the byte
stream. A block boundary is declared wherever the rolling hash satisfies a
condition — e.g., its low 22 bits are all zero, which happens on average
once every 2^22 bytes ≈ 4MB, giving a similar average block size to the
fixed scheme above, but at content-determined positions.

```
Byte stream ──▶ slide window, compute rolling hash ──▶ boundary condition met? ──▶ cut block here
```

Because a boundary is a function of the *local* bytes under the window,
not the absolute offset, an insertion only changes the one or two block
boundaries immediately around it — every block before the edit and every
block sufficiently after it (once the window has slid past the insertion)
lands on the exact same boundaries and hashes as before.

### Tradeoffs

- **Pro**: Dedup survives insertions and deletions anywhere in the file,
  not just appends — this is what makes CDC the standard choice for tools
  like `rsync`, `restic`, and IPFS, where the two sides being diffed don't
  both have full local access to both versions.
- **Con**: Variable block sizes complicate storage bookkeeping slightly
  (blocks aren't a predictable size, which matters for blob-store packing).
- **Con**: Computing a rolling hash over every byte of every file is real
  CPU cost on the client, for a benefit that — as the next section
  explains — a system like Dropbox mostly doesn't need.

## Why Dropbox Actually Uses Fixed Blocks, Not CDC

This is worth naming explicitly, because it's a common wrong assumption:
Dropbox's production sync engine chunks files into **fixed 4MB blocks**,
not content-defined ones. The reason content-defined chunking exists at
all is to solve a problem Dropbox mostly doesn't have: `rsync`'s classic
use case is diffing a file against a *remote* copy neither side can fully
re-scan cheaply, so the rolling hash is doing the work of finding where
the two byte streams still agree without transferring the whole file.
Dropbox's client, by contrast, has **both the old and the new version of
the file sitting on local disk at the same time** — it doesn't need a
clever boundary-detection trick to find what changed; it can just diff the
two local files directly and see exactly which byte ranges differ. Fixed
4MB blocks are then simply the unit that diff gets rounded to. Content-
defined chunking earns its added CPU cost specifically in the case fixed
blocks handle badly — a byte inserted near the start of a huge file with
no other local copy to diff against — which is rarer in a sync client's
daily workload than it sounds.

## Tech Choices

- **SHA-256** — the standard cryptographic hash for content-addressing;
  collision probability is negligible at any realistic scale, and it's fast
  enough on modern hardware to hash every block of every file without being
  the bottleneck.
- **Content-addressable storage** — the blob store is keyed by hash, not by
  file path or file ID, which is what makes global, cross-user dedup free:
  the storage layer has no idea two different users' files share a block,
  it just sees the same hash requested twice.
- **Fixed-size blocks (4MB)** — the actual production choice, because the
  client diffs locally rather than over the network — see above.
- **Refcounting** — every block tracks how many file versions currently
  reference it, which is the mechanism that later makes garbage collection
  of orphaned blocks possible without a full storage scan.

## How to Vocalize This in an Interview

Open by naming the core insight before any diagram: "the unit of storage
is a block, not a file — a file is just an ordered list of block hashes."
That one sentence is what unlocks incremental sync, cross-user dedup, and
cheap version history as three consequences of the same decision, instead
of three separate features. When asked about fixed-size vs. content-
defined chunking, don't just pick one — explain the boundary-shift problem
fixed blocks have, *then* explain why Dropbox accepts that cost anyway
because its client has both file versions locally and can diff directly
instead of needing a rolling hash to find the diff blind. That's the
detail that shows you understand *why* a real system made the choice it
made, not just that you memorized the choice.
