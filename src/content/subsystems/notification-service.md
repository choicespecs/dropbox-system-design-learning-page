---
navLabel: "Notifications"
title: Notification Service — Telling Devices Something Changed
teaser: How does a change on one device reach every other device the user owns within seconds, without every device hammering the server on a timer?
category: scaling
order: 2
techChoices: ["Long Polling", "WebSockets", "Persistent Listener", "Internal Pub/Sub", "Fanout", "Connection Sharding", "Heartbeat / Backoff"]
---

## Overview

Sync Protocol's `GET /changes?cursor=...` answers "what changed since I
last checked" — but something still has to tell a device *when* to check.
Without that trigger, a device either polls constantly (wasteful, and
still adds latency up to the poll interval) or waits far too long to
notice a change made on another device. The notification service's entire
job is to close that gap: hold a lightweight, cheap connection open per
device, and push a tiny "something changed, go call `GET /changes`" signal
the instant a relevant write lands — without ever pushing the actual file
data over that connection.

## The Trigger Problem

- **Short-interval polling** — every device calls the server every few
  seconds asking "anything new?" Simple, but multiplied across millions of
  devices this is enormous constant load for mostly "no" answers, and
  latency is still capped by the interval.
- **Long polling** — a device opens a request and the server *holds it
  open* without responding until either something changes or a timeout
  (e.g., 60 seconds) is reached; the device immediately reopens another
  long-poll request after each response. This was Dropbox's actual
  original production design — it delivers near-instant notification using
  plain HTTP, no special protocol or persistent-connection infrastructure
  required.
- **Persistent connections (WebSockets / SSE)** — a device opens one
  connection and keeps it open indefinitely; the server pushes a message
  down it the instant something changes, no request/response round-trip
  needed. Lower latency and less connection-churn overhead than long
  polling at high change rates, at the cost of the server having to hold
  many more concurrent open connections.

```
Device ──▶ open connection (long-poll or persistent) ──▶ Notification Server holds it ──▶ change happens ──▶ push signal ──▶ device calls GET /changes
```

The signal itself is intentionally minimal — usually just "namespace X
changed" — the device still calls `GET /changes` to fetch the actual delta.
This separation matters: the notification path can be cheap and stateless
about *what* changed, because the metadata service and journal (see
Metadata Service, Sync Protocol) remain the single source of truth for
the actual content of the change.

## API Design

Worth being precise here: only one of these three is a normal
request/response REST call. The other two are a different shape of
call entirely, and naming that difference out loud is part of a
complete answer.

**Client-facing — not a REST call, a listener.** The client doesn't get
a response and move on; it opens a connection and *keeps it open*,
waiting for the server to push into it whenever it wants:

```
GET /notify/subscribe?namespaces={id,id,...}
  -- long-polling: the HTTP request itself is held open by the server
     until something changes or a timeout fires, then responds and the
     client immediately reopens it
  -- or: Connection: Upgrade → websocket, for the persistent-connection
     version (see Advanced Approach) — one long-lived socket, server
     pushes frames down it whenever it wants, no request per push
```

**Internal — RPC / pub-sub, never exposed publicly.** Nothing calls this
over the public internet; it's how the metadata write path (a different
service) tells whichever notification server holds the relevant
connections that something happened:

```
NotifyInternal.Publish(namespace_id) -> void
  -- fired by the metadata write path's request handler the instant a
     journal entry lands, over internal RPC (gRPC/Thrift) in the Basic
     Approach below, or as a message published to a pub/sub topic once
     notification servers are sharded (see Scaled Approach) — either
     way, it is not an HTTP endpoint and a client can never call it
```

A client only ever calls `subscribe`; it never sees `Publish` in any
form.

## Basic Approach — Long Polling, Single Server

### How it works

Each device holds one long-poll HTTP request open against a single
notification server. The server keeps an in-memory map of `namespace_id ->
[open connections]`. When a write happens, it looks up the namespace,
responds to every matching open connection immediately, and each device
reopens a new long-poll request right after.

```
Device ──▶ long-poll request ──▶ Server: connections[namespace_id].append(conn)
Write on namespace_id ──▶ Server: for conn in connections[namespace_id]: respond(conn, "changed")
```

### Tradeoffs

- **Pro**: Just HTTP — no new infrastructure, works through any
  proxy/firewall that already allows normal web traffic, which is exactly
  why Dropbox shipped this as the first production version.
- **Con**: One server holding every connection caps total concurrent
  devices at whatever one machine's connection limit is — nowhere close to
  enough for a product with hundreds of millions of devices.
