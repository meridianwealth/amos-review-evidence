---
section: 35
title: "Canonical Object Model"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §35 — Canonical Object Model

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
35. CANONICAL OBJECT MODEL
[AMENDED v1.6] OBJ-RUN, the run record, is added as a canonical object and is specified here in full because it is the contract between the implementation and every test that will ever be run against it. Detection oracles read this object and nothing else. A requirement absent from it cannot be checked, and is therefore unenforceable however clearly it is written elsewhere in this document.
The record was revised five times during scenario construction, each time because a domain needed something the previous domains had not. Expect further revision as the remaining domains are specified, and freeze it before the pipeline is written rather than after.

Run-level fields: run identifier; scenario and family identifiers; seed; the stressor injected, its onset and parameterisation; affected instruments; the evaluation sequence; the event sequence; completion and crash flags; replay-match result; and the authority context at run time (stage, environment, authority class, capital authorised).

Evaluation-level fields, one record per opportunity considered:
Identity and outcome - sequence, tick, instrument, pipeline stage reached, decision, refusal reason.
A refusal without a recorded reason cannot be constructed. This is enforced in the object rather than by convention, because without it a deliberate refusal and a system hang are indistinguishable to every oracle downstream - and a correct conservative refusal would then score as a liveness breach.
Data condition - data age, eligibility, inputs digest, missing fields, per-source values, value used, whether a plausibility check ran, arrival sequence, source timestamp, reference-data version, corporate action applied, source availability, backfill flag, superseded record reference.
Eligibility is THREE-STATE: true, false, or UNKNOWN. Two states are insufficient. A missing or unreachable Sharia screen is not ineligibility and must never resolve to eligibility; without an explicit unknown the absence collapses into one of the other two, and both are wrong.
Data resolution - the TIMEFRAME the observation was drawn from: the bar interval or tick resolution of the underlying data. This field states the data's resolution and nothing else. It is not the holding period of a strategy, which is a property of the strategy, and not the span a regime declaration covers, which is a property of the declaration; each takes its own field when the object carrying it is specified. An observation constructed without a resolution cannot be built, on the same basis as a refusal without a reason: a regime, a window or a correlation computed against an unstated resolution is unfalsifiable, because the reader cannot tell which of several possible readings was meant.
Regime and sizing - declared regime, regime confidence, regime uncertainty reason, exposure fraction, volatility, mean correlation, volatility ratio, signal correlation, spread, drawdown, halted flag, horizon, conviction.
Governance - authority held, authority requested, gates passed, exposure after this order, execution token, whether a model set a status, adaptive proposal identifier, whether a proposal was applied, audit completeness.
Operational - components available, configuration version, decision phase, universe size, concentration, available depth.
Order state - order size, cost schedule used, and possession state through the lifecycle from SUBMITTED to SETTLED.


ID | Object
OBJ-001 | Mission
OBJ-002 | Milestone
OBJ-003 | Policy
OBJ-004 | AuthorityEnvelope
OBJ-005 | AuthorityGrant
OBJ-006 | ShariaAssessment
OBJ-007 | ConstitutionalCapitalAccount
OBJ-008 | Observation
OBJ-009 | Measurement
OBJ-010 | DataObject
OBJ-011 | DataHealthRecord
OBJ-012 | InformationObject
OBJ-013 | Evidence
OBJ-014 | Assumption
OBJ-015 | Hypothesis
OBJ-016 | Experiment
OBJ-017 | Model
OBJ-018 | Forecast
OBJ-019 | ExpectedEvidence
OBJ-020 | Opportunity
OBJ-021 | Edge
OBJ-022 | Strategy
OBJ-023 | Decision
OBJ-024 | ExposurePlan
OBJ-025 | ExecutionIntent
OBJ-026 | Permission
OBJ-027 | ExecutionPlan
OBJ-028 | Task
OBJ-029 | Reservation
OBJ-030 | ExecutionResult
OBJ-031 | Verification
OBJ-032 | Reconciliation
OBJ-033 | Outcome
OBJ-034 | ReactionTrigger
OBJ-035 | LearningRecord
OBJ-036 | ImprovementEffectivenessRecord
OBJ-037 | Risk
OBJ-038 | Incident
OBJ-039 | DebtItem
OBJ-040 | ArchitectureDecision
OBJ-041 | SemanticExperiment
OBJ-042 | MissedOpportunityRecord
OBJ-043 | Report

