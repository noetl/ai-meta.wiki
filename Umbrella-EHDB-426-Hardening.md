# Umbrella: ehdb#426 design-review hardening

Issue: [noetl/ai-meta#516](https://github.com/noetl/ai-meta/issues/516) · Review: [noetl/ehdb#426](https://github.com/noetl/ehdb/issues/426) (design notes on ehdb branch `review/design-notes`, `docs/design-review.md`).

## Goal

Land the review's P0s (crash/restart paths that can lose acked data or leave a store unopenable), then the P1s, and roll the result to every consumer that runs an L0 engine.

## Consumers (where the fixes take effect)

| Consumer | Pin / version | State |
| :-- | :-- | :-- |
| server (`noetl-server-rust-embedded`) | ehdb v0.14.12 in server **v3.151.2** | ✅ **on prod** 2026-11-04 06:08Z (rollback `cd6ee866`) |
| worker pools | ehdb v0.14.12 in worker **v6.11.7** | ✅ **on prod**: user 06:53Z, system 07:01Z, shard1 07:15Z (rollbacks `c78ae572` / `8d6b2c69`) |
| `noetl-cmdbus-writer` (both bus engines) | worker **v6.11.7** | ✅ **on prod** 07:27Z, owner-approved; Ready in 23 s, election epoch 28→29 (rollback `3395fe0c`) ([#460](https://github.com/noetl/ai-meta/issues/460)) |

> **Superseded on prod (verified 2026-11-22):** server **v3.165.2** (ehdb **v0.15.1**); cmdbus-writer + system pools **6.11.9**; user pool **6.19.0**; auth pool **6.18.0**. The rows above record the 2026-11-04 #426 rollout.

## Recent activity

| Date | What |
| :-- | :-- |
| 2026-11-04 | ehdb #427–#435 merged (v0.14.3–v0.14.10). server#553 → v3.151.1; kind: core 30/66 identical to v3.147.0, 202 records recovered across a restart. Pointer bump ai-meta `10240f93`. Runbook `playbooks/516-ehdb-426-rollout/`. |
| 2026-11-04 | ⚠ #430 regression found by the worker suite (journal repair on open erased the torn-tail signal); fixed by ehdb#436 → v0.14.11. worker#393 → v6.11.6 (all ehdb pins v0.14.11), image `sha256:8b70e59a…`; kind: user pool 30/66 identical, cmdbus-writer SIGKILL recovered cmdbus 25 / events 38 records. |
| 2026-11-04 | **Prod rollout complete.** The read-only pre-flight caught an empty live active part beside a stale non-empty one, which v0.14.10/11 would have resumed → ehdb#437 → v0.14.12 → server#554 **v3.151.2** + worker#394 **v6.11.7** (v3.151.1 and v6.11.6 never rolled). Kind with the prod layout planted: fresh part opened, stale part untouched, ranges disjoint; writer SIGKILL, Ready in 5 s. Prod order: server → user → system → shard1 → writer, with travel + ranch smoke green before and after each step. Pre-existing overlap → #520. |

## Still open on #426

Feed authentication; uploader/manifest-write error counters; table CRC; poison-tolerant manifest lock; journal write side + compaction + the reference journal; HLC seeding (M3); tenant isolation in retrieval / Flight / Flight SQL (Flight SQL is **off** on prod); MSRV; P2 hygiene. The issue body ticks only what is merged.

## Next concrete steps

1. #520: owner disposition for the pre-existing overlapping sealed parts (no deletion without a decision).
2. Remaining #426 P1/P2 items: feed auth, uploader/manifest-write error counters, table CRC, poison-tolerant manifest lock, journal write side and compaction, HLC seeding (M3), tenant isolation, MSRV.
3. Sequencing: the bloom-floor work (other session) may now roll the server.
