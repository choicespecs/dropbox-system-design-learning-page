---
navLabel: "Sharing & Permissions"
title: Sharing, Permissions & Public Links
teaser: How does sharing a folder with someone turn into them syncing it as if it were their own, and how does a public link serve a file to someone with no account at all?
category: auxiliary
order: 2
techChoices: ["ACL / Membership Table", "Namespace Membership", "Internal RPC", "Pre-Signed URL", "Capability Token"]
---

## Overview

Everything so far treats a namespace (Metadata Service) as one user's
private tree. Sharing breaks that assumption in a specific, structured
way: a shared folder becomes a namespace with **multiple owning users**,
each of whose devices sync it exactly like personal storage — same
journal, same notification subscriptions, same block dedup — plus a
separate, much lighter-weight mechanism for handing a file to someone with
no account and no client installed at all: a public link.

## Two Different Problems Wearing One Name

- **Shared folders (member-based sharing)** — a folder becomes visible in
  every member's own Dropbox/Drive, syncs to their devices, and every
  member can edit it going forward. This needs real authorization checks
  on every operation and full integration with sync (a shared folder's
  changes have to flow through the same journal and notification path as
  personal files).
- **Public/shareable links (link-based sharing)** — a single file or
  folder gets a URL that grants read (or sometimes write) access to anyone
  holding the link, no account needed. This needs no ongoing sync
  integration at all — it's a one-shot, stateless "can this URL read this
  blob" check, closer to a signed download than to full sharing.

Treating these as the same mechanism at different permission levels is a
common design mistake — they have almost nothing in common
operationally, and conflating them leads to either over-engineering public
links with unnecessary auth machinery, or under-securing shared folders by
modeling them as "just a link with more permissions."

## API Design

```
POST /namespaces/{namespace_id}/members
  Body: { user_id, role: "viewer" | "editor" }
  -> 200

DELETE /namespaces/{namespace_id}/members/{user_id}
  -> 200

POST /links
  Body: { file_id, permission: "view" | "edit", expires_at? }
  -> 201 { url, token }

GET /links/{token}
  -> 302 redirect to a pre-signed blob URL   |   403
```

There's no client-facing "check access" endpoint. The access check is
called *internally*, by Metadata Service and Sync Protocol, on
essentially every request touching a shared namespace — hundreds of
times more often than any client-facing sharing call above. Putting it
behind a public HTTP hop would add a full network round trip to every
metadata read and every commit, so it's an internal RPC call instead:

```
Sharing.CheckAccess(namespace_id, user_id) -> role | none
  -- called by Metadata Service and Sync Protocol's request handlers,
     in-process or over internal RPC depending on deployment — never
     reachable from outside the backend, and never goes through the
     public REST layer at all
```

`GET /links/{token}` is the opposite case: called once, by an anonymous
browser with no account, and never touches the sync path at all.

## Database Schema

```sql
-- membership: who can access which namespace, and at what level
CREATE TABLE namespace_members (
  namespace_id  BIGINT NOT NULL,
  user_id       BIGINT NOT NULL,
  role          TEXT NOT NULL,       -- 'owner' | 'editor' | 'viewer'
  added_at      TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (namespace_id, user_id)
);

-- public links: a capability token, not a user identity
CREATE TABLE shared_links (
  token         CHAR(32) PRIMARY KEY,   -- random, unguessable
  file_id       BIGINT NOT NULL,
  permission    TEXT NOT NULL,          -- 'view' | 'edit'
  expires_at    TIMESTAMPTZ,
  created_by    BIGINT NOT NULL
);
```

## Basic Approach — Owner-Only ACL Check

### How it works

Every file has exactly one owner. Sharing means adding rows to
`namespace_members`; every metadata or sync operation looks up the
caller's role for that namespace and allows or denies accordingly.

```
Request(user_id, namespace_id) ──▶ SELECT role FROM namespace_members WHERE ... ──▶ role present? proceed : 403
```

### Tradeoffs

- **Pro**: Simple, correct authorization model — a straightforward lookup
  covers every case.
- **Con**: Every single metadata/sync request now does an extra
  authorization query — fine at low volume, but this is on the hot path
  of every read and write in the system, so it needs to be fast (see
  Scaled Approach).
- **Con**: No support yet for the "anyone with the link" case at all —
  link-based access still requires an account and an explicit membership
  row, which is the wrong model for handing a file to an outside
  collaborator with no account.

