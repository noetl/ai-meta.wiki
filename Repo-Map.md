# Repo Map

Every submodule under `repos/` mapped to its role in the NoETL
ecosystem.  Use this when you don't know which repo to open.

**Last refreshed:** 2026-06-02

## Production repos (active development)

### Control plane

| Repo | Language | Role | Wiki | Version | Last commit |
|---|---|---|---|---|---|
| [`noetl/noetl`](https://github.com/noetl/noetl) | Python | Control plane (server, projector, outbox-publisher), DSL semantics, playbook runtime | [wiki](https://github.com/noetl/noetl/wiki) | v4.8.0 | 2026-06-01 |
| [`noetl/server`](https://github.com/noetl/server) | Rust | Rust port of the control plane (early skeleton; receives `put_result` from Rust worker today) | [wiki](https://github.com/noetl/server/wiki) | v2.0.1 | 2026-05-31 |
| [`noetl/gateway`](https://github.com/noetl/gateway) | Rust | Auth + SSE + subscription gatekeeper (Auth0 PKCE, runtime contract exposure) | [wiki](https://github.com/noetl/gateway/wiki) | v2.14.1 | 2026-05-29 |

### Workers

| Repo | Language | Role | Wiki | Version | Last commit |
|---|---|---|---|---|---|
| [`noetl/worker`](https://github.com/noetl/worker) | Rust | NATS pull worker; consumes commands, executes tools, emits events | [wiki](https://github.com/noetl/worker/wiki) | **v5.9.0** | 2026-06-01 |
| `noetl-worker` (Python pool) | Python | Lives inside `noetl/noetl`; still handles `agent` tool kind per `POOL_FILTER_MAP` | (in main wiki) | (with noetl/noetl) | (with noetl/noetl) |

### CLI + tools

| Repo | Language | Role | Wiki | Version | Last commit |
|---|---|---|---|---|---|
| [`noetl/cli`](https://github.com/noetl/cli) | Rust | The `noetl` CLI binary; includes `noetl-executor` shared crate for local-mode execution | [wiki](https://github.com/noetl/cli/wiki) | v4.8.0 | 2026-06-02 |
| [`noetl/tools`](https://github.com/noetl/tools) | Rust | Shared tool-kind registry crate (14 kinds: http, postgres, duckdb, gcs, snowflake, ...) | [wiki](https://github.com/noetl/tools/wiki) | v2.16.0 | 2026-06-02 |

### Operations

| Repo | Language | Role | Wiki | Version | Last commit |
|---|---|---|---|---|---|
| [`noetl/ops`](https://github.com/noetl/ops) | YAML/Helm | Kubernetes manifests, Helm chart, KEDA scalers, NATS supercluster, deployment automation | [wiki](https://github.com/noetl/ops/wiki) | (untagged) | 2026-06-01 |
| [`noetl/doctor`](https://github.com/noetl/doctor) | Rust | Operational health checks + diagnostics | [wiki](https://github.com/noetl/doctor/wiki) | — | — |
| [`noetl/e2e`](https://github.com/noetl/e2e) | YAML | End-to-end regression test fixtures (152 playbooks; 36 enabled) | [wiki](https://github.com/noetl/e2e/wiki) | — | 2026-05-18 |

### Documentation

| Repo | Role | Wiki / Site | Last commit |
|---|---|---|---|
| [`noetl/docs`](https://github.com/noetl/docs) | Docusaurus site at <https://noetl.dev/docs> — engineer-facing architecture, ADRs, Appendix H | <https://noetl.dev/docs> | 2026-06-02 |
| [`noetl/book`](https://github.com/noetl/book) | **The NoETL Book**: an mdBook guide to the whole ecosystem (Rust-Book structure + Brown CEL quizzes/visualizations). Outline `src/SUMMARY.md`, plan `docs/BOOK-PLAN.md`; every page is badged REAL / PARTIAL / TARGET. Registered 2026-11-13 ([ai-meta#563](https://github.com/noetl/ai-meta/issues/563)). No wiki repo | (not yet hosted) | 2026-11-13 |
| `noetl-wiki` | Application reference wiki for noetl/noetl | [wiki](https://github.com/noetl/noetl/wiki) | (rolling) |

### Reference applications

| Repo | Role | Wiki | Last commit |
|---|---|---|---|
| [`noetl/travel`](https://github.com/noetl/travel) | Reference SPA — domain-fork example built on NoETL (travel itinerary widgets, gateway integration) | [wiki](https://github.com/noetl/travel/wiki) | 2026-05-28 |
| [`noetl/gui`](https://github.com/noetl/gui) | Operator GUI for catalog browse + execution monitor | [wiki](https://github.com/noetl/gui/wiki) | — |

### Distribution

| Repo | Role | Wiki | Last commit |
|---|---|---|---|
| [`noetl/apt`](https://github.com/noetl/apt) | Debian package repository for CLI binaries | [wiki](https://github.com/noetl/apt/wiki) | — |

### Storage and agent architecture

⚠ `noetl/ehdb` was missing from this page entirely until 2026-09-21,
despite being a production repo since 2026-07 — the page is a
representation, and it had drifted.

| Repo | Language | Role | Wiki | Version | Last commit |
|---|---|---|---|---|---|
| [`noetl/ehdb`](https://github.com/noetl/ehdb) | Rust | Event Horizon DB — the Arrow-native storage substrate; command bus + event bus in prod since 2026-07-27 | [wiki](https://github.com/noetl/ehdb/wiki) | **v0.3.0** | (rolling) |
| [`noetl/catalog`](https://github.com/noetl/catalog) | Rust | Generalized, event-sourced catalog of NoETL internal resources (playbooks first). **Storage is EHDB** — a write is an event, a read is a fold; it stands up no datastore of its own. | [wiki](https://github.com/noetl/catalog/wiki) | — no release yet | 2026-10-06 (created) |
| [`noetl/signal-mesh`](https://github.com/noetl/signal-mesh) | Rust | Tiered A2A/ReAct agent mesh over the EHDB event log. ⚠ Design + POC — nothing deployed, nothing enabled. Consumes `ehdb-core` as a library pinned at `v0.3.0` | [wiki](https://github.com/noetl/signal-mesh/wiki) | v0.1.0 (untagged) | 2026-09-21 |

## Meta / orchestration

| Repo | Role |
|---|---|
| [`noetl/ai-meta`](https://github.com/noetl/ai-meta) | **This repo.** Cross-repo orchestration: shared `agents/rules/`, `memory/`, `sync/`, submodule pointers (`repos/`), `handoffs/`, and **this wiki** (the ecosystem dashboard) |

## Wikis as separate Git submodules

Every per-repo wiki is itself a Git repo at `<repo>.wiki.git`.
ai-meta pins each wiki as a submodule under `repos/<name>-wiki/`
so wiki updates land in the same coordinated change set as code
updates.  See [`agents/rules/wiki-maintenance.md`][r-wiki].

Wiki submodules tracked here:

- `repos/noetl-wiki/` → application docs
- `repos/noetl-server-wiki/` → Rust control plane
- `repos/noetl-worker-wiki/` → Rust pull worker
- `repos/noetl-tools-wiki/` → tool registry
- `repos/noetl-cli-wiki/` → CLI
- `repos/noetl-gateway-wiki/` → gatekeeper
- `repos/noetl-ops-wiki/` → manifests + Helm
- `repos/noetl-travel-wiki/` → SPA reference
- `repos/noetl-doctor-wiki/` → diagnostics
- `repos/noetl-e2e-wiki/` → e2e harness
- `repos/noetl-gui-wiki/` → operator GUI
- `repos/noetl-apt-wiki/` → APT repo
- `repos/ehdb-wiki/` → EHDB design docs
- `repos/signal-mesh-wiki/` → A2A signal mesh (front door to the repo docs)
- `repos/ai-meta-wiki/` → **this wiki** (the dashboard)

[r-wiki]: https://github.com/noetl/ai-meta/blob/main/agents/rules/wiki-maintenance.md
