# Umbrella: ehdb#426 design-review hardening

Issue: [noetl/ai-meta#516](https://github.com/noetl/ai-meta/issues/516) · Review: [noetl/ehdb#426](https://github.com/noetl/ehdb/issues/426) (design notes on ehdb branch `review/design-notes`, `docs/design-review.md`).

## Goal

Land the review's P0s (crash/restart paths that can lose acked data or leave a store unopenable), then the P1s, and roll the result to every consumer that runs an L0 engine.

## Consumers (where the fixes take effect)

| Consumer | Pin / version | State |
| :-- | :-- | :-- |
| server (`noetl-server-rust-embedded`) | ehdb v0.14.10 in server **v3.151.1** | kind-validated; **prod roll pending** (pre-flight + smoke definition) |
| worker pools | ehdb v0.14.11 in worker **v6.11.6** | kind-validated on the user pool; **prod rolls pending** (one pool at a time) |
| `noetl-cmdbus-writer` (both bus engines) | worker image (v6.11.6 kind-validated: SIGKILL with unsealed actives recovered both buses) | ⛔ owner-gated restart ([#460](https://github.com/noetl/ai-meta/issues/460)) |

## Recent activity

| Date | What |
| :-- | :-- |
| 2026-11-04 | ehdb #427–#435 merged (v0.14.3–v0.14.10). server#553 → v3.151.1; kind: core 30/66 identical to v3.147.0, 202 records recovered across a restart. Pointer bump ai-meta `10240f93`. Runbook `playbooks/516-ehdb-426-rollout/`. |
| 2026-11-04 | ⚠ #430 regression found by the worker suite (journal repair on open erased the torn-tail signal); fixed by ehdb#436 → v0.14.11. worker#393 → v6.11.6 (all ehdb pins v0.14.11), image `sha256:8b70e59a…`; kind: user pool 30/66 identical, cmdbus-writer SIGKILL recovered cmdbus 25 / events 38 records. |

## Still open on #426

Feed authentication; uploader/manifest-write error counters; table CRC; poison-tolerant manifest lock; journal write side + compaction + the reference journal; HLC seeding (M3); tenant isolation in retrieval / Flight / Flight SQL (Flight SQL is **off** on prod); MSRV; P2 hygiene. The issue body ticks only what is merged.

## Next concrete steps

1. Pre-flight on prod: list/verify every `*.active` on the server volume (owner go-ahead needed for the exec).
2. Roll server v3.151.1 by digest with smoke before/after; rollback `sha256:cd6ee866…`.
3. Roll worker v6.11.6 to the pools one at a time (never both system pools together), smoke between each.
4. Owner decision on the cmdbus-writer.
