---
section: 32
title: "Service Catalogue"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §32 — Service Catalogue

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
32. SERVICE CATALOGUE
ID | Service | Purpose
SVC-001 | MissionQuery | Read approved mission, milestone and constraints.
SVC-002 | PolicyEvaluate | Evaluate Sharia, risk, authority and policy.
SVC-003 | EvidenceRegister | Register evidence and provenance.
SVC-004 | EvidenceQualify | Assess quality, independence and eligibility.
SVC-005 | StateRead | Read versioned current state.
SVC-006 | StateUpdate | Propose or commit authorised state transition.
SVC-007 | HypothesisRegister | Register hypothesis, mechanism, expected evidence and falsification.
SVC-008 | ExperimentRun | Execute replay, paper or bounded experiment.
SVC-009 | ForecastProduce | Produce distribution, range, scenario or abstention.
SVC-010 | OpportunityRank | Rank opportunities by risk-adjusted mission value.
SVC-011 | EdgePromote | Change edge lifecycle under evidence and authority.
SVC-012 | DecisionEvaluate | Return decision, exposure and expected evidence.
SVC-013 | PermissionResolve | Resolve authority, blockers, limits and expiry.
SVC-014 | ExecutionPlan | Produce tasks, reservations, controls and fallbacks.
SVC-015 | ExecutionSubmit | Submit authorised external action.
SVC-016 | ExecutionVerify | Independently compare intended, reported and observed results.
SVC-017 | Reconcile | Resolve order, position, balance, risk and ledger differences.
SVC-018 | ReportRender | Render audience-specific evidence-qualified reports.
SVC-019 | IncidentOpen | Create incident and containment record.
SVC-020 | RecoveryRun | Execute tested recovery or compensation.
SVC-021 | LearningRecord | Create Predict-React-Learn record and effectiveness check.
SVC-022 | ArchitectureChangeEvaluate | Evaluate change, complexity, migration and rollback.
SVC-023 | DataHealthAssess | Assess source health and select eligible route.
SVC-024 | RegimeAssess | Assess drift, regime state and model authority.
SVC-025 | CapitalAllocate | Allocate money, risk, time, compute, words/tokens and attention.
SVC-026 | SemanticExperimentRun | Compare wording, definition, policy or framing variants.
SVC-024, RegimeAssess, is specified here in prose rather than left as the row above, on the evidence that rows do not become code: every ID in this catalogue is unreferenced anywhere in the implementation, while the one object §35 specified in prose was built against that prose. RegimeAssess COMPUTES AND EMITS THE REGIME OBJECT SPECIFIED IN §35, and that object is its output contract in full - this section adds no second description of the same thing. Every call it emits is FILTERED, set at construction and not by a consumer, because a service that computed from data available after the moment it describes would be producing a SMOOTHED call and §21 permits only a FILTERED call to inform a decision. The moment a call describes is threaded into the service as a parameter and is never read from a wall clock: a service that timestamps itself cannot be replayed, and a regime call that cannot be replayed cannot be checked against the decision it informed. The row's three duties - drift, regime state, model authority - are not one computation, and only REGIME STATE is specified here; drift and model authority remain unspecified and are not discharged by this paragraph.
```
