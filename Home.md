# NoETL Ecosystem Dashboard

**Last refreshed:** 2026-06-02 by Claude session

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

Six open umbrellas in the [`ai-task` queue][ai-task].  Each has a
dedicated page below with status, sub-tasks, related PRs, and
session decisions.

| # | Umbrella | Status | Wiki page |
|---|---|---|---|
| [#30][i30] | Execute Appendix H — phased Rust migration of runtime hot path | In flight (R-2 / R-3) | [Umbrella: Rust Worker Migration](Umbrella-Rust-Worker-Migration) |
| [#43][i43] | R-3 Phase C-2: container tool kind callback for K8s Job dispatch | In flight (design) | [Umbrella: Container Tool Callback](Umbrella-Container-Tool-Callback) |
| [#45][i45] | Replace remaining Python runtime components with Rust (server, outbox-publisher, projector) | Design (ADR landed) | [Umbrella: Python Services to Rust](Umbrella-Python-Services-To-Rust) |
| [#46][i46] | Design: "system" worker pool — privileged playbook plug-in surface | Design (ADR landed) | [Umbrella: System Pool Design](Umbrella-System-Pool-Design) |
| [#47][i47] | Rust worker: implement `task_sequence` tool kind (regression gap) | Ready to pick up | [Umbrella: Rust Worker Parity Gaps](Umbrella-Rust-Worker-Parity-Gaps) |
| [#48][i48] | Rust worker: postgres tool credential alias resolution (regression gap) | Ready to pick up | [Umbrella: Rust Worker Parity Gaps](Umbrella-Rust-Worker-Parity-Gaps) |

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

| Repo | Role | Version | Recent |
|---|---|---|---|
| [`noetl/noetl`][r-noetl] | Python control plane + DSL | v4.8.0 | KEDA multi-trigger landed (#657) |
| [`noetl/server`][r-server] | Rust control plane (early skeleton) | v2.0.1 | Receives put_result from Rust worker |
| [`noetl/worker`][r-worker] | Rust NATS pull worker | **v5.9.0** | Multi-arch image (amd64 + arm64 native) |
| [`noetl/tools`][r-tools] | Shared tool registry crate | v2.16.0 | 14 tool kinds |
| [`noetl/cli`][r-cli] | Rust CLI + local-mode runner | v4.8.0 | Includes noetl-executor crate |
| [`noetl/gateway`][r-gateway] | Gatekeeper — auth + SSE | v2.14.1 | Runtime contract Auth0 |
| [`noetl/ops`][r-ops] | Helm + manifests | (untagged) | Routing flag flipped via #138 |
| [`noetl/docs`][r-docs] | Docusaurus site | (untagged) | ADR for system pool landed (#176) |
| [`noetl/travel`][r-travel] | Reference SPA (domain-fork example) | (untagged) | Production |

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

```
              ┌──────────────────┐
              │  Gateway         │  noetl/gateway  v2.14.1
              │  (Rust)          │  auth · SSE · subscriptions
              └────────┬─────────┘
                       │ HTTPS
              ┌────────▼─────────┐
              │  Server (Python) │  noetl/noetl    v4.8.0
              │  noetl-server    │  catalog · execute · events
              └────────┬─────────┘
                       │
        ┌──────────────┼──────────────────┐
        │              │                  │
        ▼              ▼                  ▼
  ┌──────────┐  ┌────────────┐    ┌────────────┐
  │ outbox-  │  │ projector  │    │ NATS       │
  │ publisher│  │ (Python)   │    │ JetStream  │
  │ (Python) │  │            │    │            │
  └──────────┘  └────────────┘    └─────┬──────┘
                                        │
                          ┌─────────────┼────────────┐
                          ▼             ▼            ▼
                    ┌─────────┐  ┌──────────┐  ┌─────────────┐
                    │ Python  │  │ Rust     │  │ system-pool │
                    │ worker  │  │ worker   │  │ (proposed)  │
                    │ pool    │  │ v5.9.0   │  │ #45 #46     │
                    └─────────┘  └──────────┘  └─────────────┘
                       agent       shared          system_*
                       kind        kinds           kinds
```

Per-pool NATS routing scheme details: [noetl/ai-meta#42][i42]
(merged 2026-06-01).

[i42]: https://github.com/noetl/ai-meta/issues/42

**In-flight migration:** Python → Rust on the runtime hot path
(see [Umbrella: Rust Worker Migration](Umbrella-Rust-Worker-Migration))
and the parallel non-worker services
(see [Umbrella: Python Services to Rust](Umbrella-Python-Services-To-Rust)).

## Sessions log

Chronological notes on what each session accomplished — see
[Sessions Log](Sessions-Log).

**Most recent:**

- **2026-06-02** — v5.9.0 worker multi-arch republish; routing
  flag flip end-to-end on kind; regression run surfaced
  noetl/ai-meta#47 + #48 (Rust worker parity gaps); system-pool
  ADR + wikis landed.
  [Session details](Sessions-Log#2026-06-02-rust-worker-v590-validation--system-pool-adr)
- **2026-06-01** — PR-5 routing flag cutover landed on ops main;
  noetl/ai-meta#44 multi-arch publishing umbrella opened.
- **2026-05-30** — PR-2c worker noetl-tools registry adoption
  completed (8 sub-PRs).

## Releases

See [Releases](Releases) for the per-repo release log with links
to GitHub Releases pages.

Recent (2026-06):

- `noetl/worker` **v5.9.0** — multi-arch native arm64 image; KEDA
  multi-trigger scaler.
- `noetl/cli` **v4.8.0** — port-conflict probe + global `--context`
  flag.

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
- [Observability](Observability) — metrics + traceability +
  snowflake IDs ([rule][r-obs]).

[rules]: https://github.com/noetl/ai-meta/tree/main/agents/rules
[r-issue]: https://github.com/noetl/ai-meta/blob/main/agents/rules/issue-tracking.md
[r-wiki]: https://github.com/noetl/ai-meta/blob/main/agents/rules/wiki-maintenance.md
[r-handoff]: https://github.com/noetl/ai-meta/blob/main/agents/rules/handoffs.md
[r-deploy]: https://github.com/noetl/ai-meta/blob/main/agents/rules/deployment-validation.md
[r-exec]: https://github.com/noetl/ai-meta/blob/main/agents/rules/execution-model.md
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