## Scaled Approach — Cached ACLs + Namespace Integration

### How it works

Cache the internal access-check result (short TTL, invalidated on
membership change) since the same user repeatedly hits the same namespace
across a sync
session. On the sync side, treat a newly shared folder as if the new
member's client just discovered a new namespace: it gets its own entry in
that device's local index, its own subscription in the Notification
Service, and its changes flow through the same journal as the owner's —
sharing isn't a special sync mode, it's "this namespace now has two
owners," which every other subsystem already handles correctly once
membership says so.

```
Add member ──▶ namespace_members row ──▶ new member's client discovers namespace ──▶ subscribes to journal + notifications, same as any namespace
Access check ──▶ cache hit? use cached role : query + cache with short TTL
```

### Tradeoffs

- **Pro**: Sharing requires zero special-casing in Sync Protocol,
  Metadata Service, or Notification Service — they already work per-
  namespace and per-member; sharing just adds a row and lets the existing
  machinery pick it up.
- **Pro**: Caching keeps the extra authorization check from being a
  meaningful tax on every hot-path request.
- **Con**: Cache invalidation on `DELETE /namespaces/{id}/members/{user_id}` has to be immediate and
  reliable — a stale cached "still has access" entry after someone is
  removed from a shared folder is a real security bug, not just a
  freshness inconvenience like most other caches in this system.

## Advanced Approach — Public Links via Pre-Signed URLs

### How it works

A public link never grants access through the membership/ACL path at all
— it's a **capability token**: possessing the unguessable `token` in
`shared_links` *is* the authorization, with no user identity involved.
`GET /links/{token}` validates the token (exists, not expired, permission
level) and returns a **pre-signed URL** — a time-limited, cryptographically
signed URL pointing directly at the blob in the block/storage layer,
generated on demand so the anonymous requester downloads the actual bytes
directly from storage instead of proxying through the application
servers.

```
Anonymous browser ──▶ GET /links/{token} ──▶ validate token, not expired ──▶ generate pre-signed blob URL (5 min TTL) ──▶ 302 redirect
                                                                                                    │
                                                                                                    ▼
                                                                          Browser downloads directly from blob storage
```

### Tradeoffs

- **Pro**: Public link traffic never touches the metadata database or the
  sync path at all — it's isolated to a token lookup and a storage-layer
  redirect, so a viral public link can't put load on infrastructure shared
  users depend on for sync.
- **Pro**: The pre-signed URL's short TTL means even a leaked download URL
  (copy-pasted somewhere, cached by a proxy) stops working quickly, without
  needing to revoke anything.
- **Con**: Revoking a link (`expires_at` in the past, or deleting the row)
  only stops *future* `GET /links/{token}` calls — a pre-signed URL already
  handed out remains valid until its own short TTL expires, an unavoidable
  small window given the whole point is that it's checked once and then
  used directly.

## Tech Choices

- **Namespace membership table** — sharing modeled as "this namespace has
  more than one member," reusing every existing per-namespace mechanism
  instead of inventing a parallel one.
- **Cached ACL checks with short TTL** — keeps authorization off the
  critical-path latency budget while staying correct enough for a
  permission model.
- **Internal RPC** — the access check itself is a service-to-service call
  from Metadata Service and Sync Protocol, never a public endpoint; it
  runs on every request touching a shared namespace, which is exactly why
  it can't afford to be a public HTTP hop.
- **Capability tokens (unguessable, bearer-style)** — the standard model
  for "anyone with this specific link" access, deliberately decoupled from
  user identity.
- **Pre-signed URLs** — the standard way to let a client fetch a blob
  directly from storage without proxying bytes through the application
  tier, and without requiring the client to have real storage credentials.

## How to Vocalize This in an Interview

Split this into two problems out loud before designing either one:
"member-based sharing needs to integrate with sync — it's really just a
namespace with more than one owner. Public links don't need sync
integration at all — they're a stateless, one-shot capability check
against the blob store." That framing is the answer itself, more than any
individual mechanism — naming that these are different problems is what
prevents the common mistake of trying to force public links through the
same ACL machinery shared folders need. For the public-link deep dive,
lead with pre-signed URLs and explain why: anonymous traffic on a viral
link should never be able to add load to the same database and sync
infrastructure that logged-in users depend on for their own file sync.
