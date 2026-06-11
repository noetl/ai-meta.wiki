# Umbrella — Subscription / Listener Tool (RFC)

**ai-task:** [noetl/ai-meta#90](https://github.com/noetl/ai-meta/issues/90)
· **Opened:** 2026-06-11
· **Revised:** 2026-06-11 (v2 — `kind: Subscription` first-class type + store-and-forward spool layer)
· **Status:** Design / RFC — open for review.  No feature code lands until the model is accepted.
· **Primary repo:** `repos/tools` (the tool surface) — spans server / gateway / worker / cli / ops.
· **Relates to:** [System Pool Design](Umbrella-System-Pool-Design) (#46), [Secrets Wallet](Umbrella-Secrets-Wallet) (#61), [Rust Server Port](Umbrella-Rust-Server-Port) (#49).

> This page IS the RFC.  It is grounded in the code as it exists on
> 2026-06-11 — every "today" claim cites a file + line.  Read the
> [Execution Model](Execution-Model) and [Data Access Boundary](Data-Access-Boundary)
> pages first; the design is constrained by both.
>
> **v2 delta (2026-06-11):** two refinements from review — (1) a
> first-class catalog type **`kind: Subscription`** that completely
> isolates this workload class (own type, runtime, command segment,
> lifecycle, scaling) instead of a `trigger:` block on an ordinary
> playbook; (2) a configurable **store-and-forward spool** layer so a
> subscription can buffer incoming data when a downstream dependency is
> down and replay it in order on recovery.  See §2, §4.1, §7.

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
that, plus five hard requirements that a naive "just add a subscribe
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
4. **Complete workload isolation as a first-class type** *(v2)*. This
   class is operationally and schematically different enough from
   request-driven playbooks that it deserves its own catalog **type**,
   not a flag on the ordinary playbook kind — its own validation,
   lifecycle, runtime, command segment, and scaling. See §2.1.
5. **Resilience / store-and-forward** *(v2)*. When a downstream the
   subscription depends on (target storage, a database, a Pub/Sub/Kafka
   topic it produces to) is unavailable, the workload must be able to
   **accumulate incoming data in a fallback buffer** (object store, or
   local disk in CLI mode) and **replay it in order** when the
   dependency recovers — all configurable. See §7.

## 2. The core model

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
   │ Kafka topic   │──┼──►│  Subscription runtime│ per  │  Normal NoETL         │
   └───────────────┘  │   │  (holds the sub,     │ msg  │  execution on a       │
                      │   │   fetches + acks,    │─────►│  DEDICATED pool:      │
   ┌───────────────┐  │   │   spools on outage)  │      │  POST /api/execute    │
   │ Pub/Sub push  │  │   └──────────────────────┘      │  → noetl.commands.    │
   │ Webhook POST  │──┴──►┌──────────────────────┐      │      subscription.*   │
   └───────────────┘      │  Gateway push-ingress│─────►│  → dedicated worker   │
                          │  (auth, verify, map) │ per  │  → tool dispatch      │
                          └──────────────────────┘ msg  │  → call.done event    │
                                                        └──────────────────────┘
                              ▲ spool on downstream-down │
                              │                          ▼
                          ┌────────────────────────────────────┐
                          │  Store-and-forward spool (§7)       │
                          │  object store / local disk;         │
                          │  noetl://spool/... refs; ordered     │
                          │  replay on recovery; event-logged   │
                          └────────────────────────────────────┘
```

### 2.1 `kind: Subscription` — a first-class catalog type *(v2, recommended)*

This RFC's recommended model is a **dedicated catalog entry type**,
`kind: Subscription`, registered alongside the ordinary `kind: Playbook`.
This is the answer to open question #6 (was: distinct kind vs a
`trigger:` block) — **distinct kind wins**, because the two workload
classes differ on every axis that matters:

| Axis | `kind: Playbook` (request-driven) | `kind: Subscription` (source-driven) |
|---|---|---|
| **Trigger** | `POST /api/execute` from a user / gateway / parent | A source: it activates and runs until deactivated |
| **Lifetime** | Ephemeral — one DAG run, then gone | Long-lived — a registered, activatable resource |
| **Scheduler** | Orchestrated as a DAG of steps | *Activated* on a runtime; per-message it dispatches an ordinary run |
| **Runtime** | Shared worker pool (`noetl.commands.shared`) | **Dedicated** pool + command segment (`noetl.commands.subscription` / a per-subscription segment) |
| **Scaling** | KEDA on shared-command lag | KEDA on **source backlog** (Pub/Sub undelivered / Kafka lag) + a dedicated execution pool |
| **Lifecycle ops** | execute / cancel | register → **activate** → pause / resume → **drain** → deactivate |
| **Validation** | step/tool DAG schema | source + mode + dispatch + spool schema (no `workflow:` DAG required) |
| **RBAC** | per-execution | activation is a privileged op (it opens a long-lived ingress) |

Modelling it as a flag on an ordinary playbook would entangle this
lifecycle into the step orchestrator, force subscription concerns through
the DAG validator, and put the firehose on the shared command stream by
default. A distinct type keeps the isolation **schematic** (different
catalog kind, different validation) *and* **operational** (different
runtime, pool, segment, scaler) — exactly requirement 4.

A `kind: Subscription` entry lives in the catalog
(`noetl.catalog`) like any other, but the control plane treats it
differently: it is never dispatched as a one-shot DAG. Instead a
**subscription runtime** *activates* it (pull/continuous) or the
**gateway** *registers its ingress route* (push). The three prongs below
are the **activation modes** of one `kind: Subscription` type.

### 2.2 Three activation modes (prongs), each reusing existing primitives

- **Mode A — bounded-drain (scheduled).** `mode: pull`,
  `activation: scheduled`. The subscription's fetch runs as an *atomic*
  bounded drain — a registry tool (`tool: subscription`, op `poll`)
  modelled byte-for-byte on `js_consume` — driven on a cadence by the
  orchestrator (the `system/projector` pattern,
  [System Pool Design](Umbrella-System-Pool-Design)). Fits the worker
  slot contract with **zero new runtime**. Good for low/medium-volume
  pull. **Ships first** (Phase 1); it is the incremental on-ramp that
  later modes reuse.
- **Mode B — continuous (dedicated runtime).** `mode: pull`,
  `activation: continuous`. A long-lived **subscription runtime** (a new
  run-mode of the worker workspace, like the system pool reused the
  worker binary) holds the subscription open and turns each message into
  a normal `POST /api/execute`. Runs on an in-cluster KEDA-scaled
  **dedicated pool** *or* out-of-cluster on **Cloud Run**. For high
  volume / true streaming where a poll cadence is too coarse.
- **Mode C — push (gateway-fronted).** `mode: push`. Webhooks and
  Pub/Sub *push* land on the gateway, which already is the authenticated
  ingress edge (`repos/gateway/src/main.rs:230-288`). The gateway
  verifies the token/secret, maps the request to an execution, returns
  2xx. No long-lived process — the source holds the "subscription," NoETL
  receives.

In all three, **the message becomes a normal `execution_id`-scoped run on
the subscription's dedicated pool**. Listening is decoupled from the
atomic block model; the block model is never violated.

## 3. Fit with the current tool / dispatch / event-sourcing model

### 3.1 The bounded-drain tool (Mode A) is a registry tool like any other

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

It is `js_consume` generalised across backends. The worker dispatch match
(`repos/worker/src/executor/command.rs:205-457`) needs **no change** —
registry lookup is generic.

### 3.2 The subscription runtime (Mode B) reuses the worker binary's shape, not its loop

The system worker pool was built by **reusing the existing `noetl/worker`
Rust binary with distinct configuration** — "NOT a new compiled binary"
([System Pool Design](Umbrella-System-Pool-Design), Phase 1). The
subscription runtime follows the same philosophy but inverts the loop:
where the worker *pulls commands and runs blocks*, the runtime *pulls
source messages and emits executions*. It is a thin new run-mode (a
`noetl subscribe` / `noetl-subscription` build of the same workspace)
whose body is:

```
loop {
    let batch = source.fetch(batch_size, timeout).await?;   // Pub/Sub / NATS / Kafka client
    for msg in batch {
        match dispatch(msg) {                               // POST /api/execute (dedicated pool)
            Ok(_)            => source.ack(msg).await?,      // ack only after server 202s
            Err(downstream)  => spool_or_stop(msg, downstream).await?,   // §7
        }
    }
}
```

Crucially the runtime **does not execute playbook logic** and **does not
touch `noetl.*` tables** — it calls the server API
(`agents/rules/data-access-boundary.md`). It is an ingress producer. The
actual work runs on the subscription's **dedicated** pool via
`noetl.commands.subscription.<eid>` (extending the `pool_segment` routing
at `repos/server/src/handlers/execute.rs:705-709`, which today maps
`system/` → `system`, else `shared`).

### 3.3 Gateway push-ingress (Mode C) extends the existing callback edge

The gateway already terminates inbound async callbacks
(`POST /api/internal/callback`, `repos/gateway/src/main.rs:237`) and runs
per-request auth middleware (`repos/gateway/src/auth/middleware.rs:20-114`).
A webhook/push endpoint is the same pattern with a different verifier
(§6). The gateway never touches domain data — it authenticates and
forwards, exactly its charter (gateway = gatekeeper only,
[Execution Model](Execution-Model)).

### 3.4 Event-sourcing: the message's life is the execution's event log

Every ingested message produces an `execution_id`
(`repos/server/src/handlers/execute.rs:84-88`, snowflake at the
application boundary per `agents/rules/observability.md` Principle 3) and
a `playbook.started` event. The source message id + attributes ride in
the event `meta`. From there it is an ordinary run: `command.issued` →
`command.claimed` → `call.done` → `playbook.completed`
(`repos/server/src/db/models/event.rs:10-53`). Subscription lifecycle and
spool operations get their own event types (§4.2, §7.4). **The event log
is the traceability story** — the same in local, in-cluster, and
out-of-cluster modes, because all three emit the same envelope. An
out-of-cluster Cloud Run runtime emits via `POST /api/events` /
`POST /api/execute` over HTTPS, never via a private DB connection.

## 4. Catalog + playbook-facing schema (YAML)

### 4.1 `kind: Subscription` — the recommended shape

One catalog type carries all three activation modes. The `dispatch`
block names the ordinary playbook to run per message (or an inline
`workflow:` for trivial cases). `runtime`, `pool`, `spool`, and `scaling`
are the isolation + resilience knobs.

```yaml
# Continuous pull on a dedicated in-cluster pool (Mode B) — IoT scale.
apiVersion: noetl.io/v1
kind: Subscription
metadata:
  name: iot-sensor-stream
  path: subscriptions/iot-sensor-stream
spec:
  source: pubsub                          # pubsub | nats | kafka | webhook
  mode: pull
  activation: continuous                  # continuous (Mode B) | scheduled (Mode A)
  auth: "pubsub_iot"                       # Secrets Wallet alias — no default (no-default-connection.md)
  subscription: "projects/acme/subscriptions/sensors"

  runtime:
    target: dedicated-pool                # dedicated-pool | cloud-run | local
    pool: iot                             # dedicated runtime pool name
    batch: 500
    max_in_flight: 1000                   # outstanding un-acked / un-spooled cap (backpressure)

  dispatch:
    playbook: domain/ingest_sensor_reading
    payload_from: message.json            # message.body | message.json | message.attributes
    execution_pool: iot                   # downstream commands → noetl.commands.iot.<eid>

  spool:                                  # §7 — store-and-forward (all fields optional; default off)
    mode: hybrid                          # off | buffer_and_ack | hybrid
    backend: gcs                          # gcs | s3 | nats_object | local_disk
    bucket: "gs://acme-noetl-spool/iot"
    auth: "gcs_spool"                     # Wallet alias for the bucket
    circuit:
      trip_after: 5                       # consecutive downstream failures → open
      probe_after_ms: 30000               # half-open probe interval
    ordering: per_key                     # global | per_key | none
    ordering_key: "device_id"             # for per_key lanes
    retention:
      max_age_hours: 72
      max_bytes: "50Gi"
      on_full: stop_acking                # stop_acking | drop_to_dlq | alert_only
    drain:
      on_recovery: ordered_then_live      # ordered_then_live | interleave
      rate_per_sec: 200
      max_replay_attempts: 10             # exceed → dead-letter the item

  scaling:
    keda:
      trigger: pubsub                     # source-backlog scaler
      min: 1                              # a pull subscription always holds ≥1 runtime
      max: 20
      lag_threshold: 500
```

```yaml
# Scheduled bounded drain (Mode A) — ships first, no new runtime.
apiVersion: noetl.io/v1
kind: Subscription
metadata:
  name: orders-drain
  path: subscriptions/orders-drain
spec:
  source: nats
  mode: pull
  activation: scheduled                   # orchestrator drives a bounded fetch on cadence
  cadence: "*/1 * * * *"                  # or KEDA on consumer lag
  auth: "nats_main"
  stream: "ORDERS"
  consumer: "orders-drain"                # durable consumer must already exist
  runtime:
    target: dedicated-pool
    pool: subscription
    batch: 50
    timeout_ms: 3000
  dispatch:
    playbook: domain/process_order
    payload_from: message.json
  # spool omitted → defaults to off; a scheduled drain naturally
  # stop-acks (the source holds the backlog) — see §7.5.
```

```yaml
# Push: Pub/Sub push fronted by the gateway (Mode C).
apiVersion: noetl.io/v1
kind: Subscription
metadata:
  name: billing-events
  path: subscriptions/billing-events
spec:
  source: pubsub
  mode: push
  ingress:
    gateway_path: /ingress/billing-events
    verify:
      type: pubsub_oidc                   # Google-signed OIDC JWT on the push request
      audience: "https://gw.noetl.acme/ingress/billing-events"
      service_account: "pubsub-push@acme.iam.gserviceaccount.com"
  dispatch:
    playbook: domain/handle_billing_event
    payload_from: message.json
    execution_pool: subscription
  spool:
    mode: buffer_and_ack                  # push/webhook can't redeliver → buffer is the durability tier
    backend: gcs
    bucket: "gs://acme-noetl-spool/billing"
    auth: "gcs_spool"
```

```yaml
# Push: generic inbound webhook (Mode C), HMAC-verified.
apiVersion: noetl.io/v1
kind: Subscription
metadata:
  name: stripe-webhook
  path: subscriptions/stripe-webhook
spec:
  source: webhook
  mode: push
  ingress:
    gateway_path: /ingress/stripe
    verify:
      type: hmac_sha256                   # signature over the raw body
      header: "Stripe-Signature"
      secret: "stripe_webhook_secret"     # Wallet alias — NOT an env var
  dispatch:
    playbook: domain/handle_stripe_event
    payload_from: message.body
  spool:
    mode: buffer_and_ack
    backend: gcs
    bucket: "gs://acme-noetl-spool/stripe"
    auth: "gcs_spool"
```

```yaml
# Kafka continuous pull on Cloud Run (Mode B, out-of-cluster).
apiVersion: noetl.io/v1
kind: Subscription
metadata:
  name: edge-clickstream
  path: subscriptions/edge-clickstream
spec:
  source: kafka
  mode: pull
  activation: continuous
  auth: "kafka_edge"
  topic: "edge.clicks"
  group: "noetl-edge"
  runtime:
    target: cloud-run                     # runs OUTSIDE the main k8s cluster
    server_url: "https://api.noetl.acme"  # how the out-of-cluster runtime reaches the control plane
    concurrency: 80                       # Cloud Run per-instance concurrency = backpressure knob
    max_instances: 50
  dispatch:
    playbook: domain/ingest_click
    payload_from: message.json
    execution_pool: shared
  spool:
    mode: hybrid
    backend: gcs                          # Cloud Run reaches GCS directly (external system, keychain-auth)
    bucket: "gs://acme-noetl-spool/clicks"
    auth: "gcs_spool"
```

### 4.2 The bounded-drain `tool: subscription` (Mode A internals)

`activation: scheduled` compiles to a normal playbook step using a new
atomic tool kind — the unit Phase 1 ships. It is also usable standalone
inside any ordinary playbook for ad-hoc bounded fetches:

```yaml
- step: drain_telemetry
  tool:
    kind: subscription
    source: pubsub
    operation: poll                       # bounded fetch — returns immediately
    auth: "pubsub_telemetry"
    subscription: "projects/acme/subscriptions/telemetry-pull"
    batch: 100
    timeout_ms: 4000
    ack: on_success                       # on_success | auto | manual(return ack ids)
  next:
    - step: process_batch                 # downstream steps fan out over drain_telemetry.messages
```

### 4.3 Subscription lifecycle events

Activation is a state machine, recorded in the event log so the operator
can replay "when did this subscription go down / drain / pause":
`subscription.registered`, `subscription.activated`,
`subscription.paused`, `subscription.resumed`,
`subscription.draining`, `subscription.deactivated`. These are new
`event_type` values alongside the existing taxonomy
(`repos/server/src/db/models/event.rs:10-53`).

## 5. Architecture per execution target

### 5.1 In-cluster dedicated pool (KEDA-scaled)

The same KEDA shape the worker pools already use — one `ScaledObject` per
pool, NATS-JetStream consumer-lag trigger
(`repos/ops/ci/manifests/keda/scaledobject-worker-rust-pool.yaml:36-63`).
Two complementary scalers:

- **Subscription runtime pool** scales on **source backlog** (Pub/Sub
  `num_undelivered_messages`, Kafka consumer lag, NATS consumer lag) via
  the matching KEDA scaler for that source. min 1 (a pull runtime must
  always have ≥1 instance holding the subscription); max sized to source
  partitions / Pub/Sub flow-control.
- **Dedicated execution pool** for the subscription's runs scales on the
  `noetl.commands.<pool>` JetStream consumer lag — identical to the
  existing `scaledobject-worker-system-pool.yaml` but a new `iot` /
  `subscription` segment via the same `pool_segment` routing.

**Isolation boundary:** the firehose lands on `noetl.commands.iot.*`,
consumed by `noetl_worker_pool_iot`, scaled independently. A backlog on
IoT traffic scales the IoT pool, never touching `noetl_worker_pool_shared`.
The shared command stream and shared worker pool are unaffected — this is
the in-cluster answer to requirements 2 + 4.

### 5.2 Out-of-cluster (Cloud Run)

For IoT scale that should not consume cluster capacity at all, the
runtime runs as a Cloud Run service:

- **Pull mode:** Cloud Run service with `min-instances ≥ 1` holding the
  Pub/Sub/Kafka subscription, fetching + dispatching via HTTPS to the
  control-plane `server_url`. Scales on Cloud Run's own
  request/CPU/concurrency autoscaler.
- **Push mode:** Cloud Run is the natural push target — Pub/Sub push or a
  webhook hits the Cloud Run URL directly (or via the gateway). Scales
  0→N on request rate; `--concurrency` is per-instance backpressure;
  `--max-instances` is the ceiling.

**Isolation boundary:** out-of-cluster means the firehose never enters
the cluster network until it is already a well-formed execution request.
The runtime authenticates to the control plane with a service-account
bearer token (the `NOETL_INTERNAL_API_TOKEN` shape the system pool uses,
[System Pool Design](Umbrella-System-Pool-Design) "Auth flow").

**Event flow back:** the Cloud Run runtime emits `POST /api/execute`
(plus subscription/spool audit events via `POST /api/events`) over HTTPS.
It holds **no** DB connection (`agents/rules/data-access-boundary.md`).
The event log on the control plane is complete regardless of where the
runtime ran.

### 5.3 CLI local mode

Local mode today runs a playbook in-process with no server/NATS and emits
a `RunOutcome` to stdout (`repos/cli/src/playbook_runner.rs:47-378`). The
executor already has a **pluggable `EventSink`** — `StdoutEventSink` for
CLI, `NatsEventSink` for the worker, same event shape, different sink
(`repos/cli/executor/src/events.rs`).

Extend local mode with `noetl subscribe <subscription.yaml>`:

- Holds the subscription **in-process** (the same source-client code the
  runtime uses).
- For each message runs the `dispatch.playbook` in-process (reusing the
  local `PlaybookRunner`), or posts to a configured `server_url`.
- Emits **event-sourced records** via the `EventSink`: a
  `StdoutEventSink` (pretty, dev) or a new `FileEventSink` that appends
  one event per line to a local file — same stream a server run produces,
  just to a file instead of `noetl.event`.
- **Spool backend = `local_disk`** (§7.6): the same store-and-forward
  layer, writing spooled messages to a local directory instead of an
  object store.

This satisfies requirement 3: the *same event model* in local,
in-cluster, and out-of-cluster — only the sink (`stdout` / `file` /
`POST /api/events`) and the spool backend (`local_disk` / `gcs`) vary.

## 6. Gateway auth + secret design (push / webhook)

The gateway is the only component that terminates untrusted inbound
traffic, so push/webhook verification lives there. It stays a gatekeeper
— verify, then forward; never touch domain data.

**Where secrets live.** Every verification secret (HMAC signing key,
expected bearer token, Pub/Sub audience config) is a **Secrets Wallet**
entry, resolved by alias — never a gateway env var. The wallet uses
forward-only envelope encryption: a per-record DEK (AES-256-GCM) wrapped
by a KEK from the configured provider (`local` dev / `gcp-kms`)
(`repos/server/src/crypto/envelope.rs`, `repos/server/src/services/{keychain,credential}.rs`).

| `verify.type` | Check the gateway performs | Secret source |
|---|---|---|
| `hmac_sha256` | Recompute HMAC over the raw body, constant-time compare against the `header` value | Wallet alias |
| `bearer` | Constant-time compare `Authorization: Bearer` against expected token (`secrets.compare_digest` shape the server already uses for `/api/internal/*`) | Wallet alias |
| `pubsub_oidc` | Validate the Google-signed OIDC JWT: signature vs Google JWKS, `aud` == configured audience, `email` == configured push SA | Config in the Subscription spec; Google JWKS public |
| `none` | Reject — push ingress always verifies | — |

**Flow** (extends `repos/gateway/src/main.rs:230-288` public routes):

```
POST /ingress/{subscription}  (no session auth — a source, not a user)
  1. look up the Subscription spec by gateway_path
  2. resolve verify secret from the Wallet (alias → decrypted value)
  3. verify per the table above
       fail → 401/403, log subscription.message.rejected, source retries
  4. success → POST {server}/api/execute  (or spool, if downstream circuit open — §7)
  5. return 2xx so the source acks
```

Observability triad: span `gateway.ingress.{subscription}`, counters
`noetl_ingress_received_total{subscription}` /
`noetl_ingress_rejected_total{subscription,reason}`, `execution_id` on the
forward.

## 7. Resilience — store-and-forward spool *(v2)*

The default backpressure model (§8) is **stop-acking → source
redelivers**: cheapest and most durable, because the source (Pub/Sub /
Kafka / JetStream) is the durable buffer. But it has two gaps:

1. **Bounded source retention.** A multi-hour downstream outage can
   exceed Pub/Sub's redelivery window or a short-retention Kafka topic —
   data is lost to the source's own GC.
2. **Push/webhooks don't redeliver reliably.** A generic webhook that
   gets a non-2xx may retry a few times then give up. Stop-acking has
   nothing to stop — the data is gone.

The **spool** is a configurable store-and-forward layer that closes both
gaps: when a downstream the subscription depends on is unavailable,
accumulate incoming messages in a durable fallback buffer and replay them
in order on recovery.

### 7.1 What "downstream" means + circuit-breaker trip

"Downstream" = whatever the `dispatch.playbook` ultimately depends on to
make progress: a target object store / DB it writes to, or a Pub/Sub /
Kafka topic it produces to. Detection is a **circuit breaker** keyed per
downstream dependency:

- The runtime watches dispatch outcomes. A run that fails with a
  downstream-unavailable signal (connection refused / timeout / 5xx /
  `call.error` whose tool error is classified retryable —
  `repos/worker/src/executor/command.rs` already classifies terminal vs
  retryable) increments the breaker.
- `circuit.trip_after` consecutive failures **open** the circuit → the
  subscription transitions to `spooling`: new messages go straight to the
  spool instead of attempting the failing downstream.
- After `circuit.probe_after_ms` the breaker goes **half-open** — one
  probe dispatch. Success → **closed** → drain (§7.3). Failure → re-open.

Circuit state is persisted (NATS KV in-cluster, a small server endpoint
or KV for Cloud Run, a local file in CLI) so it survives a runtime
restart mid-outage.

### 7.2 Buffer-and-ack vs stop-acking — the durability tradeoff (configurable)

This is the crux, exposed as `spool.mode`:

| `spool.mode` | Behaviour when downstream is down | Durability owner | Cost | Use when |
|---|---|---|---|---|
| `off` (default) | **Stop-acking.** Don't ack; let the source redeliver later. | The source | None | Pull sources with generous retention; short blips |
| `buffer_and_ack` | Write the message to the spool backend, **then ack** the source. | The spool backend (e.g. GCS 11-nines) | 1 object write / msg | Push/webhooks (can't redeliver); long outages; short-retention sources |
| `hybrid` | Stop-acking first (absorb short blips on the source); escalate to buffer-and-ack only when the source nears its redelivery/retention limit, or always-buffer for push sources. | Source, then spool | Writes only during sustained outage | The general recommendation for pull at scale |

The tradeoff is explicit: `buffer_and_ack` survives arbitrarily long
outages and non-redelivering sources, but moves durability from the
battle-tested source to the spool backend (and adds a write per message).
`off` is free and leans on the source. `hybrid` gets the best of both.

### 7.3 Spool backend, ordering, retention, drain

**Backend (configurable).** Reuses existing object-store primitives — no
new storage subsystem:

- `gcs` / `s3`: the spool object is written via the tenant's bucket
  credential (an **external system** → keychain-resolved, direct access
  allowed, `agents/rules/data-access-boundary.md`). Mirrors how the
  `artifact` / `result_fetch` tools and the Result Store stage payloads
  under `noetl://` refs (`repos/server/src/services/result_store.rs`,
  `repos/tools/src/tools/artifact.rs`).
- `nats_object`: the NATS Object Store ops already in the `nats` tool
  (`object_put` / `object_get` / `object_list`,
  `repos/tools/src/tools/nats.rs`) — good for in-cluster, no extra cloud
  dependency.
- `local_disk`: a directory, for CLI mode.

Each spooled item is one object with metadata: `{ subscription, source,
message_id, recv_seq (snowflake), sha256, ordering_key, attempts }`. The
payload is the raw message body; the metadata + a `noetl://spool/...` ref
go in the event log (§7.4) — the same payload-ref split the Result Store
already uses (payload in object store, ref + SHA-256 in the event).

**Ordering on replay.** `spool.ordering`:
- `global` — strict receive-order replay (kills parallelism; only for
  low-volume critical streams).
- `per_key` — per `ordering_key` lanes (per `device_id`, per Kafka
  partition, per Pub/Sub ordering key). Order preserved within a lane,
  lanes drain in parallel. **Recommended default for IoT.**
- `none` — replay in any order (max throughput; only when the playbook is
  order-independent).

**Retention.** `spool.retention`: `max_age_hours` + `max_bytes`. On
`on_full`: `stop_acking` (fall back to source-redelivery — the spool is
full, stop taking ownership), `drop_to_dlq` (move oldest to a
dead-letter prefix + alert), or `alert_only`.

**Drain on recovery.** Circuit closes → a drain pass replays the spool in
`ordering` order at `drain.rate_per_sec`. `drain.on_recovery`:
`ordered_then_live` (drain the backlog fully before resuming live
dispatch — preserves global order) or `interleave` (resume live + drain
concurrently — lower latency, only safe with `per_key`/`none` ordering).
An item that fails `drain.max_replay_attempts` times is a **poison
message** → dead-lettered (so one bad message can't wedge the drain
forever).

### 7.4 Spool + the event log (traceability)

Every spool operation is event-sourced, so the spool is fully auditable
and replayable from the event log — consistent with NoETL's event
sourcing:

- `subscription.message.spooled` — `{ message_id, recv_seq, spool_ref:
  "noetl://spool/...", reason, sha256 }`
- `subscription.circuit.opened` / `subscription.circuit.closed` — `{
  downstream, failure_count }`
- `subscription.spool.draining` — `{ pending_count, pending_bytes }`
- `subscription.message.replayed` — `{ message_id, recv_seq,
  execution_id }` (links the spooled item to the run it finally drove)
- `subscription.message.dead_lettered` — `{ message_id, recv_seq,
  attempts, dlq_ref }`

A reviewer can reconstruct an entire outage from the log: when the
circuit opened, how many messages spooled, when it drained, which items
poisoned. The payload bytes live in the object store under the ref; the
metadata lives in `noetl.event` — never the payload itself in the DB
(same discipline as the Result Store).

### 7.5 Interaction with the scheduled bounded drain (Mode A)

Mode A (scheduled bounded drain) **naturally stop-acks** — it fetches a
bounded batch, and if the downstream is down the batch simply isn't
acked and the next cadence re-fetches it from the source. So for Mode A
the spool defaults to `off` and the source is the buffer. Mode A only
needs a spool if its source is a non-redelivering push (it isn't — push
is Mode C) or has very short retention; in that edge case `buffer_and_ack`
applies identically.

### 7.6 Spool across the three runtimes

| Runtime | Spool backend | Circuit state | Event sink |
|---|---|---|---|
| In-cluster dedicated pool | `gcs` / `s3` / `nats_object` | NATS KV | `POST /api/events` |
| Cloud Run (out-of-cluster) | `gcs` / `s3` (keychain-auth, external) | NATS KV or a server KV endpoint | `POST /api/events` over HTTPS |
| CLI local | `local_disk` | local file | `FileEventSink` (JSONL) |

The model is identical everywhere; only the backend + state store + sink
differ — the same "vary the sink, keep the event model" principle as the
rest of the RFC.

## 8. Scaling + backpressure

| Mode | Scale signal | Backpressure mechanism |
|---|---|---|
| **Bounded-drain (A)** | Orchestrator cadence + `batch` | Bounded by construction; slow downstream → deeper backlog next drain (or spool, §7.5). No unbounded buffer. |
| **In-cluster runtime (B)** | KEDA on **source backlog** | `max_in_flight` caps outstanding un-acked/un-spooled messages; runtime stops fetching at the cap. Downstream down → stop-ack or spool (§7). |
| **In-cluster execution pool (B)** | KEDA on `noetl.commands.<pool>` lag | Dedicated pool absorbs the firehose independently of `shared`. |
| **Cloud Run runtime (B)** | Cloud Run autoscaler (req/CPU/concurrency) | `--concurrency` bounds per-instance in-flight; `--max-instances` the ceiling. |
| **Gateway push (C)** | Source push rate; gateway scales as a stateless deployment | Reject 429/503 when downstream saturated → source backs off + retries; OR buffer_and_ack to spool (§7.2) for non-redelivering sources. |
| **CLI local** | n/a (single process) | In-process `max_in_flight`; loop blocks fetching at the cap. |

Unifying principle: **NoETL never buffers an unbounded firehose in
process memory.** Un-acked messages stay in the source (the durable
buffer built for it); when the source can't be the buffer (long outage,
non-redelivering push), the **spool** (§7) is the durable buffer instead.
Every mode's backpressure is "stop acking / stop fetching / return
non-2xx / spool-and-ack" — at-least-once delivery, idempotency handled by
the playbook keying on `message_id` (carried in event `meta`, and on
every spooled item).

## 9. Open questions / risks

**Resolved in v2:**

- ~~**OQ6 — catalog `kind: Subscription` vs a `trigger:` block.**~~
  **Resolved: distinct `kind: Subscription`** (§2.1) — complete schematic
  + operational isolation is the requirement.

**Still open:**

1. **Runtime packaging: new run-mode of `noetl/worker` or new binary?**
   The runtime's loop (produces executions, doesn't consume commands) is
   different enough that a `noetl subscribe` run-mode in the worker
   workspace is probably cleaner than overloading the worker. **Lean:**
   new run-mode, shared client + source crates. Decide at Phase 2.
2. **Exactly-once vs at-least-once — now sharper because the spool
   *replays*.** All sources are at-least-once, and a spool drain
   deliberately re-delivers. Do we offer an opt-in server-side dedup
   window (`noetl.ingest_dedup(message_id, subscription, seen_at)` behind
   `/api/internal/ingest`)? Adds a DB write per message — costly at IoT
   scale. **Lean:** document the idempotency contract (key on
   `message_id`); offer dedup as an opt-in only for low-volume critical
   streams.
3. **Circuit-breaker scope.** Per-downstream-dependency vs
   per-subscription? A playbook may have several downstreams; one being
   down shouldn't spool traffic that doesn't touch it. **Lean:**
   per-declared-downstream, with a per-subscription default for the
   simple single-downstream case.
4. **Spool ordering vs throughput.** `global` ordering serialises the
   drain; `per_key` is the compromise. Default? **Lean:** `per_key` with
   a documented `ordering_key`, `none` when the playbook is
   order-independent.
5. **Spool object lifecycle, GC, and cost.** A long outage at IoT volume
   can write a lot of object-store data; who GCs drained items, and
   what's the cost ceiling? **Lean:** drained items deleted immediately;
   `retention.max_bytes` + `on_full` is the cost ceiling; surface
   `noetl_subscription_spool_bytes` as a gauge.
6. **Poison messages.** A message that always fails downstream must not
   wedge an `ordered_then_live` drain forever — handled by
   `drain.max_replay_attempts` → dead-letter, but for `global` ordering a
   dead-lettered item creates a gap. Acceptable? **Lean:** yes, with a
   `subscription.message.dead_lettered` event so the gap is auditable.
7. **Source-client dependency weight.** Pub/Sub + Kafka + NATS Rust
   clients are heavy; feature-gate per source (mirrors the feature-flag
   discipline in `rust-analyzer.md`).
8. **Pub/Sub push needs a public, TLS, OIDC-verifying endpoint.**
   In-cluster that's an Ingress in front of the gateway; Cloud Run gives
   it free. Document the GKE Ingress + cert requirement in `repos/ops`.
9. **`/api/execute` per message at IoT scale.** One execute per message
   may overwhelm the server. Options: `POST /api/execute/batch`, or the
   runtime publishes directly to a NATS ingress subject the server
   projects. **Lean:** add batch execute in the scale-hardening phase;
   start per-message.
10. **Ack timing under the spool.** With `spool.mode: off`,
    ack-after-dispatch (server 202s); with `buffer_and_ack`,
    ack-after-spool-write. Ack-after-`playbook.completed` (needs a
    callback join) stays an opt-in for low-volume critical streams.
11. **`/ingress/*` attack surface.** Mandatory per-subscription
    verification (no `verify: none`), strict body-size limits,
    per-subscription rate limits. Threat-model before Phase 3.

## 10. Phased implementation plan

Each phase is independently shippable and kind-validated
(`agents/rules/deployment-validation.md`) before the next.

| Phase | Deliverable | Repos | Depends on |
|---|---|---|---|
| **1** | **Bounded-drain `subscription` tool (Mode A).** `tool: kind: subscription, operation: poll` for `nats` (wrap `js_consume`), `pubsub` pull, `kafka` poll. Atomic registry tool, feature-gated source clients. A scheduled-drain example. | `tools` (primary), `cli` (enum), `worker` (dep bump), `ops` (example) | — (reuses worker model) |
| **2** | **`kind: Subscription` catalog type + subscription runtime (Mode B, in-cluster pull).** New catalog kind + validation; new run-mode; lifecycle events; `subscription`/`iot` pool segment in server routing + a dedicated KEDA pool. | `server` (catalog kind + routing), `worker` (run-mode), `ops` (pool + KEDA), `cli` (parse) | Phase 1; #46 routing |
| **3** | **Gateway push-ingress (Mode C).** `/ingress/{subscription}` routes; `hmac_sha256` / `bearer` / `pubsub_oidc` verifiers; Wallet-alias secret resolution; ingress audit events. Pub/Sub push + webhook. | `gateway` (primary), `server` (catalog lookup), `ops` (Ingress + cert) | Phase 2; #61 Wallet |
| **4** | **Store-and-forward spool (§7).** Configurable `spool` block; circuit breaker; `gcs`/`s3`/`nats_object` backends (reuse Result-Store / object-store primitives); ordered replay; spool event types; spool-state KV. | `tools`/`worker` (spool engine + backends), `server` (event types + circuit-state endpoint/KV), `ops` (bucket + KV) | Phases 2–3 (spool matters most for push, Phase 3) |
| **5** | **Out-of-cluster Cloud Run target.** Container + Cloud Run deploy recipe for the runtime; service-account bearer auth; HTTPS event + spool flow-back. | `ops` (primary), `worker` (run-mode parity), `docs` | Phase 2; Phase 4 for spool-on-CloudRun |
| **6** | **CLI local `noetl subscribe` + `FileEventSink` + `local_disk` spool.** In-process subscription; event-sourced JSONL; local-disk spool; Pub/Sub-emulator dev recipe. | `cli` (primary), `tools` (shared source + spool) | Phases 1, 4 |
| **7** | **Scale hardening (optional, volume-driven).** `POST /api/execute/batch`; opt-in server-side dedup window; per-subscription rate limits. | `server`, `gateway` | Phases 2–3; real volume data |

**Phase 1 is the minimum cut** — real value (unified bounded subscription
fetch across Pub/Sub/NATS/Kafka) using only the existing
worker/dispatch/event model, no new runtime, no new gateway surface. It
validates the YAML schema + source-client abstraction every later phase
reuses. **The spool (Phase 4) lands right after push-ingress (Phase 3),**
because push/webhooks are where `buffer_and_ack` is non-optional (they
can't redeliver).

When each phase is dispatched, open per-submodule sub-issues per
[issue-tracking.md](Issue-Tracking) Tier 2 (e.g.
`noetl/server#NN — Round 02 (Phase 2: kind: Subscription catalog type)`),
each linking up to #90; the umbrella closes after Phase 6 (Phase 7 is
volume-gated and may spin into its own umbrella).

## 11. Recent activity

| Date | Event |
|---|---|
| **2026-06-11** | RFC drafted + filed as [#90](https://github.com/noetl/ai-meta/issues/90); board 3 (Todo); wiki page created. No code. |
| **2026-06-11 (v2)** | Two review refinements folded in: first-class **`kind: Subscription`** catalog type (resolves OQ6 — full schematic + operational isolation) and a configurable **store-and-forward spool** layer (§7 — circuit breaker, buffer-and-ack vs stop-acking, ordered replay, object-store/local-disk backends, event-logged). Phase plan re-cut to 7 phases (spool = Phase 4). |

## 12. Next concrete steps

1. **Review the `kind: Subscription` model** (§2.1) — confirm the
   distinct-type isolation over a playbook flag.
2. **Review the spool tradeoff matrix** (§7.2) — confirm `hybrid` as the
   pull default and `buffer_and_ack` as the push default.
3. **Confirm Phase 1 scope** — the `subscription` drain tool unifying
   `js_consume` + Pub/Sub-pull + Kafka-poll. Open `noetl/tools#NN` when
   dispatched.
4. **Decide open questions 1, 2, 3, 4, 10** before Phase 2/4 — they shape
   the schema (runtime packaging, dedup, circuit scope, ordering default,
   ack timing).
5. **Consider an `agents/rules/streaming-isolation.md`** rule if the
   dedicated-pool + out-of-cluster + spool boundary is accepted as
   durable convention (parallels `data-access-boundary.md`).

## 13. Related

- [Execution Model](Execution-Model) — the atomic-block + callback rules this RFC is constrained by.
- [Data Access Boundary](Data-Access-Boundary) — why out-of-cluster runtimes call the API (and why the spool's *payload* goes to the tenant object store while its *metadata* flows through the event log).
- [System Pool Design](Umbrella-System-Pool-Design) (#46) — the dedicated-pool + bearer-token-auth primitives reused here.
- [Secrets Wallet](Umbrella-Secrets-Wallet) (#61) — where push/webhook verification secrets and spool-bucket credentials live.
- [Rust Server Port](Umbrella-Rust-Server-Port) (#49) — owns the new `kind: Subscription` catalog type + any `/api/internal/*` ingest/circuit endpoints.
- `repos/tools/src/tools/nats.rs:8-20` — the bounded-`js_consume`-not-subscriptions anchor.
- `repos/server/src/services/result_store.rs` + `repos/tools/src/tools/artifact.rs` — the `noetl://` payload-ref staging the spool reuses.