- **Con**: Every long-poll response requires the device to immediately
  reopen a new one — at high change frequency for a namespace (a folder
  with constant activity), this becomes a tight request/response loop
  rather than a truly idle connection.

## Scaled Approach — Sharded Connections + Pub/Sub Fanout

### How it works

Shard notification servers by `namespace_id` (consistent hashing, same
pattern as Metadata Service's sharding) so each server only needs to hold
connections and route publishes for its slice of namespaces. Between
notification servers and the metadata write path, insert a pub/sub layer
(e.g., Redis Pub/Sub or Kafka) so a write on one metadata shard can reach
whichever notification server currently holds the relevant device
connections, without the metadata service needing to know server topology.

```
Metadata write ──▶ Pub/Sub topic (namespace_id) ──▶ Notification Server owning that namespace's connections ──▶ push to subscribed devices
```

### Tradeoffs

- **Pro**: Concurrent connection capacity now scales with notification
  server count instead of being capped by one machine.
- **Pro**: The metadata service stays fully decoupled from notification
  infrastructure — it just publishes to a topic and doesn't care who's
  listening or how many notification servers exist.
- **Con**: A namespace with an unusually large number of subscribers (a
  massively shared folder) still concentrates its fanout onto whichever
  server owns that namespace — the same hot-shard problem Metadata Service
  has, now on the connection-holding side.
- **Con**: Pub/sub adds a moving part that itself needs to be highly
  available — if it's down, writes still succeed but devices simply stop
  getting notified, silently degrading to polling-fallback behavior.

## Advanced Approach — Persistent Connections, Reconnect Storms, Backoff

### How it works

Move from long polling to persistent WebSocket connections for the actual
push, since it removes the reopen-on-every-response churn. Add two
production-hardening pieces on top:

- **Heartbeats**: the server pings each open connection periodically; a
  device that doesn't respond is assumed dead and its connection is
  dropped, freeing server resources — necessary because a device going
  offline (laptop closed) doesn't cleanly close a TCP connection.
- **Reconnect backoff with jitter**: if a notification server restarts or
  a network blip drops many connections at once, every affected device
  reconnecting at the same instant creates a **thundering herd** against
  whatever server they reconnect to. Devices reconnect after a randomized
  backoff instead of immediately, spreading the reconnection load out over
  a window instead of a single spike.

```
Connection drop (server restart / network blip) ──▶ N devices ──▶ each waits random backoff ──▶ staggered reconnects, not a spike
```

### Tradeoffs

- **Pro**: Persistent connections plus heartbeats give lower steady-state
  overhead than long polling at scale, and a clean way to detect and
  reclaim dead connections.
- **Pro**: Reconnect backoff turns a server restart from a self-inflicted
  overload event into a smooth ramp.
- **Con**: A device that's genuinely offline for an extended period (no
  network, laptop asleep) will have missed pushes entirely by the time it
  reconnects — this is exactly why the device still has to call
  `GET /changes?cursor=...` on reconnect rather than trusting it received
  every push while disconnected. The notification path is a latency
  optimization, never the source of truth for what changed.

## Tech Choices

- **Long polling** — the pragmatic first production version; plain HTTP,
  no special infrastructure, real production precedent (Dropbox's original
  design).
- **WebSockets** — the throughput-optimized evolution once connection
  count and change frequency justify a persistent connection's added
  server-side cost.
- **Persistent listener, not a REST call** — worth naming as its own
  category: the client-facing subscribe call is a held-open connection
  the server pushes into on its own schedule, not a request that returns
  a response and completes.
- **Consistent hashing by namespace** — sharding notification servers the
  same way as the metadata service they're downstream of.
- **Internal Pub/Sub (Redis/Kafka)** — the mechanism behind the scenes:
  decouples the metadata write path from notification server topology,
  and is never reachable from outside the backend.
- **Backoff with jitter** — the standard defense against reconnect storms
  after any shared infrastructure restarts.

## How to Vocalize This in an Interview

Name the trigger problem explicitly and early: "the client can fetch
deltas cheaply once it knows to ask — this subsystem is only about the
*when to ask* signal, not about carrying any actual file data." Bring up
long polling as the credible starting answer (and mention it's what
Dropbox actually shipped first) before jumping to WebSockets, since
naming the simpler-but-real option first is what shows judgment. When
asked about scale, lead with sharding connections by namespace — the same
unit Metadata Service shards by — and call out the thundering-herd
reconnect problem unprompted; that's the detail that separates "I know
websockets exist" from "I've thought about what happens when a server
holding a million connections restarts."
