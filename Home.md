# NoETL Ecosystem Dashboard

**Last refreshed:** 2026-06-02 (Claude session — architecture pivot: rest of migration goes via system playbooks; #30, #45 closed; #46 promoted to primary umbrella)
**Refresh cadence:** every session that lands meaningful cross-repo work (per `agents/rules/wiki-maintenance.md` Rule 0a)

> **2026-06-02 architectural decision.** The remaining Python
> runtime services (outbox publisher, projector) migrate via
> **compilable + pluggable system playbooks** on the system worker
> pool — not via new compiled Rust binaries.  See
> [Umbrella: System Pool Design (primary migration umbrella)](Umbrella-System-Pool-Design)
> for the full plan.  Closed: [#30 Appendix H](https://github.com/noetl/ai-meta/issues/30)
> and [#45 Python services → Rust](https://github.com/noetl/ai-meta/issues/45).

Single pane of glass for the NoETL platform.  Every active umbrella,
every submodule, every release lands here so a single page shows
what's in flight, what shipped, what's next.

> **Convention.** This wiki is the cross-repo dashboard.  Per-repo
> wikis (e.g. [noetl/server wiki][server-wiki],
> [noetl/ops wiki][ops-wiki]) document **that** repo's surface;
> this wiki documents the **system** of repos.  See
> [Wiki convention](Wiki-Convention) for the split.

[server-wiki]: https://github.com/noetl/server/wiki
[ops-wiki]: https://github.com/noetl/ops/wiki

## Active umbrellas

Five open umbrellas in the [`ai-task` queue][ai-task].  Each has a
dedicated page below with status, sub-tasks, related PRs, and
session decisions.

> **Two primary umbrellas — interlocked.**  [#49][i49] (Rust
> server port) provides the API endpoints [#46][i46] (system pool
> playbooks) consumes.  Phase C of #49 (internal endpoints)
> unblocks Phase 2 of #46.

| # | Opened | Last update | Umbrella | Status | Wiki page |
|---|---|---|---|---|---|
| **[#49][i49]** | 2026-06-02 | 2026-06-02 | **Rust server FastAPI parity port — primary** | Phase C ✅ shipped + **kind-validated on Python** (v4.10.1); Rust v2.1.1 unit-tested, kind-validation deferred | [Umbrella: Rust Server Port](Umbrella-Rust-Server-Port) |
| **[#46][i46]** | 2026-06-02 | 2026-06-02 | **System worker pool + system playbooks — primary** | Phase 1 + Phase 2.a complete (routing, deployment env, playbook YAML, internal API).  Tiny `system/outbox_publisher.yaml` auth-block follow-up is the last gate to end-to-end outbox publishing; then Phase 2.b (projector) and Phase 3 (more playbooks) | [Umbrella: System Pool Design](Umbrella-System-Pool-Design) |
| [#43][i43] | 2026-06-02 | 2026-06-02 | R-3 Phase C-2: container tool kind callback for K8s Job dispatch | In flight (design) | [Umbrella: Container Tool Callback](Umbrella-Container-Tool-Callback) |
| ~~[#47][i47]~~ | 2026-06-02 | 2026-06-02 | ~~Rust worker: implement `task_sequence` tool kind (regression gap)~~ | ✅ shipped — routed to python pool via noetl/noetl#662 (v4.12.0); umbrella row stays for #48 | [Umbrella: Rust Worker Parity Gaps](Umbrella-Rust-Worker-Parity-Gaps) |
| [#48][i48] | 2026-06-02 | 2026-06-02 | Rust worker: postgres tool credential alias resolution (regression gap) | Ready to pick up | [Umbrella: Rust Worker Parity Gaps](Umbrella-Rust-Worker-Parity-Gaps) |

[i49]: https://github.com/noetl/ai-meta/issues/49

### Recently closed (last 7 days)

| # | Closed | Title |
|---|---|---|
| [#45](https://github.com/noetl/ai-meta/issues/45) | **2026-06-02** | Replace remaining Python runtime components with Rust (server, outbox-publisher, projector) — superseded by #46 |
| [#30](https://github.com/noetl/ai-meta/issues/30) | **2026-06-02** | Execute Appendix H — phased Rust migration of runtime hot path; R-1/R-2/R-3 work landed, R-4 superseded |
| [#44](https://github.com/noetl/ai-meta/issues/44) | 2026-06-02 | noetl/worker release: publish multi-arch (amd64 + arm64) container image |
| [#42](https://github.com/noetl/ai-meta/issues/42) | 2026-06-02 | R-3 Phase C-1: agent tool kind — design + unblock the Rust-side execution path |
| [#41](https://github.com/noetl/ai-meta/issues/41) | 2026-06-02 | R-3 Phase B-4: KEDA dual-scaling — add ScaledObject for the Rust worker pool |
| [#40](https://github.com/noetl/ai-meta/issues/40) | 2026-06-02 | R-3 Phase B-3: noetl/worker — bump noetl-tools to ^2.16 |
| [#39](https://github.com/noetl/ai-meta/issues/39) | 2026-06-02 | R-3 Phase B-2: add 'mcp' tool kind to noetl-tools |
| [#38](https://github.com/noetl/ai-meta/issues/38) | 2026-06-02 | R-3 Phase B-1: add 'nats' tool kind to noetl-tools |
| [#37](https://github.com/noetl/ai-meta/issues/37) | 2026-06-01 | Status endpoint reports completed=False for ~30s (projection lag) |
| [#36](https://github.com/noetl/ai-meta/issues/36) | 2026-06-01 | Server batch projector chokes on inline mixed-type rows |

[ai-task]: https://github.com/noetl/ai-meta/issues?q=is%3Aissue+is%3Aopen+label%3Aai-task
[i30]: https://github.com/noetl/ai-meta/issues/30
[i43]: https://github.com/noetl/ai-meta/issues/43
[i45]: https://github.com/noetl/ai-meta/issues/45
[i46]: https://github.com/noetl/ai-meta/issues/46
[i47]: https://github.com/noetl/ai-meta/issues/47
[i48]: https://github.com/noetl/ai-meta/issues/48

## Ecosystem map

See the [Repo Map](Repo-Map) page for the full submodule inventory.
Quick view of the production repos and their current versions:

| Repo | Role | Version | Last commit | Recent |
|---|---|---|---|---|
| [`noetl/noetl`][r-noetl] | Python control plane + DSL | v4.8.0 | 2026-06-01 | KEDA multi-trigger landed via [#657](https://github.com/noetl/noetl/pull/657) |
| [`noetl/server`][r-server] | Rust control plane (early skeleton) | v2.0.1 | 2026-05-31 | Receives put_result from Rust worker |
| [`noetl/worker`][r-worker] | Rust NATS pull worker | **v5.9.0** | 2026-06-01 | Multi-arch image (amd64 + arm64 native) via [#39](https://github.com/noetl/worker/pull/39) |
| [`noetl/tools`][r-tools] | Shared tool registry crate | v2.16.0 | 2026-06-02 | 14 tool kinds; NATS MCP dispatch |
| [`noetl/cli`][r-cli] | Rust CLI + local-mode runner | v4.8.0 | 2026-06-02 | Includes `noetl-executor` crate |
| [`noetl/gateway`][r-gateway] | Gatekeeper — auth + SSE | v2.14.1 | 2026-05-29 | Runtime contract Auth0 |
| [`noetl/ops`][r-ops] | Helm + manifests | (untagged) | 2026-06-01 | Routing flag flipped via [#138](https://github.com/noetl/ops/pull/138) |
| [`noetl/docs`][r-docs] | Docusaurus site | (untagged) | 2026-06-02 | ADR for system pool landed via [#176](https://github.com/noetl/docs/pull/176) |
| [`noetl/travel`][r-travel] | Reference SPA (domain-fork example) | (untagged) | 2026-05-28 | Production |

[r-noetl]: https://github.com/noetl/noetl
[r-server]: https://github.com/noetl/server
[r-worker]: https://github.com/noetl/worker
[r-tools]: https://github.com/noetl/tools
[r-cli]: https://github.com/noetl/cli
[r-gateway]: https://github.com/noetl/gateway
[r-ops]: https://github.com/noetl/ops
[r-docs]: https://github.com/noetl/docs
[r-travel]: https://github.com/noetl/travel

## Architecture at a glance

### Today

```
              ┌──────────────────┐
              │  Gateway         │  noetl/gateway  v2.14.1
              │  (Rust)          │  auth · SSE · subscriptions
              └────────┬─────────┘
                       │ HTTPS
              ┌────────▼─────────────────────────────────────┐
              │  noetl-server (Python v4.10.1 + Rust v2.1.1) │
              │  catalog · execute · events · /api/internal  │
              │  [✅ /api/internal/* on both servers]        │
              └────────┬─────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────────┐
        │              │                  │
        ▼              ▼                  ▼
  ┌──────────┐  ┌────────────┐    ┌────────────┐
  │ outbox-  │  │ projector  │    │ NATS       │
  │ publisher│  │ (Python)   │    │ JetStream  │
  │ (Python) │  │            │    │ NOETL_*    │
  │ ↓ to-be- │  │ ↓ to-be-   │    └─────┬──────┘
  │ retired  │  │ retired    │          │
  └──────────┘  └────────────┘          │
                                        │
                  ┌─────────────────────┼─────────────────────┐
                  ▼                     ▼                     ▼
            ┌──────────┐          ┌──────────┐         ┌──────────────────┐
            │ Python   │          │ Rust     │         │ worker-system-   │
            │ worker   │          │ worker   │         │ pool (Rust ✅)   │
            │ pool     │          │ pool     │         │ + NOETL_INTERNAL │
            │          │          │ v5.9.0   │         │   _API_TOKEN env │
            └──────────┘          └──────────┘         └──────────────────┘
              agent kind            shared kinds          system_* kinds
              consumer:             consumer:             consumer:
              noetl_worker_pool     ..._pool_shared       ..._pool_system
              filter:               filter:               filter:
              (legacy)              noetl.commands.       noetl.commands.
                                    shared.>              system.>

[Status legend: ✅ = shipped + kind-validated; ↓ = to-be-retired by
 system playbook taking over its function]
```

**What's live on kind right now (2026-06-02 end of session):**

- `noetl-server` (Python v4.10.1 + Rust v2.1.1 unit-tested) — `/api/internal/*` endpoints; kind-validated on Python.
- `worker-system-pool` deployed + idle on `noetl.commands.system.>` consumer; bearer token mounted from K8s Secret.
- `system/outbox_publisher.yaml` registered in the catalog (after [noetl/ops#142](https://github.com/noetl/ops/pull/142) merged).
- `outbox-publisher` (Python) + `projector` (Python) **still running** — handover happens once Phase 2.a.2 server routing lands.

Per-pool NATS routing scheme details: [noetl/ai-meta#42][i42]
(merged 2026-06-01).

[i42]: https://github.com/noetl/ai-meta/issues/42

### Two primary umbrellas interlock

```
   ┌──────────────────────┐          ┌──────────────────────────┐
   │  noetl/ai-meta #49   │          │   noetl/ai-meta #46      │
   │  Rust server port    │          │   System pool playbooks  │
   │                      │          │                          │
   │  Phase A: reads      │          │                          │
   │  Phase B: writes     │          │                          │
   │  Phase C: internal   ├─────────►│  Phase 2:                │
   │   endpoints          │ unblocks │   system/outbox_publisher│
   │                      │          │   system/projector       │
   │  Phase D: engine     │          │                          │
   │  Phase E: SSE etc    │          │  Phase 1.b: deployment   │
   │  Phase F: shards     │          │                          │
   │                      │          │  retires Python pods:    │
   │  (Phase C lands on   │          │   - noetl-outbox-        │
   │   both Python+Rust   │          │     publisher            │
   │   in parallel)       │          │   - noetl-projector      │
   └──────────┬───────────┘          └──────────┬───────────────┘
              │                                 │
              │ produces                        │ consumes
              ▼                                 ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ HTTP API surface (server is the data gatekeeper)             │
   │                                                              │
   │  POST /api/internal/outbox/claim                             │
   │  POST /api/internal/outbox/mark-published                    │
   │  POST /api/internal/outbox/mark-failed                       │
   │  GET  /api/internal/outbox/pending-count                     │
   │  POST /api/internal/events/project                           │
   └──────────────────────────────────────────────────────────────┘
```

Phase C of #49 is the **single PR that unblocks both umbrellas' next phases**.  Lands on both Python (`noetl/noetl`) and Rust (`noetl/server`) — system playbooks call HTTP, not DB, so they don't care which server is responding.

### Long-term Python trajectory

```
TODAY (2026-06-02):           AFTER #46 PHASE 2:           LONG TERM:

PYTHON:                       PYTHON:                       PYTHON:
  noetl-server (FastAPI)        noetl-server                   (none in platform)
  noetl-worker (Py pool)        noetl-worker (Py pool)
  noetl-outbox-publisher        ❌ retired                     Python lives INSIDE
  noetl-projector               ❌ retired                     containers dispatched
  Python tool impls             Python tool impls              by the container tool
  DSL parser (Python)           DSL parser (Python)            kind (#43):
                                                                 - Agent container
RUST:                         RUST:                              - Tenant containers
  noetl-worker (user pool)      noetl-worker (user pool)
  noetl/server (skeleton)       noetl/server (Phase C done)    Each container is a
  noetl/cli                     noetl/cli                      one-shot K8s Job;
  noetl/tools                   noetl/tools                    exits when done.
  noetl/executor                noetl/executor
                                noetl-worker-system-pool      Platform runtime is
                                (Rust, runs system playbooks) 100% Rust; Python is
                                                              a container payload.
```

Python becomes an implementation detail of containers NoETL dispatches — not a platform runtime requirement.  Same shape as Kubernetes: the orchestrator doesn't care what's inside the container.

**In-flight migration tracking:**
- Compiled-core Rust port: [Umbrella: Rust Server Port](Umbrella-Rust-Server-Port) (#49)
- Plug-in ring system playbooks: [Umbrella: System Pool Design](Umbrella-System-Pool-Design) (#46)

## Sessions log

Chronological notes on what each session accomplished — see
[Sessions Log](Sessions-Log).

**Most recent (top of log):**

- **2026-06-02 (afternoon)** — *Architecture pivot: rest of
  migration moves to system playbooks*.  Closed
  [#30](https://github.com/noetl/ai-meta/issues/30) (Appendix H
  worker migration: R-1/R-2/R-3 done, R-4 superseded) and
  [#45](https://github.com/noetl/ai-meta/issues/45) (compiled
  Rust rewrite plan dropped).  Promoted
  [#46](https://github.com/noetl/ai-meta/issues/46) to primary
  migration umbrella with expanded scope.  ADR revised (v2) on
  docs site — publisher + projector reclassified from compiled
  core → plug-in ring.
  [Session details](Sessions-Log#2026-06-02-afternoon--architecture-pivot-system-playbooks)
- **2026-06-02 (morning)** — *Rust worker v5.9.0 validation +
  system pool ADR (v1)*.  Republished v5.9.0 as native multi-
  arch; per-pool NATS routing proven end-to-end on kind (468
  commands through `noetl_worker_pool_shared`); master
  regression run surfaced two Rust-worker parity gaps; system-
  pool ADR landed via [noetl/docs#176](https://github.com/noetl/docs/pull/176);
  ai-meta wiki initialised as ecosystem dashboard.  Filed:
  [#45](https://github.com/noetl/ai-meta/issues/45),
  [#46](https://github.com/noetl/ai-meta/issues/46),
  [#47](https://github.com/noetl/ai-meta/issues/47),
  [#48](https://github.com/noetl/ai-meta/issues/48).
  [Session details](Sessions-Log#2026-06-02--rust-worker-v590-validation--system-pool-adr)
- **2026-06-01** — *PR-5 routing flag cutover + multi-arch umbrella*.
  `NOETL_COMMAND_ROUTING_ENABLED=true` merged on ops via
  [noetl/ops#138](https://github.com/noetl/ops/pull/138).  Filed
  [#44](https://github.com/noetl/ai-meta/issues/44).
- **2026-05-31** — *Tools v2.16.0 + NATS MCP dispatch*.
  `noetl/tools` v2.16.0; `noetl/server` v2.0.1 with event envelope
  EE-3.
- **2026-05-30** — *PR-2c noetl-tools registry sweep complete*.
  8 sub-PRs under [#36](https://github.com/noetl/ai-meta/issues/36)
  closed; [noetl/cli#19](https://github.com/noetl/cli/issues/19) closed.

## Releases

See [Releases](Releases) for the per-repo release log with links
to GitHub Releases pages.

Recent (2026-06):

- **2026-06-02** — `noetl/worker` **v5.9.0** republish — native
  multi-arch image (amd64 + arm64); KEDA multi-trigger scaler.
- **2026-05-31** — `noetl/server` **v2.0.1** — event envelope EE-3.
- **2026-05-31** — `noetl/tools` **v2.16.0** — NATS MCP dispatch.
- **2026-05-30** — `noetl/cli` **v4.8.0** — port-conflict probe +
  global `--context` flag.

## Conventions

How agents (Claude / Codex / Cursor) operate across this
ecosystem — pointers into the rule files in
[`agents/rules/`][rules]:

- [Issue tracking](Issue-Tracking) — when + how to open an
  ai-task issue ([rule][r-issue]).
- [Wiki convention](Wiki-Convention) — ai-meta wiki vs per-repo
  wikis ([rule][r-wiki]).
- [Handoffs](Handoffs) — file-based cross-agent dispatch
  ([rule][r-handoff]).
- [Deployment validation](Deployment-Validation) — kind-first
  before GKE ([rule][r-deploy]).
- [Execution model](Execution-Model) — the foundational shape
  ([rule][r-exec]).
- [Data access boundary](Data-Access-Boundary) — NoETL data via
  server API only; workers never touch `noetl.*` direct
  ([rule][r-data]).
- [Observability](Observability) — metrics + traceability +
  snowflake IDs ([rule][r-obs]).

[rules]: https://github.com/noetl/ai-meta/tree/main/agents/rules
[r-issue]: https://github.com/noetl/ai-meta/blob/main/agents/rules/issue-tracking.md
[r-wiki]: https://github.com/noetl/ai-meta/blob/main/agents/rules/wiki-maintenance.md
[r-handoff]: https://github.com/noetl/ai-meta/blob/main/agents/rules/handoffs.md
[r-deploy]: https://github.com/noetl/ai-meta/blob/main/agents/rules/deployment-validation.md
[r-exec]: https://github.com/noetl/ai-meta/blob/main/agents/rules/execution-model.md
[r-data]: https://github.com/noetl/ai-meta/blob/main/agents/rules/data-access-boundary.md
[r-obs]: https://github.com/noetl/ai-meta/blob/main/agents/rules/observability.md

## How to use this dashboard

- **Just landed in this codebase?** Read [Repo Map](Repo-Map),
  then [Execution Model](Execution-Model), then the umbrella for
  whatever you're working on.
- **Picking up an in-flight task?** Find the matching umbrella
  page above; it has the full state of the work + the next
  concrete step.
- **Need to file new work?** Follow the
  [issue tracking convention](Issue-Tracking) — open the ai-task
  issue on `noetl/ai-meta`, then add the umbrella to the table
  above and create the corresponding wiki page.
- **Maintenance pass?** Refresh this Home + the [Sessions Log](Sessions-Log)
  + the [Releases](Releases) page when you bump a submodule
  pointer.
