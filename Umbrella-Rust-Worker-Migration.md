# Umbrella — Rust Worker Migration (Appendix H)

**ai-task:** [noetl/ai-meta#30](https://github.com/noetl/ai-meta/issues/30)
· **Status:** In flight (R-2 / R-3 phases)
· **Blueprint:** [Appendix H of the global hybrid cloud architecture](https://noetl.dev/docs/architecture/noetl_global_hybrid_cloud_grid_distributed_architecture_blueprint#h-rust-migration-path-and-unified-executor-roadmap)

## Goal

Migrate the runtime hot path from Python to Rust while protecting
the production Python platform.  Phased rollout so each step is
independently shippable + rollback-able.

## Phases

### R-0 — Blueprint update ✅

Appendix H drafted in
[noetl/docs#174](https://github.com/noetl/docs/pull/174).
Landed 2026-05-29.

### R-1 — Shared `noetl-executor` crate ✅

CLI and worker depend on the same execution-engine crate; ≥80%
shared code path.

| Sub-task | Status | PRs |
|---|---|---|
| R-1.1 PR-1 — crate skeleton | ✅ | noetl/cli#... |
| R-1.1 PR-2a — extract YAML types | ✅ | noetl/cli#... |
| R-1.1 PR-2b — extract parser + command-gen | ✅ | noetl/cli#... |
| R-1.1 PR-2c — replace inline tools with noetl-tools (8 sub-PRs) | ✅ | noetl/cli#... |
| R-1.1 PR-2d — integration tests + docs | ✅ | noetl/cli#19 closed |
| R-1.2 PR-1 — publish executor 0.1.0 to crates.io | ✅ | |
| R-1.2 PR-2a — i64 execution_id alignment | ✅ | |
| R-1.2 PR-2b/c — worker condition module adopts executor | ✅ | |
| R-1.2 PR-2d — worker NatsCommandSource impl | ✅ | |
| R-1.2 PR-2e — worker observability harness | ✅ | |

### R-2 — Arrow + Flight ✅ (mostly)

| Sub-task | Status |
|---|---|
| R-2.1 — arrow-rs in noetl-tools | ✅ |
| R-2.2 PR-A/B — tabular encoder fallback | ✅ |
| R-2.3 Phase A — pyarrow.flight.FlightServerBase on Python server | ✅ |
| R-2.3 Phase B — noetl-arrow-flight-client crate | ✅ |
| R-2.3 Phase C1 — `get_flight_info` discovery | ✅ |
| R-2.3 Phase C2 — mTLS + token auth | ✅ |

### R-3 — Tool-kind parity 🔄

Rust worker reaches tool-kind parity for the production playbook
mix.  KEDA scales Rust and Python pools off the same NATS subjects
(per-pool routing).

| Sub-task | Status | Tracking |
|---|---|---|
| Per-pool NATS subject routing (PRs 1-6) | ✅ | [#42](https://github.com/noetl/ai-meta/issues/42) |
| KEDA multi-trigger scaler | ✅ | [noetl/noetl#657](https://github.com/noetl/noetl/pull/657) |
| `task_sequence` tool kind | ⏳ Ready to pick up | [#47](https://github.com/noetl/ai-meta/issues/47) |
| Credential alias resolution | ⏳ Ready to pick up | [#48](https://github.com/noetl/ai-meta/issues/48) |
| Container tool kind callback (K8s Job dispatch) | 🔄 Design in flight | [#43](https://github.com/noetl/ai-meta/issues/43) |
| Multi-arch image publishing | ✅ | [#44](https://github.com/noetl/ai-meta/issues/44) closed; worker v5.9.0 |
| Routing flag flip on prod-shaped env | ✅ | ops main; configmap-server.yaml |

### R-4 — `_handle_event_inner` decision point

Six-month review based on production load data — port to Rust if
`handle_event` p90 is materially constraining, otherwise declare
hybrid the durable design.  Not yet reached.

## Recent activity

- 2026-06-02 — kind validation against v5.9.0 surfaced #47 + #48
  (regression gaps).  Routing scheme proven end-to-end.
- 2026-06-01 — ops PR-5 flag flip merged.  Pool routing now
  active everywhere ai-meta points.
- 2026-05-31 — Rust worker observability harness PR-2e merged;
  `/metrics` endpoint + snowflake event_id.

## Next concrete steps

1. **Pick up [#47](https://github.com/noetl/ai-meta/issues/47)**
   (task_sequence tool kind).  Read Python implementation in
   `repos/noetl/noetl/worker/process.py` first to decide between
   Option A (implement in noetl-tools) and Option B (route to
   Python pool).
2. **Pick up [#48](https://github.com/noetl/ai-meta/issues/48)**
   (credential alias resolution).  Add
   `ControlPlaneClient::get_credential` if not present; wire into
   tool dispatch path so `auth: "<alias>"` resolves before
   reaching the tool.
3. **Continue [#43](https://github.com/noetl/ai-meta/issues/43)**
   container tool kind callback design.
4. Re-run kind regression after #47 + #48 land; target ≥45/53
   COMPLETED (today's 17/53 + the ~35 gap fixes).

## Related

- [Umbrella: Rust Worker Parity Gaps](Umbrella-Rust-Worker-Parity-Gaps)
  — #47 + #48 grouped.
- [Umbrella: Container Tool Callback](Umbrella-Container-Tool-Callback)
  — #43.
- [Umbrella: Python Services to Rust](Umbrella-Python-Services-To-Rust)
  — #45, the **non-worker** services parallel umbrella.
- [Releases](Releases) — worker, tools, cli release history.
