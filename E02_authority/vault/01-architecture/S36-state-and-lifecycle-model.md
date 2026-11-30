---
section: 36
title: "State And Lifecycle Model"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §36 — State And Lifecycle Model

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
36. STATE AND LIFECYCLE MODEL
Scope | States
Organisation mode | DESIGN_ONLY -> SHADOW -> REPLAY -> PAPER -> MICRO_LIVE -> CONTROLLED -> SCALE -> SUSPENDED -> RECOVERY
Capability | PROPOSED -> QUALIFYING -> SHADOW -> ACTIVE -> CONSTRAINED -> SUSPENDED -> RETIRED
Evidence | RECEIVED -> QUALIFIED / CONFLICTED / REJECTED -> AGED -> SUPERSEDED / RETAINED
Edge | PROPOSED -> RESEARCHING -> VALIDATING -> QUALIFIED -> ACTIVE -> CONSTRAINED -> SUSPENDED -> RETIRED
Execution | DRAFT -> PREFLIGHT -> AUTHORISED -> RESERVED -> SUBMITTED -> ACKNOWLEDGED -> OBSERVED -> VERIFIED -> RECONCILED -> CLOSED
Learning | PREDICTED -> MONITORING -> RESOLVED -> ATTRIBUTED -> RESPONSE_APPROVED -> IMPLEMENTED -> EFFECT_VERIFIED -> CLOSED
Regime | STABLE -> WATCH -> SHIFT_DETECTED -> REGIME_UNCERTAIN -> RECALIBRATING -> STABLE / CONSTRAINED
Data health | HEALTHY -> DEGRADED -> UNUSABLE -> RECOVERING -> HEALTHY

Every transition records trigger, old state, evidence, controls, authority, new state, verification and learning linkage. Higher-level state constrains lower-level action.
```
