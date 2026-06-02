# Releases

Per-repo release history with links to GitHub Releases pages.
Maintained alongside submodule pointer bumps.

> **How this page stays current.** Every `chore(sync): bump <repo>
> to <sha>` commit in ai-meta should add a line here if the bumped
> SHA is a tagged release.  See
> [Wiki Convention](Wiki-Convention) and
> [Sessions Log](Sessions-Log) for cross-references.

## noetl/worker

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v5.9.0** | 2026-06-02 | Multi-arch image republish — native amd64 + arm64 runners (fixed QEMU timeout from initial v5.9.0 publish).  KEDA multi-trigger scaler.  Per-pool routing scheme integration. | [release](https://github.com/noetl/worker/releases/tag/v5.9.0) |
| v5.8.0 | 2026-05-31 | Snowflake event_id + `meta.attempts`; NATS consumer-lag gauge; observability harness | [release](https://github.com/noetl/worker/releases/tag/v5.8.0) |
| v5.6.0 | 2026-05-29 | Worker tabular encoder (Arrow IPC fallback) + credential scrubbing | [release](https://github.com/noetl/worker/releases/tag/v5.6.0) |
| v5.1.0 | 2026-05-27 | Initial noetl-tools registry adoption (PR-2c sweep) | [release](https://github.com/noetl/worker/releases/tag/v5.1.0) |

## noetl/cli

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v4.8.0** | 2026-05-30 | Port-conflict probe; global `--context` flag; Auth0 dashboard URL fix (regional segment) | [release](https://github.com/noetl/cli/releases/tag/v4.8.0) |
| v4.7.0 | 2026-05-27 | `noetl context init --from-gateway` for runtime contract bootstrap | [release](https://github.com/noetl/cli/releases/tag/v4.7.0) |

## noetl/tools

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v2.16.0** | 2026-05-31 | NATS MCP dispatch tool kind | [release](https://github.com/noetl/tools/releases/tag/v2.16.0) |
| v2.12.0 | 2026-05-28 | result_fetch tool kind (Flight client → server) | [release](https://github.com/noetl/tools/releases/tag/v2.12.0) |
| v2.11.0 | 2026-05-28 | Tabular encoder helper | [release](https://github.com/noetl/tools/releases/tag/v2.11.0) |

## noetl/server

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v2.0.1** | 2026-05-31 | Event envelope EE-3 (snowflake event_id, `meta.attempts`) | [release](https://github.com/noetl/server/releases/tag/v2.0.1) |
| v1.0.3 | 2026-05-29 | Skeleton at ~1,967 LoC engine | [release](https://github.com/noetl/server/releases/tag/v1.0.3) |

## noetl/gateway

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v2.14.1** | 2026-05-29 | Runtime contract Auth0 exposure | [release](https://github.com/noetl/gateway/releases/tag/v2.14.1) |
| v2.12.0 | 2026-05-25 | Subscription routing rework | [release](https://github.com/noetl/gateway/releases/tag/v2.12.0) |

## noetl/noetl

| Version | Date | Notes | GitHub Release |
|---|---|---|---|
| **v4.8.0** | 2026-06-01 | KEDA multi-trigger ScaledObject generator; pool routing module (`pool_routing.py`) | [release](https://github.com/noetl/noetl/releases/tag/v4.8.0) |
| v4.7.0 | 2026-05-30 | terminal-event fast path + handle_event perf tuning rounds 1-5 | [release](https://github.com/noetl/noetl/releases/tag/v4.7.0) |

## Untagged / continuous

These repos don't tag formally; track via submodule pointer SHAs.

- `noetl/docs` — Docusaurus site, deploys on push to main
- `noetl/ops` — Helm chart + manifests, deploys via the
  `automation/development/noetl.yaml` playbook
- `noetl/travel` — Cloudflare Pages deploys on push to main
- `noetl/e2e` — test fixtures, no release artefact
