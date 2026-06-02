# Umbrella — Rust Worker Parity Gaps (regression-surfaced)

**ai-task:** [#47](https://github.com/noetl/ai-meta/issues/47),
[#48](https://github.com/noetl/ai-meta/issues/48)
· **Surfaced:** 2026-06-02 (kind regression run)
· **Filed:** 2026-06-02
· **Last update:** 2026-06-02
· **Parent umbrella:** [Rust Worker Migration](Umbrella-Rust-Worker-Migration)
· **Status:** Ready to pick up (both filed, no implementation started)

## Goal

Close the two parity gaps surfaced by the 2026-06-02 kind
regression run so the Rust worker handles the production playbook
mix without falling back to the Python pool for these specific
cases.

## Gaps

### Gap 1 — `Tool not found: task_sequence`

[#47](https://github.com/noetl/ai-meta/issues/47)

The Rust worker doesn't implement the `task_sequence` tool kind.
~25 sub-playbooks in the regression suite use it (tests/control-flow/*,
test/vars_simple, vars_test/*, etc.) and all fail on the Rust pool.

**Fingerprint:**

```
ERROR noetl_worker::worker: Command execution failed
  execution_id=640421571655369719
  command_id=640421579230281755
  step=process:task_sequence
  error=Tool not found: task_sequence
```

**Two implementation options** (issue lists both — implementer
picks after reading Python source):

- Option A: implement in `noetl-tools` registry → both Rust
  worker + CLI gain it.
- Option B: extend `POOL_FILTER_MAP` so `task_sequence` routes to
  the Python pool segment.

**Recommendation:** read
`repos/noetl/noetl/worker/process.py` for the Python
implementation first.  My read of the failure pattern
(`task_sequence` appears as a `tool_kind` on the command, same
field as `python`/`http`) suggests Option A.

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

| Gap | Owning crate | Wiki updates needed |
|---|---|---|
| #47 task_sequence | `noetl/tools` (Option A) or `noetl/noetl` (Option B) | If A: noetl/tools wiki + noetl/worker wiki adoption page.  If B: noetl/server wiki routing page + ai-meta `CLAUDE.md` POOL_FILTER_MAP comment block. |
| #48 alias resolution | `noetl/worker` | noetl/worker wiki dispatch-flow page + noetl/tools per-tool pages clarifying `auth` field accepts both struct and string. |

## Recent activity

| Date | Event |
|---|---|
| **2026-06-02** | Both gaps **surfaced + filed** during kind regression run against worker v5.9.0 (master_regression_test execution_id `640418956389385052`). [Session details](Sessions-Log#2026-06-02--rust-worker-v590-validation--system-pool-adr). |
| **2026-06-02** | Run statistics: 53 sub-playbooks attempted, 17 COMPLETED / 53 FAILED / 15 zombie RUNNING.  468 commands processed through `noetl_worker_pool_shared` consumer. |

## Next concrete steps

1. Decide Option A vs B for #47.  Read
   `repos/noetl/noetl/worker/process.py` for `task_sequence`
   implementation.
2. Decide PR sequencing — both gaps independent, can land in
   parallel.
3. After each PR merges, re-run kind regression to confirm the
   failure count drops by the expected delta (#47: ~25 → 0; #48:
   ~10 → 0).
4. When both close, the regression baseline becomes 17/53 + ~35
   = ~45/53 ≈ 85% pass.  Remaining ~8-12 failures are external
   deps (Duffel/Snowflake/google_oauth) — out of scope for Rust
   parity, in scope for kind-fixture credentials work.

## Related

- [Umbrella: Rust Worker Migration](Umbrella-Rust-Worker-Migration)
  — parent.
- [Sessions Log: 2026-06-02](Sessions-Log#2026-06-02-rust-worker-v590-validation--system-pool-adr)
  — the regression run that surfaced both gaps.
- noetl-tools wiki: <https://github.com/noetl/tools/wiki>
- noetl-worker wiki: <https://github.com/noetl/worker/wiki>
