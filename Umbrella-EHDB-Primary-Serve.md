# Umbrella: EHDB primary serve path — a writer-fronted tier service

**Issue:** [noetl/ai-meta#257](https://github.com/noetl/ai-meta/issues/257) ·
**Status:** In progress · **Primary repo:** [`noetl/worker`](https://github.com/noetl/worker)

> ⚠ **Nothing is primary anywhere.** Every slice below is inert by default:
> the tier-service address (`NOETL_EHDB_TIER_SERVICE_ADDR` / `_BIND`) is set
> in no environment, so `is_reachable()` is false and `primary` demotes to the
> incumbent. Prod runs all four tiers in `shadow`.

## What this umbrella is for

A tier in `primary` mode claims to serve authoritatively. For that claim to be
honest it needs a **single durable store** to serve *from* — a writer-fronted
tier service — rather than the pod-local fragment each worker happens to hold.
This umbrella builds that service and the policy that decides when a tier may
use it.

The safety property throughout: **divergence demotes; it never serves a wrong
answer and never fails the caller.** The incumbent is the store with history,
so when EHDB and the incumbent disagree the incumbent answers and the tier is
marked degraded. `primary` only ever appends, so demoting loses nothing.

## The serve decision needs three conditions, not one

Serving requires the tier is `primary`, **a durable service is actually
reachable**, and parity held on this operation. Collapsing that into the flag
alone is how [worker#251](https://github.com/noetl/worker/pull/251) shipped a
`primary` that turned verification off — the flag was treated as sufficient
when it was only necessary.

The middle condition is where the interesting bugs have lived.

## Recent activity

| Date | What | Artefacts |
| :-- | :-- | :-- |
| 2026-08-11 | **Re-promotion becomes evidence-based.** `is_reachable()` read the cached-negative deadline as its verdict, so a lapsed cooldown restored belief with nothing having contacted the service. Belief moved to `VERIFIED_REACHABLE`, set only by a real successful op and cleared by any transport failure; `is_reachable()` now reads no clock. Bounded startup-probe retry with backoff. New `noetl_ehdb_dataplane_ops_total{operation="reachability"}`. Five-arm kind gate PASS + **mutation-checked twice**. | [worker#262](https://github.com/noetl/worker/pull/262) → **v5.115.3**, ai-meta `245bda68` |
| 2026-08-10 | **Traced audit closes all wiring gaps.** GAP 1 — `probe_at_startup` was spawned only inside `spawn_event_writer_host`, gated on `NOETL_EVENT_BUS_HOST` which workers do not set, so no worker ever contacted the service and `primary` could never promote. GAP 2 — no append on the live path called the client, so a service that died *after* startup never demoted. | [worker#261](https://github.com/noetl/worker/pull/261) → **v5.115.2** |
| 2026-08-10 | **Reachability is measured by the append, not inferred from config.** The policy was fed `TierClientConfig::from_env().is_some()` — which measures *configured*, not *reachable* — so a black-hole address counted as a durable service. | [worker#260](https://github.com/noetl/worker/pull/260) |
| 2026-08-10 | Permanent guard for the arm-D reachability defect. | [worker#259](https://github.com/noetl/worker/pull/259) |
| 2026-08-10 | Primary-serve policy wired into the event-log append path; tier client accepts DNS names, not only IP literals. | [worker#257](https://github.com/noetl/worker/pull/257), [worker#258](https://github.com/noetl/worker/pull/258) |

## The recurring failure mode

Four separate rounds of this work shipped correct *logic* fed by a **lying
input**, and each was caught only by the kind gate:

1. `config.is_some()` answered "is it configured", not "is it reachable".
2. The probe that would have answered it was never spawned on the worker.
3. Nothing on the append path ever re-measured, so death-after-startup was invisible.
4. The cooldown deadline was read as a verdict, so **time** re-promoted a dead service.

Each is an instance of the same shape: a **representation** of reachability
that nothing forced to agree with reality. See
[`representation-drift`](https://github.com/noetl/ai-meta/blob/main/agents/rules/representation-drift.md)
— and note that #4 was *unreachable* until #2 was fixed, which is why it
survived three prior rounds.

## The gate that catches them

`scratchpad/gate_pr6.sh` — five arms, every assertion read from the worker's
own `/metrics` outcome labels (behaviour, not source), parsed with `awk` over
exact label matches:

| arm | asserts |
| :-- | :-- |
| A | flag-off shadow mirrors and **never** reports `served_primary` |
| B | primary + reachable + parity **serves** (makes C/D/E non-vacuous) |
| C | primary with no service configured demotes, and **records** the demotion |
| D | primary with a black-hole address demotes — never-contacted ≠ healthy |
| E1 | reachable at boot then **killed**: demotes within a bounded number of events, and **stays** demoted across a cooldown lapse |
| E2 | service **restored**: re-promotes, and only alongside a successful append |

⚠ **Arm E1's bound is the subtle part.** Asserting `delta == 0` across the kill
half is wrong — the accepted one-operation lag means a bounded number of
events legitimately serve before the first failed append demotes. The
assertion that carries the fix is E1's **second wave**, run after the
cached-negative window has provably lapsed with the service still dead.

## Next concrete steps

1. **Decide whether any tier goes `primary` in a non-prod environment first.**
   Nothing is primary anywhere today; the slices above make it *safe* to try,
   they do not constitute a decision to try.
2. **Durability of the tier store.** The kind gate mounts `/data/eventbus` from
   a PVC so the store survives a writer restart; any real deployment must do
   the same — the durable dir is otherwise pod-local.
3. **Reachability is per-pod and process-global** (GAP 3, named not fixed). Each
   worker's verdict reflects its own client operations, which is correct — a
   worker that cannot reach the writer must demote regardless of its peers.
4. **The query path also records the verdict** (GAP 4, named not fixed), so a
   read can promote the append path. Both speak to the same service, so this is
   sound, but it is an implicit coupling.

## Related

- [Umbrella: Event WAL Storage](Umbrella-Event-WAL-Storage)
- [Data Access Boundary](Data-Access-Boundary)
- [Deployment Validation](Deployment-Validation)
- [Sessions Log](Sessions-Log) — 2026-08-11 entry
