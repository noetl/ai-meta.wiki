# Umbrella: distributed, content-addressed playbook catalog

Issue [noetl/ai-meta#548](https://github.com/noetl/ai-meta/issues/548). The RFC is [`docs/rfc/distributed-playbook-catalog.md`](https://github.com/noetl/ai-meta/blob/main/docs/rfc/distributed-playbook-catalog.md), in [#549](https://github.com/noetl/ai-meta/pull/549). Component page: [server wiki: Content-Addressed-Catalog](https://github.com/noetl/server/wiki/Content-Addressed-Catalog).

## Recent activity

| Date | What | Where | Validation |
|---|---|---|---|
| 2026-11-10 | RFC (design, phased plan, as-built REAL vs TARGET) | ai-meta#549 | — |
| 2026-11-10 | Phase 1: digest identity, dedup, sources, execution pinning, `version` honoured | server#572, ops#371 | kind 18/18, with a control that reproduces the defect; Postgres test |
| 2026-11-10 | Phase 2: bloom advert over item 9, signed peer resolve, locate and import, S3-API fetch | server#573, ops#372 | kind 30/30, two control planes |
| 2026-11-10 | Phase 3: hot reload for loops; compiled-playbook WASM prototype | server#574, ops#373 | kind 12/12; wasmtime host test |

## Next concrete steps

1. Owner review and merge, in stack order: #572, then #573, then #574, each with its ops PR.
2. Worker: set fuel or epoch limits on the plug-in host before any compiled playbook is used for real.
3. TARGET items from RFC §9:
   - `db://` and `ehdb://` resolvers;
   - keychain-alias source credentials;
   - transitive import;
   - handoff to run on the peer;
   - dropping `noetl.catalog.content`.
4. Prod enablement is a separate, explicit decision. No flag is set in any prod manifest.

## Decisions

- The digest is semantic: the sorted-key JSON of the YAML, not the raw bytes.
- Pins use a `catalog_id` watermark, not a timestamp.
- Imports go under `peer/<id>/` and never shadow a local path.
- The bloom rides the item-9 registration. A central registry is rejected for now.
- Hot reload needs the server flag, the root's policy and an explicit `@latest`, together.
