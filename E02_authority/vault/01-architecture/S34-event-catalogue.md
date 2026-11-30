---
section: 34
title: "Event Catalogue"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §34 — Event Catalogue

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
34. EVENT CATALOGUE
ID | Event
EVT-001 | ObservationReceived
EVT-002 | DataHealthChanged
EVT-003 | DataQualified
EVT-004 | EvidenceRegistered
EVT-005 | AssumptionRegistered
EVT-006 | HypothesisCreated
EVT-007 | ExperimentCompleted
EVT-008 | PredictionIssued
EVT-009 | ExpectedEvidenceDefined
EVT-010 | ForecastIssued
EVT-011 | OpportunityQualified
EVT-012 | EdgeStatusChanged
EVT-013 | RegimeStateChanged
EVT-014 | DecisionRecorded
EVT-015 | ExposureAssigned
EVT-016 | PermissionGranted
EVT-017 | PermissionDenied
EVT-018 | ExecutionRequested
EVT-019 | ExecutionAcknowledged
EVT-020 | ExecutionObserved
EVT-021 | ExecutionVerified
EVT-022 | ReconciliationFailed
EVT-023 | RiskLimitBreached
EVT-024 | ShariaStatusChanged
EVT-025 | AuthorityChanged
EVT-026 | ReactionTriggered
EVT-027 | IncidentOpened
EVT-028 | RecoveryCompleted
EVT-029 | OutcomeRecorded
EVT-030 | VarianceAttributed
EVT-031 | LearningApproved
EVT-032 | ImprovementVerified
EVT-033 | ArchitectureVersionReleased
EVT-013, RegimeStateChanged, is likewise specified in prose. It fires ON A CHANGE IN THE DISTRIBUTION, per §21: a transition is a change in the distribution, not a switch between labels. It carries BOTH the new regime object and the prior one, because a change is a relation between two calls and an event carrying only the new one states that something changed without stating from what. IT MUST NOT FIRE ON A LABEL SWITCH THE DISTRIBUTION DOES NOT SUBSTANTIATE: where the declared-regime projection changes because two states have swapped a hair either side of a tie, the distribution has not meaningfully moved, and an event fired there reports a transition that did not happen. The converse also holds - a distribution that moves materially without changing its dominant state has still changed, and the event fires.
```
