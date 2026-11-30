---
section: 39
title: "Conformance Criteria"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §39 — Conformance Criteria

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
39. CONFORMANCE CRITERIA
A conformant implementation must pass canonical-object validation, authority resolution, Sharia eligibility, cost-source consistency, data-health routing, deterministic replay, evidence lineage, prediction coverage, decision and exposure logic, execution idempotency, independent reconciliation, security baseline, restore test, incident drill and stage-specific mission/commercial exit evidence.
No hard blocker may be hidden by a composite score.
[AMENDED v1.6] Change impact assessment. Any change is assessed not only against the area it was intended to improve but across its full blast radius - every area reachable through the declared read dependencies. Each affected area is assessed against ITS OWN measure, and the result is reported as a trade rather than a headline figure.
Areas are classified by compensability. Most may be traded against a gain elsewhere. Governance conformance, Sharia eligibility and deterministic replay may NOT: a change that improves every other area while degrading one of these has not made a favourable trade, it has failed, and no gain elsewhere offsets it.
An area within the blast radius that no test exercises is reported as UNKNOWN, never as neutral. An area that moves while outside the declared radius invalidates the dependency map itself, and therefore every prior assessment that used it - so the map is verified against observed reads during every run rather than maintained by hand and trusted.
Every active component must have owner, tests, monitoring, fallback, retirement and learning linkage.
All material reports must state evidence mode and limitation.
The active implementation must be reproducible from a clean release manifest.
Any non-conformance creates a versioned issue with owner, response, due gate and retest.
[AMENDED v1.1] Cost-source consistency is evidenced by tests T1-T8 below, of which T1 and T2 are the closing tests for R-002.
T1 | Static scan for cost literals across source, configuration, fixtures and notebooks | passes when no numeric cost constant exists outside the registry
T2 | Single-resolver instrumentation | passes when every cost value originates from resolve_cost
T3 | Cost determinism | passes when identical arguments return identical results across processes
T4 | Bitemporal correctness | passes when no future-recorded schedule is ever selected
T5 | Missing-schedule behaviour | passes when the call raises and no default is returned
T6 | Schedule-change spanning | passes when each window uses its own schedule with no blend
T7 | Absent-component integrity | passes when no borrow or financing field exists
T8 | Amplification reporting | passes when every economics-gate result carries its cost/net factor
T9 | Authority ceiling enforcement | passes when COMP-007 refuses every escalation exceeding the COMP-001 mapping
T10 | Effective-sample boundary | passes when an object carrying nominal_n without effective_sample is rejected
An object carrying nominal_n without a corresponding effective_sample is invalid at the registry boundary.
```
