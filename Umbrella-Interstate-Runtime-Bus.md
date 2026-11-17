# Umbrella: Interstate bus — mailboxes for registered runtimes, as events

**Issue:** [noetl/ai-meta#586](https://github.com/noetl/ai-meta/issues/586)
**Opened:** 2026-11-16 · **Status:** RFC merged 2026-11-17; nothing built; every phase flag-gated and OFF by default

**RFC:** [`docs/rfc/interstate-runtime-bus.md`](https://github.com/noetl/ai-meta/blob/main/docs/rfc/interstate-runtime-bus.md)
(PR [#587](https://github.com/noetl/ai-meta/pull/587), merge `df2752ef`).
**Companion:** [Umbrella: Worker cells + Firecracker](Umbrella-Worker-Cells-Firecracker) (#584) defines the cell and
its mailbox inside one runtime. This RFC adds the runtime level above it.

## What it proposes

- **Four pieces already exist**: the item-9 instance registry and inbox, the catalog §12 cross-instance delegate
  (2 s poll), #559 push completion with slot parking, and the ehgraph topology writer. The bus unifies them instead
  of adding a fifth channel.
- **The gap is the event log.** The item-9 task board is in-memory and emits no events. CLI local runs use
  `execution_id: 0`. A cross-runtime handoff cannot be replayed or audited today.
- **Addressing:** `noetl://<ni>` → `/mbx/inbox`, `/mbx/cap/<tier>/<profile>`, `/mbx/reply/<eid>/<step>`,
  `/executions/<eid>`, `/results/<tenant>/…`. A sender cannot name another runtime's cell.
- **Envelope `interstate/v1`:** declared context (pin, principal, trace, deadline, shrinking budgets), idempotency
  key, causation link, large inputs by digest-checked reference.
- **Delivery:** at-least-once with dedup as an event; no cross-runtime order; backpressure by caps and `nack`;
  `request` parks the sender via #559 (needs `NOETL_STATE_BUILDER=offserver`, #570).
- **Event sourcing:** mailboxes become EHDB subjects; eight events per handoff across the two logs.
- **Trust:** deny-by-default, scoped grants, no credentials cross a runtime, gateway is the only ingress.

## Decisions

- **Q1 — DECIDED 2026-11-16 (owner):** result references are qualified by runtime id,
  `noetl://<ni>/results/<tenant>/…`, matching catalog references. Tenant names matching `ni-[0-9a-f]{32}` or a
  reserved authority (`execution`, `local`, `spool`) are forbidden. References are qualified at the boundary, never
  at rest, so runtime ids stay out of the immutable log. Migration R0–R4 (RFC §3.4.4): audit, readers first,
  advertise `interstate.refs: 1`, qualify behind `NOETL_INTERSTATE_REFS`, refuse unqualified refs.
  ⚠ Today's `parse_result_ref` would silently read a runtime id as a tenant (risk R10), so readers ship first.
- Follow-on **Q1a**: a successor record for in-flight refs if instance keys ever rotate.

## Phases

I0–I10. The test bed is the two-runtime kind rig (ops#379). Flags: `NOETL_INTERSTATE_EVENTS`, `_ENVELOPE`,
`_REFS`, `_MAILBOX_STORE=ehdb`, `_REPLY_PARK`, CLI `--interstate`, `_CANCEL`, `_FORWARD`, `_CELL_ROUTING`.

## Recent activity

| Date | What |
| :-- | :-- |
| 2026-11-16 | RFC drafted; issue #586 opened; draft PR #587 |
| 2026-11-16 | Q1 decided by owner and folded in as §3.4 (`4d27ddd1`) |
| 2026-11-17 | Owner approved; #587 merged (`df2752ef`) after #585; docs check green with both files on main |

## Next concrete steps

1. Owner decisions Q2–Q10 (RFC §12.1).
2. I0: measure today's handoff (M1, M2) on the two-runtime rig; R0 reference audit (M8).
3. I1: `interstate.*` events for today's item-9 and §12 handoffs, flag off by default.
