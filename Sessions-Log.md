# Sessions Log

Chronological log of agent sessions that touched the NoETL
ecosystem.  Each entry links to the durable artefacts (PRs,
commits, wiki updates, ai-task issues) so future sessions can
pick up where the last one ended.

> **How this log stays current.** Each session adds an entry at
> the **top** when meaningful work lands (issues opened, PRs
> merged, pointer bumps, design decisions captured).  Use the
> [Issue Tracking convention](Issue-Tracking) to decide what's
> worth logging — same threshold: anything that will outlive the
> session.

---

## 2026-06-02 — Rust worker v5.9.0 validation + system pool ADR

**Agent:** Claude (multi-hour session)
**Repos touched:** `noetl/worker`, `noetl/ai-meta`, `noetl/docs`,
`noetl/server.wiki`, `noetl/ops.wiki`, `noetl/ai-meta.wiki` (this)

### Highlights

1. **noetl/worker v5.9.0 republished as native multi-arch.**  The
   initial v5.9.0 release used QEMU to cross-compile linux/arm64
   on `ubuntu-latest` and timed out at ~70 min for the cargo-chef
   cold cache, leaving GHCR with an amd64-only image.  PR
   [noetl/worker#39](https://github.com/noetl/worker/pull/39)
   refactored the release workflow to use native `ubuntu-24.04-arm`
   runners with a `publish-manifest` job that merges per-arch tags
   into a multi-arch list.  Republish completed in ~25 min total.
   apple-silicon kind cluster can now `podman pull` the image
   natively.  Bumped via ai-meta@8fc2679.  Refs
   [#44](https://github.com/noetl/ai-meta/issues/44).

2. **Per-pool routing scheme validated end-to-end on kind.**
   Server image rebuilt with current main (carries
   `pool_routing.py` from #42 PR-1).  Routing flag flipped via
   ConfigMap.  hello_world execution claimed by the Rust pool via
   `noetl_worker_pool_shared` consumer (`noetl.commands.shared.>`
   filter subject); 3 commands → 3 step.exit events → COMPLETED.
   NATS consumer state: `noetl_worker_pool_shared.delivered=3`
   (was 0 before flag flip).

3. **Master regression run** (53 sub-playbooks, 36 enabled in
   `e2e/fixtures/playbook_test_config.yaml`) drove **468
   commands** through the Rust pool over ~40 min.  Outcome:
   17 COMPLETED / 53 FAILED / 15 zombie RUNNING.  Two real
   Rust-worker parity gaps surfaced — both filed as ai-task
   issues:

   - [#47](https://github.com/noetl/ai-meta/issues/47) — Rust
     worker missing `task_sequence` tool kind (~25 failures).
   - [#48](https://github.com/noetl/ai-meta/issues/48) — Rust
     worker doesn't resolve credential alias strings to
     `AuthConfig` (~10 failures).

   Remaining ~18 failures clustered around external deps not
   configured in kind (Duffel, Snowflake, google_oauth).  Rust
   worker itself ran stable — no panics, no NATS disconnects.

4. **System worker pool + WASM plug-in surface — design ADR
   landed.**  Two new umbrella issues filed during the design
   conversation:

   - [#45](https://github.com/noetl/ai-meta/issues/45) — Replace
     remaining Python runtime components (outbox-publisher,
     projector, server) with Rust.  Compiled rewrite; same crate,
     four binaries.
   - [#46](https://github.com/noetl/ai-meta/issues/46) — System
     worker pool concept: privileged playbook plug-in surface
     analogous to Oracle's SYS schema.  WASM as the plug-in
     compilation target (`wasmtime`, hot reload, capability-based
     imports).

   Three documentation pages landed reflecting the design:

   - Docs site ADR:
     [noetl/docs#176](https://github.com/noetl/docs/pull/176)
     merged → `docs/architecture/system_pool_and_wasm_plugins.md`.
     Bumped via ai-meta@eda6eed.
   - noetl-server wiki:
     [runtime-shape](https://github.com/noetl/server/wiki/runtime-shape)
     (implementation-level companion).
   - noetl-ops wiki:
     [system-worker-pool](https://github.com/noetl/ops/wiki/system-worker-pool)
     (operational shape — KEDA scaler, Deployment, ServiceAccount,
     Helm opt-in).

5. **ai-meta wiki initialised as ecosystem dashboard.**  Per
   user request: "use ai-meta wiki as todo umbrella tracker for
   all issues and submodule repos."  Added as submodule under
   `repos/ai-meta-wiki/`.  Initial pages: Home (dashboard with
   active-umbrella table + ecosystem map), Repo Map, Releases,
   this Sessions Log, per-umbrella pages (#30, #43, #45, #46,
   #47/#48 grouped, #51).

### Open from this session

- [#47](https://github.com/noetl/ai-meta/issues/47) — `task_sequence`
  parity gap, ready to pick up.
- [#48](https://github.com/noetl/ai-meta/issues/48) — credential
  alias resolution gap, ready to pick up.
- [#45](https://github.com/noetl/ai-meta/issues/45) — Python
  services Rust rewrite, ADR done, sub-tracks pending.
- [#46](https://github.com/noetl/ai-meta/issues/46) — system pool
  + WASM design, ADR done, no implementation started.

---

## 2026-06-01 — PR-5 routing flag cutover + multi-arch publishing umbrella

**Agent:** Claude

### Highlights

- Routing flag flip merged via
  [noetl/ops#138](https://github.com/noetl/ops/pull/138):
  `NOETL_COMMAND_ROUTING_ENABLED=true` in
  `configmap-server.yaml`.  Server publishes start landing on
  `noetl.commands.shared.<eid>` / `noetl.commands.python.<eid>`
  instead of bare `noetl.commands`.
- Multi-arch publishing umbrella opened as
  [noetl/ai-meta#44](https://github.com/noetl/ai-meta/issues/44).
  GHCR's `ghcr.io/noetl/worker:5.9.0` was discovered to be
  amd64-only on apple-silicon attempt to pull.  Initial fix via
  QEMU added; later refactored to native runners (see 2026-06-02
  above).

---

## 2026-05-31 — Tools v2.16.0 + NATS MCP dispatch

**Agent:** Claude

### Highlights

- `noetl/tools` v2.16.0 published with NATS MCP dispatch tool
  kind.  `noetl-server` v2.0.1 carries event envelope EE-3 (snowflake event_id, `meta.attempts`).

---

## 2026-05-30 — PR-2c noetl-tools registry sweep complete

**Agent:** Claude

### Highlights

- 8 sub-PRs landed under #36 umbrella migrating Rust worker tool
  dispatch from inline implementations to the shared
  `noetl-tools` registry.  Closed
  [noetl/cli#19](https://github.com/noetl/cli/issues/19) +
  [noetl/ai-meta#36](https://github.com/noetl/ai-meta/issues/36).

---

## How to add a session entry

Top of this file.  Template:

```markdown
## YYYY-MM-DD — <one-line headline>

**Agent:** Claude / Codex / Cursor
**Repos touched:** comma-separated

### Highlights

1. **Headline of first major outcome.**  Body with links to PRs,
   commits, issues.  Cite SHA via ai-meta@<sha7> for pointer
   bumps.
2. **Next outcome.** ...

### Open from this session

- [#NN](url) — brief.
```

Keep entries tight — the **changes** + **links** are the value;
prose narrative belongs in PR descriptions and issue comments,
not here.
