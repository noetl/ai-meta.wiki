# Umbrella — Domain-Specific SLM Platform (RFC, design)

**ai-task:** [noetl/ai-meta#139](https://github.com/noetl/ai-meta/issues/139)
· **Opened:** 2026-06-25
· **Last update:** 2026-06-25 (RFC + umbrella + 11 children filed; design only)
· **Status:** RFC draft (design + tracking only — no model trained, no infra, no prod change)
· **RFC:** [`docs/rfc/domain-slm-platform.md`](https://github.com/noetl/ai-meta/blob/main/docs/rfc/domain-slm-platform.md)
· **Reference implementation:** [noetl/travel#63](https://github.com/noetl/travel/issues/63) (the travel-domain SLM)
· **Generalizes:** [`repos/travel/docs/rfc/travel-slm.md`](https://github.com/noetl/travel/blob/main/docs/rfc/travel-slm.md)
· **Built on:** [#104](https://github.com/noetl/ai-meta/issues/104) (result tier → registry substrate), [#107](https://github.com/noetl/ai-meta/issues/107) (distributed-OS program → execution substrate)

> **Tooling for organizations to build AND continuously improve their own domain-specific Small Language Models — entirely orchestrated by NoETL playbooks (MLOps-as-playbooks).** Travel (#63) proves it end-to-end; this umbrella extracts the generic, config-driven framework from it so a *second* domain stands up its SLM by writing one config object, not a pipeline.

## Goal

Generalize the travel SLM's MLOps-as-playbooks pattern into a reusable, multi-domain framework with three parts:

1. **A parameterized template pack** `automation/mlops/slm/<stage>` (dataset_build, finetune, eval, shadow_eval, package, deploy, retrain_orchestrator + new traffic_capture, drift_monitor) instantiated by **one org-facing `slm.config.yaml`** (I/O contract + data sources + teacher(s) + base-model/recipe + eval metrics/targets + serving target + improvement cadence/gates). The org provides config + schemas + prompts + seed data; the framework supplies every stage's step DAG.
2. **A continuous-improvement loop**: production-traffic capture → quality/drift monitoring → teacher-assisted / human-in-the-loop relabel → scheduled retrain → shadow-eval vs incumbent + a deterministic floor → gated auto-promotion with model-registry versioning + instant rollback. All stages are NoETL playbooks on a schedule.
3. **Domain-agnostic platform foundations** generalizing travel #70/#71/#72: G1 container/GPU job dispatch, G2 long-async orchestration, G3 artifact storage + a versioned model/dataset/eval registry (on #104), plus G4 experiment store, G5 lineage, G6 cost controls.

The success test: **a second domain runs the same templates by config only, zero framework edits.**

## The org-facing config surface (what makes it "tooling")

An org writes one declarative config — no pipeline code. Seven blocks: **I/O contract** (role schemas + prompts + decoding grammar + optional deterministic oracle), **data sources** (event-log replay scope + seed/adversarial corpora + redaction policy), **teacher(s)** (labeling ceiling, keychain alias), **model/train** (base family/size + recipe + role layout), **eval** (floor + ceiling + metrics/targets + eval sets), **serving** (CPU/GPU target + the consuming playbook's engine flags), **continuous improvement** (capture rate + schedule + retrain/promotion gates + governance/budget). The framework supplies the stage DAGs, teacher fan-out + oracle cross-check + schema-validation, GPU-job dispatch + long-async, registry + metric computation + gating, deploy + flag-flip + rollback, capture + drift + scheduled retrain, and the observability/data-access/secrets compliance. See RFC §2.2 for the full annotated config.

## The continuous-improvement loop + its gates

```
live traffic → traffic_capture → drift_monitor → [retrain TRIGGER?]
                                                        │ yes
   relabel (teacher + oracle, human-in-loop) ──────────┘
        → finetune (challenger) → eval (vs floor + incumbent)
        → shadow_eval (live) → [PROMOTE gates] → deploy (registry version + flag flip)
                                     │ fail → registered, human notified
   rollback = re-flip flag to prior registry version (instant)
```

- **Retrain triggers** (RFC §4.1) — quality regression (> 2pts), outcome regression (> 1.5× baseline corrections/errors), schema-validity dip (< 99.5%), distribution drift (> 5% new intents/tools/entities), data volume (≥ N new labels), contract change (forces retrain), cadence floor (≥ max staleness) — AND a G6 budget check (over-budget **defers + alerts**, never silently skips).
- **Promotion gates** (RFC §4.2) — floor (≥ deterministic baseline on every metric), incumbent-offline (≥ incumbent, no regression > tolerance), schema-validity == 100%, shadow-live (match-rate + p95 ≤ incumbent), latency/cost (≤ budget + ≤ incumbent cost), no-harm-slice (no critical slice regresses). Per-role promotion; every promote/rollback is an auditable event; rollback is a flag re-flip because every version stays in the registry.

## Children

| # | Title | Role |
|---|---|---|
| [#140](https://github.com/noetl/ai-meta/issues/140) | Phase A: prove the framework on travel via the generic templates | phase |
| [#141](https://github.com/noetl/ai-meta/issues/141) | Phase B: extract + parameterize the template pack + land G1/G2/G3 | phase |
| [#142](https://github.com/noetl/ai-meta/issues/142) | Phase C: continuous-improvement loop + registry/experiment/lineage | phase |
| [#143](https://github.com/noetl/ai-meta/issues/143) | Phase D: packaging / plugin + setup skill for external orgs | phase |
| [#144](https://github.com/noetl/ai-meta/issues/144) | G1 container/GPU k8s-Job dispatch tool kind (generalizes travel#70) | foundation |
| [#145](https://github.com/noetl/ai-meta/issues/145) | G2 long-running async job orchestration (generalizes travel#71) | foundation |
| [#146](https://github.com/noetl/ai-meta/issues/146) | G3 artifact storage + model/dataset/eval registry (generalizes travel#72; on #104) | foundation |
| [#147](https://github.com/noetl/ai-meta/issues/147) | G4 experiment / eval-metrics store | foundation |
| [#148](https://github.com/noetl/ai-meta/issues/148) | G5 model lineage / provenance | foundation |
| [#149](https://github.com/noetl/ai-meta/issues/149) | G6 cost / quota controls | foundation |
| [#150](https://github.com/noetl/ai-meta/issues/150) | continuous-improvement-loop engine | loop |

## Relationship to travel (the reference implementation)

Travel#63 is the **already-in-flight worked example** that proves the framework, not a sub-project built later. The generic `slm/<stage>` templates are extracted from travel's `travel-slm/<stage>` playbooks (travel is config instance #1); G1/G2/G3 are the generalization of travel#70/#71/#72 (those become the *seeds*; the platform issues are where the domain-agnostic feature lands; travel consumes it). Travel's contract is the first filled-in config surface, validating the §2.2 schema. Travel's issues + wiki get a "reference implementation of #139" note; no scope change to travel. RFC §7.

## Next concrete steps

1. Platform owner answers the open decisions (RFC §10): internal-capability vs external-marketplace, self-hosted vs managed, supported base-model families, build-vs-buy the registry/experiment store, human-in-the-loop scope, teacher policy + budget, auto-promotion default, GPU-pool ownership.
2. Phase A (#140) — run travel's un-gated stages (dataset/eval/shadow + capture/drift) on the generic templates + travel config; produce floor/ceiling/baseline by the framework.
3. Phase B (#141) — extract the template pack + land G1/G2/G3; prove the **extraction test** with a second toy domain.

## Open decisions (for the platform owner)

1. Internal capability vs external product/marketplace offering.
2. Self-hosted-only vs managed control plane.
3. Which base-model families to support (pin a set vs open per domain).
4. Build vs buy the registry + experiment tracking (native catalog on #104 vs MLflow/W&B/DVC behind the playbook interface).
5. Human-in-the-loop labeling scope.
6. Teacher model policy + per-domain token budget.
7. Auto-promotion default on (gated) vs human-approves-the-flip.
8. GPU pool ownership + serving-target default (CPU-only vs GPU).

## Related

- RFC: [`docs/rfc/domain-slm-platform.md`](https://github.com/noetl/ai-meta/blob/main/docs/rfc/domain-slm-platform.md)
- Reference impl RFC: [`repos/travel/docs/rfc/travel-slm.md`](https://github.com/noetl/travel/blob/main/docs/rfc/travel-slm.md) · [travel wiki travel-slm](https://github.com/noetl/travel/wiki/travel-slm)
- [Umbrella: Event WAL Storage](Umbrella-Event-WAL-Storage) (#104 — registry substrate)
- [Execution Model](Execution-Model) · [Data Access Boundary](Data-Access-Boundary) · [Observability](Observability)
