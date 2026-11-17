# Umbrella: Worker pools as intercommunicating cells, with Firecracker microVM isolation

**Issue:** [noetl/ai-meta#584](https://github.com/noetl/ai-meta/issues/584)
**Opened:** 2026-11-16 · **Status:** RFC merged 2026-11-17; nothing built; every phase flag-gated and OFF by default

**RFC:** [`docs/rfc/firecracker-cells-worker-pool.md`](https://github.com/noetl/ai-meta/blob/main/docs/rfc/firecracker-cells-worker-pool.md)
(PR [#585](https://github.com/noetl/ai-meta/pull/585), merge `1190bf4a`).
**Companion:** [Umbrella: Interstate runtime bus](Umbrella-Interstate-Runtime-Bus) (#586) uses the same mailbox model one level up.

## What it proposes

- **The problem.** A worker slot is a share of one process. In-process tool kinds share memory, and python/shell
  inherit the worker environment (there is no `env_clear`). WASM is serialized behind a mutex. `kind: container`
  is a K8s Job with a callback. Isolation is per pool, not per step.
- **A cell** = boundary + runtime profile + resource envelope + mailbox + identity. Admission is by resource
  envelope instead of a fixed slot count (`WORKER_MAX_CONCURRENT`, default 4).
- **Firecracker** is one cell backend. It has a jailer, vsock-only guests, no server token inside the guest, and
  snapshots as content-addressed artifacts with a post-restore uniqueness contract. Kata RuntimeClass is the
  alternative (Option K).
- **Multi-runtime tool lists** keep control flow (`task_sequence` jumps and retries) on the host, and tools run in
  per-profile cells.
- **Intercommunicating Cells** (Lee, 1962) is cited honestly: the paper is associative storage, not message
  passing. Mailboxes and supervision are borrowed from microkernels and actor systems and labelled as borrowed.

## Phases

F0–F10. F0 is the platform check: GKE nested virtualization (Autopilot needs a ComputeClass, GKE
≥1.37.0-gke.4713000, and a privileged WorkloadAllowlist), and whether the podman kind cluster has `/dev/kvm`.
Flags: `NOETL_CELL_METADATA`, `NOETL_SUBPROCESS_ENV_ALLOWLIST`, `NOETL_CELL_BACKEND`, `NOETL_CELL_SNAPSHOT`,
`NOETL_CELL_ADMISSION`, `NOETL_CELL_ROUTING`, `NOETL_CELL_HARD_CANCEL`, `NOETL_CELL_SPLIT_SEQUENCE`,
`NOETL_CELL_SESSIONS`.

## Recent activity

| Date | What |
| :-- | :-- |
| 2026-11-16 | RFC drafted; issue #584 opened; draft PR #585 |
| 2026-11-16 | Cross-linked with the interstate RFC (#586) |
| 2026-11-17 | Owner approved; #585 merged (`1190bf4a`); cross-links verified on main |

## Next concrete steps

1. Owner decisions Q1–Q8 (RFC §11).
2. F0: measure the platform blockers above. All throughput and boot numbers are open measurements M1–M8; none
   are invented.
