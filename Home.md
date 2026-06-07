# NoETL Ecosystem Dashboard

**Last refreshed:** 2026-06-07 (Claude session — **server#147 merged — noetl-server v2.50.1 fixes the status-query bug surfaced during the Phase D R4 kind-val.**  `ExecutionService::get_status` now (1) looks up `playbook.completed` / `playbook.failed` events FIRST and returns COMPLETED / FAILED directly, and (2) accepts `'success'` lowercase in the `completed_steps` counter — matching what workers actually emit.  Server lib **499/0/0** (was 493).  Kind-validated end-to-end: prior execution flipped `RUNNING`→`COMPLETED` on the same DB data; fresh fanout_reduce execution reached COMPLETED in ~600ms wall (was previously stuck indefinitely).  Pointer bumped: `repos/server` → `d26abf8`.  Phase D R4 read-side endpoint now matches the orchestrator's decision the moment a terminal event lands.  Prior: **Phase D R4 — fanout_reduce kind-val GREEN on Rust-only stack.** 🎉  Built noetl-server-rust:v2.50.0 from server@499b079 via podman + Dockerfile, loaded into kind, rolled the deployment, ran the fanout_reduce_phase6 fixture from e2e@5da36ea.  Direct DB query against `noetl.event` confirms ALL THREE barrier assertions pass: (1) `playbook.completed` event exists @ 14:25:57.254, (2) exactly 1 `step.enter` for `reduce_customer` (barrier prevented double-dispatch), (3) `reduce_customer.command.completed` AFTER both branches' `command.completed` (orchestrator waited for both upstreams).  Server log confirms: `Step 'reduce_customer' already dispatched in this pass, skipping` (same-pass dedup caught the sibling arc) + `Orchestrator marked execution as terminal terminal_event=playbook.completed`.  **Phase D R4 closes at the orchestrator + e2e level.**  Surfaced separately: `GET /api/executions/{id}/status` returns RUNNING after `playbook.completed` lands (read-side bug, doesn't affect orchestrator correctness) — filed as [noetl/server#146](https://github.com/noetl/server/issues/146).  Prior: **e2e#32 merged — Phase D R4 fanout_reduce kind-val rig ready.**  Durable fixture + script land under `noetl/e2e`: `fixtures/playbooks/fanout_reduce/fanout_reduce_phase6.yaml` (canonical fan-in shape, `start → branch_a/branch_b → reduce_customer → end`) + `scripts/kind_validate_fanout_reduce.sh` (three assertions: COMPLETED status + exactly-one reduce step.enter + reduce.command.completed AFTER both branches').  Modeled after `kind_validate_container_callback.sh`.  Pointer bumped: `repos/e2e` → `5da36ea`.  **Phase D R4 slices 1-3 all shipped at the artefact level.**  Next housekeeping: build a fresh noetl-server image carrying v2.50.0 + load into kind + run the rig to capture green-state evidence.  Prior: **server#145 merged — noetl-server v2.50.0 ships Phase D R4 slice 2.**  `state::apply_event` gains a `"step.skipped" | "step_skipped"` arm that records the step into `state.steps` with `StepState::Skipped` (sets `entered_at` + `completed_at` to the event timestamp).  Closes the gap slice 1's `#[ignore]` test documented — the fan-in barrier now correctly treats a guard-skipped upstream as terminal (no more deferred-forever reduce steps when an upstream's `when` guard evaluates false).  Slice 1's previously-ignored `test_reduce_step_treats_skipped_upstream_as_done` flipped to active + 2 new state-level tests; lib **493/0/0 ignored** (was 490/0/+1).  Pointer bumped: `repos/server` → `499b079`.  Phase D R4 slice 1 (barrier) + slice 2 (skipped state) both shipped at the orchestrator level; remaining work is kind-validation against `fanout_reduce_phase6`.  Prior: **worker#60 merged — noetl-worker v5.14.0 ships the last code piece of the Container Tool Callback umbrella (#43).**  Round 4 worker-side `pending_callback` adoption: `executor::command` checks `tool_result.pending_callback` after success, when `Some(true)` logs INFO + bumps `noetl_worker_call_done_skipped_pending_callback_total{tool_kind}` + **skips its own `call.done` emit** so the server's container-callback endpoint owns the terminal event via the watcher path; when `None` (every existing tool, default) the emit path is preserved bit-for-bit.  126/0 lib tests against published noetl-executor 0.4.1.  Pointer bumped: `repos/worker` → `f96da71`.  Kind-validation against a fresh worker image is the remaining housekeeping step.  Prior: **cli#56 + server#143 merged.** noetl-cli **v4.10.0** ships noetl-executor 0.4.1 (bridge propagates `ToolResult.pending_callback`; release-cli workflow publishing to crates.io now); noetl-server **v2.49.0** ships Phase D R4 first slice — fan-in / reduce barrier ([noetl/server#143](https://github.com/noetl/server/pull/143), closes [server#142](https://github.com/noetl/server/issues/142), tracks [noetl/ai-meta#49](https://github.com/noetl/ai-meta/issues/49) Phase D R4).  Orchestrator now defers dispatch of any step with `incoming_arcs.len() > 1` until ALL upstream steps reach a terminal state; pre-PR it fired the reduce step on the FIRST completing upstream, never seeing the others' results — broke the canonical `fanout_reduce_phase6` shape.  New `build_incoming_arcs(steps)` helper mirrors the Python planner's `incoming` map across all four `NextSpec` variants; barrier-defer check between same-pass dedup and dispatch; single-upstream targets unaffected.  Server lib **490 passed / 0 failed / 1 ignored** (the ignored test documents an `apply_event` `step.skipped` follow-up).  Pointers bumped: `repos/cli` → `77be8be` (v4.10.0), `repos/server` → `be37e5c` (v2.49.0).  Worker PR #60 still draft — waiting on noetl-executor 0.4.1 publish (`cargo build` resolves 0.4.0 today; flips green after publish lands).  Prior: **Container Tool Callback umbrella #43 Round 4 worker-side `pending_callback` adoption — PRs open, blocked on noetl-executor 0.4.1 publish.**  Two-PR chain across `noetl/cli` (executor bridge propagation, [PR #56](https://github.com/noetl/cli/pull/56), closes [cli#55](https://github.com/noetl/cli/issues/55) — noetl-executor 0.4.1 patch propagates the new `ToolResult.pending_callback` field through `reshape_duckdb_result`; 102/0 unit) and `noetl/worker` ([PR #60](https://github.com/noetl/worker/pull/60) **draft, blocked**, closes [worker#59](https://github.com/noetl/worker/issues/59) — `executor::command` checks `tool_result.pending_callback` after success: when `Some(true)` it logs INFO with `execution_id` + bumps the new `noetl_worker_call_done_skipped_pending_callback_total{tool_kind}` counter + **skips its own `call.done` emit**; when `None` the existing emit path is preserved bit-for-bit).  Cargo.toml bumps: worker's `noetl-tools = "2.18"` → `"2.21"` + `noetl-executor = "0.3"` → `"0.4"`.  126/0 worker lib tests pass against the local cli executor; CI here turns green automatically after cli#56 merges + noetl-executor 0.4.1 publishes to crates.io.  Once Round 4 lands + kind-validates with `e2e/scripts/kind_validate_container_callback.sh`, the chain runs in steady-state shape (worker dispatches Job + releases slot without emit; watcher → server's `/api/internal/container-callback/...` emits the only `call.done`; server's `noetl_container_callback_stale_total{state}` goes back to ~0).  Pre-existing: **Container Tool Callback umbrella #43 CLOSED — all four Rust rounds shipped** ([e2e#30](https://github.com/noetl/e2e/pull/30), closed e2e#29; commit `17de21d`).  Round 5 lands the kind-val rig that closes the umbrella: two fixtures (`container_callback_happy_path/` + `container_callback_oom/`) + `scripts/kind_validate_container_callback.sh` rig.  Happy-path uses `alpine:3.19` `sleep+echo`; OOM uses `python:3.12-alpine` with a 40 MiB `bytes()` allocation under a 32Mi memory limit.  Rig preflights (`kubectl + noetl + curl`; watcher Deployment exists + rolled out), registers + executes each fixture, scrapes the server's `/metrics` BEFORE + AFTER, asserts the sum of `noetl_container_callback_total{state=...}` + `noetl_container_callback_stale_total{state=...}` moved by ≥ 1 (the sum-both-counters strategy handles the worker-side `pending_callback` adoption transition).  On failure: dumps watcher logs (tail 50) + server logs filtered to /container-callback/.  Returns 0 on both green; 1 otherwise.  **All 4 Rust rounds in:** Round 1 ops k8s-watcher (ops@8892043), Round 2 server callback endpoint (v2.48.0), Round 3 Tool::Container + ToolResult.pending_callback marker (tools v2.21.0), Round 5 kind-val rig (e2e@17de21d).  Round 4 (Python parity) stays parked per the Rust-only standing direction.  Worker-side `pending_callback` adoption remains as a coordinated follow-up; until it lands the watcher's callback is recorded by `noetl_container_callback_stale_total` (harmless race — playbooks see early completion; the stale-counter dashboard is the migration signal).  **noetl/ai-meta#43 Round 3 — `Tool::Container` + `ToolResult.pending_callback` marker — landed v2.21.0** ([tools#37](https://github.com/noetl/tools/pull/37), closed tools#36).  Closes the last code round in the chain.  `Tool::Container` creates a labeled K8s Job (`noetl.execution-id` + `noetl.step-name` + `noetl.tool-kind=container` labels on both Job + PodTemplate) and returns immediately — the worker slot frees as soon as the create-Job RPC returns.  ContainerConfig mirrors the umbrella's catalog YAML shape (image + command + args + env with literal `value` XOR `value_from { secret_name, secret_key }` + resources + timeout_seconds + service_account + namespace + backoff_limit + restart_policy).  Default namespace: `noetl`; default `backoffLimit: 0` (playbook's own `retry:` block owns retries); default `restartPolicy: Never`.  `generateName: noetl-container-<slug>-<eid>-` where the slug strips chars outside `[a-zA-Z0-9-]` (DNS-1123-safe), truncates to 20, lowercases.  **Additive `ToolResult.pending_callback: Option<bool>`** marker with `skip_serializing_if`; existing consumers see no change.  Set by `Tool::Container` to `Some(true)` to signal "I created an external work item; suppress your normal call.done emit".  Worker-side adoption (suppressing emit when marker set) is a coordinated follow-up — until then the worker emits `call.done` immediately and the watcher's later callback is treated as stale (recorded by `noetl_container_callback_stale_total`).  Harmless race during the transition.  10 existing struct-literal sites backfilled with `pending_callback: None`.  17 new unit tests covering label propagation, generateName shape, slug stripping, env literal + secret-ref, value XOR value_from, empty image rejection, resources requests/limits propagation, defaults (backoff = 0; restartPolicy = Never), service_account, timeout + deadline; lib 258/0.  **Container Tool Callback umbrella #43 — only Round 5 remains** (kind-val rig, [e2e#29](https://github.com/noetl/e2e/issues/29)).  **noetl/ai-meta#43 Round 1 — noetl-k8s-watcher Deployment + RBAC + shell watcher script — landed** ([ops#167](https://github.com/noetl/ops/pull/167), closed ops#166; ops@8892043): external K8s Job watcher that observes Job state transitions in the `noetl` namespace and POSTs terminal-state events to noetl-server's Round-2 endpoint.  Five files in `ci/manifests/k8s-watcher/`: README + rbac.yaml (ServiceAccount + ClusterRole — Jobs/Pods get,list,watch read-only, cluster-scoped) + configmap.yaml (env config + 147-line watcher.sh body) + deployment.yaml (single-replica, Recreate strategy, initContainer waits for noetl-server's /api/health) + kustomization.yaml.  Shell MVP per the sub-issue note — `kubectl get jobs --watch -o json` piped through jq + curl; a pure-Rust binary is a clean follow-up once the contract proves itself.  jq classifier maps K8s Job conditions to the six `TerminalState` enum variants (failed_image_pull / failed_oom / failed_node_lost finer-grain mapping is a follow-up).  3× retry with backoff on 5xx/transport; never on 4xx (server's Round-2 is idempotent so duplicate POSTs are harmless).  `Authorization: Bearer` from the existing `noetl-internal-api-token` Secret — same Secret the system worker pool mounts; no new infra.  `kubectl kustomize` renders 327 lines of valid YAML; `sh -n watcher.sh` clean; jq classification dry-run resolves a `Complete` Job to `succeeded`.  **Round 1 unblocks Round 3** ([tools#36](https://github.com/noetl/tools/issues/36) — `Tool::Container`): the worker can dispatch a labeled Job knowing the watcher will close the loop.  End-to-end kind-val of the full Round-1 ↔ Round-2 chain lives in the README and can run by manually `kubectl apply`-ing a labeled Job before Round 3 lands the tool side.  **noetl/ai-meta#43 Round 2 — container-callback endpoint — landed v2.48.0** ([server#141](https://github.com/noetl/server/pull/141), closed server#140): `POST /api/internal/container-callback/{execution_id}/{step}` — external K8s watcher (Round 1, [ops#166](https://github.com/noetl/ops/issues/166)) POSTs Job terminal-state events here when a Job carrying the `noetl.execution-id` label transitions to a terminal state.  Six `TerminalState` variants matching the umbrella's failure-mode taxonomy: `succeeded` / `failed` / `failed_image_pull` / `failed_oom` / `failed_node_lost` / `failed_timeout`.  Each survives in `meta.terminal_state` so the playbook can branch on the specific failure reason.  Stale check: single indexed SELECT on `noetl.event` for the execution_id; zero rows → bump `noetl_container_callback_stale_total{state}` + log INFO + return 202.  Match → emit `call.done` via the standard `insert_event` path.  Returns 202 unconditionally on path-param validation success (the watcher is idempotent + may race with retries; the server should not 4xx on a stale callback).  Auth via the existing `RequireInternalApiToken` extractor.  Two new counters + structured INFO logs per `agents/rules/observability.md` Principle 1.  7 new unit tests; lib 487/0.  Round 2 lands first per the umbrella's recommended ordering — smallest blast radius; unblocks Round 1 (watcher Deployment) + Round 3 ([tools#36](https://github.com/noetl/tools/issues/36) — `Tool::Container`).  **noetl/ai-meta#64 — `artifact` tool kind added to Rust noetl-tools registry — landed v2.20.0** ([tools#35](https://github.com/noetl/tools/pull/35), closed tools#34): a thin `ArtifactTool` adapter translates the Python-era YAML shape (`action: get` + `input.result_ref`) into a `ResultFetchTool` call.  Keeps the three e2e fixtures (`test_output_select.yaml`, `test_gcs_storage.yaml`, `test_storage_tiers.yaml`) working without modification.  `action: put` returns `ToolError::Configuration` pointing operators at the worker's `call.done` emit path per `agents/rules/execution-model.md` (the playbook-side push surface is intentionally absent in the Rust path).  All six pass-through fields (`prefer`/`flight_endpoint`/`bearer_token`/`tls_ca_path`/`client_cert_path`/`client_key_path`) honoured.  8 new unit tests; lib 241/0.  Backward compatible — new tool kind; existing tools untouched.  **ai-meta#64 closes; ai-meta#54 e2e sweep can now retry `test_output_select` once the worker bumps to noetl-tools v2.20.0.**  **Secrets Wallet umbrella #61 — three cloud-specific dynamic-secret providers shipped; umbrella feature-complete** (v2.45.0 + v2.46.0 + v2.47.0).  **Phase 6d.1 — AWS STS `AssumeRoleWithWebIdentity` provider** ([server#137](https://github.com/noetl/server/pull/137), closed server#132; v2.45.0): exchanges the EKS-projected ServiceAccount JWT for short-lived AWS temporary credentials via STS.  No SigV4 — the WebIdentityToken IS the credential (STS anonymous action).  Response parser accepts both XML (legacy / VPC endpoints) and JSON (modern STS).  15 unit tests.  **Phase 6d.3 — Azure AAD client-credentials provider** ([server#139](https://github.com/noetl/server/pull/139), closed server#134; v2.46.0): off-cluster (non-IMDS) AAD `client_credentials` flow for deployments outside AKS that need to call Azure APIs.  Service-principal triple from env (`AZURE_TENANT_ID`/`AZURE_CLIENT_ID`/`AZURE_CLIENT_SECRET`); sovereign-cloud override via `NOETL_AZURE_AAD_HOST`.  14 unit tests.  **Phase 6d.2 — GCP `iamcredentials.generateAccessToken` provider** ([server#138](https://github.com/noetl/server/pull/138), closed server#133; v2.47.0): mints short-lived OAuth2 access tokens for a *target* service account via workload-identity impersonation.  Caller's Workload-Identity token from the GKE metadata server; configurable scope + lifetime; 10 unit tests.  All three providers return `SecretValue.expires_at` populated — Phase 6d's `cache_decision` clamps cache TTL to `min(default, expires_at - now - safety_margin)`; Phase 7c.3's background refresh re-resolves inside the window.  **Secrets Wallet umbrella #61 is now feature-complete** — all named phases shipped (envelope encryption + KMS + 5 static-secret providers + 3 dynamic-secret providers + residency policy + cross-region broker + KEK rotation + audit + auto-renewal with stampede collapse).  Lib 470/0.  **Secrets Wallet #61 Phase 7c.3: resolver-side stampede mutex + background re-resolve — landed v2.44.0** ([server#136](https://github.com/noetl/server/pull/136), closed server#135): wires the Phase-7c decision primitive + the Phase-7c.2 cache-side companion into the resolver's cache-hit path.  When `CredentialService::try_resolve_keychain` hits a fresh-but-aging row, the cached value returns IMMEDIATELY (worker fetches stay on the fast path) and a background `tokio::spawn` re-resolves via the Phase-3b SecretProvider + updates the cache via `KeychainService::set`.  Stampede collapse: new `src/services/keychain_refresh.rs` `RefreshInflight` (Arc<tokio::sync::Mutex<HashSet<(i64, String)>>>) — `try_claim`/`release`.  N workers crossing the refresh threshold for the same `(catalog_id, alias)` collapse to one provider call; concurrent callers piggy-back via `noetl_secret_refresh_total{outcome="stampede_collapsed"}`.  Refactor: extracted `resolve_via_provider` from `try_resolve_keychain` so cache-miss inline + background refresh share identical code (no behavior drift).  Failure-mode discipline: `should_refresh` read errors → log + skip (cached value already went out, never fail the credential lookup); provider failure in background → bump `outcome="failed"` + release slot; stampede → bump `outcome="stampede_collapsed"`.  6 new unit tests covering single-claim / second-claim-fails / release-allows-reclaim / distinct-keys-don't-collide / release-is-idempotent / clone-shares-inner-state (load-bearing: stampede collapse works across `CredentialService` clones).  Lib 441/0.  Phase 7c-series is now wire-complete; the only remaining work on the umbrella is the three cloud-specific dynamic-secret providers (6d.1 / 6d.2 / 6d.3) — each its own sub-issue.  **Secrets Wallet #61 Phase 7c.2: KeychainService::should_refresh primitive — landed v2.43.0** ([server#131](https://github.com/noetl/server/pull/131), closed server#130): cache-side companion of the Phase 7c decision primitive.  `KeychainService::should_refresh(catalog_id, keychain_name, execution_id, scope_type, now)` reads the cache row's `expires_at`, asks `secrets::dynamic::should_refresh_default` (honours `KEYCHAIN_CACHE_REFRESH_WINDOW_SECS`), bumps `noetl_secret_refresh_total{outcome="triggered"}` on a true return.  Falls through to false when the row is missing, has no `expires_at`, is already expired (eviction path, not refresh), or is outside the refresh window.  Backward compatible — new method, existing call sites unchanged.  Next (7c.3): per-`(catalog_id, alias)` `tokio::sync::Mutex` stampede collapse + background `tokio::spawn` that re-resolves via the Phase-3b SecretProvider path + writes via `KeychainService::set`.  **Secrets Wallet #61 Phase 7b.2: `noetl.secret_audit` table + DbAuditSink + GET query endpoint — landed v2.43.0** ([server#129](https://github.com/noetl/server/pull/129), closed server#128): durable storage path for the Phase 7b service.  `noetl.secret_audit` table provisioned via `CREATE TABLE IF NOT EXISTS` at server startup (server-owned, no out-of-band migration step) — `audit_id` PK, `credential` + `execution_id` + `occurred_at` indexed, secret value column never declared.  `DbAuditSink` impl of `AuditSink` writes via `db::queries::secret_audit::insert` (ON CONFLICT DO NOTHING for idempotency).  New `GET /api/internal/secret-audit?credential=&execution_id=&from=&to=&limit=` returns bounded rows ORDER BY occurred_at DESC (hard cap 10_000).  Backward compatible — `NoopAuditSink` stays the default when `NOETL_SECRET_AUDIT_REQUIRED` is unset.  **Secrets Wallet #61 Phase 7a.2: KEK rotation endpoint + key-status + DB scans — landed v2.42.0** ([server#127](https://github.com/noetl/server/pull/127), closed server#126): operator-facing wrap of the Phase 7a primitive.  `POST /api/internal/wallet/rotate-kek?batch_size=&max_batches=&table=` runs a batched cursor scan across `noetl.credential` + `noetl.keychain`, calls `rewrap_storage_string` per row (per-row UPDATE + per-version count queries), returns `RotateSummary { processed, rewrapped, skipped, failed, last_id }` for progress checkpointing across runs.  `GET /api/internal/wallet/key-status` reports per-version row counts so an operator can confirm completion before retiring the old KEK.  `classify_failure` heuristic maps thrown errors to `parse_error\|failed_unwrap\|failed_wrap\|failed` so the `noetl_wallet_rotate_total{table, status}` counter splits clean.  Plaintext NEVER reconstructed (Phase 7a invariant preserved).  **Secrets Wallet umbrella #61 status:** Phases 1–7 all shipped; remaining queue is the three cloud-specific dynamic providers (6d.1 AWS STS [server#132](https://github.com/noetl/server/issues/132) · 6d.2 GCP iamcredentials [server#133](https://github.com/noetl/server/issues/133) · 6d.3 Azure AAD [server#134](https://github.com/noetl/server/issues/134)) + Phase 7c.3 stampede-collapse wire-up.  Claude session — **Secrets Wallet #61 Phase 7c: token auto-renewal primitives — landed v2.41.0 — closes Phase 7 (all named phases 1–7 now complete)** ([server#125](https://github.com/noetl/server/pull/125), closed server#124): final named round of the Secrets Wallet umbrella.  `secrets::dynamic::should_refresh(expires_at, refresh_window, now)` decision primitive — true iff `expires_at` is set, still valid, and within the refresh window; `KEYCHAIN_CACHE_REFRESH_WINDOW_SECS` env (default 60).  Two new metrics: `noetl_secret_refresh_total{outcome="triggered\|succeeded\|failed\|stampede_collapsed"}` counter (`failed` alert-worthy — provider unreachable AND a cached token about to expire) + `noetl_secret_refresh_duration_seconds` histogram (50ms–5s buckets).  5 new unit tests; lib 427/0.  Lib-only.  After this: 7c.2 wires the cache + resolver + stampede mutex.  **Phase 7 closes — all named rounds (1–7) of the Secrets Wallet umbrella are done.**  Remaining queue is discrete follow-up sub-issues: 7a.2 / 7b.2 / 7c.2 (`.2` endpoint+DB rounds) + 6d.1 / 6d.2 / 6d.3 (AWS STS / GCP iamcredentials / Azure AAD dynamic providers).  **Secrets Wallet #61 Phase 7b primitives: secret-resolution audit service — landed v2.40.0** ([server#123](https://github.com/noetl/server/pull/123), closed server#122): `services::secret_audit::AuditEvent` struct (NEVER contains the secret value); bounded `Operation` + `Outcome` enums; `AuditSink` trait + `NoopAuditSink` default + `SecretAuditService` wrapper with `record_async` (fire-and-forget, never blocks resolver) + `record_strict` (caller awaits; used when compliance mandates the row exist before the value releases) + `record` (dispatches by strict-mode); `NOETL_SECRET_AUDIT_REQUIRED` env (default false); `noetl_secret_audit_writes_total{operation, outcome, status}` counter (`failed_strict` alert-worthy — wallet refused to release a credential because the audit couldn't be recorded).  8 new unit tests; lib 422/0.  Lib-only.  Next: 7b.2 `noetl.secret_audit` table + DbAuditSink + query endpoint + handler wire-up, or **7c token auto-renewal** (OAuth2/JWT refresh-before-expiry in Phase-3c cache).  **Secrets Wallet #61 Phase 7a: KEK rotation primitives — landed v2.39.0** ([server#121](https://github.com/noetl/server/pull/121), closed server#120): starts Phase 7 (rotation + audit + auto-renewal).  `KeyManager::current_key_version()` trait accessor + `EnvelopeCipher::rewrap_storage_string` primitive (parse → if same version `Skipped`; else unwrap with historical version → re-wrap with current → `Rewrapped { old, new, new_storage_string }`).  Plaintext payload NEVER reconstructed — pure DEK re-wrap, AES-GCM ciphertext bytes byte-identical.  `noetl_wallet_rotate_total{table, status}` counter.  4 new unit tests; lib 414/0.  Lib-only — no schema migration.  Next: 7a.2 rotation endpoint + DB scans, then 7b `secret_audit` table.  **Secrets Wallet #61 Phase 6e: cross-region broker — landed v2.38.0 — closes Phase 6** ([server#119](https://github.com/noetl/server/pull/119), closed server#118): `BrokerRegistry` from `NOETL_SECRET_BROKER_REGISTRY` env (JSON `region → URL`); `POST /api/internal/cross-region/resolve` peer endpoint (validates `expected_entry_region == server_region()`, resolves locally, seals via Phase-5a primitives to the requesting worker's pubkey); `get_sealed` falls back to broker on `ResidencyViolation`; `KeychainDef.no_broker_fallback` per-credential opt-out; `AppError::CrossRegionUnreachable → HTTP 502`.  Two new metrics: `noetl_secret_broker_call_total{broker_region, outcome}` + `noetl_secret_broker_call_duration_seconds{broker_region}` histogram (50ms–5s buckets).  10 new unit tests; lib 410/0.  Both residency shapes now operational: hard isolation (strict + no broker = HTTP 403) + soft federation (strict + broker = transparent cross-region routing).  **Phase 6 closes.**  Next: Phase 7 (KEK rotation + secret_audit + token auto-renewal).  **Secrets Wallet #61 Phase 6d primitives: dynamic-secret support + cache honors issuer TTL — landed v2.37.0** ([server#117](https://github.com/noetl/server/pull/117), closed server#116): `SecretValue.expires_at` field + `secrets::dynamic::cache_decision()` honoring `min(default_ttl, expires_at - now - safety_margin)` with `SkipCacheAlreadyExpired` when the deadline is already past; `KEYCHAIN_CACHE_DYNAMIC_SAFETY_MARGIN_SECS` env (default 60); `noetl_secret_dynamic_ttl_seconds` histogram + `noetl_secret_cache_skip_total{reason="already_expired"}` counter.  7 new unit tests; lib 398/0.  Backward compatible.  Follow-ups (each its own sub-issue): 6d.1 AWS STS · 6d.2 GCP iamcredentials · 6d.3 Azure AAD.  Next: 6e cross-region broker.  **Secrets Wallet #61 Phase 6c: residency-policy gate — landed v2.36.0** ([server#115](https://github.com/noetl/server/pull/115), closed server#114): `KeychainDef.residency` enum (`none\|advisory\|strict`, default none) + `allowed_regions` allowlist; resolver runs the gate BEFORE any provider call so strict-mode mismatches short-circuit with `AppError::ResidencyViolation` (HTTP 403, clear message that NEVER includes the value); `noetl_secret_residency_check_total{policy, decision}` counter — `strict + violation_blocked` is alert-worthy, `advisory + violation_allowed` is the migration-window signal.  Defensive: empty string in allowlist never matches empty server region.  8 new unit tests; lib 391/0.  Lib-only — no schema migration.  Next: 6d dynamic short-lived secrets (STS / AAD / GCP iamcredentials).  **Secrets Wallet #61 Phase 6b: ProviderRegistry + per-(provider, region) metrics — landed v2.35.0** ([server#113](https://github.com/noetl/server/pull/113), closed server#112): server-side cache of `(provider_id, region) → Arc<dyn SecretProvider>` (RwLock + double-checked locking — concurrent `get_or_build` for the same key only builds once); optional TTL via `NOETL_SECRET_PROVIDER_TTL_SECONDS` env (default 0 = process lifetime).  New `noetl_secret_provider_build_total{provider,region,status="cache_hit\|ok\|error"}` counter + `noetl_secret_resolve_duration_seconds{provider,region}` histogram (bucketed 5 ms – 5 s, observed regardless of outcome so dashboards surface "slow" + "failing" independently).  7 new unit tests; lib 383/0.  Lib-only.  Next: 6c residency enforcement (`residency: strict\|advisory\|none` + `ResidencyViolation` fail-closed).  **Secrets Wallet #61 Phase 6a: region tag on keychain entries + per-region routing — landed v2.34.0** ([server#111](https://github.com/noetl/server/pull/111), closed server#110): starts Phase 6 (residency-aware distributed resolution).  `KeychainDef.region` optional field (no schema migration — lives in existing JSON blob); `SecretRef.region` provider-agnostic; AWS provider consumes it as the regional endpoint with explicit precedence (`<region>:` ref prefix > field > legacy `project` overload > `AWS_REGION` env).  New `NOETL_SERVER_REGION` env + `server_region()` / `effective_region()` fallback helpers.  `noetl_secret_resolve_total{provider,region,status}` counter per observability.md Principle 1 (region label bounded-cardinality, `execution_id` stays on the matching span).  5 new unit tests; lib 376/0.  Lib-only — backward compatible: entries without `region:` resolve exactly as before, the new metric records `region="-"` for the legacy path.  Next: 6b provider registry + per-(provider, region) health metrics.  **Secrets Wallet #61 Phase 5c: worker integration — landed v5.13.0** ([worker#58](https://github.com/noetl/worker/pull/58), closed worker#57): long-lived X25519 keypair generated once at worker startup, pubkey registered in the `runtime` JSON blob, `ControlPlaneClient::get_sealed_credential` calls the `/sealed` endpoint, unseals via the same primitives (drift-guard test pins server constants), `zeroize`s the cleartext after the auth-alias resolver consumes it.  Env-gated `NOETL_SEALED_CREDENTIALS=true|1|yes` defaults off (backward compat).  8 worker-side unit tests; lib 125/0.  Cross-repo kind-val (server :5b + worker :5c, env on): worker registers with `worker_public_key` in its runtime JSON; `GET /api/credentials/phase5b-test-bearer/sealed?worker_id=<pod>` returns a valid `SealedEnvelope` (alg=x25519-hkdf-sha256-chacha20-poly1305 v=1, 32-byte eph_pub, 228-byte ciphertext) and bumps `noetl_credentials_sealed_total{status="ok"}` to 1.  **Phase 5 (sealed payload delivery) is fully merged** across server (5a+5b) + worker (5c).  **Secrets Wallet #61 Phase 5b: wire format + sealing endpoint — landed v2.33.0** ([server#109](https://github.com/noetl/server/pull/109), closed server#108): workers opt in by including `worker_public_key` (b64 X25519 pubkey) in their register payload's `runtime` JSON blob (**no schema migration**); new `GET /api/credentials/{id}/sealed?worker_id=<name>` returns a `SealedEnvelope`; 400 when the worker_pool row exists but didn't register a key.  Kind-validated end-to-end (registered a worker_pool with a Python-generated X25519 pubkey → `cryptography` + HKDF + ChaCha20-Poly1305 opened the envelope → recovered the bearer token + scope round-trip).  `noetl_credentials_sealed_total{status}` counter + `credential.seal` span per observability.md.  **Secrets Wallet #61 Phase 5a: sealed payload crypto primitives — landed v2.32.0** ([server#107](https://github.com/noetl/server/pull/107), closes server#106): `src/crypto/sealed.rs` X25519 ECDH + HKDF-SHA256 + ChaCha20-Poly1305 sealed-box (nonce derived from the shared secret, AAD pins `alg`+`v` for clean alg-mismatch rejection); 12 unit tests (round-trip, tamper, alg/version-mismatch, JSON wire stability), lib **369/0**, clippy lib-clean.  Defense-in-depth on top of Phase-4 mTLS: cleartext never enters the response body.  Lib-only; 5b adds the runtime-registry worker pubkey + sealing endpoint, 5c the worker side.  **Secrets Wallet #61 Phase 4d: Helm chart values-gated mTLS for GKE — merged** (ops@0fc0dc8) ([ops#165](https://github.com/noetl/ops/pull/165), closes ops#164): `automation/helm/noetl/` exposes `tls.*` values (cert-manager Issuer ref + bootstrap-CA option + per-leaf knobs); off-mode renders byte-identical to main (existing deployments unaffected); on-mode produces 2 Issuers + 3 Certificates + server mTLS env + worker mTLS env + https URL override + mTLS-aware init container.  Kind end-to-end: applied chart certs to a fresh ns, cert-manager materialised `noetl-server-tls` + `noetl-worker-tls` Secrets with `ca.crt`/`tls.crt`/`tls.key`.  Production GKE points the issuer at a `ClusterIssuer` backed by GCP CAS or SPIRE/SPIFFE.  **Secrets Wallet #61 providers 3.x: AWS Secrets Manager + Azure Key Vault providers — landed v2.31.0** ([server#105](https://github.com/noetl/server/pull/105), closed server#104): two new backends behind the one `SecretProvider` trait — **AWS SM** with **hand-rolled SigV4** (no aws-sdk dep tree; signing key verified against AWS's published reference vector) + **Azure KV** with **IMDS Managed Identity**.  Ref shapes `[<region>:]<secret-id>[#<json-key>]` (AWS) and `[<vault>/]<secret-name>[#<version>]` (Azure).  21 new unit tests; lib 357/0.  Cloud-only backends — kind-val at the unit-test layer like GCP.  **Secrets Wallet #61 Phase 4c: cert-manager mTLS overlay for the Rust stack — merged** (ops@37d4d6c) ([ops#163](https://github.com/noetl/ops/pull/163), closed ops#162): `ci/manifests/noetl/tls/` issues the server+worker certs in-cluster via cert-manager (self-signed CA → leaf certs) + strategic-merge patches; fixes the two findings (server probes → `tcpSocket`, worker `wait-for-api` init → mTLS curl).  Declaratively kind-validated (cert-manager v1.16.2 installed, **zero manual cert gen**) — a `hello_world` playbook COMPLETED over full mTLS.  **Phase 4 transport mTLS now functionally complete** (server 4a + worker 4b + ops 4c).  **Providers 3.x — AWS SM + Azure KV (PR open):** [server#105](https://github.com/noetl/server/pull/105) — hand-rolled SigV4 (no aws-sdk dep tree; signing key verified against AWS reference vector) + IMDS Managed Identity; ref shapes `[<region>:]<secret-id>[#<json-key>]` (AWS) and `[<vault>/]<secret-name>[#<version>]` (Azure); 21 new unit tests.  **Secrets Wallet #61 Phase 4b: worker control-plane mTLS client — landed v5.12.0** ([worker#56](https://github.com/noetl/worker/pull/56), closed worker#55): the worker presents a client cert (`NOETL_TLS_CLIENT_CERT`/`KEY` + `NOETL_TLS_CA`, rustls-tls reqwest) to the Phase-4a server; **cross-repo kind-val** — server in mTLS mode + worker with its cert ran a `hello_world` playbook to **COMPLETED** over https+mTLS (worker registered, 0 heartbeat failures, command-claim + events all over mTLS).  Finding for 4c: the `wait-for-api` init container curls plain HTTP → blocks against an mTLS server.  **Secrets Wallet #61 Phase 4a: server opt-in TLS/mTLS listener — landed v2.30.0** ([server#103](https://github.com/noetl/server/pull/103), closed server#102): `NOETL_TLS_CERT`+`NOETL_TLS_KEY` ⇒ HTTPS, `+NOETL_TLS_CLIENT_CA` ⇒ mTLS (`ring` rustls + `axum-server bind_rustls` + graceful shutdown); `Server listening (TLS) tls=true mtls=true`; curl w/ client cert → 200, w/o → TLS-rejected, plain HTTP → refused; mTLS breaks httpGet K8s probes → `tcpSocket`.  Starts Phase 4 (transport security); Phases 4/5 reordered (transport mTLS first, payload sealing second).  Next: 4b worker mTLS client → 4c ops certs.  **Secrets Wallet #61 providers 3.x: HashiCorp Vault provider landed (noetl-server v2.29.0, server#101; closed server#100)** — a `provider: vault` keychain alias resolves from a Vault KV v2 secret, kind-validated end-to-end against an in-cluster Vault (second backend validatable on kind after K8s).  **#62 landed (noetl-server v2.28.1, server#99):** the `/api/executions` list query GROUP BY'd the entire 3.2M-row `noetl.event` table (6.5 s); candidate-first rewrite (pick recent executions from the start-event index, then aggregate only those) + `bool_or` status-drift fix — kind-validated **6.5 s → 0.015 s** (~430×), identical list, statuses corrected (was all-RUNNING).  **Secrets Wallet #61 providers 3.x: Kubernetes Secrets provider landed (noetl-server v2.28.0, server#97; closed server#96)** — a `provider: k8s` keychain alias resolves from an in-cluster Secret, kind-validated end-to-end with a real value (the first secret backend that can be on kind; GCP needs GKE).  **#63 closed** (rounds 1+2): the python tool accepts the nested `script.source.code` (inline) shape (noetl-tools v2.19.3 tools#33 + worker#54 merged; `test_script_loading` kind-validated → `playbook.completed`); `file`/`gcs`/`http` loaders split to #65.  Prior context: **Secrets Wallet #61** (server#97, closed server#96) — a `provider: k8s` keychain alias resolves from an in-cluster Secret via the API server + ServiceAccount token + cluster CA, kind-validated end-to-end with a real value (the first secret backend that can be on kind; GCP needs GKE).  11 unit tests, lib 318/0.  Earlier this session: **e2e regression sweep (#54)** on the Rust-only kind stack (v2.27.1): 16 PASS / 3 correct-FAIL across the Tier-1 self-contained fixtures; found + fixed an **orchestrator-strand bug** — a deterministic evaluate error (an invalid `{{ ctx.* }}` template in a step `code` body) emitted no terminal event and hung the run in `RUNNING` forever; `trigger_orchestrator` now emits terminal `playbook.failed` — **landed v2.27.2** (server#95 + e2e#28; closed server#94).  Three deferred findings filed: #62 (slow `/api/executions` list query, 7–8 s), #63 (python `script.source.code` shape), #64 (`artifact` tool kind).  Earlier this session: server main **fully green (306/0)** after the `NextSpec` untagged-order parser fix (v2.27.1, server#93) — the `next: [{step}]` list form was silently dropping its arcs.  **Secrets Wallet (Rust) #61 — Phases 1–3 complete + keychain caching**: `auth: "{{ alias }}"` against a `provider: gcp` keychain entry resolves from GCP Secret Manager on a credential miss (R1–R3b, server v2.23.0–v2.26.0), masked, never in the data flow; **Phase 3c** (server v2.27.0, server#91) adds an execution-scoped envelope-encrypted **cache** so it isn't re-fetched per step, and fixes the long-broken keychain storage layer / `/api/keychain` endpoints.  Standalone leak-prone `secrets` tool removed (tools v2.19.2); keychain-kind standardization pointer debt cleared (ops#161 + travel#58).  **Next: providers 3.x (AWS/Azure/Vault/K8s), sealed+mTLS (4–5), residency (6), rotation+audit (7).**  server **v2.30.0** + worker v5.11.3 + tools v2.19.3)
**Refresh cadence:** every session that lands meaningful cross-repo work (per `agents/rules/wiki-maintenance.md` Rule 0a)

> **Standing direction (2026-06-04).** Per [memory entry][m-rust-only],
> Python tiers are deprioritized.  Forward Rust-only e2e work
> is tracked under [#54][i54] (Phase F R5).  Python pieces stay
> deployable for backwards-compat on GKE but are NOT a target
> for new feature work.

[m-rust-only]: https://github.com/noetl/ai-meta/blob/main/memory/inbox/2026/06/20260605-005607-standing-direction-rust-only-focus-ignore-python-tasks.md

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

Three open in the [`ai-task` queue][ai-task] — two umbrellas
(#54, #49) plus one follow-up (#65 split from #63).  Each umbrella has a dedicated page
below with status, sub-tasks, related PRs, and session decisions.

| # | Opened | Last update | Umbrella | Status | Wiki page |
|---|---|---|---|---|---|
| **[#54][i54]** | 2026-06-04 | **2026-06-05** | **Phase F R5 — regression + e2e validation (Rust-only)** | Tier 1 (cargo unit) ✅; Tier 3 (kind validation rigs) ✅; Tier 4 (e2e playbooks): the full v10 control-flow surface now runs end-to-end on Rust-only — `start_with_action`, `end_with_action`, `loop_test`, `control_flow_workbook` all reach `playbook.completed`; `actions_test` correct-fails (missing `TEST_SECRET` env).  This iteration: 6 server commits (v2.19.5 — catalog INT4 + catalog_id alias + ToolSpec skip-null + orchestrator end-step-with-action + template Chainable-undefined + end-step trigger gate; server#68) + 1 worker commit (v5.11.1 — array `tool_config` preserve for task_sequence; worker#43) + tools v2.18.1 (task_sequence worker-envelope).  Tier 2 (Python pytest) dropped from R5 scope.  **Credential-path widening** (server v2.19.6 + worker v5.11.2): keychain `postgres` credential register→decrypt→alias-resolve→connect proven end-to-end — `iterator_save_test`'s `create_table` runs against the real `demo_noetl` DB.  **`iterator_save_test` is GREEN** — reaches `playbook.completed` and writes 3 rows to the real `demo_noetl` DB (iterator ×3 → task_sequence pipeline transform→save_item → `_prev` chaining → nested keychain credential → postgres).  Full credential + iterator + pipeline chain fixed + validated: credential store TEXT/base64 (server#71), `credential:`-key alias (worker#46), nested task_sequence aliases (worker#48), task_sequence `_prev`/`_results` defer-render (server#73 v2.19.7).  **Observability:** postgres tool now surfaces the real SQLSTATE + message instead of opaque `db error` (tools#21 v2.18.2 + worker#49 dep bump) — validated: a bad query reports `ERROR: relation "..." does not exist (SQLSTATE 42P01)`.  **Regression rig underway** — ~30 self-contained fixtures swept; three canonical-v10 config-shape classes fixed in noetl-tools v2.18.4 (postgres/duckdb `command:` alias + multi-statement SQL, tools#24; duckdb alias + http param/header coercion, tools#26) and adopted by the worker (worker#50/#51); `duckdb_test`, `json_serialization_save`, `duckdb_retry_query`, pagination/{offset,cursor,max_iterations,pipeline} now GREEN.  **2026-06-05 e2e sweep (v2.27.1):** swept the Tier-1 self-contained fixture set (16 PASS, 3 correct-FAIL); found + fixed an **orchestrator-strand bug** — a deterministic evaluate error (an invalid `{{ ctx.* }}` template in a step `code` body) WARN'd and emitted **no terminal event**, stranding the run in `RUNNING` forever; `trigger_orchestrator` now emits a terminal `playbook.failed` — **landed v2.27.2** (server#95 + e2e#28; closed server#94).  Three deferred findings filed: **#62** (`/api/executions` list status query 7–8 s, O(all events)), **#63** (python `script.source.code` shape), **#64** (`artifact` tool kind).  Remaining R5: clear #62/#63/#64, finish external-infra fixtures, sharded-N=2 mode, production cutover. | [Umbrella: Rust Server Port](Umbrella-Rust-Server-Port) (R5 follow-ups tracked there) |
| **[#49][i49]** | 2026-06-02 | **2026-06-04** | **Rust server FastAPI parity port — primary** | v2.19.4 deployed.  Phase A (reads) + Phase B (writes) + Phase C (internal endpoints) + Phase D (orchestrator engine) + Phase E (SSE) + Phase F (sharding) all shipped.  v10 playbook compatibility complete on the Rust path: workload + input alias + pipeline shape + failure termination + workbook resolution + orchestrator template context. | [Umbrella: Rust Server Port](Umbrella-Rust-Server-Port) |
| [#65](https://github.com/noetl/ai-meta/issues/65) | 2026-06-05 | 2026-06-05 | noetl-tools: external python script loaders (`file`/`gcs`/`http` source types) | Todo — split from #63 (the larger script-fetching subsystem) | (tracked on #63) |

[i43]: https://github.com/noetl/ai-meta/issues/43
[i49]: https://github.com/noetl/ai-meta/issues/49
[i54]: https://github.com/noetl/ai-meta/issues/54
[i61]: https://github.com/noetl/ai-meta/issues/61

### Recently closed (last 7 days)

| # | Closed | Title |
|---|---|---|
| [#43](https://github.com/noetl/ai-meta/issues/43) | **2026-06-07** | R-3 Phase C-2: container tool kind — design callback pattern for K8s Job dispatch.  All four Rust rounds shipped (1 k8s-watcher ops@8892043 / 2 callback endpoint server v2.48.0 / 3 Tool::Container tools v2.21.0 / 5 kind-val rig e2e@17de21d).  Round 4 (Python parity) parked per Rust-only direction.  Worker-side `pending_callback` adoption is a coordinated follow-up. |
| [#64](https://github.com/noetl/ai-meta/issues/64) | **2026-06-07** | noetl-tools: `artifact` tool kind missing from Rust registry — landed via tools#35 v2.20.0 (thin `ArtifactTool` adapter translating the Python-era YAML shape into a `ResultFetchTool` call) |
| [#61](https://github.com/noetl/ai-meta/issues/61) | **2026-06-07** | Secrets Wallet (Rust): envelope encryption + KMS/secret-provider plugins + sealed worker delivery + distributed multi-region resolution — **all named phases + 6d.X cloud dynamic providers shipped**; umbrella feature-complete |
| [#62](https://github.com/noetl/ai-meta/issues/62) | **2026-06-05** | noetl-server: `/api/executions` list query candidate-first rewrite + status-drift fix (server#99 v2.28.1) — 6.5 s → 0.015 s (~430×) |
| [#63](https://github.com/noetl/ai-meta/issues/63) | **2026-06-05** | noetl-tools: python tool accepts nested `script.source.code` (inline) — tools#33 v2.19.3 + worker#54 adoption, `test_script_loading` kind-validated; external loaders split to #65 |
| [#60](https://github.com/noetl/ai-meta/issues/60) | **2026-06-04** | Rust orchestrator template context doesn't expose step data for next.arcs / step.when |
| [#59](https://github.com/noetl/ai-meta/issues/59) | **2026-06-04** | Rust orchestrator doesn't resolve tool.kind:workbook references to inline actions |
| [#58](https://github.com/noetl/ai-meta/issues/58) | **2026-06-04** | Rust orchestrator doesn't emit playbook.failed on command.failed — executions stall |
| [#57](https://github.com/noetl/ai-meta/issues/57) | **2026-06-04** | Rust server rejects flat (name-as-field) pipeline shape in v10 playbook YAML |
| [#56](https://github.com/noetl/ai-meta/issues/56) | **2026-06-04** | Canonical v10 playbook workload + input alias unrecognized on Rust stack |
| [#55](https://github.com/noetl/ai-meta/issues/55) | **2026-06-04** | Rust server EventEmitRequest.execution_id wire-type drift blocks worker traffic |
| [#53](https://github.com/noetl/ai-meta/issues/53) | 2026-06-04 | Rust worker → Rust server e2e compatibility (Phase D R3b/R3c terminal completion gap) |
| [#52](https://github.com/noetl/ai-meta/issues/52) | 2026-06-03 | noetl-tools: add js_consume operation to nats tool kind |
| [#51](https://github.com/noetl/ai-meta/issues/51) | 2026-06-03 | Fix system/outbox_publisher.yaml auth block to use AuthResolver pattern |
| [#50](https://github.com/noetl/ai-meta/issues/50) | 2026-06-03 | Phase 2.a — system/outbox_publisher playbook + routing + auth wiring |

[ai-task]: https://github.com/noetl/ai-meta/issues?q=is%3Aissue+is%3Aopen+label%3Aai-task

## Ecosystem map

See the [Repo Map](Repo-Map) page for the full submodule inventory.
Quick view of the production repos and their current versions
(2026-06-04):

| Repo | Role | Version | Recent |
|---|---|---|---|
| [`noetl/server`][r-server] | Rust control plane | **v2.48.0** | **Container Tool Callback umbrella #43 Round 2 — `POST /api/internal/container-callback/{execution_id}/{step}`** (v2.48.0, server#141; closes [server#140](https://github.com/noetl/server/issues/140); tracks [noetl/ai-meta#43](https://github.com/noetl/ai-meta/issues/43)): external K8s watcher (Round 1, [ops#166](https://github.com/noetl/ops/issues/166)) POSTs Job terminal-state events here; handler validates path params, checks staleness via a single indexed SELECT on `noetl.event`, and emits a `call.done` event with the structured terminal state on match (or bumps `noetl_container_callback_stale_total` + returns 202 if no events exist for the execution).  Six `TerminalState` variants survive in `meta.terminal_state` so playbooks can branch on the specific failure reason.  Two new counters; 7 new unit tests; lib 487/0.  Round 2 lands first per the umbrella's recommended ordering — smallest blast radius; unblocks Round 1 (watcher Deployment) + Round 3 ([tools#36](https://github.com/noetl/tools/issues/36) — `Tool::Container`).  **Secrets Wallet #61 cloud-specific dynamic-secret providers shipped — umbrella feature-complete** (v2.45.0 server#137 + v2.46.0 server#139 + v2.47.0 server#138): 6d.1 AWS STS `AssumeRoleWithWebIdentity` (EKS IRSA path; no SigV4 — token IS the credential); 6d.3 Azure AAD client-credentials (off-cluster non-IMDS path; sovereign-cloud overrides via env); 6d.2 GCP `iamcredentials.generateAccessToken` (workload-identity impersonation of a target SA).  All three return `SecretValue.expires_at` populated — Phase 6d's `cache_decision` clamps cache TTL accordingly; Phase 7c.3 background refresh re-resolves inside the window.  39 new unit tests across the three providers; lib 470/0.  **Secrets Wallet umbrella is feature-complete:** envelope encryption + KMS + 5 static-secret providers (GCP-SM, K8s, Vault, AWS-SM, Azure-KV) + 3 dynamic-secret providers (AWS-STS, GCP-IAM, Azure-AAD) + residency policy + cross-region broker + KEK rotation + audit + auto-renewal with stampede collapse.  **Phase 7c.3 — background-refresh wire-up + stampede collapse** (v2.44.0, server#136): cache-hit path now spawns a background `tokio::spawn` to re-resolve via the provider + update the cache via `KeychainService::set` when the row is inside the refresh window.  Cached value returns IMMEDIATELY to the caller — worker fetches stay on the fast path.  Stampede collapse via new `src/services/keychain_refresh.rs` `RefreshInflight` (Arc<tokio::sync::Mutex<HashSet<(i64, String)>>>); concurrent refreshes for the same `(catalog_id, alias)` collapse to one provider call.  Refactor: extracted `resolve_via_provider` from `try_resolve_keychain` so cache-miss inline + background refresh share identical code.  Phase 7c series wire-complete (7c + 7c.2 + 7c.3).  **Phase 7a.2 / 7b.2 / 7c.2 — operator-facing rotation + audit storage + cache-refresh primitive** (v2.42.0 server#127 + v2.43.0 server#129 + server#131): 7a.2 wraps the Phase-7a `rewrap_storage_string` primitive with `POST /api/internal/wallet/rotate-kek` (batched cursor scan of `noetl.credential` + `noetl.keychain`, `RotateSummary { processed, rewrapped, skipped, failed, last_id }` for progress checkpointing) and `GET /api/internal/wallet/key-status` (per-version row counts).  7b.2 adds the `noetl.secret_audit` table (`CREATE TABLE IF NOT EXISTS` at startup; server-owned), `DbAuditSink` impl, and `GET /api/internal/secret-audit?credential=&execution_id=&from=&to=&limit=` (bounded; ORDER BY occurred_at DESC; hard cap 10_000).  7c.2 adds `KeychainService::should_refresh(catalog_id, keychain_name, execution_id, scope_type, now)` — cache-side companion of the Phase-7c decision primitive; reads the row's `expires_at`, asks `secrets::dynamic::should_refresh_default` (honours `KEYCHAIN_CACHE_REFRESH_WINDOW_SECS`), bumps `noetl_secret_refresh_total{outcome="triggered"}` on true.  Backward compatible.  Next: 7c.3 stampede-collapse mutex + background re-resolve; 6d.1/.2/.3 cloud-specific dynamic providers.  **Phase 7c — token auto-renewal primitives (closes Phase 7)** (v2.41.0, server#125): final named round of the Secrets Wallet umbrella.  `secrets::dynamic::should_refresh(expires_at, refresh_window, now)` decision primitive (true iff `expires_at` set + still valid + within refresh window); `KEYCHAIN_CACHE_REFRESH_WINDOW_SECS` env (default 60).  `noetl_secret_refresh_total{outcome}` counter (`triggered\|succeeded\|failed\|stampede_collapsed`; `failed` alert-worthy) + `noetl_secret_refresh_duration_seconds` histogram (50ms–5s buckets).  5 new unit tests; lib 427/0.  Lib-only.  **All named phases (1–7) of the Secrets Wallet umbrella are complete.**  Remaining queue is discrete follow-up sub-issues only.  **Phase 7b primitives — secret-resolution audit service** (v2.40.0, server#123): durable audit trail of every credential resolution.  `AuditEvent` struct (NEVER contains the secret value); bounded `Operation` + `Outcome` enums; `AuditSink` trait + `NoopAuditSink` default + `SecretAuditService` wrapper with `record_async` (fire-and-forget, never blocks resolver) + `record_strict` (await, used when compliance mandates the row exist before the value releases) + `record` (dispatches by strict-mode).  `NOETL_SECRET_AUDIT_REQUIRED` env (default false; `1`/`true`/`TRUE`/`yes`/`YES` enable strict).  `noetl_secret_audit_writes_total{operation, outcome, status}` counter (`failed_strict` alert-worthy).  8 new unit tests; lib 422/0.  Lib-only.  **Phase 7a — KEK rotation primitives** (v2.39.0, server#121): starts Phase 7.  `KeyManager::current_key_version()` trait accessor; `EnvelopeCipher::rewrap_storage_string` primitive (parse → if same version `Skipped`; else unwrap with historical version → re-wrap with current → `Rewrapped { old_key_version, new_key_version, new_storage_string }`).  Plaintext payload NEVER reconstructed — pure DEK re-wrap, AES-GCM ciphertext bytes stay byte-identical.  `noetl_wallet_rotate_total{table, status}` counter (`skipped\|rewrapped\|failed_unwrap\|failed_wrap\|parse_error`).  4 new unit tests; lib 414/0.  Lib-only.  **Phase 6e — cross-region broker (closes Phase 6)** (v2.38.0, server#119): `BrokerRegistry` (`region → broker_url` from `NOETL_SECRET_BROKER_REGISTRY` env; empty default = pre-6e fail-closed); `POST /api/internal/cross-region/resolve` peer endpoint validates `expected_entry_region == server_region()` (defensive against stale peer registries), resolves locally, seals via Phase-5a primitives to the requesting worker's pubkey directly; `get_sealed` handler falls back to broker on `AppError::ResidencyViolation`; `KeychainDef.no_broker_fallback` per-credential opt-out; `AppError::CrossRegionUnreachable → HTTP 502`.  Two new metrics: `noetl_secret_broker_call_total{broker_region, outcome}` + `noetl_secret_broker_call_duration_seconds{broker_region}` histogram (50ms–5s).  10 new unit tests; lib 410/0.  Both residency shapes operational: hard isolation (strict + no broker = HTTP 403) + soft federation (strict + broker registered = transparent cross-region routing).  **Phase 6 closes.**  **Phase 6d primitives — dynamic-secret support + cache honors issuer TTL** (v2.37.0, server#117): `SecretValue.expires_at: Option<DateTime<Utc>>` field; `src/secrets/dynamic.rs` `cache_decision()` honors `min(default_ttl, expires_at - now - safety_margin)` and returns `SkipCacheAlreadyExpired` when the deadline is already past or inside the operator's safety margin; `KEYCHAIN_CACHE_DYNAMIC_SAFETY_MARGIN_SECS` env (default 60); `resolve_keychain_entry_with_meta` returns the bundle's earliest `expires_at`; `CredentialService::resolve_via_provider` consumes the helper.  Two new metrics: `noetl_secret_dynamic_ttl_seconds` histogram (1m/5m/15m/1h/4h/12h buckets) + `noetl_secret_cache_skip_total{reason}` counter.  7 new unit tests; lib 398/0.  Backward compatible (providers without `expires_at` keep the 600 s default).  **Phase 6c — residency-policy gate** (v2.36.0, server#115): `KeychainDef.residency` enum (`none\|advisory\|strict`, default none) + `allowed_regions` allowlist; resolver runs the gate at the top of `resolve_keychain_entry` BEFORE any provider call so strict-mode mismatches short-circuit with `AppError::ResidencyViolation` (HTTP 403, clear "credential X is region-locked to Y; this server is in Z" message that NEVER includes the value).  `noetl_secret_residency_check_total{policy, decision}` counter — `strict + violation_blocked` is alert-worthy, `advisory + violation_allowed` is the migration-window signal.  8 new unit tests; lib 391/0.  **Phase 6b — ProviderRegistry + per-(provider, region) metrics** (v2.35.0, server#113): server-side cache of `(provider_id, region) → Arc<dyn SecretProvider>` so the resolver doesn't rebuild from env on every cache-miss; RwLock + double-checked locking on the build path so concurrent `get_or_build` for the same key only builds once.  Optional TTL via `NOETL_SECRET_PROVIDER_TTL_SECONDS`.  New `noetl_secret_provider_build_total{provider,region,status="cache_hit\|ok\|error"}` counter + `noetl_secret_resolve_duration_seconds{provider,region}` histogram (5 ms – 5 s buckets).  7 new unit tests; lib 383/0.  **Phase 6a — region tag on keychain entries + per-region routing** (v2.34.0, server#111): starts Phase 6 (residency-aware distributed resolution).  `KeychainDef.region` optional field (no schema migration — lives in existing JSON blob); `SecretRef.region` provider-agnostic; AWS provider consumes it as the regional endpoint with explicit precedence (`<region>:` ref prefix > field > legacy `project` overload > `AWS_REGION` env).  New `NOETL_SERVER_REGION` env + `server_region()` / `effective_region()` fallback helpers.  `noetl_secret_resolve_total{provider,region,status}` counter per observability.md Principle 1.  5 new unit tests; lib 376/0.  Lib-only — backward compatible.  **Phase 5b — wire format + sealing endpoint** (v2.33.0, server#107): new `GET /api/credentials/{id}/sealed?worker_id=<name>` returns a `SealedEnvelope` (X25519-sealed credential JSON) addressed to the named worker; workers opt in by including `worker_public_key` in their register payload's `runtime` JSON blob — no schema migration; 400 BadRequest when the worker_pool row exists but didn't register a key; `noetl_credentials_sealed_total{status}` counter + `credential.seal` span per observability.md.  Kind-validated end-to-end (Python `cryptography` + HKDF + ChaCha20-Poly1305 opens the envelope → recovers the bearer token + scope round-trip).  **Phase 5a — sealed payload crypto primitives** (v2.32.0, server#107): `src/crypto/sealed.rs` X25519 ECDH + HKDF-SHA256 + ChaCha20-Poly1305 sealed-box (nonce derived from the shared secret, AAD pins `alg`+`v` for clean alg-mismatch rejection); 12 unit tests (round-trip, tamper, alg/version-mismatch, JSON wire stability); lib 369/0. Defense-in-depth on top of Phase-4 mTLS — cleartext never enters the response body. Lib-only; 5b adds the runtime-registry worker pubkey + sealing endpoint, 5c the worker side.  **Providers 3.x — AWS Secrets Manager + Azure Key Vault** (v2.31.0, server#105): two new backends behind the one `SecretProvider` trait completing the 5-provider matrix.  **AWS SM** uses hand-rolled **AWS Signature Version 4** signing (no aws-sdk dep tree; signing key verified by a unit test against AWS's published reference vector); ref shape `[<region>:]<secret-id>[#<json-key>]` with JSON-key extraction for multi-field secrets; creds from env (the IRSA-injected triple).  **Azure KV** uses **IMDS Managed Identity** (AKS/VMs) with TTL-cached bearer; ref shape `[<vault>/]<secret-name>[#<version>]`; sovereign clouds via `NOETL_AZURE_KEYVAULT_DNS_SUFFIX`.  21 new unit tests; lib **357/0**; cloud-only backends (kind-val at unit-test layer like GCP).  **Phase 4a — opt-in TLS/mTLS listener** (v2.30.0, server#103): the worker↔server credential channel (`GET /api/credentials/<alias>`) was plain HTTP; opt-in TLS via `NOETL_TLS_CERT`+`NOETL_TLS_KEY` (`+NOETL_TLS_CLIENT_CA` ⇒ mTLS), `ring` rustls + `axum-server bind_rustls`, kind-validated (200 w/ client cert, rejected w/o, plain HTTP refused).  **Providers 3.x — HashiCorp Vault provider** (v2.29.0, server#101): a `provider: vault` keychain alias resolves from a Vault KV v2 secret (`X-Vault-Token`; ref `[<mount>/]<path>#<key>`), kind-validated end-to-end against an in-cluster Vault — second backend validatable on kind after K8s.  **`/api/executions` list perf + status fix** (v2.28.1, server#99, #62): candidate-first rewrite (start-event index, not a 3.2M-row seq scan) — 6.5 s → 0.015 s (~430×), identical list; `bool_or` status-drift fix (was all-RUNNING).  **Secrets Wallet #61 providers 3.x — Kubernetes Secrets provider** (v2.28.0, server#97): a `provider: k8s` keychain alias resolves from an in-cluster Secret via the API server + ServiceAccount token + cluster CA — the first secret backend kind-validated end-to-end with a real value (GCP needs GKE).  **Orchestrator-strand fix** (v2.27.2, server#95): a deterministic evaluate failure (an invalid template in a step `code` body, an unknown step in a `next` arc, malformed routing) now emits a terminal `playbook.failed` instead of stranding the run in `RUNNING` forever — surfaced by the #54 e2e sweep (closed server#94).  **Parser fix** (v2.27.1, server#93): `NextSpec` untagged-variant order — the list form `next: [{step: x}]` was deserialized into a struct `Router` positionally, silently dropping its arcs (and defeating unknown-step validation); sequence-shaped variants now precede the struct.  **Secrets Wallet Phase 3c — keychain cache** (v2.27.0, server#91): execution-scoped, envelope-encrypted, TTL'd cache so an `auth: "{{ alias }}"` lookup isn't re-fetched from the secret manager per step; **+ fixed the keychain storage layer** (queries never matched the table — also repairs the `/api/keychain` endpoints).  **Phase 3 (resolution) complete** — R3b (v2.26.0) resolves a `provider: gcp` keychain alias from GCP Secret Manager on a credential miss; built on R3a/R2/R1 (v2.23.0–v2.25.0).  Phases 1–2: Cloud KMS for the KEK (v2.22.0); envelope encryption (v2.21.0) |
| [`noetl/worker`][r-worker] | Rust NATS pull worker | **v5.13.0** | **Secrets Wallet #61 Phase 5c — sealed credential delivery** (v5.13.0, worker#58): long-lived X25519 keypair generated once at startup, pubkey registered in the `runtime` JSON blob, `ControlPlaneClient::get_sealed_credential` calls `/api/credentials/{id}/sealed`, unseals via the same primitives (drift-guard test pins server constants), `zeroize`s the cleartext after the auth-alias resolver consumes it.  Env-gated (`NOETL_SEALED_CREDENTIALS=true|1|yes`, defaults off — backward compat).  Cross-repo kind-val (server :5b + worker :5c, env on): server seals to the worker's registered pubkey; `noetl_credentials_sealed_total{status="ok"}` increments per fetch.  Prior: v5.12.0 — **Phase 4b control-plane mTLS client** (worker#56) — `NOETL_TLS_CLIENT_CERT`/`KEY` + `NOETL_TLS_CA` (rustls-tls reqwest); v5.11.3 adopts noetl-tools 2.19.0 (GCP Secret Manager provider, worker#53) → 2.18.5 dollar-quote splitter (worker#52) → 2.18.4 duckdb alias + http coercion (worker#51) |
| [`noetl/tools`][r-tools] | Shared tool registry crate | **v2.21.0** | **Container Tool Callback umbrella #43 Round 3 — `Tool::Container` + `ToolResult.pending_callback` marker** (v2.21.0, tools#37; closes [tools#36](https://github.com/noetl/tools/issues/36); tracks [noetl/ai-meta#43](https://github.com/noetl/ai-meta/issues/43)): `Tool::Container` creates a labeled K8s Job (`noetl.execution-id` + `noetl.step-name` + `noetl.tool-kind=container` on both Job + PodTemplate) and returns immediately — worker slot frees on create-Job RPC return.  ContainerConfig mirrors the catalog YAML shape (image + command + args + env with `value` XOR `value_from { secret_name, secret_key }` + resources + timeout_seconds + service_account + namespace + backoff_limit + restart_policy).  Default ns `noetl`, default `backoffLimit: 0`, default `restartPolicy: Never`.  `generateName: noetl-container-<slug>-<eid>-` (DNS-1123-safe).  Additive `ToolResult.pending_callback: Option<bool>` marker — worker-side adoption is a coordinated follow-up; 10 existing struct literals backfilled.  17 new unit tests; lib 258/0.  **`artifact` tool kind added — get-only `result_fetch` alias** (v2.20.0, tools#35; closes [noetl/ai-meta#64](https://github.com/noetl/ai-meta/issues/64)): thin `ArtifactTool` adapter translates the Python-era YAML shape (`action: get` + `input.result_ref`) into a `ResultFetchTool` call.  Keeps the three e2e fixtures (`test_output_select.yaml`, `test_gcs_storage.yaml`, `test_storage_tiers.yaml`) working without modification.  `action: put` returns a configuration error pointing at the worker's `call.done` emit path per `agents/rules/execution-model.md`.  All six `result_fetch` pass-through fields honoured.  8 new unit tests; lib 241/0.  Backward compatible.  **python tool accepts nested `script.source.code` (inline) shape** (v2.19.3, tools#33, #63 round 1): `PythonConfig.code` optional, `resolve_code()` takes flat `code:` or `script.source.code`; external `file`/`gcs`/`http` sources error clearly (round 2 = loaders + kind-val).  **Standalone `secrets` tool removed** (tools#31) — secret resolution moves to the server-side auth/keychain path (the tool leaked the value into the data flow); GCP SM client re-homed into noetl-server (Phase 3b).  `secret_manager` alias dropped → single `secrets` name (tools#30, v2.19.1).  Phase 3a GCP SM provider was v2.19.0 (tools#29, now superseded).  Prior: dollar-quote splitter (tools#27, v2.18.5); duckdb alias + http coercion (tools#26, v2.18.4) |
| [`noetl/cli`][r-cli] | Rust CLI + local-mode runner | v4.9.0 | Includes `noetl-executor` 0.4.0 crate |
| [`noetl/gateway`][r-gateway] | Gatekeeper — auth + SSE | **v3.2.0** | Phase F R3b-2 shard-info twin endpoint |
| [`noetl/noetl`][r-noetl] | Python control plane (legacy; retained for back-compat) | v4.12.1 | Deprioritized per [Rust-only direction][m-rust-only]; pytest debt at [noetl/noetl#663](https://github.com/noetl/noetl/issues/663) parked |
| [`noetl/ops`][r-ops] | Helm + manifests | (untagged) | **Container Tool Callback umbrella #43 Round 1 — `noetl-k8s-watcher` Deployment + RBAC + shell watcher script** (ops#167; closes [ops#166](https://github.com/noetl/ops/issues/166); tracks [noetl/ai-meta#43](https://github.com/noetl/ai-meta/issues/43)): external K8s Job watcher in `ci/manifests/k8s-watcher/` POSTs terminal-state events to noetl-server's Round-2 endpoint when Jobs carrying `noetl.execution-id` labels transition to a terminal state.  Shell MVP per the sub-issue; cluster-scoped read-only RBAC; single-replica Deployment with the bitnami/kubectl image + jq/curl installed at startup.  Unblocks Round 3 (`Tool::Container`).  Prior: Phase F R4-5 kind validation script for N=2 shards |
| [`noetl/docs`][r-docs] | Docusaurus site | (untagged) | ADR Implementation-status block |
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

### Today — kind cluster is fully Rust

The 2026-06-04 session retired all Python deployments + their
services + configmaps from the kind cluster (per the user
directive "delete all legacy stuff").  Local validation runs
against the Rust topology by default:

```
              ┌──────────────────┐
              │  Gateway         │  noetl/gateway  v3.2.0
              │  (Rust)          │  auth · SSE · subscriptions · shard routing
              └────────┬─────────┘
                       │ HTTPS
              ┌────────▼──────────────────────────────┐
              │  noetl-server-rust  (v2.19.7)         │
              │  catalog · execute · events ·         │
              │  /api/internal · DbPoolMap sharding   │
              │  orchestrator engine · SSE            │
              │  workbook resolution · pipeline parse │
              └────────┬──────────────────────────────┘
                       │
              ┌────────▼─────────┐
              │   NATS JetStream │  NOETL_COMMANDS stream
              │   + Postgres     │  noetl.event + noetl.command
              └────────┬─────────┘
                       │
        ┌──────────────┴──────────────┐
        ▼                             ▼
  ┌──────────────────┐         ┌──────────────────┐
  │ noetl-worker-    │         │ worker-system-   │
  │ rust v5.11.3     │         │ pool             │
  │ (shared pool)    │         │ (Rust, runs      │
  │                  │         │  system          │
  │ noetl-tools      │         │  playbooks)      │
  │ v2.18.1:         │         │                  │
  │ python · shell · │         │ Consumer:        │
  │ http · postgres  │         │  ..._pool_system │
  │ duckdb · rhai ·  │         │ Filter:          │
  │ task_sequence ·  │         │  noetl.commands. │
  │ playbook · noop  │         │  system.>        │
  └──────────────────┘         └──────────────────┘
   Consumer:                     [Outbox publisher +
    ..._pool_shared               projector migrated
   Filter:                        to system playbooks
    noetl.commands.               via Phase 2.a]
    shared.>
```

**Retired this session (2026-06-04):** `noetl-server` (Python
deploy), `noetl-worker` (Python deploy), `noetl-outbox-publisher`
(Python deploy), `noetl-projector` (Python statefulset), and
the `noetl`/`noetl-ext`/`noetl-projector`/`noetl-worker-metrics`
services + 4 legacy configmaps + `noetl-worker` SA.  The kind
cluster is the regression-test topology for Rust-only e2e.

[Status legend: ✅ = shipped + kind-validated]

### v10 playbook compatibility on Rust (closed loop)

Six interlocking gaps fixed in one iteration brought
`control_flow_workbook` end-to-end on the Rust-only stack —
exercising the complete v10 control-flow surface:

```
playbook YAML  ──►  noetl-server-rust orchestrator                 noetl-worker-rust
                                                                   + noetl-tools v2.18
─────────────────  ──────────────────────────────────────────────  ──────────────────
workload: {...}   ► #56 workload + input alias decode               PythonTool wrapper
tool.kind: python ► (existing dispatch)                             globals().update(args)
tool.kind:                                                          ► #17 capture
  workbook        ► #59 parser substitutes inline action            `result = {...}`
                                                                    global → data
tool: [{...}]     ► #57 ToolDefinition::Pipeline accepts both       ► #18 TaskSequenceTool
  (pipeline)        flat (name-as-field) + nested (label-as-key)     runtime
                                                                    
{{ step.field }}  ► #60 build_context exposes step data at top
  in next.arcs      level (not just steps.<name>); apply_event
                    captures call.done before command.completed
                    overwrites
                    
command.failed    ► #58 trigger_orchestrator on command.failed
                    + dedicated short-circuit in process_in_progress
                    emits playbook.failed terminal
                    
worker → server   ► #55 EventEmitRequest accepts i64 wire shape
  event emission    (was rejecting integer execution_id)
```

Validated end-to-end:

```
noetl exec tests/fixtures/playbooks/control_flow_workbook
→ playbook_started
→ start (python)
→ eval_flag (workbook→python; is_hot=true captured via marker)
→ hot_path (next.arc when="{{ eval_flag.is_hot == true }}" matched)
→ parallel hot_task_a + hot_task_b
→ playbook.completed ✅
```

### Long-term Python trajectory

Per the Rust-only direction, Python pieces stay only as:

1. **Container payloads** — runtime stays Rust; user code that
   wants Python ships in a container dispatched by the
   container tool kind (#43, in design).
2. **Back-compat GKE deployments** — existing Python pods on the
   production cluster aren't removed (yet) since GKE traffic
   still uses them; no new feature work goes there.

The kind cluster is the canary for the Rust-only topology.
When the operator runs the validation rigs end-to-end against
their live cluster, R5 cutover decision will move the
production topology to match.

## Sessions log

Chronological notes on what each session accomplished — see
[Sessions Log](Sessions-Log).

**Most recent (top of log):**

- **2026-06-05** — *Rust-only regression rig — canonical v10 SQL + http config shapes*.
  Swept ~30 self-contained e2e fixtures against the Rust-only kind stack
  and fixed three config-shape classes in noetl-tools: postgres `command:`
  alias + multi-statement SQL (tools#24, v2.18.3), a task_sequence→duckdb
  regression test (tools#25), and the duckdb `command:` alias + http
  `params`/`headers`/`form` non-string coercion (tools#26, v2.18.4).
  Worker adopted both (worker#50, worker#51).  Newly GREEN: `duckdb_test`,
  `json_serialization_save`, `duckdb_retry_query`,
  `pagination/{offset,cursor,max_iterations,pipeline}`, `retry_simple_config`.
  Recovered the cluster first (server had latched into `NATS not configured`
  after a podman restart).  Server-side follow-up noted: `loop_with_pagination`
  renders `{{ execution_id }}` empty in a multi-statement postgres `command`.
- **2026-06-05** — *postgres-tool observability — real SQLSTATE errors*.
  noetl-tools 2.18.2 (tools#21) + worker dep bump (worker#49): the
  postgres tool surfaces the real SQLSTATE + message instead of the
  opaque `db error`.  Validated end-to-end — a bad query reports
  `ERROR: relation "..." does not exist (SQLSTATE 42P01)` in the
  `call.error` event.  Closes the last follow-up from the
  credential/iterator saga.
- **2026-06-05** — *`iterator_save_test` GREEN — full v10 + credential + iterator-pipeline surface validated*.
  server#73 (v2.19.7) defers task_sequence `_prev`/`_results` refs at
  command-build so nested-pipeline templates render at runtime.
  `iterator_save_test` reaches `playbook.completed` and writes 3 rows
  to the real `demo_noetl` DB — the deepest v10 path (iterator → pipeline
  → `_prev` chaining → nested credential → postgres write).  Closes the
  credential + iterator + pipeline chain (server#71, worker#46,
  worker#48, server#73).
- **2026-06-05** — *Nested-pipeline credentials + template-timing finding*.
  worker#48 (v5.11.3) — the worker now pre-resolves keychain aliases
  on task_sequence SUB-tasks; `iterator_save_test`'s nested `save_item`
  postgres step connects to `demo_noetl`.  Closes the credential-path
  chain (store → alias-key → nested resolution, all validated).  Last
  `iterator_save_test` blocker found + filed: server#72 — the server
  pre-renders task_sequence `{{ _prev.* }}` refs (runtime-only) to
  empty → malformed SQL (a symptom the v2.19.5 Chainable change
  surfaced).
- **2026-06-05** — *Keychain-credential path validated on Rust-only*.
  Continuing R5 Tier 4, registered the `pg_k8s` postgres credential
  and probed the DB-backed fixtures.  Surfaced + fixed a 3-bug chain
  in the keychain subsystem: credential store bound AES-GCM `Vec<u8>`
  to a TEXT column (server#71, v2.19.6); alias resolution read only
  the `auth:` key not v10's `credential:` (worker#46, v5.11.2).
  Proven: `iterator_save_test`'s `create_table` connects + runs DDL
  against the real `demo_noetl` DB.  Third bug — nested-pipeline
  credentials (task_sequence sub-tasks bypass worker resolution) —
  filed as worker#47 for a follow-up round.
  [Session details](Sessions-Log#2026-06-05-keychain-credential-path-validated-on-rust-only)
- **2026-06-05** — *v10 control-flow runs end-to-end on Rust-only*.
  Phase F R5 Tier 4 re-probe found + fixed 7 more bugs across the
  Rust stack (server v2.19.5 server#69 6 commits, worker v5.11.1
  worker#44, tools v2.18.1).  Four v10 fixtures now reach
  `playbook.completed` — `start_with_action`, `end_with_action`,
  `loop_test`, `control_flow_workbook`; `actions_test` correct-fails
  on a missing `TEST_SECRET` env.  Root-cause chain: catalog SQL
  type drift → ToolSpec null-serialization → worker array-config
  drop → orchestrator end-step skip + task_sequence label-wrap →
  minijinja `Lenient`-vs-`Chainable` undefined → end-step trigger
  gate.  Also: rust-analyzer workspace setup + rule (ai-meta@38287b7).
  [Session details](Sessions-Log#2026-06-05-v10-control-flow-end-to-end-on-rust-only)
- **2026-06-04 (late evening)** — *Rust-only e2e complete + legacy cleanup*.
  Six interlocking server gaps closed in one iteration (#55–#60)
  + two noetl-tools fixes (#15, #16); worker dep bump; kind cluster
  legacy Python deployments retired.  control_flow_workbook runs
  fully end-to-end on the Rust-only stack.  Standing direction
  pinned: Rust-only focus, ignore Python tasks.
  [Session details](Sessions-Log#2026-06-04-rust-only-e2e-complete--orchestrator-template--noetl-tools-chain--legacy-cleanup)
- **2026-06-04 (afternoon)** — *Pipeline + failure termination + workbook resolution*.
  Three server PRs landed together as v2.19.3 (#61, #63, #65).
- **2026-06-04 (morning)** — *EE-5 lax decode + workload + input alias*.
  v2.19.1 + v2.19.2 — unblocked Rust worker → Rust server
  emission + canonical v10 playbook compatibility.
- **2026-06-04 (early morning)** — *Phase F R4-5 + R4 complete*.
  N=2 shard kind validation script + ExecutionService refactor.
- **2026-06-03** — *Phase F R4 series* — DbPoolMap N+1 pool layer,
  AppState wiring, per-execution handler cutover, cluster-wide
  list fan-out.
- **2026-06-02 (afternoon)** — *Architecture pivot: rest of migration
  moves to system playbooks*.  Closed #30, #45; promoted #46.

## Releases

See [Releases](Releases) for the per-repo release log with links
to GitHub Releases pages.

Recent (2026-06):

- **2026-06-05** — `noetl/tools` **v2.18.4** — duckdb `command:` alias
  (parity with postgres) + http `params`/`headers`/`form` non-string
  coercion (tools#26); worker adopts it (worker#51).  Unblocks the
  pagination + http + duckdb-`command` fixtures.
- **2026-06-05** — `noetl/tools` **v2.18.3** — postgres `command:` alias
  + multi-statement SQL on postgres + duckdb (tools#24, closes tools#23);
  worker adopts it (worker#50).  `duckdb_test` + `json_serialization_save`
  GREEN.
- **2026-06-05** — `noetl/tools` **v2.18.2** — postgres tool surfaces
  the real SQLSTATE + message instead of `db error` (tools#21); worker
  bumped to it (worker#49).
- **2026-06-05** — `noetl/server` **v2.22.0** — **Secrets Wallet Phase 2**:
  GCP Cloud KMS `KeyManager` (Cloud KMS `:encrypt`/`:decrypt` + Workload
  Identity); runtime `NOETL_KMS_PROVIDER` (local/gcp-kms); KEK can leave the
  process (server#81, tracks #61). Kind-validated on local.
- **2026-06-05** — `noetl/server` **v2.21.0** — **Secrets Wallet Phase 1c/1d**:
  credentials + keychain store envelope-encrypted (per-record DEK wrapped by
  the KEK); self-describing `{"v":1,…}` blob, forward-only (server#79,
  tracks #61). Kind-validated end-to-end.
- **2026-06-05** — `noetl/server` **v2.20.0** — **Secrets Wallet Phase 1b**:
  envelope-encryption core — `KeyManager`/`LocalDevKms`/`EnvelopeCipher`
  (server#77).
- **2026-06-05** — `noetl/server` **v2.19.8** — **Secrets Wallet Phase 1a**:
  remove the all-zeros default encryption key, fail closed (server#75,
  tracks #61). Kind-validated.
- **2026-06-05** — `noetl/tools` **v2.18.5** — dollar-quote-aware statement
  splitter; the 2.18.3 splitter shredded plpgsql `$$ … $$` blocks (tools#27).
- **2026-06-05** — `noetl/server` **v2.19.7** — defer task_sequence
  `_prev`/`_results` refs at command-build (server#73); nested-pipeline
  templates render at runtime → `iterator_save_test` GREEN.
- **2026-06-05** — `noetl/worker` **v5.11.3** — resolve keychain
  aliases on task_sequence sub-tasks (worker#48); nested
  postgres-in-pipeline steps connect.
- **2026-06-05** — `noetl/server` **v2.19.6** — credential store
  base64-armors the AES-GCM blob for the TEXT `data_encrypted`
  column (server#71); keychain creds register + round-trip.
- **2026-06-05** — `noetl/worker` **v5.11.2** — resolves keychain
  alias under the v10 `credential:` key (worker#46).
- **2026-06-05** — `noetl/server` **v2.19.5** — v10 control-flow
  end-to-end (server#69, 6 commits): catalog INT4 + catalog_id
  alias, ToolSpec skip-null, orchestrator end-step-with-action +
  task_sequence flatten + intra-pass dedup, template Chainable-
  undefined, end-step trigger gate.
- **2026-06-05** — `noetl/worker` **v5.11.1** — preserve array
  `tool_config` for task_sequence (worker#44).
- **2026-06-05** — `noetl/tools` **v2.18.1** — task_sequence
  `parse_tasks` accepts worker-envelope shape.
- **2026-06-04** — `noetl/server` **v2.19.4** — orchestrator
  template context: step data at top level + call.done capture.
- **2026-06-04** — `noetl/tools` **v2.18.0** — TaskSequenceTool.
- **2026-06-04** — `noetl/tools` **v2.17.1** — PythonTool result-
  global capture.
- **2026-06-04** — `noetl/server` **v2.19.3** — three fixes
  shipped together: pipeline flat shape decode (#61), failure
  termination (#63), workbook resolution (#65).
- **2026-06-04** — `noetl/server` **v2.19.2** — v10 workload +
  input alias (#59).
- **2026-06-04** — `noetl/server` **v2.19.1** — EE-5 lax decode
  for integer execution_id (#57).
- **2026-06-04** — `noetl/server` **v2.19.0** — Phase F R4-4b
  (ExecutionService refactor + cluster-wide list fan-out).
- **2026-06-04** — `noetl/server` **v2.13.0 → v2.19.0** — Phase
  F R4 series (DbPoolMap N+1 pool layer through R4-5 kind
  validation).
- **2026-06-04** — `noetl/gateway` **v3.2.0** — Phase F R3b-2
  shard-info twin endpoint.

## Conventions

How agents (Claude / Codex / Cursor) operate across this
ecosystem — pointers into the rule files in
[`agents/rules/`][rules]:

- [Issue tracking](Issue-Tracking) — when + how to open an
  ai-task issue ([rule][r-issue]).
- [Wiki convention](Wiki-Convention) — ai-meta wiki vs per-repo
  wikis ([rule][r-wiki]).  **Rule 0a** enumerates the four
  wiki pages that drift together; spot-check Home against the
  open-issue list at session start.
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
  + the [Releases](Releases) page + the matching `Umbrella-*.md`
  page when you bump a submodule pointer.  All four pages drift
  together — see Rule 0a's checklist.
