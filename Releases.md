# Releases

Per-repo release history with links to GitHub Releases pages.
Maintained alongside submodule pointer bumps.

**Last refreshed:** 2026-06-02

> **How this page stays current.** Every `chore(sync): bump <repo>
> to <sha>` commit in ai-meta should add a line here if the bumped
> SHA is a tagged release.  See
> [Wiki Convention](Wiki-Convention) and
> [Sessions Log](Sessions-Log) for cross-references.

## Timeline (all repos, last 14 days)

| Date | Repo | Version | Headline |
|---|---|---|---|
| **2026-06-03** | `noetl/server` | **v2.3.0** | Phase B Round 1 — Prometheus metrics surface.  Adds the global `Registry` (lazy `OnceLock`) + `GET /metrics` exposition (gated by `AppConfig.disable_metrics`).  First instrumented write boundary: `POST /api/events` records `noetl_events_ingested_total{event_type, status}` + `noetl_event_ingest_duration_seconds{event_type}` on every dispatch (handler split into wrapper + inner so both Ok and Err paths record).  Per `agents/rules/observability.md` Principles 1+2+4 — `_total` / `_seconds` suffixes, low-cardinality labels only, `execution_id` stays on spans.  Foundation for "verify under load" — Round 2 of [noetl/server#21](https://github.com/noetl/server/issues/21) fans the same instrumentation across the other 5 Phase B POST endpoints; Round 3 wires a Rust worker pool pointed at the Rust server; Round 4 is the load smoke.  Merged via [#24](https://github.com/noetl/server/pull/24). |
| **2026-06-03** | `noetl/server` | **v2.2.1** | Phase A drive-by — closes the catalog `null`-vs-omit drift.  `CatalogEntryResponse` adds the missing `layout` field and drops `skip_serializing_if = "Option::is_none"` from `content` / `payload` / `meta` / `layout` so optional JSON fields serialise as explicit `null`, matching Python pydantic's no-`exclude_none` default.  Surfaced in the parity harness for `POST /api/catalog/list` after v2.2.0 landed; same null-vs-omit pattern as the v2.2.0 `UiSchemaField` fix.  Kind-validated PASS byte-identical for both `POST /api/catalog/list` and `GET /api/catalog/{path}/ui_schema`.  Merged via [#23](https://github.com/noetl/server/pull/23). |
| **2026-06-03** | `noetl/tools` | **v2.17.0** | Adds bounded `js_consume` operation to the `nats` tool kind — pulls up to `batch` (≤1000) messages from a pre-existing durable pull consumer with a hard `timeout_ms` cap (≤5000ms).  Honors the execution-model "never hold a worker slot indefinitely" rule.  Unblocks Phase 2.b of [noetl/ai-meta#46](https://github.com/noetl/ai-meta/issues/46) (system pool — projector replacement playbook will drain NOETL_EVENTS via js_consume).  Closes [noetl/ai-meta#52](https://github.com/noetl/ai-meta/issues/52).  Merged via [#14](https://github.com/noetl/tools/pull/14). |
| **2026-06-03** | `noetl/server` | **v2.2.0** | Phase A round 5 — **closes Phase A**.  Ports `/api/catalog/{path}/ui_schema` (~720 LoC including 26 unit tests): YAML inference + inline `# ui:` directive scanner + field-kind branching, byte-identical to the Python pydantic wire shape after timestamp normalisation.  Drive-by schema fixes: `catalog.version` aligned to Postgres `smallint` (i16, not i32) across model + queries + service; `get_catalog_by_id` corrected from `WHERE id` to `WHERE catalog_id` (same alias-vs-column drift as v2.1.5).  Closes [noetl/server#18](https://github.com/noetl/server/issues/18).  Merged via [#20](https://github.com/noetl/server/pull/20).  Pairs with [noetl/ops#152](https://github.com/noetl/ops/pull/152) (parity harness normalises `generated_at`). |
| **2026-06-03** | `noetl/ops` | (untagged @ `3ef4013`) | Parity harness adds `generated_at` to NORMALIZE_JQ so the new ui_schema probe shows PASS instead of DIFF on the ephemeral per-request timestamp.  [#152](https://github.com/noetl/ops/pull/152). |
| **2026-06-02** | `noetl/server` | **v2.1.6** | Phase A round 4 parity fix — removes `/api/runtimes` (Rust-side innovation with no Python equivalent; no callers across worker/cli/tools/gateway).  Handler retained with `#[allow(dead_code)]` for the eventual Python backport.  [#19](https://github.com/noetl/server/pull/19).  Pairs with [noetl/ops#151](https://github.com/noetl/ops/pull/151).  Follow-up [noetl/server#18](https://github.com/noetl/server/issues/18) tracks the full `/api/catalog/{path}/ui_schema` port (~260 LoC YAML inference). |
| **2026-06-02** | `noetl/ops` | (untagged @ `881e8db`) | Parity harness drops the `/api/runtimes` probe after noetl/server#19.  [#151](https://github.com/noetl/ops/pull/151). |
| **2026-06-02** | `noetl/server` | **v2.1.5** | event_type literals + catalog column-name fixes from #49 Phase A round 3.  Same root cause as v2.1.3 + v2.1.4: Rust written against imagined schema.  [#17](https://github.com/noetl/server/pull/17). |
| **2026-06-02** | `noetl/ops` | (untagged @ `bef4784`) | Parity harness round 2 — adds 8 more read endpoints (executions, vars, catalog, runtimes) with kubectl-based auto-discovery of live fixtures.  [#150](https://github.com/noetl/ops/pull/150).  Pairs with noetl/server#16. |
| **2026-06-02** | `noetl/server` | **v2.1.4** | TIMESTAMP fix for `/api/executions` + `/api/executions/{id}` — `noetl.event.created_at` is naive TIMESTAMP but Rust expected TIMESTAMPTZ; added `AT TIME ZONE 'UTC'` in 3 query sites.  Surfaced by #150 round-2 harness.  [#16](https://github.com/noetl/server/pull/16). |
| **2026-06-02** | `noetl/ops` | (untagged @ `7f7a624`) | Read-endpoint parity diff harness — `validate-server-parity.sh` hits 6 read endpoints on Python + Rust servers and surfaces shape drift.  [#149](https://github.com/noetl/ops/pull/149).  Pairs with noetl/server#15. |
| **2026-06-02** | `noetl/server` | **v2.1.3** | Credential SQL fix — all 8 queries referenced column `data` but real schema is `data_encrypted`.  Surfaced by #149 parity harness.  [#15](https://github.com/noetl/server/pull/15). |
| **2026-06-02** | `noetl/ops` | (untagged @ `6849e3c`) | `system/outbox_publisher.yaml` auth-block fix — switches both `tool: http` steps to the standard `auth: {type: bearer, credential: NOETL_INTERNAL_API_TOKEN}` block.  Closes [#51](https://github.com/noetl/ai-meta/issues/51); kind-validated `200 OK` on `/api/internal/outbox/claim` from the system pool worker.  [#148](https://github.com/noetl/ops/pull/148). |
| **2026-06-02** | `noetl/ops` | (untagged @ `54c1446`) | Rust server kind deployment manifest — [#147](https://github.com/noetl/ops/pull/147).  Pairs with noetl/server#14 (#49 Phase C kind-validation). |
| **2026-06-02** | `noetl/server` | **v2.1.2** | axum 0.8 path-syntax fix — migrates 18 `/:name` route captures to `/{name}`.  Without this fix v2.1.1 panics in `Router::route()` at startup.  Surfaced + fixed during #49 Phase C kind-validation.  [#14](https://github.com/noetl/server/pull/14). |
| **2026-06-02** | `noetl/ops` | (untagged @ `6e82ff2`) | Kind validation rig for credential alias resolution — [#146](https://github.com/noetl/ops/pull/146).  Pairs with noetl/worker#40. |
| **2026-06-02** | `noetl/worker` | **v5.10.0** | Resolve credential aliases in tool config dispatch — `auth: "<alias>"` strings now look up the keychain at dispatch time and substitute the noetl-tools `AuthConfig` shape (or merge postgres connection fields).  Closes [#48](https://github.com/noetl/ai-meta/issues/48) — Rust worker no longer fails with `invalid type: string ..., expected struct AuthConfig`.  [#40](https://github.com/noetl/worker/pull/40). |
| **2026-06-02** | `noetl/ops` | (untagged @ `d103443`) | Kind validation rig for task_sequence → python routing — [#145](https://github.com/noetl/ops/pull/145).  Pairs with noetl/noetl#662. |
| **2026-06-02** | `noetl/noetl` | **v4.12.0** | Route `task_sequence` to python pool — `POOL_FILTER_MAP` gains `"task_sequence": "python"`.  Closes [#47](https://github.com/noetl/ai-meta/issues/47) — Rust worker no longer fails with `Tool not found: task_sequence`.  [#662](https://github.com/noetl/noetl/pull/662). |
| **2026-06-02** | `noetl/ops` | (untagged @ `66282e7`) | Kind validation rig for system-pool path-based routing — [#144](https://github.com/noetl/ops/pull/144).  Pairs with noetl/noetl#661. |
| **2026-06-02** | `noetl/noetl` | **v4.11.0** | Path-based pool routing for `system/*` playbooks (POOL_PATH_PREFIX_MAP + catalog_path_for LRU cache + 6-tuple publish path) — [#661](https://github.com/noetl/noetl/pull/661).  #46 Phase 2.a.2 complete. |
| **2026-06-02** | `noetl/ops` | (untagged @ `b6dd205`) | System pool deployment env wiring — `NOETL_KEYCHAIN_ENV_VARS=NOETL_INTERNAL_API_TOKEN` — [#143](https://github.com/noetl/ops/pull/143).  #46 Phase 2.a.3 complete. |
| **2026-06-02** | `noetl/ops` | (untagged @ `b77244e`) | `playbooks/system/outbox_publisher.yaml` — first system playbook — [#142](https://github.com/noetl/ops/pull/142).  #46 Phase 2.a.1 complete. |
| **2026-06-02** | `noetl/ops` | (untagged @ `a529e55`) | System worker pool deployment manifests + `/api/internal/*` validation rig — [#141](https://github.com/noetl/ops/pull/141), [#139](https://github.com/noetl/ops/pull/139).  #46 Phase 1.b complete. |
| **2026-06-02** | `noetl/server` | **v2.1.1** | events/project schema-match fix (partitioned table, NOT NULL cols, ON CONFLICT DO NOTHING) — [#13](https://github.com/noetl/server/pull/13) |
| **2026-06-02** | `noetl/noetl` | **v4.10.1** | Internal API kind-validation fixes (router prefix, dict-row, noetl.event schema) — [#660](https://github.com/noetl/noetl/pull/660) |
| **2026-06-02** | `noetl/server` | **v2.1.0** | Rust mirror of `/api/internal/*` endpoints — [#12](https://github.com/noetl/server/pull/12).  Closes #49 Phase C on the Rust side. |
| **2026-06-02** | `noetl/noetl` | **v4.10.0** | Internal API endpoints (`/api/internal/outbox/*` + `/events/project`) for system worker pool — [#659](https://github.com/noetl/noetl/pull/659) |
| **2026-06-02** | `noetl/worker` | **v5.9.0 republish** | Native multi-arch (amd64 + arm64); replaces failed QEMU build |
| **2026-06-01** | `noetl/noetl` | **v4.8.0** | KEDA multi-trigger ScaledObject generator; `pool_routing.py` |
| **2026-05-31** | `noetl/tools` | **v2.16.0** | NATS MCP dispatch tool kind |
| **2026-05-31** | `noetl/server` | **v2.0.1** | Event envelope EE-3 (snowflake event_id, `meta.attempts`) |
| **2026-05-30** | `noetl/cli` | **v4.8.0** | Port-conflict probe; global `--context` flag |
| **2026-05-29** | `noetl/gateway` | **v2.14.1** | Runtime contract Auth0 exposure |
| **2026-05-29** | `noetl/server` | v1.0.3 | Skeleton at ~1,967 LoC engine |
| **2026-05-28** | `noetl/tools` | v2.12.0 | result_fetch tool kind (Flight client → server) |
| **2026-05-28** | `noetl/tools` | v2.11.0 | Tabular encoder helper |
| **2026-05-27** | `noetl/cli` | v4.7.0 | `noetl context init --from-gateway` |
| **2026-05-27** | `noetl/worker` | v5.1.0 | Initial noetl-tools registry adoption (PR-2c sweep) |

## noetl/worker

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v5.10.0** | 2026-06-02 | Resolve credential aliases in tool config dispatch.  New `src/executor/auth_alias.rs` (~430 LoC, 11 unit tests + 3 HTTP-integration tests) runs before `serde_json::from_value` and handles bare `auth: "<alias>"` strings.  4 credential types supported (postgres / bearer / api_key / basic); playbook overrides win over keychain defaults; missing alias → clear `Credential alias '<name>' not found in keychain` error.  Closes [#48](https://github.com/noetl/ai-meta/issues/48).  Merged via [#40](https://github.com/noetl/worker/pull/40). | [release](https://github.com/noetl/worker/releases/tag/v5.10.0) |
| **v5.9.0** | 2026-06-02 | Multi-arch image republish — native amd64 + arm64 runners (fixed QEMU timeout from initial v5.9.0 publish).  KEDA multi-trigger scaler.  Per-pool routing scheme integration. | [release](https://github.com/noetl/worker/releases/tag/v5.9.0) |
| v5.8.0 | 2026-05-31 | Snowflake event_id + `meta.attempts`; NATS consumer-lag gauge; observability harness | [release](https://github.com/noetl/worker/releases/tag/v5.8.0) |
| v5.6.0 | 2026-05-29 | Worker tabular encoder (Arrow IPC fallback) + credential scrubbing | [release](https://github.com/noetl/worker/releases/tag/v5.6.0) |
| v5.1.0 | 2026-05-27 | Initial noetl-tools registry adoption (PR-2c sweep) | [release](https://github.com/noetl/worker/releases/tag/v5.1.0) |

## noetl/cli

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v4.8.0** | 2026-05-30 | Port-conflict probe; global `--context` flag; Auth0 dashboard URL fix (regional segment) | [release](https://github.com/noetl/cli/releases/tag/v4.8.0) |
| v4.7.0 | 2026-05-27 | `noetl context init --from-gateway` for runtime contract bootstrap | [release](https://github.com/noetl/cli/releases/tag/v4.7.0) |

## noetl/tools

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v2.17.0** | 2026-06-03 | Bounded `js_consume` operation on the `nats` tool kind — pulls up to `batch` (≤1000) messages from a pre-existing durable pull consumer with a hard `timeout_ms` cap (≤5000ms).  Honors the execution-model "never hold a worker slot indefinitely" rule: `JS_CONSUME_BATCH_MAX = 1000`, `JS_CONSUME_TIMEOUT_MAX_MS = 5_000` enforced at the function call site so a misconfigured playbook can't keep a slot for minutes.  Returns immediately with an empty `messages` array when the stream is idle.  Unblocks Phase 2.b of [noetl/ai-meta#46](https://github.com/noetl/ai-meta/issues/46) — the projector replacement system playbook will drain NOETL_EVENTS via js_consume.  Closes [noetl/ai-meta#52](https://github.com/noetl/ai-meta/issues/52).  Merged via [#14](https://github.com/noetl/tools/pull/14). | [release](https://github.com/noetl/tools/releases/tag/v2.17.0) |
| **v2.16.0** | 2026-05-31 | NATS MCP dispatch tool kind | [release](https://github.com/noetl/tools/releases/tag/v2.16.0) |
| v2.12.0 | 2026-05-28 | result_fetch tool kind (Flight client → server) | [release](https://github.com/noetl/tools/releases/tag/v2.12.0) |
| v2.11.0 | 2026-05-28 | Tabular encoder helper | [release](https://github.com/noetl/tools/releases/tag/v2.11.0) |

## noetl/server

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v2.3.0** | 2026-06-03 | Phase B Round 1 of [noetl/server#21](https://github.com/noetl/server/issues/21) (noetl/ai-meta#49) — Prometheus metrics surface, the foundation for "verify under load."  New module `src/metrics.rs` (~180 LoC + 5 unit tests) provides a global `Registry` via `OnceLock`, lazy-init counters and histograms via `OnceLock<IntCounterVec>` / `OnceLock<HistogramVec>`, and a `gather_text()` helper that renders the standard Prometheus text-exposition format.  `GET /metrics` route added to `health_routes` in `main.rs`, gated by the existing `AppConfig.disable_metrics` knob (default on); handler in `handlers/health.rs::metrics` returns `text/plain; version=0.0.4; charset=utf-8`.  First instrumented write boundary: `POST /api/events` is split into a thin wrapper (`handle_event`) + body (`handle_event_inner`) so the wrapper can record `noetl_events_ingested_total{event_type, status}` (counter — one increment per call, Ok or Err) and `noetl_event_ingest_duration_seconds{event_type}` (histogram, buckets 1ms–10s) without coupling the body to the metrics module.  Per `agents/rules/observability.md` Principles 1+2+4: `_total` / `_seconds` suffix conventions, `event_type` + `status` are low-cardinality enum labels, `execution_id` is NOT a Prometheus label (cardinality blow-up — it stays on tracing spans only per Principle 4).  Kind-validated against live cluster: counter increments and histogram buckets populate correctly after sample `POST /api/events` traffic.  Merged via [#24](https://github.com/noetl/server/pull/24). | [release](https://github.com/noetl/server/releases/tag/v2.3.0) |
| **v2.2.1** | 2026-06-03 | Phase A drive-by — closes the catalog `null`-vs-omit drift surfaced by the parity harness after v2.2.0 landed.  `CatalogEntryResponse` (in `src/db/models/catalog.rs`) gets the missing `pub layout: Option<serde_json::Value>` field, and the `skip_serializing_if = "Option::is_none"` attrs are dropped from `content` / `layout` / `payload` / `meta` so optional JSON fields serialise as explicit `null`, matching Python pydantic's default (no `exclude_none` config on the source model at `repos/noetl/noetl/server/api/catalog/schema.py:133`).  Same null-vs-omit pattern as the v2.2.0 `UiSchemaField` fix — the catalog/list response had the bug for the same reason, just not exercised by Phase A round 5.  Kind-validated PASS byte-identical for `POST /api/catalog/list` (was DIFF on `layout: null` missing); ui_schema probe also still PASS — no regression.  Merged via [#23](https://github.com/noetl/server/pull/23). | [release](https://github.com/noetl/server/releases/tag/v2.2.1) |
| **v2.2.0** | 2026-06-03 | Phase A round 5 — **closes Phase A** of noetl/ai-meta#49.  Ports `/api/catalog/{path}/ui_schema` (~720 LoC including 26 unit tests in `src/services/ui_schema.rs`): YAML parse + inline `# ui:` directive scanner (secret / enum / credential / description) + immediate-child-of-workload indent detection + field-kind branching (boolean/integer/number/null/object/array/string/enum) — byte-identical to the Python pydantic wire shape (optional fields serialised as explicit `null`, not omitted) after harness normalisation of the per-request `generated_at` timestamp via [noetl/ops#152](https://github.com/noetl/ops/pull/152).  Route mounted as `/api/catalog/{*tail}` (axum's equivalent of FastAPI's `{path:path}` for slash-bearing catalog paths) with handler suffix-matching `/ui_schema`.  Drive-by schema fixes flushed during kind validation: `catalog.version` aligned to Postgres `smallint` (i16, not i32) across `CatalogEntry` / `CatalogEntryResponse` / `CatalogRegisterResponse` + the three query function signatures + the service-side parse — without this, the new route returned `mismatched types; Rust type i32 (as SQL type INT4) is not compatible with SQL type INT2`; `get_catalog_by_id` corrected from the never-matching `WHERE id = $1` to `WHERE catalog_id = $1` (same alias-vs-column drift as the v2.1.5 catalog list fix).  Closes [noetl/server#18](https://github.com/noetl/server/issues/18).  Merged via [#20](https://github.com/noetl/server/pull/20). | [release](https://github.com/noetl/server/releases/tag/v2.2.0) |
| **v2.1.6** | 2026-06-02 | Phase A round 4 — removes `/api/runtimes` (Rust-side innovation; no Python equivalent and no callers across worker/cli/tools/gateway) for byte-identical contract per noetl/ai-meta#49 constraint #2.  Handler `runtime::list_all` retained with `#[allow(dead_code)]` for the eventual Python backport (re-wiring is a one-line `main.rs` edit).  Pairs with [noetl/ops#151](https://github.com/noetl/ops/pull/151) (harness probe drop).  The companion `/api/catalog/{path}/ui_schema` gap is tracked separately as [noetl/server#18](https://github.com/noetl/server/issues/18) (full ~260 LoC YAML inference helper port — deserves its own PR + kind validation, not a one-shot fix).  Merged via [#19](https://github.com/noetl/server/pull/19). | [release](https://github.com/noetl/server/releases/tag/v2.1.6) |
| **v2.1.5** | 2026-06-02 | event_type literals + catalog column-name fixes — Rust queries used underscore-style event_types (`playbook_started/completed/failed`) but real values are dot-style (`playbook.initialized/completed/failed`); catalog SELECTs referenced `id` but real PK is `catalog_id`; both bugs same root cause as the v2.1.3 credential and v2.1.4 timestamp fixes (Rust written against an imagined schema rather than the live one).  6 sites in `ExecutionService` + 5 sites in `db/queries/catalog.rs` updated.  Surfaced by noetl/ai-meta#49 Phase A round 3.  Merged via [#17](https://github.com/noetl/server/pull/17). | [release](https://github.com/noetl/server/releases/tag/v2.1.5) |
| **v2.1.4** | 2026-06-02 | `noetl.event.created_at` is naive TIMESTAMP (no tz) but Rust services decoded into `DateTime<Utc>` (TIMESTAMPTZ); both `/api/executions` and `/api/executions/{id}` returned 500.  Added `AT TIME ZONE 'UTC'` to 3 query sites in `ExecutionService::list` + `get`.  No struct change.  Surfaced by noetl/ops#150 round-2 parity harness.  Merged via [#16](https://github.com/noetl/server/pull/16). | [release](https://github.com/noetl/server/releases/tag/v2.1.4) |
| **v2.1.3** | 2026-06-02 | Credential SQL fix — all 8 queries in `src/db/queries/credential.rs` referenced column `data` (which doesn't exist); real schema has `data_encrypted`.  Fixed by `data_encrypted AS data` in SELECTs + using the real column name in INSERT/UPDATE.  Surfaced by the noetl/ops#149 parity diff harness; `GET /api/credentials` no longer 500s on column lookup (deeper TEXT/BYTEA type mismatch surfaces underneath — tracked as follow-up).  Merged via [#15](https://github.com/noetl/server/pull/15). | [release](https://github.com/noetl/server/releases/tag/v2.1.3) |
| **v2.1.2** | 2026-06-02 | axum 0.8 path-syntax fix — migrates all 18 path captures from the v0.7 `:name` style to the v0.8 `{name}` style.  Without this fix the v2.1.1 binary panics in `Router::route()` at startup before binding the HTTP listener, so the server had never actually run in any deployment until now.  Surfaced during #49 Phase C kind-validation.  Merged via [#14](https://github.com/noetl/server/pull/14). | [release](https://github.com/noetl/server/releases/tag/v2.1.2) |
| **v2.1.1** | 2026-06-02 | events/project schema-match fix (partitioned `noetl.event` table, NOT NULL cols, ON CONFLICT DO NOTHING).  Merged via [#13](https://github.com/noetl/server/pull/13). | [release](https://github.com/noetl/server/releases/tag/v2.1.1) |
| **v2.1.0** | 2026-06-02 | Rust mirror of `/api/internal/*` endpoints (5 outbox + projector routes; bearer-token auth gate; tracing spans).  Merged via [#12](https://github.com/noetl/server/pull/12). | [release](https://github.com/noetl/server/releases/tag/v2.1.0) |
| **v2.0.1** | 2026-05-31 | Event envelope EE-3 (snowflake event_id, `meta.attempts`) | [release](https://github.com/noetl/server/releases/tag/v2.0.1) |
| v1.0.3 | 2026-05-29 | Skeleton at ~1,967 LoC engine | [release](https://github.com/noetl/server/releases/tag/v1.0.3) |

## noetl/gateway

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v2.14.1** | 2026-05-29 | Runtime contract Auth0 exposure | [release](https://github.com/noetl/gateway/releases/tag/v2.14.1) |
| v2.12.0 | 2026-05-25 | Subscription routing rework | [release](https://github.com/noetl/gateway/releases/tag/v2.12.0) |

## noetl/noetl

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v4.12.0** | 2026-06-02 | Route `task_sequence` to python pool — `POOL_FILTER_MAP` gains `"task_sequence": "python"`.  `task_sequence` is an engine-level pipeline construct (~1.2k LoC `TaskSequenceExecutor` + ~11 special-case engine sites), not a tool kind in the noetl-tools sense; routing closes the regression gap [#47](https://github.com/noetl/ai-meta/issues/47) without multi-week Rust port work.  Merged via [#662](https://github.com/noetl/noetl/pull/662). | [release](https://github.com/noetl/noetl/releases/tag/v4.12.0) |
| **v4.11.0** | 2026-06-02 | Path-based pool routing for `system/*` playbooks.  Extends `pool_routing.py` with `POOL_PATH_PREFIX_MAP` (privileged catalog path → pool segment); precedence rule: path wins over tool kind.  Adds `catalog_path_for(catalog_id)` LRU cache.  Threads `playbook_path` through the publish pipeline (4 emit call sites + `_publish_commands_with_recovery` + reaper).  Closes [#46 Phase 2.a.2](https://github.com/noetl/ai-meta/issues/46).  Merged via [#661](https://github.com/noetl/noetl/pull/661). | [release](https://github.com/noetl/noetl/releases/tag/v4.11.0) |
| **v4.10.1** | 2026-06-02 | Kind-validation fixes for v4.10.0: router prefix `/api/internal` → `/internal`; dict-row tuple subscript in pending-count; `noetl.event` schema match (partitioned table, NOT NULL cols, ON CONFLICT DO NOTHING).  Merged via [#660](https://github.com/noetl/noetl/pull/660). | [release](https://github.com/noetl/noetl/releases/tag/v4.10.1) |
| **v4.10.0** | 2026-06-02 | Internal API endpoints (`/api/internal/outbox/{claim,mark-published,mark-failed,pending-count}` + `/api/internal/events/project`) for the system worker pool; bearer-token gated.  Unblocks [#46 Phase 2](https://github.com/noetl/ai-meta/issues/46) system playbooks. | [release](https://github.com/noetl/noetl/releases/tag/v4.10.0) |
| v4.8.0 | 2026-06-01 | KEDA multi-trigger ScaledObject generator; pool routing module (`pool_routing.py`) | [release](https://github.com/noetl/noetl/releases/tag/v4.8.0) |
| v4.7.0 | 2026-05-30 | terminal-event fast path + handle_event perf tuning rounds 1-5 | [release](https://github.com/noetl/noetl/releases/tag/v4.7.0) |

## Untagged / continuous

These repos don't tag formally; track via submodule pointer SHAs.

- `noetl/docs` — Docusaurus site, deploys on push to main
- `noetl/ops` — Helm chart + manifests, deploys via the
  `automation/development/noetl.yaml` playbook
- `noetl/travel` — Cloudflare Pages deploys on push to main
- `noetl/e2e` — test fixtures, no release artefact
