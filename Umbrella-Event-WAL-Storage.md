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
- **Topology-resolving names — the existing Resource Locator, not a new
  scheme.** The super-cluster spans cloud providers, regions, zones,
  hybrid datacenters, and Kubernetes clusters, so names must resolve to
  where the bytes live. Two layers (from the
  [Global Hybrid Supercluster Blueprint](https://github.com/noetl/docs/blob/main/docs/architecture/noetl_global_hybrid_cloud_grid_distributed_architecture_blueprint.md)
  §4/§7/§8): the **stable logical URI**
  `noetl://<tenant>/<project>/results/<execution_id>/<step>/<frame>/<attempt>@<version>`
  (location-independent, never renamed on failover), resolved to a
  physical cell/shard prefix via
  `shard_key = hash(tenant_id + project_id + execution_affinity) %
  shard_count → region + cell + shard`. The frame index is mandatory for
  fan-out. Derivable from (tenant, project, execution_id) with zero
  central lookup; only the small cell endpoint map needs a registry;
  replication/DR via the §8 location descriptor + `resolve()`. Buys
  idempotent overwrite, prefix GC, deterministic replay, locality-aware
  routing.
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
| 2026-06-19 | **Off-server-drive × gate reconciliation PROVEN — the last real blocker before the `PUBLISH_ONLY` flip.** Gate-ON (`PUBLISH_ONLY=true`) **with** the off-server worker-driven drive (`PLUGIN_DRIVE=true`) + materializer sole writer is green on kind (the combo #103 only validated with the in-process drive): fresh exec + cursor fan-out → COMPLETED, server wrote 0 `noetl.event` rows (all PUBLISHED), materializer materialized all exactly once (rows==distinct, 0 dup, 0 catalog_id=0), read-your-writes held via the relocated trigger. The off-server drive does **not** read `noetl.event`; the server rebuilds `WorkflowState` from the committed log and passes the bounded state into `__orchestrate__`, so no worker-side read-cache was needed for steady state. Server v3.29.2 adds the WAL-rebuild for the crash-recovery edge: cold-cache apply rebuilds from the durable log instead of dropping the in-flight result (hard-kill-mid-drive → `cold_rebuild` → COMPLETED). Committed e2e rig `kind_validate_orchestrate_gate.sh`. | [server#238](https://github.com/noetl/server/pull/238) (v3.29.2) · [e2e#61](https://github.com/noetl/e2e/pull/61) |
| 2026-06-16 | **R02b — worker stamps `reference.uri`.** Over-budget durable references now carry the stable logical URI `.../<frame>/<row>/<attempt>`. `nats::source::translate` copies the orchestrator-stamped `cursor.{frame,row}` into `render_context` (the executor Command drops raw metadata); dispatch site builds the URI via `ResultCoordinates`. Additive; first consumer is the materialiser. 3 tests. | [worker#98](https://github.com/noetl/worker/issues/98) · PR [worker#99](https://github.com/noetl/worker/pull/99) |
| 2026-06-16 | **R02 / R02a — fan-out coordinate (tools).** `ResultCoordinates` gains `row` for the two-level cursor coordinate; logical URI + §7 key → `.../<frame>/<row>/<attempt>`. R02a (orchestrator stamps `cursor.{frame,row}` on body commands, `orchestrator.rs:948`) was already in place. v3.12.0. | [tools#69](https://github.com/noetl/tools/issues/69) · PR [tools#70](https://github.com/noetl/tools/pull/70) |
| 2026-06-16 | **Round 01 — naming foundation.** Shared `noetl_tools::locator`: `ResourceLocator` (logical URI), `ResultCoordinates` (§7 physical key), `shard_key` (stable FNV-1a), `CellPlacement`, legacy parse. Pure scaffold, 12 unit tests, not yet wired. v3.11.0. | [tools#67](https://github.com/noetl/tools/issues/67) · PR [tools#68](https://github.com/noetl/tools/pull/68) |
| 2026-06-16 | Umbrella opened; design blueprint landed + topology aligned with the Resource Locator | [#104](https://github.com/noetl/ai-meta/issues/104) · docs PR [docs#180](https://github.com/noetl/docs/pull/180) |

## Next concrete steps

1. **Flip readiness (with #103):** the off-server-drive × gate
   reconciliation is **done + proven** (2026-06-19). The only remaining
   blocker before `PUBLISH_ONLY` is operator-safe is the **2
   ExecutionService cancel/finalize sites** (still synchronous under the
   gate; correct — no lost/double writes; need `AppState`). After that the
   flip is a staged operator decision behind a materializer-lag alert.
2. Red-team the blueprint's open questions: logical-URI version semantics
   (overwrite-on-retry vs keep-every), local-tail bound before
   back-pressure, non-tabular fallback format, how a tool declares itself
   side-effecting (tool-registry attribute), and whether `execution_id`
   affinity should feed `shard_key` so a single execution's results stay
   co-celled.
3. Extend the materialiser consumer to write Arrow Feather under the
   derived URN; add the resolve-by-derived-URN read path.
4. Switch the worker's over-budget reference from a carried opaque `ref`
   to the logical URI (state carries tenant/project/execution coordinates
   + `extracted` only); resolve it to the physical cell/shard location at
   read time.

## Related

- [Umbrella: Orchestrator Scaling](Umbrella-Orchestrator-Scaling) — the
  references-in-state predicate block this builds on.
- Blueprint predecessor: [Sink-Driven Data Storage](https://github.com/noetl/docs/blob/main/docs/architecture/sink_driven_storage.md)
  (Python-era result-reference pattern).
