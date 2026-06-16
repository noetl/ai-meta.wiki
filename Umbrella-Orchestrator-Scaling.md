# Umbrella: Orchestrator Scaling (#101)

**Issue:** [noetl/ai-meta#101](https://github.com/noetl/ai-meta/issues/101)
**Status:** In progress — block a + b landed in **noetl/server v3.9.0**; block-b
stage 2 (references-in-state + frame pruning) + the GKE-tier benchmark still ahead.
**Primary repo:** `noetl/server` (+ `noetl/worker`)

## Update 2026-06-15 — block b landed (server v3.9.0)

[noetl/server#197](https://github.com/noetl/server/pull/197) → v3.9.0 (`1760c19`):
**projection-snapshot bounded rebuild** (memory flat — 167KB snapshot at 200k
events, was OOM at ~19k), **throttled consistency COUNT** (O(events) per-trigger
COUNT off the hot path), a **background reconcile poller** that force-advances
every active execution every 8s so a missed non-triggering straggler can't
permanently deadlock the cursor, **results-by-reference resolution**, and the
**`GET /api/executions/{id}` memory-bomb fix** (was loading all events).

Validated: kind 10×1000 (flat memory, 0 OOMs across 200k events); GKE
db-g1-small + PgBouncer 10×200 (cleared the prior `fetch_vital_signs` deadlock,
poller observed advancing a stuck execution, 0 fails / 0 restarts, Cloud SQL
~15 backends). Connection topology: server keeps its own small bounded `noetl`
pool; workers multiplex `demo_noetl` through a separate PgBouncer pool.

## Goal

Make the Rust orchestrator hold up under high cursor concurrency and large tool
results. Two coupled problems surfaced validating `test_pft_flow_v2` at scale on
kind, fixed together.

## The two fixes

### 1. Incremental orchestrator state

`trigger_orchestrator` reloaded and replayed the **whole** `noetl.event` log on
every completion — O(n) per trigger, O(n²) over a run. Under high cursor
concurrency the simultaneous full loads spiked memory and OOM-killed the server
(1Gi limit).

A per-execution `OrchStateCache` (`src/state.rs`) now holds the reconstructed
`WorkflowState` and advances it by applying only events newer than
`last_event_id`, behind a per-execution lock — one execution's completion
triggers serialise; different executions never contend. A count mismatch (a late
straggler event) falls back to a full rebuild for correctness; terminal
executions are evicted to free memory. Cursor frame tracking moved into
`StepInfo` (`CursorFrame`) so it survives incremental application instead of
being reconstructed by a full scan each trigger.

### 2. Results-by-reference resolution

The worker stages tool results over its inline budget in the durable result
store and emits a `{data:{_ref}}` placeholder + a sibling `reference` block,
nested under the `call.done` envelope at `result.context.result.reference`. The
orchestrator never resolved those when reading events to build state — so a
cursor claim that returned its rows by reference looked like it returned **zero
rows** → 0-row frames → the loop re-claimed the same pending rows forever
(observed: 20,844 events, work-queue stuck at `pending=5`). Any result over the
default 100 KB budget would have hit this in production.

`hydrate_result_references` (`src/handlers/events.rs`) resolves the reference
(both nested and top-level envelope shapes) from `noetl.result_store` and
splices the data in place **before** `from_events` / `evaluate_state` see the
events, so `extract_user_data` / the cursor drive / `build_context` read it like
an inline result.

The worker side ([worker#89](https://github.com/noetl/worker/pull/89)) makes the
inline budget env-configurable (`NOETL_EVENT_RESULT_CONTEXT_MAX_BYTES`, default
100 KB) so ops can tune it and tests can force the reference path.

> Note: the table actually written is `noetl.result_store` (columns
> `result_id, name, scope, source_step, data, …`). The richer `noetl.result_ref`
> schema (`extracted`, `preview`, store tiers) exists in DDL but is currently
> unused/empty — relevant to the follow-up below.

## Recent activity

| Date | What | Pointers |
| :-- | :-- | :-- |
| 2026-06-15 | Both PRs opened + kind-validated green. PFT `test_pft_flow_v2` (1 facility × 5 patients, worker budget=256 forcing every result by reference) COMPLETED — 34 references / 9 steps stored+resolved, 292 events (vs 20,844 runaway pre-fix), all 25 work-queue rows `done`. server 666 tests pass, worker 19 pass, clippy clean. | [server#197](https://github.com/noetl/server/pull/197) · [worker#89](https://github.com/noetl/worker/pull/89) |

## Next concrete steps

1. Merge [server#197](https://github.com/noetl/server/pull/197) +
   [worker#89](https://github.com/noetl/worker/pull/89); bump ai-meta pointers;
   update server wiki (results-by-reference resolution behavior) at pointer-bump
   time.
2. **Follow-up (separate work, user-steered):** extend the contract so
   `event.result` and `command.context` carry references **only** — never inline
   data — with an `extracted` predicate-fields block on the reference for
   round-trip-free `when:`/`set:` evaluation (the `result_ref.extracted` column
   was designed for this). Open design questions: predicate eval via extracted
   fields vs. full resolve; field selection via explicit `output_select:` vs.
   auto-extract. Part of the user's projection + reference + step-container /
   heterogeneous-runtime model.

## Related

- [Umbrella: Cursor / Claim Loop Mode](Umbrella-Cursor-Loop-Mode) — the cursor
  loop these fixes scale.
- [`agents/rules/execution-model.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/execution-model.md)
  — "workers hydrate inputs from the shared cache" is the boundary
  results-by-reference resolution implements.
- [noetl/server deployment-specification](https://github.com/noetl/server/wiki/deployment-specification)
  · [noetl/worker deployment-specification](https://github.com/noetl/worker/wiki/deployment-specification)
  (`NOETL_EVENT_RESULT_CONTEXT_MAX_BYTES`).
