# Umbrella: Transfer Tool — Resolve Credential Aliases for Source/Target

**Issue:** [noetl/ai-meta#99](https://github.com/noetl/ai-meta/issues/99)
**Opened:** 2026-06-14
**Status:** Open — Todo

## Goal

The `transfer` tool (`noetl_tools::tools::transfer`) inlines credentials
in the tool config and cannot resolve credential aliases.  When a
`data_transfer/snowflake_postgres` fixture uses an aliased Snowflake
source with key-pair fields (`private_key`, `public_key`), the transfer
step fails — the tool has no path to look up the alias and has no
Snowflake key-pair auth fields.

Acceptance:
- `TransferConfig.source` and `TransferConfig.target` support credential
  aliases (resolved via the worker's credential-alias mechanism, the same
  way other tools resolve `auth: "{{ alias }}"` through `SNOWFLAKE_FIELD_MAP`
  / `POSTGRES_FIELD_MAP` etc.).
- The Snowflake source path gains `private_key` / `public_key` fields
  (matching `SnowflakeConfig`) so the transfer tool can authenticate via
  key-pair JWT when the aliased credential carries those fields.
- The worked example fixture (`repos/e2e/fixtures/data_transfer/snowflake_postgres`)
  runs to `playbook.completed` on kind against the live `sf_test` account.

## Context

Surfaced 2026-06-14 during the [#98](https://github.com/noetl/ai-meta/issues/98)
Snowflake validation session.  After the two `tool: snowflake` steps
(`create_sf_database` + `setup_sf_table`) passed via key-pair JWT, the
`transfer_sf_to_pg` step failed: the `transfer` tool reads inlined
credentials and the Snowflake source connector has no `private_key` /
`public_key` fields at all.

The immediate question is **where** credential injection belongs:

- **Option A — worker injects at dispatch time**, the same way
  `apply_source_credential` / `SNOWFLAKE_FIELD_MAP` already works for
  `tool: snowflake` steps.  The transfer tool would declare its own
  field map so the worker merges the resolved credential into the source
  / target config before dispatch.
- **Option B — transfer tool calls the credential API at run time**,
  similar to how the server's `CredentialService` resolves aliases
  per `data-access-boundary.md`.  This puts credential resolution
  inside the tool itself rather than in the worker dispatch layer.

Per `agents/rules/data-access-boundary.md`, business-logic credentials
live in the NoETL keychain and are referenced by alias inside playbook
steps.  Either option must honor that boundary.

## Recent activity

| Date | What |
|---|---|
| **2026-06-14** | Umbrella filed from the #98 Snowflake validation.  `transfer_sf_to_pg` step fails: inline creds only, no alias support, no key-pair fields on the Snowflake source. |

## Next concrete steps

1. Decide Option A (worker-injects) vs Option B (tool-calls-API); document the decision here.
2. Add `private_key` / `public_key` to the Snowflake source struct in `transfer.rs`.
3. Wire credential-alias resolution for both `source` and `target` under the chosen option.
4. Kind-validate the full `data_transfer/snowflake_postgres` fixture end-to-end.
5. Update `repos/noetl-tools-wiki/Snowflake-Tool.md` (new key-pair fields on the transfer source).

## Pointers

- Transfer tool: `repos/tools/src/tools/transfer.rs`
- Snowflake config: `repos/tools/src/tools/snowflake.rs` (`SnowflakeConfig`)
- Worker field maps: `repos/worker/src/auth_alias.rs` (`SNOWFLAKE_FIELD_MAP`)
- Fixture: `repos/e2e/fixtures/data_transfer/snowflake_postgres/`
- Related: [#98](https://github.com/noetl/ai-meta/issues/98) (regression baseline)
- Related: [Snowflake-Tool wiki page](https://github.com/noetl/tools/wiki/Snowflake-Tool)
- Rule: [`agents/rules/data-access-boundary.md`](https://github.com/noetl/ai-meta/blob/main/agents/rules/data-access-boundary.md)