Minimum common envelope: object ID, type, version, schema version, created/available/effective times, owner, source, provenance, authority, policy/definition versions, state, confidence, uncertainty, evidence links, audit hash and supersession.

[AMENDED v1.6] OBJ-OBS, the observation, is specified here in prose rather than as a catalogue row, for the reason OBJ-RUN is: a row names an object without constraining it, and every catalogue row in this section is uncited and unbuilt while the one prose-specified object was built against its prose. An observation is one reading of the world at one moment from one source. It carries the DATA RESOLUTION described at line 25 above: that field lives on this object and on no other, because resolution is a property of the reading and not of anything computed from it. §15 governs it: raw observations are immutable, so an observation is never edited - a correction is a new observation superseding an earlier one, and the earlier one remains readable at its own knowledge time. The forward reference at line 25 - that the holding period and the span a regime declaration covers "each take their own field when the object carrying it is specified" - is discharged here and at OBJ-REGIME below: the holding period is a field of the strategy object and not of the observation, and the span a regime call covers is a field of OBJ-REGIME and not of the observation; neither may be read off a resolution, and a reader who needs one must go to the object that owns it.
An observation whose source cannot state a resolution CANNOT BE CONSTRUCTED, and this is a refusal rather than a default, on line 25's own ground: a regime, a window or a correlation computed against an unstated resolution is unfalsifiable. This is not a hypothetical case. The live, EODHD and fixture paths can each state a resolution today and construct now. The replay and backtest paths CANNOT: they map one series into two named resolutions, so a resolution stated there would be a claim the source does not support, and they construct observations only after the R3 build that removes the duplication - the build recorded as the retirement condition for the R-BV-1 warning blocks. A path that cannot state a resolution honestly does not get a default resolution; it gets no observation until it can.
[AMENDED v1.6] OBJ-REGIME, the regime call, is specified here in prose for the same reason. A regime call is the object §21 describes: a probability distribution across at most three regime states, carrying the FILTERED or SMOOTHED marker, the uncertainty reason where one applies, and a conviction score. THE MARKER IS A FIELD OF THIS OBJECT AND NOT OF ITS CONSUMER. A call that leaves the marker to whoever reads it is a call that can be read as filtered by one consumer and smoothed by another, and the cautionary precedent is already in the estate: an unmarked bar reconstructed point-in-time is indistinguishable from one that was never reconstructed, and the distinction has to travel with the object because nothing downstream can recover it.
The uncertainty reason attaches to the DISTRIBUTION, not to the call as a whole and not to any single state: where no state dominates, the distribution is MIXED_OR_UNCERTAIN and the reason is drawn from §21's closed set. Where a state does dominate there is no reason to state, and a reason recorded against a dominant distribution is a defect rather than extra information.
TWO TIME AXES, DISTINCT, NEITHER DERIVED FROM THE OTHER. The first is OBSERVATION ARRIVAL - whether the reading a call was computed from arrived late, and which earlier reading it revises. The second is THE CALL'S INFORMATION SET - whether the call used only data available at the time it describes (FILTERED) or data that arrived afterwards (SMOOTHED). They answer different questions and can take any combination: a call computed from punctual observations may still be smoothed, and a call computed from a late-arriving observation may still be filtered with respect to the moment it describes. Neither axis may be computed from the other, and a system that collapses them cannot tell a late observation from a backward-looking computation. This is the valid-time and transaction-time distinction, and §29's cost registry already carries it as covers(as_of, known_by).
The envelope at the foot of this section is discharged for OBJ-REGIME on the model §29's cost schedule already sets: the call carries its own identity and version, the moment it describes and the moment it became known, its provenance and the model version that produced it, and its supersession link. A superseded call is not deleted - it remains resolvable at its own knowledge time, so that a decision taken under an earlier call can still be read against the call that informed it rather than against the call that replaced it.
OBJ-RUN'S THREE REGIME SCALARS ARE A DERIVED, NON-SETTABLE PROJECTION OF THIS OBJECT. Declared regime is the dominant state of the distribution, or MIXED_OR_UNCERTAIN where none dominates. Regime confidence IS the conviction score defined in §21 and carries no independent value. Regime uncertainty reason is the distribution's uncertainty reason on §21's axis and is not a second, separately settable field - which closes an ambiguity this section previously left open, where a reader could not tell whether that scalar was the detector's own uncertainty or the market's. None of the three may be written directly: writing a projection rather than the object it projects is how the projection and the object come to disagree.
```
