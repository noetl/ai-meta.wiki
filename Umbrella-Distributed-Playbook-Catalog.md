# Umbrella: distributed, content-addressed playbook catalog

Issue [noetl/ai-meta#548](https://github.com/noetl/ai-meta/issues/548). The RFC is [`docs/rfc/distributed-playbook-catalog.md`](https://github.com/noetl/ai-meta/blob/main/docs/rfc/distributed-playbook-catalog.md), in [#549](https://github.com/noetl/ai-meta/pull/549). Component page: [server wiki: Content-Addressed-Catalog](https://github.com/noetl/server/wiki/Content-Addressed-Catalog).

## Recent activity

| Date | What | Where | Validation |
|---|---|---|---|
| 2026-11-10 | RFC (design, phased plan, as-built REAL vs TARGET) | ai-meta#549 | — |
| 2026-11-10 | Phase 1: digest identity, dedup, sources, execution pinning, `version` honoured | server#572, ops#371 | kind 18/18, with a control that reproduces the defect; Postgres test |
| 2026-11-10 | Phase 2: bloom advert over item 9, signed peer resolve, locate and import, S3-API fetch | server#573, ops#372 | kind 30/30, two control planes |
| 2026-11-10 | Phase 3: hot reload for loops; compiled-playbook WASM prototype | server#574, ops#373 | kind 12/12; wasmtime host test |
| 2026-11-11 | Phases 1–3 merged → server v3.157.0 / v3.158.0 / v3.159.0; `db://` + `ehdb://` resolvers → v3.160.0 | server#572–#574, #577; ops#371–#373, #375, #377 | as above; flags off |
| 2026-11-11 | Worker WASM fuel / time / memory limits, default on → worker v6.13.0 | worker#399 | worker tests |
| 2026-11-11 | Cross-instance execution (RFC §12): `remote: import\|delegate`, pin held across the remote call → server v3.161.0, tools v4.6.0, worker v6.15.0, cli v6.4.0 | server#579, tools#119, worker#401, cli#110, ops#379, ai-meta#551 | kind 50/50, two full runtimes; Postgres pin test |

## Next concrete steps

Everything is merged. No flag is set in any prod manifest.

1. Prod enablement is a separate, explicit owner decision, one flag at a time: `NOETL_CATALOG_CAS` → `_PINNING` → `_DISCOVERY` → `_REMOTE_*`.
2. Cross-instance TARGET items (RFC §12):
   - B pushes completion to A (A polls every 2 s today);
   - cancelling A's run cancels B's delegated run;
   - delegation in batch execute;
   - the CLI and `noetl serve` calling another instance (they refuse by name today);
   - B's pin anchored at A's root start;
   - an ehgraph edge from A's call to B's execution.
3. Remaining RFC §9 TARGET items:
   - keychain-alias source credentials;
   - transitive import;
   - dropping `noetl.catalog.content`.

## Decisions

- The digest is semantic: the sorted-key JSON of the YAML, not the raw bytes.
- Pins use a `catalog_id` watermark, not a timestamp.
- Imports go under `peer/<id>/` and never shadow a local path.
- The bloom rides the item-9 registration. A central registry is rejected for now.
- Hot reload needs the server flag, the root's policy and an explicit `@latest`, together.
- Cross-instance references are `noetl://<instance>/<path>[@v][#sha256:…]` or `peer/<instance>/<path>`. `remote: import` (the default) or `remote: delegate` is chosen per step, with `NOETL_CATALOG_REMOTE_MODE` as the fallback.
- The remote pin is first-writer-wins per execution root on A. B keeps one pin per (origin instance, origin root).
- A cached `peer/` import never outranks the owner in a new tree. Kind found this bug before merge.
- B serves only paths matching `NOETL_CATALOG_REMOTE_SERVE_ALLOW`, and fails closed.
