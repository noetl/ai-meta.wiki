### NoETL Dashboard

- **[Home](Home)** — overview
- [Repo Map](Repo-Map)
- [Releases](Releases)
- [Sessions Log](Sessions-Log)
- **[Codex Handover](Codex-Handover)** — Muno/travel + SLM + safe deploy
- **[Handover #169 JWT](Handover-169-JWT)** — Auth0 JWT verify: shadow → enforce

### Active Umbrellas

- **[Catalog Model on EHDB](Umbrella-Catalog-Model)** ([#427](https://github.com/noetl/ai-meta/issues/427)) — generalized catalog of internal resources; **EHDB is the only store**; P0+P1 landed
- **[EHDB Primary Serve Path](Umbrella-EHDB-Primary-Serve)** ([#257](https://github.com/noetl/ai-meta/issues/257)) — writer-fronted tier service; **nothing is primary anywhere**
- **[Domain-Specific SLM Platform](Umbrella-Domain-SLM-Platform)** ([#139](https://github.com/noetl/ai-meta/issues/139)) — RFC (design); travel#63 is the reference impl
- **[Secrets Wallet](Umbrella-Secrets-Wallet)** ([#61](https://github.com/noetl/ai-meta/issues/61)) — SECURITY (design)
- **[Rust Server Port](Umbrella-Rust-Server-Port)** ([#49](https://github.com/noetl/ai-meta/issues/49)) — PRIMARY
- **[Decoupled Context + Event Chain](Umbrella-Decoupled-Context-Event-Chain)** ([#115](https://github.com/noetl/ai-meta/issues/115)) — RFC (design), reframes #101
- [Orchestrator Scaling](Umbrella-Orchestrator-Scaling) ([#101](https://github.com/noetl/ai-meta/issues/101)) — reframed by #115; consume side = #115 Phase 1
- [Event WAL + Derivable Storage](Umbrella-Event-WAL-Storage) ([#104](https://github.com/noetl/ai-meta/issues/104)) — Round 01 (locator) PR open
- [WASM Plug-in Compilation](Umbrella-WASM-Plugin-Compilation) ([#105](https://github.com/noetl/ai-meta/issues/105)) — system-pool plug-in hot-reload (ADR Phase 4)
- [Interstate Runtime Bus](Umbrella-Interstate-Runtime-Bus) ([#586](https://github.com/noetl/ai-meta/issues/586)) — mailboxes for registered runtimes, as events (RFC merged)
- [Worker Cells + Firecracker](Umbrella-Worker-Cells-Firecracker) ([#584](https://github.com/noetl/ai-meta/issues/584)) — cell model, microVM isolation (RFC merged)
- [Distributed Playbook Catalog](Umbrella-Distributed-Playbook-Catalog) ([#548](https://github.com/noetl/ai-meta/issues/548)) — content digests, execution pinning, cross-cluster discovery, compiled playbooks
- **[System Pool Design](Umbrella-System-Pool-Design)** ([#46](https://github.com/noetl/ai-meta/issues/46)) — PRIMARY
- [Regression Baseline Migration](Umbrella-Regression-Baseline) ([#98](https://github.com/noetl/ai-meta/issues/98)) — e2e
- [Subscription / Listener Tool](Umbrella-Subscription-Listener) ([#90](https://github.com/noetl/ai-meta/issues/90)) — RFC
- [Container Tool Callback](Umbrella-Container-Tool-Callback) ([#43](https://github.com/noetl/ai-meta/issues/43))
- [Rust Worker Parity Gaps](Umbrella-Rust-Worker-Parity-Gaps) ([#47](https://github.com/noetl/ai-meta/issues/47) · [#48](https://github.com/noetl/ai-meta/issues/48))
- [Event Envelope Reconciliation](Umbrella-Event-Envelope) ([#51 in TaskList](#))

### Closed Umbrellas

- **[Cursor Loop Mode](Umbrella-Cursor-Loop-Mode)** ([#100](https://github.com/noetl/ai-meta/issues/100)) — server v3.8.0 + tools v3.10.1, 2026-06-15
- **[Transfer Tool Credentials](Umbrella-Transfer-Tool-Credentials)** ([#99](https://github.com/noetl/ai-meta/issues/99)) — tools v3.10.0 + worker v5.22.0, 2026-06-14
- **[Explicit Input Binding](Umbrella-Explicit-Input-Binding)** ([#77](https://github.com/noetl/ai-meta/issues/77)) — v3.0.0 shipped 2026-06-09
- [Rust Worker Migration](Umbrella-Rust-Worker-Migration) ([#30](https://github.com/noetl/ai-meta/issues/30))
- [Python Services → Rust](Umbrella-Python-Services-To-Rust) ([#45](https://github.com/noetl/ai-meta/issues/45))

### Conventions

- **[Agent Coordination](Agent-Coordination)** — Claude ⇄ Codex lanes + shared-surface deconfliction
- [Issue Tracking](Issue-Tracking)
- **[Continuous Integration](Continuous-Integration)** — the ai-meta pointer + docs gate, and every repo's PR-gate status
- [Wiki Convention](Wiki-Convention)
- [Handoffs](Handoffs)
- [Deployment Validation](Deployment-Validation)
- [Execution Model](Execution-Model)
- [Data Access Boundary](Data-Access-Boundary)
- [Observability](Observability)

### Specs

- [Specs Index](Specs-Index) — cross-repo + architectural specs

### Per-repo wikis

- [noetl/noetl wiki](https://github.com/noetl/noetl/wiki) — app + DSL
- [noetl/server wiki](https://github.com/noetl/server/wiki) — Rust control plane
- [noetl/worker wiki](https://github.com/noetl/worker/wiki) — Rust pull worker
- [noetl/tools wiki](https://github.com/noetl/tools/wiki) — tool registry crate
- [noetl/cli wiki](https://github.com/noetl/cli/wiki) — CLI + local mode
- [noetl/gateway wiki](https://github.com/noetl/gateway/wiki) — gatekeeper
- [noetl/ops wiki](https://github.com/noetl/ops/wiki) — Helm + manifests
- [noetl/travel wiki](https://github.com/noetl/travel/wiki) — domain SPA reference
- [Docs site](https://noetl.dev/docs) — engineer-facing architecture
