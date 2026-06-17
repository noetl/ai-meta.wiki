# Umbrella: Event WAL + Derivable Result Storage

Tracking issue: [noetl/ai-meta#104](https://github.com/noetl/ai-meta/issues/104)
· Board: [roadmap 3](https://github.com/orgs/noetl/projects/3/views/1)
· Blueprint: [`docs/architecture/event_wal_and_derivable_storage.md`](https://github.com/noetl/docs/blob/main/docs/architecture/event_wal_and_derivable_storage.md)

## Goal

Make the event/result path fast **and** crash-resilient at the same
time, folding the CQRS event-log split
([#103](https://github.com/noetl/ai-meta/issues/103)) and
references-in-state ([#101](https://github.com/noetl/ai-meta/issues/101))
into one model instead of parallel tracks.

The model in one paragraph: each atomic cycle (a tool result **or** a
condition evaluation) appends to a local in-process buffer the running
orchestrator/worker reads immediately, and publishes the same event to a
NATS JetStream stream in parallel. The JetStream publish-ack is the
durability boundary — the stream is the write-ahead log, and the
synchronous `noetl.event` INSERT leaves the hot path. Two pools drain the
log: a **projector** → `projection_snapshot` (read model) and a
**materialiser** → Arrow Feather in object store. Result locations are
**derived from a URN** computed from execution identity, so state carries
predicate fields and derivable coordinates, never a payload and never an
opaque reference string. A crashed instance resumes from the last acked
offset and replays only the local-only tail.

## The load-bearing decisions

- **Durability barrier sits at side-effecting tool boundaries only.**
  Pure condition evaluations and re-runnable tools go local +
  asynchronous publish (never block). A side-effecting tool (charges a
  card, sends a message) is durable at its boundary, and a resume skips a
  cycle whose completion is already durable (URN exists / cycle acked).
  Not every cycle (that's the synchronous write we're escaping); not
  never (that re-charges cards on crash).
- **Collision-free URN grammar.**
  `urn:noetl:result:<execution_id>:<step>:<frame_or_claim_index>:<attempt>`.
  The frame/claim index is mandatory for fan-out (cursor mode produces
  many results per step). Buys idempotent overwrite, prefix GC,
  deterministic replay, prefix discovery.
- **Result tiers.** Small → inline; over-budget tabular → Arrow Feather;
  over-budget non-tabular → JSON/Parquet. The navigable predicate
  `extracted` block stays inline in all tiers; only the carried
  `reference.ref` string is superseded by derivation.

## What already exists vs new

**Scaffolded (do not rebuild):** `noetl_events` stream + projector
consumer + shadow materialiser consumer (#103); Arrow IPC encoder + shm
lease cache; result store + `NOETL_EVENT_RESULT_CONTEXT_MAX_BYTES`
threshold; the bounded navigable `extracted` block (the references-in-
state stall fix); application-side snowflake IDs.

**New (the three pieces):** derivable URN addressing; local-first dual
write (extends 2d-3 worker-publish); Arrow Feather durable tier under the
materialiser.

## Recent activity

| Date | What | Pointer |
| :-- | :-- | :-- |
| 2026-06-16 | Umbrella opened; design blueprint landed | [#104](https://github.com/noetl/ai-meta/issues/104) · docs `feat/event-wal-derivable-storage` `fdbc388` |

## Next concrete steps

1. Red-team the blueprint's open questions: attempt semantics
   (overwrite-on-retry vs keep-every), local-tail bound before
   back-pressure, non-tabular fallback format, how a tool declares itself
   side-effecting (tool-registry attribute).
2. Land #103's 2d-3 (worker publishes its native event shape to
   `noetl_events`) — this becomes the local-first dual write.
3. Extend the materialiser consumer to write Arrow Feather under the
   derived URN; add the resolve-by-derived-URN read path.
4. Switch the worker's over-budget reference from a carried `ref` to the
   derived URN (state carries coordinates + `extracted` only).

## Related

- [Umbrella: Orchestrator Scaling](Umbrella-Orchestrator-Scaling) — the
  references-in-state predicate block this builds on.
- Blueprint predecessor: [Sink-Driven Data Storage](https://github.com/noetl/docs/blob/main/docs/architecture/sink_driven_storage.md)
  (Python-era result-reference pattern).
