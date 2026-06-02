# Umbrella — Rust Worker Parity Gaps (regression-surfaced)

**ai-task:** [#47](https://github.com/noetl/ai-meta/issues/47) ✅ closed,
[#48](https://github.com/noetl/ai-meta/issues/48) ⏳ ready
· **Surfaced:** 2026-06-02 (kind regression run)
· **Filed:** 2026-06-02
· **Last update:** 2026-06-02
· **Parent umbrella:** [Rust Worker Migration](Umbrella-Rust-Worker-Migration)
· **Status:** Gap 1 (#47) shipped via noetl/noetl#662 (v4.12.0); Gap 2 (#48) is the last remaining piece.

## Goal

Close the two parity gaps surfaced by the 2026-06-02 kind
regression run so the Rust worker handles the production playbook
mix without falling back to the Python pool for these specific
cases.

## Gaps

### Gap 1 — `Tool not found: task_sequence` ✅ shipped

[#47](https://github.com/noetl/ai-meta/issues/47) · Resolved via [noetl/noetl#662](https://github.com/noetl/noetl/pull/662) (v4.12.0) + [noetl/ops#145](https://github.com/noetl/ops/pull/145)

The Rust worker doesn't implement the `task_sequence` tool kind.
~25 sub-playbooks in the regression suite use it
(tests/control-flow/*, test/vars_simple, vars_test/*, etc.) and all
failed on the Rust pool.

**Original fingerprint:**

```
ERROR noetl_worker::worker: Command execution failed
  execution_id=640421571655369719
  command_id=640421579230281755
  step=process:task_sequence
  error=Tool not found: task_sequence
```

**Decision: Option B — route to python pool.**

Reading the Python source disambiguated the question.  `task_sequence`
is an **engine-level pipeline construct**, not a tool kind in the
noetl-tools sense:

- `noetl/worker/task_sequence_executor.py` (~1.2k LoC) ships
  `TaskSequenceExecutor` with pipeline-local data threading via
  `_prev` (Clojure-style `->`), per-task flow-control rules
  (`continue`/`retry`/`break`/`jump`/`fail` matched on `when`
  predicates over the task's outcome envelope), template bindings
  for `_task`/`_prev`/`_attempt`/`output`/`results`/`ctx.*`/`iter.*`,
  retry/backoff machinery, and a parametrized policy DSL.
- ~11 special-case sites in
  `noetl/core/dsl/engine/executor/{events,commands,state,store,common}.py`
  key off the synthetic `<parent>:task_sequence` step name —
  covers loop-state init, step.exit handling, replay state
  restoration, command emission, parent-step normalization, and
  event correlation.
- Rust workspace (`repos/worker`, `repos/tools`, `repos/cli`) had
  **zero references** to `task_sequence`.

Porting that surface to Rust is multi-week work with no runtime
benefit — each inner task's tool already dispatches through the
worker's existing `_execute_tool` callback.  Routing the kind to
the python pool is the right shape.

**Implementation:** one-line addition to `POOL_FILTER_MAP` in
`noetl/core/runtime/pool_routing.py`:

```python
POOL_FILTER_MAP = {
    "agent": "python",
    "task_sequence": "python",   # NEW
}
```

When the routing flag is on, the command publishes to
`noetl.commands.python.<eid>`; the Rust pool's consumer's filter
(`noetl.commands.shared.>`) no longer matches; the Python pool's
catch-all consumer (`noetl_worker_pool`, filter=None) picks it up
and `TaskSequenceExecutor` runs the pipeline.

**Kind validation (2026-06-02):** Python pool delivery delta +1 ✅;
Rust pool delivery delta 0 ✅; no `Tool not found` line in Rust
worker logs ✅.

### Gap 2 — `invalid type: string "pg_local", expected struct AuthConfig`

[#48](https://github.com/noetl/ai-meta/issues/48)

The Rust worker passes credential alias strings (e.g.
`"pg_local"`) through to the postgres tool as raw strings.
Python resolves the alias against the keychain at dispatch time
and substitutes the AuthConfig struct.  ~10 sub-playbooks affected
(every postgres step that uses `auth: "<alias>"` instead of inline
credentials).

**Fingerprint:**

```
ERROR noetl_worker::worker: Command execution failed
  execution_id=640418972487123831
  command_id=640418976614318976
  step=create_test_results_table
  error=invalid type: string "pg_local", expected struct AuthConfig
```

**Implementation sketch:**

1. Add `ControlPlaneClient::get_credential(alias)` method (if not
   already present) that calls `/api/keychain/<alias>`.
2. In `repos/worker/src/executor/command.rs` dispatch path, when
   `tool.auth` deserialises to a string instead of a struct,
   resolve via the keychain endpoint and substitute the
   AuthConfig.
3. Cover with unit tests for alias + missing-alias paths.
4. Apply to **all** tool kinds that accept auth (postgres + http +
   duckdb + snowflake + gcs + ...).

## Sub-task tracking

| Gap | PR(s) | Status | Wiki updates |
|---|---|---|---|
| #47 task_sequence | noetl/noetl#662 (v4.12.0) + noetl/ops#145 | ✅ shipped | noetl wiki [`pool_routing`](https://github.com/noetl/noetl/wiki/pool_routing) `task_sequence` row added |
| #48 alias resolution | (TBD) | ⏳ ready to pick up | noetl/worker wiki dispatch-flow page + noetl/tools per-tool pages clarifying `auth` field accepts both struct and string. |

## Recent activity

| Date | Event |
|---|---|
| **2026-06-02** | Both gaps **surfaced + filed** during kind regression run against worker v5.9.0 (master_regression_test execution_id `640418956389385052`). [Session details](Sessions-Log#2026-06-02--rust-worker-v590-validation--system-pool-adr). |
| **2026-06-02** | Run statistics: 53 sub-playbooks attempted, 17 COMPLETED / 53 FAILED / 15 zombie RUNNING.  468 commands processed through `noetl_worker_pool_shared` consumer. |
| **2026-06-02** | Gap #1 (task_sequence) shipped via noetl/noetl#662 (v4.12.0) + noetl/ops#145.  POOL_FILTER_MAP gains `"task_sequence": "python"`; routes to the catch-all Python consumer.  Kind-validated end-to-end. |

## Next concrete steps

1. **Implement Gap 2 (#48)** alias resolution in `repos/worker`:
   - Add `ControlPlaneClient::get_credential(alias)` if not present.
   - Extend `executor/command.rs` dispatch path: when `tool.auth`
     deserialises to a string instead of a struct, resolve via the
     keychain endpoint and substitute the AuthConfig.
   - Unit tests for alias + missing-alias paths.
   - Apply to all tool kinds that accept auth
     (postgres + http + duckdb + snowflake + gcs + ...).
2. Re-run kind regression to confirm the ~10 alias-resolution
   failures drop to zero.
3. When Gap 2 closes, the regression baseline becomes
   17/53 + ~25 (Gap 1, now routed to working Python pool) + ~10
   (Gap 2 fix) = ~52/53 ≈ 98% pass.  Remaining ~1-3 failures are
   external deps (Duffel/Snowflake/google_oauth) — out of scope
   for Rust parity, in scope for kind-fixture credentials work.

## Related

- [Umbrella: Rust Worker Migration](Umbrella-Rust-Worker-Migration)
  — parent.
- [Sessions Log: 2026-06-02](Sessions-Log#2026-06-02-rust-worker-v590-validation--system-pool-adr)
  — the regression run that surfaced both gaps.
- noetl-tools wiki: <https://github.com/noetl/tools/wiki>
- noetl-worker wiki: <https://github.com/noetl/worker/wiki>
