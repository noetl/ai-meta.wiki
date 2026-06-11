# Umbrella — Subscription / Listener Tool (RFC)

**ai-task:** [noetl/ai-meta#90](https://github.com/noetl/ai-meta/issues/90)
· **Opened:** 2026-06-11
· **Status:** Design / RFC — open for review.  No feature code lands until the model is accepted.
· **Primary repo:** `repos/tools` (the tool surface) — spans server / gateway / worker / cli / ops.
· **Relates to:** [System Pool Design](Umbrella-System-Pool-Design) (#46), [Secrets Wallet](Umbrella-Secrets-Wallet) (#61), [Rust Server Port](Umbrella-Rust-Server-Port) (#49).

> This page IS the RFC.  It is grounded in the code as it exists on
> 2026-06-11 — every "today" claim cites a file + line.  Read the
> [Execution Model](Execution-Model) and [Data Access Boundary](Data-Access-Boundary)
> pages first; the design is constrained by both.

---

## 1. Problem statement

NoETL playbooks can **fetch** from a message source on a bounded cadence
but cannot **subscribe** to one.

The `nats` tool's `js_consume` operation is deliberately a *bounded*
pull-consumer fetch — it asks a named durable consumer for up to `batch`
messages, waits at most `timeout_ms` (capped at 5000ms), and returns
whatever it got (`repos/tools/src/tools/nats.rs:8-20`).  The header
comment states the constraint explicitly:

> The tool deliberately does NOT expose long-lived subscriptions or push
> consumers — those would hold a worker slot indefinitely while waiting
> for an external event, which violates the NoETL execution model.

That constraint is correct and load-bearing.  A worker slot is an atomic
compute block (`agents/rules/execution-model.md`); the pull loop
acquires a semaphore permit per command (`repos/worker/src/worker.rs:234-250`)
and a block "must not hold a worker slot waiting for an external
operation that takes more than a few seconds" (callback/hook rule).

So there is no first-class way for a playbook to say *"subscribe to this
Google Pub/Sub subscription / NATS stream / Kafka topic / inbound
webhook, and run this playbook for every message"*.  Users want exactly
that, plus three hard requirements that a naive "just add a subscribe
tool" design fails:

1. **Push and pull both.** Pull = a runtime actively fetches + acks.
   Push = an endpoint receives messages/webhooks (Pub/Sub push, generic
   webhooks).  Sources span Google Pub/Sub (both modes), NATS, Kafka,
   and must be extensible.
2. **IoT / high-volume isolation.** A source can produce a firehose that
   would overwhelm the shared command stream and starve normal
   playbooks.  This class must run on **dedicated** runtimes — an
   in-cluster KEDA pool AND an out-of-cluster option (Cloud Run) — so it
   never degrades the main server/worker path, while events still flow
   back for traceability.
3. **Same event model everywhere.** Local (CLI), in-cluster, and
   out-of-cluster execution must all emit the same event-sourced
   records, so a listener is debuggable identically regardless of where
   it runs.

## 2. The core tension and how this RFC resolves it

A listener is **inherently long-lived**.  A worker tool is **inherently
atomic**.  These cannot be the same thing.  The mistake to avoid is
bolting a blocking `subscribe()` onto the `Tool` trait
(`repos/tools/src/registry.rs:132-144`) — that reintroduces exactly the
slot-holding the platform forbids.

The resolution is to split "listening" from "processing" and give each a
home that matches its lifetime:

```
        SOURCE                INGRESS (long-lived)            PROCESSING (atomic)
   ┌───────────────┐
   │ Pub/Sub pull  │──┐
   │ NATS stream   │  │   ┌──────────────────────┐      ┌──────────────────────┐
   │ Kafka topic   │──┼──►│  Listener runtime    │ per  │  Normal NoETL         │
   └───────────────┘  │   │  (holds the sub,     │ msg  │  execution:           │
                      │   │   fetches + acks)    │─────►│  POST /api/execute    │
   ┌───────────────┐  │   └──────────────────────┘      │  → command on NATS    │
   │ Pub/Sub push  │  │   ┌──────────────────────┐      │  → worker claims slot │
   │ Webhook POST  │──┴──►│  Gateway push-ingress│─────►│  → tool dispatch      │
   └───────────────┘      │  (auth, verify, map) │ per  │  → call.done event    │
                          └──────────────────────┘ msg  └──────────────────────┘
```

Three reconciliation prongs, each reusing primitives that already exist:

- **Prong A — bounded-drain tool (`tool: subscription`, op `poll`).**
  An *atomic* tool that fetches up to N messages and returns, modelled
  byte-for-byte on `js_consume`.  Driven on a cadence by a scheduled
  system playbook (the same shape as `system/projector` /
  `system/outbox_publisher`, [System Pool Design](Umbrella-System-Pool-Design)).
  Fits the worker slot contract with **zero new runtime**.  Good for
  low/medium-volume pull.  **Ships first.**
- **Prong B — listener runtime (dedicated long-lived host).**  A new
  runtime *role* (like the gateway is a special edge, not a worker) that
  holds the subscription open and turns each message into a normal
  execution via `POST /api/execute`.  Required for high-volume / true
  push-pull where a poll cadence is too coarse.  Runs in-cluster
  (KEDA-scaled dedicated pool) **or** out-of-cluster (Cloud Run).
- **Prong C — gateway push-ingress.**  Webhooks and Pub/Sub *push* land
  on the gateway, which already is the authenticated ingress edge
  (`repos/gateway/src/main.rs:230-288`).  The gateway verifies the
  token/secret, maps the request to an execution, and returns 2xx.  No
  long-lived process at all — the source holds the "subscription," NoETL
  just receives.

In all three, **the message becomes a normal `execution_id`-scoped
playbook run**.  Listening is decoupled from the atomic block model; the
block model is never violated.

## 3. Fit with the current tool / dispatch / event-sourcing model

### 3.1 The bounded-drain tool (Prong A) is a registry tool like any other

Adding it touches the same surfaces every tool kind touches
(`repos/tools/src/tools/mod.rs:56-79`, the 18 existing kinds):

- New `repos/tools/src/tools/subscription.rs` implementing the `Tool`
  trait — `name() -> "subscription"`, async `execute()` returning a
  `ToolResult` with the fetched batch in `data`.
- `registry.register(SubscriptionTool::new())` in `create_default_registry()`.
- Serde config struct parsed from the flattened `ToolConfig.config`
  (`repos/tools/src/registry.rs:13-33`).
- CLI `Tool` enum variant for local parsing
  (`repos/cli/executor/src/playbook.rs:336-390`).
- Observability triad per `agents/rules/observability.md`: a
  `tool.dispatch.subscription` span, a `noetl_subscription_messages_fetched_total{source}`
  counter, `execution_id` on every line.

It is `js_consume` generalised across backends.  The worker dispatch
match (`repos/worker/src/executor/command.rs:205-457`) needs **no
change** — registry lookup is generic.

### 3.2 The listener runtime (Prong B) reuses the worker binary's shape, not its loop

The system worker pool was built by **reusing the existing `noetl/worker`
Rust binary with distinct configuration** — "NOT a new compiled binary"
([System Pool Design](Umbrella-System-Pool-Design), Phase 1).  The
listener runtime follows the same philosophy but inverts the loop: where
the worker *pulls commands and runs blocks*, the listener *pulls source
messages and emits executions*.  It is a thin new run-mode (a `noetl
listen` subcommand / a `noetl-listener` build of the same workspace)
whose body is:

```
loop {
    let batch = source.fetch(batch_size, timeout).await?;   // Pub/Sub / NATS / Kafka client
    for msg in batch {
        // map message → execution request
        POST {server}/api/execute  { path: <target_playbook>,
                                     payload: <msg.body>,
                                     meta: { source, message_id, attributes } }
        source.ack(msg).await?;     // ack only after the server 202s
    }
}
```

Crucially the listener **does not execute playbook logic** and **does
not touch `noetl.*` tables** — it calls the server API
(`agents/rules/data-access-boundary.md`).  It is an ingress producer.
The actual work runs on the normal worker pool (or a dedicated worker
pool, §5) via the standard
`noetl.commands.{segment}.<eid>` path (`repos/server/src/handlers/execute.rs:684-742`).

### 3.3 Gateway push-ingress (Prong C) extends the existing callback edge

The gateway already terminates inbound async callbacks
(`POST /api/internal/callback`, `repos/gateway/src/main.rs:237`) and runs
per-request auth middleware (`repos/gateway/src/auth/middleware.rs:20-114`).
A webhook/push endpoint is the same pattern with a different verifier:

```
POST /ingress/{listener_name}        (gateway, public route, NO session auth)
    → verify per-listener secret      (HMAC signature / bearer / Pub/Sub OIDC JWT)
    → on success: forward to server   POST /api/execute { path, payload, meta }
    → return 2xx (ack) / 401-403 (reject, source retries)
```

The gateway never touches domain data — it authenticates and forwards,
exactly its charter (gateway = gatekeeper only,
[Execution Model](Execution-Model)).

### 3.4 Event-sourcing: the message's life is the execution's event log

Every ingested message produces an `execution_id`
(`repos/server/src/handlers/execute.rs:84-88`, snowflake at the
application boundary per `agents/rules/observability.md` Principle 3) and
a `playbook.started` event.  The source message id + attributes ride in
the event `meta`.  From there it is an ordinary run: `command.issued` →
`command.claimed` → `call.done` → `playbook.completed`
(`repos/server/src/db/models/event.rs:10-53`).  **The event log is the
traceability story** — the same in local, in-cluster, and out-of-cluster
modes, because all three emit the same envelope.  This is what makes the
"events still flow back" requirement (req. 3) fall out for free: an
out-of-cluster Cloud Run listener emits via `POST /api/events` /
`POST /api/execute` over HTTPS, never via a private DB connection.

## 4. Playbook-facing schema (YAML)

Two declaration shapes, because Prong A and Prongs B/C have different
lifetimes:

### 4.1 Bounded-drain tool — a step inside a scheduled playbook (Prong A)

Used inside a normal playbook that the orchestrator runs on a cadence
(the `system/projector` pattern).  This is the **incremental, ships-first**
form.

```yaml
# Pull a bounded batch from a Google Pub/Sub subscription, ack on success.
- step: drain_telemetry
  tool:
    kind: subscription
    source: pubsub                       # pubsub | nats | kafka
    operation: poll                       # bounded fetch — returns immediately
    auth: "pubsub_telemetry"              # credential alias → service-account JSON (no default; no-default-connection.md)
    subscription: "projects/acme/subscriptions/telemetry-pull"
    batch: 100                            # max messages this fetch
    timeout_ms: 4000                      # cap; tool clamps like js_consume
    ack: on_success                       # on_success | auto | manual(return ack ids)
  next:
    - step: process_batch                 # downstream steps fan out over drain_telemetry.messages
```

```yaml
# NATS JetStream durable pull (this is literally today's js_consume, unified under subscription)
- step: drain_orders
  tool:
    kind: subscription
    source: nats
    operation: poll
    auth: "nats_main"
    stream: "ORDERS"
    consumer: "orders-drain"              # durable consumer must already exist
    batch: 50
    timeout_ms: 3000
```

```yaml
# Kafka bounded poll (new client; consumer group commits offset on success)
- step: drain_clicks
  tool:
    kind: subscription
    source: kafka
    operation: poll
    auth: "kafka_events"                  # alias → { brokers, sasl, tls }
    topic: "clickstream"
    group: "noetl-clicks"
    batch: 200
    timeout_ms: 5000
```

### 4.2 Listener resource — a long-lived subscription (Prongs B/C)

A new catalog kind, `kind: Listener`, registered like a playbook but
*activated* by a listener runtime / the gateway rather than dispatched as
a one-shot.  It declares the source, the activation mode, and the
**target playbook** to run per message.

```yaml
# Pull-mode listener on a dedicated runtime (Prong B) — high volume.
apiVersion: noetl.io/v1
kind: Listener
metadata:
  name: iot-sensor-stream
  path: listeners/iot-sensor-stream
spec:
  source: pubsub
  mode: pull                              # runtime fetches + acks continuously
  auth: "pubsub_iot"                      # Secrets Wallet alias
  subscription: "projects/acme/subscriptions/sensors"
  runtime:
    target: dedicated-pool                # dedicated-pool | cloud-run | local
    pool: iot                             # KEDA-scaled dedicated worker/listener pool
    max_in_flight: 1000                   # backpressure: outstanding un-acked messages
    batch: 500
  dispatch:
    playbook: domain/ingest_sensor_reading
    payload_from: message.body            # message.body | message.json | message.attributes
    execution_pool: iot                   # downstream commands route to the iot worker segment
```

```yaml
# Push-mode listener fronted by the gateway (Prong C) — Pub/Sub push.
apiVersion: noetl.io/v1
kind: Listener
metadata:
  name: billing-events
  path: listeners/billing-events
spec:
  source: pubsub
  mode: push
  ingress:
    gateway_path: /ingress/billing-events # gateway exposes this public route
    verify:
      type: pubsub_oidc                   # Google-signed OIDC JWT on the push request
      audience: "https://gw.noetl.acme/ingress/billing-events"
      service_account: "pubsub-push@acme.iam.gserviceaccount.com"
  dispatch:
    playbook: domain/handle_billing_event
    payload_from: message.json
```

```yaml
# Generic inbound webhook (Prong C) — same machinery, HMAC verification.
apiVersion: noetl.io/v1
kind: Listener
metadata:
  name: stripe-webhook
  path: listeners/stripe-webhook
spec:
  source: webhook
  mode: push
  ingress:
    gateway_path: /ingress/stripe
    verify:
      type: hmac_sha256                   # signature over the raw body
      header: "Stripe-Signature"
      secret: "stripe_webhook_secret"     # Secrets Wallet alias — NOT an env var
  dispatch:
    playbook: domain/handle_stripe_event
    payload_from: message.body
```

```yaml
# Kafka high-throughput listener on Cloud Run (Prong B, out-of-cluster).
apiVersion: noetl.io/v1
kind: Listener
metadata:
  name: edge-clickstream
  path: listeners/edge-clickstream
spec:
  source: kafka
  mode: pull
  auth: "kafka_edge"
  topic: "edge.clicks"
  group: "noetl-edge"
  runtime:
    target: cloud-run                     # runs OUTSIDE the main k8s cluster
    server_url: "https://api.noetl.acme"  # how the out-of-cluster listener reaches the control plane
    concurrency: 80                       # Cloud Run per-instance concurrency = backpressure knob
    max_instances: 50
  dispatch:
    playbook: domain/ingest_click
    payload_from: message.json
    execution_pool: shared
```

The `dispatch.execution_pool` field is the seam that keeps a firehose off
the shared command stream (§5): it selects the `noetl.commands.<segment>`
subject the resulting executions publish to.

## 5. Architecture per execution target

### 5.1 In-cluster dedicated pool (KEDA-scaled)

The same KEDA shape the worker pools already use — one `ScaledObject` per
pool, NATS-JetStream consumer-lag trigger
(`repos/ops/ci/manifests/keda/scaledobject-worker-rust-pool.yaml:36-63`).
Two complementary scalers:

- **Listener pool** scales on **source backlog** (Pub/Sub
  `num_undelivered_messages`, Kafka consumer lag, NATS consumer lag) via
  the matching KEDA scaler for that source. min 1 (a pull listener must
  always have ≥1 instance holding the subscription); max sized to source
  partitions / Pub/Sub flow-control.
- **Dedicated worker pool** for the listener's executions scales on the
  `noetl.commands.<pool>` JetStream consumer lag — identical to the
  existing `scaledobject-worker-system-pool.yaml` but a new `iot` segment
  via the same `pool_segment` routing
  (`repos/server/src/handlers/execute.rs:705-709`, today maps
  `system/` → `system`, else `shared`; add `iot`).

**Isolation boundary:** the firehose lands on `noetl.commands.iot.*`,
consumed by `noetl_worker_pool_iot`, scaled independently.  A backlog on
IoT traffic scales the IoT pool, never touching `noetl_worker_pool_shared`.
The shared command stream and shared worker pool are unaffected — this is
the in-cluster answer to req. 2.

### 5.2 Out-of-cluster (Cloud Run)

For IoT scale that should not consume cluster capacity at all, the
listener runtime runs as a Cloud Run service:

- **Pull mode:** a Cloud Run service with `min-instances ≥ 1` holding the
  Pub/Sub/Kafka subscription, fetching + dispatching via HTTPS to the
  control-plane `server_url`.  Scales on Cloud Run's own
  request/CPU/concurrency autoscaler.
- **Push mode:** Cloud Run is the natural push target — Pub/Sub push or a
  webhook hits the Cloud Run URL directly (or via the gateway).  Scales
  0→N on request rate; `--concurrency` is the per-instance backpressure
  knob; `--max-instances` is the ceiling.

**Isolation boundary:** out-of-cluster means the firehose never enters
the cluster network until it is already a well-formed execution request.
The listener authenticates to the control plane with a service-account
bearer token (the same `NOETL_INTERNAL_API_TOKEN` shape the system pool
uses, [System Pool Design](Umbrella-System-Pool-Design) "Auth flow").

**Event flow back for traceability:** the Cloud Run listener emits
`POST /api/execute` (and any direct `POST /api/events` for listener-level
audit — `listener.message.received`, `listener.message.dispatched`,
`listener.message.dropped`) over HTTPS.  It holds **no** DB connection
(`agents/rules/data-access-boundary.md`).  The event log on the control
plane is therefore complete regardless of where the listener ran — a
sensor reading ingested from Cloud Run is indistinguishable in the event
log from one ingested in-cluster.

### 5.3 CLI local mode

Local mode today runs a playbook in-process with no server/NATS and emits
a `RunOutcome` to stdout (`repos/cli/src/playbook_runner.rs:47-378`).  The
executor already has a **pluggable `EventSink`** —
`StdoutEventSink` for CLI, `NatsEventSink` for the worker, same event
shape, different sink (`repos/cli/executor/src/events.rs`).

Extend local mode with a `noetl listen <listener.yaml>` entry point:

- Holds the subscription **in-process** (the same source-client code the
  listener runtime uses).
- For each message, runs the `dispatch.playbook` in-process (reusing the
  local `PlaybookRunner`) — **or** posts to a configured `server_url` if
  the operator wants local-ingress-but-remote-execution.
- Emits **event-sourced records** via the `EventSink`: a
  `StdoutEventSink` (pretty, for dev) or a new `FileEventSink` /
  `JsonlEventSink` that appends one event per line to a local file — so
  the local run produces the same event stream a server run would, just
  to a file instead of `noetl.event`.

This satisfies req. 4: the *same event model* in local, in-cluster, and
out-of-cluster — the only thing that varies is the sink (`stdout` /
`file` / `POST /api/events`).  A developer can run an IoT listener on
their laptop against a real Pub/Sub emulator and get a replayable event
log.

## 6. Gateway auth + secret design (push / webhook)

The gateway is the only component that terminates untrusted inbound
traffic, so push/webhook verification lives there.  It stays a
gatekeeper — verify, then forward; never touch domain data.

**Where secrets live.** Every verification secret (HMAC signing key,
expected bearer token, Pub/Sub audience config) is a **Secrets Wallet**
entry, resolved by alias — never a gateway env var.  The wallet uses
forward-only envelope encryption: a per-record DEK (AES-256-GCM) wrapped
by a KEK from the configured provider (`local` dev / `gcp-kms`)
(`repos/server/src/crypto/envelope.rs`, `repos/server/src/services/{keychain,credential}.rs`).
This is the same discipline the [Execution Model](Execution-Model)
secrets rule mandates: business-logic secrets in the keychain, referenced
by alias, never in worker/gateway env.

**Verification by `verify.type`:**

| `verify.type` | Check the gateway performs | Secret source |
|---|---|---|
| `hmac_sha256` | Recompute HMAC over the raw request body, constant-time compare against the `header` value | Wallet alias (`stripe_webhook_secret`) |
| `bearer` | Constant-time compare `Authorization: Bearer` against expected token (the `secrets.compare_digest` shape the server already uses for `/api/internal/*`) | Wallet alias |
| `pubsub_oidc` | Validate the Google-signed OIDC JWT: signature against Google's JWKS, `aud` == configured audience, `email` == configured push service account | Config (audience + SA) in the Listener spec; Google JWKS public |
| `none` | Reject — push ingress always verifies | — |

**Flow** (extends `repos/gateway/src/main.rs:230-288` public routes):

```
POST /ingress/{listener}  (no session auth — a source, not a user)
  1. look up the Listener spec by gateway_path
  2. resolve verify secret from the Wallet (alias → decrypted value)
  3. verify per the table above
       fail → 401/403, log listener.message.rejected, source retries
  4. success → POST {server}/api/execute
       { path: dispatch.playbook, payload: <mapped>, meta: {source, message_id, ...} }
  5. return 2xx so the source acks
```

Observability triad: span `gateway.ingress.{listener}`, counters
`noetl_ingress_received_total{listener}` /
`noetl_ingress_rejected_total{listener,reason}`, `execution_id` on the
forward (`agents/rules/observability.md`).

## 7. Scaling + backpressure

| Mode | Scale signal | Backpressure mechanism |
|---|---|---|
| **Bounded-drain tool (A)** | Orchestrator cadence (how often the scheduled drain playbook runs) + `batch` | The drain is bounded by construction — it never fetches more than `batch`; if downstream is slow, the next drain simply runs against a deeper backlog. No unbounded buffer. |
| **In-cluster listener pool (B)** | KEDA on **source backlog** (Pub/Sub undelivered / Kafka lag / NATS lag) | `max_in_flight` caps outstanding un-acked messages; the listener stops fetching when the cap is hit (Pub/Sub flow control / Kafka `max.poll.records` / NATS pull batch). Slow downstream → un-acked messages → source redelivers later, no data loss. |
| **In-cluster execution pool (B)** | KEDA on `noetl.commands.iot` JetStream consumer lag | The dedicated pool absorbs the firehose independently of `shared`. If executions back up, the `iot` pool scales to its max; the shared pool is untouched. |
| **Cloud Run listener (B)** | Cloud Run autoscaler (request rate / CPU / concurrency) | `--concurrency` bounds per-instance in-flight; `--max-instances` bounds total. Push: Pub/Sub/webhook retry on non-2xx is the natural backpressure. Pull: the fetch loop respects the same `max_in_flight` cap. |
| **Gateway push-ingress (C)** | Source's own push rate; gateway scales as a normal stateless deployment | Reject with 429/503 when the downstream `/api/execute` is saturated → source backs off + retries. The gateway holds no queue; it is a verify-and-forward hop. |
| **CLI local (B/local)** | n/a (single process) | In-process `max_in_flight` cap; the loop blocks fetching when the cap is reached. |

The unifying principle: **NoETL never buffers an unbounded firehose
in-process.**  Un-acked messages stay in the source (Pub/Sub / Kafka /
JetStream), which is the durable buffer built for exactly this.  Every
mode's backpressure is "stop acking / stop fetching / return non-2xx" so
the source redelivers — at-least-once delivery, idempotency handled by
the playbook keying on `message_id` (carried in event `meta`).

## 8. Open questions / risks

1. **Listener runtime: new subcommand of `noetl/worker` or new binary?**
   The system pool reused the worker binary with config.  A listener's
   loop is different enough (it produces executions, doesn't consume
   commands) that a `noetl-listener` run-mode in the same workspace is
   probably cleaner than overloading the worker.  **Recommendation:** new
   run-mode in the worker workspace, shared client + source crates.
   Decide at Phase 2.
2. **Exactly-once vs at-least-once.**  All three sources are
   at-least-once. The RFC assumes idempotent playbooks keyed on
   `message_id`. Do we offer a server-side dedup window (a
   `noetl.ingest_dedup(message_id, listener, seen_at)` table behind an
   `/api/internal/ingest` endpoint) as an opt-in?  Adds a DB write per
   message — costly at IoT scale. **Lean:** no platform dedup in v1;
   document the idempotency contract.
3. **Source-client dependency weight.**  Pub/Sub + Kafka + NATS Rust
   clients are heavy. Feature-gate per source so a build only pulls the
   clients it uses (mirrors `rust-analyzer.md` feature-flag discipline).
4. **Pub/Sub push needs a public, TLS-terminated, OIDC-verifying
   endpoint.**  In-cluster that's an Ingress in front of the gateway;
   Cloud Run gives it for free. Document the GKE Ingress + cert
   requirement in `repos/ops`.
5. **`/api/execute` per message at IoT scale.**  One HTTP execute per
   message may itself overwhelm the server. Options: (a) a batch execute
   endpoint `POST /api/execute/batch`; (b) the listener publishes
   directly to a NATS ingress subject the server projects. **Lean:** add
   `POST /api/execute/batch` in Phase 3 once volume is real; start with
   per-message.
6. **Catalog `kind: Listener` vs a `trigger:` block on a playbook.**
   Modelling listeners as a distinct catalog kind keeps activation logic
   out of the orchestrator. Alternative: a `trigger:` block on a normal
   playbook. **Lean:** distinct `kind: Listener` — cleaner separation,
   matches the "ephemeral blueprint" framing.
7. **Ack-after-dispatch vs ack-after-completion.**  Acking when the
   server 202s (dispatch) means a downstream crash loses the message's
   *processing* but the event log records receipt. Acking after
   `playbook.completed` holds the message far longer and needs a callback
   join. **Lean:** ack-after-dispatch (at-least-once + idempotent
   playbook); offer ack-after-completion as an opt-in for low-volume
   critical streams.
8. **Security of `/ingress/*`.**  Public unauthenticated-by-session
   routes are an attack surface. Mandatory per-listener verification
   (no `verify: none`), strict body-size limits, and per-listener rate
   limits on the gateway. Threat-model this before Phase 4.

## 9. Phased implementation plan

Each phase is independently shippable and kind-validated
(`agents/rules/deployment-validation.md`) before the next.

| Phase | Deliverable | Repos | Depends on |
|---|---|---|---|
| **1** | **Bounded-drain `subscription` tool (Prong A).** `tool: kind: subscription, operation: poll` for `nats` (wrap existing `js_consume`), `pubsub` pull, `kafka` poll. Atomic, registry tool, feature-gated source clients. A scheduled-drain example playbook. | `tools` (primary), `cli` (enum), `worker` (dep bump), `ops` (example) | — (reuses worker model) |
| **2** | **Listener runtime + `kind: Listener` (Prong B, in-cluster pull).** New run-mode; `kind: Listener` catalog entry; `/api/execute` per message; `iot` pool segment in server routing + a dedicated KEDA pool. | `worker` (run-mode), `server` (routing + catalog kind), `ops` (pool + KEDA), `cli` (parse) | Phase 1; #46 routing |
| **3** | **Gateway push-ingress (Prong C).** `/ingress/{listener}` routes; `hmac_sha256` / `bearer` / `pubsub_oidc` verifiers; Wallet-alias secret resolution; listener audit events. Pub/Sub push + generic webhook. | `gateway` (primary), `server` (catalog lookup), `ops` (Ingress + cert), `tools` (none) | Phase 2; #61 Wallet |
| **4** | **Out-of-cluster Cloud Run target.** Container + Cloud Run deploy recipe for the listener run-mode; service-account bearer auth to the control plane; HTTPS event flow-back. | `ops` (primary), `worker` (run-mode parity), `docs` | Phase 2 |
| **5** | **CLI local `noetl listen` + `FileEventSink`.** In-process listener; event-sourced JSONL output; Pub/Sub-emulator dev recipe. | `cli` (primary), `tools` (source clients shared) | Phase 1 |
| **6** | **Scale hardening (optional, volume-driven).** `POST /api/execute/batch`; opt-in server-side dedup; per-listener rate limits. | `server`, `gateway` | Phases 2–3; real volume data |

**Phase 1 is the minimum cut** — it delivers real value (unified
bounded subscription fetch across Pub/Sub/NATS/Kafka) using only the
existing worker/dispatch/event model, no new runtime, no new gateway
surface. It validates the YAML schema and the source-client abstraction
that every later phase reuses.

When each phase is dispatched, open per-submodule sub-issues per
[issue-tracking.md](Issue-Tracking) Tier 2 (e.g.
`noetl/tools#NN — Round 01 (Phase 1: subscription drain tool)`), each
linking up to #90; the umbrella closes after Phase 5 (Phase 6 is
volume-gated and may spin into its own umbrella).

## 10. Recent activity

| Date | Event |
|---|---|
| **2026-06-11** | RFC drafted + filed as [#90](https://github.com/noetl/ai-meta/issues/90); board 3 (Todo); this wiki page created. No code. |

## 11. Next concrete steps

1. **Review the three-prong model** (§2) — accept or revise the
   listener-runtime / bounded-drain / gateway-ingress split.
2. **Confirm Phase 1 scope** — the `subscription` drain tool unifying
   `js_consume` + Pub/Sub-pull + Kafka-poll. Open `noetl/tools#NN` when
   dispatched.
3. **Decide open questions 1, 6, 7** (runtime packaging, catalog kind,
   ack timing) before Phase 2 — they shape the schema.
4. **Consider a `agents/rules/streaming-isolation.md`** rule if the
   dedicated-pool + out-of-cluster boundary is accepted as durable
   convention (parallels `data-access-boundary.md`).

## 12. Related

- [Execution Model](Execution-Model) — the atomic-block + callback rules this RFC is constrained by.
- [Data Access Boundary](Data-Access-Boundary) — why out-of-cluster listeners call the API, never the DB.
- [System Pool Design](Umbrella-System-Pool-Design) (#46) — the dedicated-pool + bearer-token-auth primitives reused here.
- [Secrets Wallet](Umbrella-Secrets-Wallet) (#61) — where push/webhook verification secrets live.
- [Rust Server Port](Umbrella-Rust-Server-Port) (#49) — owns any new `/api/internal/*` ingest endpoints.
- `repos/tools/src/tools/nats.rs:8-20` — the bounded-`js_consume`-not-subscriptions anchor this RFC builds on.
