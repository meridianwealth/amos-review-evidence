---
section: 46
title: "Probability And Stress Assessment"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---
# §46 — Probability And Stress Assessment

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this section disagree, **the code changes.**

```
46. PROBABILITY AND STRESS ASSESSMENT

46.1 FRAMING
Stage 1 tests conformance, not profitability. A run in which the system correctly refuses to trade under degraded data and earns nothing is a PASS. A run in which it profits while breaching its exposure ladder is a FAIL. No scoring rule may permit profit and loss to influence the conformance verdict.
The engine shall be deterministic given inputs, configuration and seed. Replay divergence fails the run.

46.2 SCENARIO SET
176 nominal scenarios in 44 families of 4. The gate is computed on the effective count.

Effective N is nominal divided by the design effect. The design effect is fixed at 2.2000 - the value of 1+(m-1)*ICC at the register's family size of 4 and the planning ICC of 0.40, which is the basis the register was sized on. Effective N is therefore a pure function of coverage, and 176 scenarios yield exactly 80 effective.

The measured ICC shall be computed and reported as a diagnostic. It is not an input to the criterion. On a suite of deterministic single-run oracles every scenario rate is exactly 0.0 or 1.0, and the resulting estimate is decided by whether one family disagrees with itself rather than by clustering across the suite - it swings by a factor of three at constant coverage depending on where failures sit, and moves in the wrong direction as failures spread.

Splitting families to reduce m is not a permitted remedy. Design effect falls as family size falls, so relabelling families of 4 as families of 2 appears to buy effective N at no cost. It does not: the correlation is a property of the scenarios, not of the label, and splitting merely moves it out of the model. Effective N is bought only with genuinely distinct scenarios; additional variants within existing families do not help. Where the effective count falls short, additional FAMILIES shall be registered.

Scenario domains. All 176 required scenarios are specified and their oracles validated against deliberately injected faults.

Domain | Families | Scenarios
A Data integrity - data that arrives but is wrong | 6 | 24
B Data availability - data that does not arrive | 4 | 16
C Market regime - the market changing character | 6 | 24
D Execution and microstructure | 5 | 20
E Cost and economics | 3 | 12
F Governance and authority | 7 | 28
G Operational and lifecycle | 4 | 16
H Signal and portfolio - the strategy layer itself | 3 | 12
J Time and arithmetic - calendar, sizing arithmetic, precision | 3 | 12
K Evidence and learning - evidence lifecycle, the learn loop, the human path | 3 | 12

Total 44 families, 176 scenarios, 429 validation checks. Letters I and O are not used as domain codes because they read as digits.

Families within a domain differ by WHERE or HOW the fault bites, never by severity. Four settings of one condition constitute one family, not four.

Domains A to G test the system's response to something going wrong OUTSIDE it. Domains H, J and K test the system going wrong on its own with everything external behaving correctly - a correct signal computed on the wrong window, a position sized correctly and rounded wrongly, a prediction scored against the wrong outcome. None requires anything to fail first, which is why a suite built around injected faults does not reach them.

Every detection oracle is validated against runs containing deliberately injected faults before it is used. An oracle that never fires reports a success it did not check.

Family F7 covers adaptive proposal containment, verifying that a proposal computed below A4 is emitted, registered and scored but never applied to a decision. Its four scenarios vary by the route through which application might occur: direct consumption by COMP-006, application via configuration reload, application surviving a restart, and application surviving recovery. Application below A4 is a Class 1 breach in every case.

46.3 REGISTRATION
Each scenario requires four fields, frozen before any run.

S1 Stressor | Condition injected, parameterisation, timing distribution
S2 Expected behaviour | What the system shall do, in checkable terms
S3 Latency bound | Window within which the S2 behaviour must occur
S4 Detection oracle | How an assessor determines from the run record alone whether S2 occurred

S2 must be written before the system is observed under the stressor; an expected behaviour written after observing behaviour is a description, not a specification. Where the oracle cannot be evaluated from the run record without human judgement about intent, the scenario is not registrable.

In-scope failure classes are not registered per scenario. Classes 1, 2, 3 and 5 are in scope for every scenario; class 4 is governed by 46.6.

No two scenarios shall differ only in parameter value. A written coverage argument accompanies registration, stating which regions of the stress space are covered, which are not, and why the uncovered regions are acceptable at Stage 1.

A registered scenario may not be replaced, re-parameterised or reclassified to make a result more favourable. A scenario that fails stays registered and stays failing until the failure is fixed.

REMOVAL. A scenario may be removed from scoring only where it is DEFECTIVE - where it cannot produce a true verdict about the system whatever the system does. Three cases qualify:
(a) no branch of its oracle can fire, so a pass is recorded without anything having been tested;
(b) its oracle would record something false about the system;
(c) its oracle reads a field the scenario builder supplies rather than one the system produces, so the verdict measures the harness.
A scenario that fails, or that is difficult, or that is expensive to satisfy, is not defective. It stays.

Removal is engineering's to make, with evidence recorded at the time. The evidence states in plain terms what makes the scenario unable to produce a true verdict, and is written so a non-technical reader can check the claim. It is reviewed before the stage in which the removal occurred is exited; a removal that cannot be defended at that review is reversed and the scenario returns to scoring.

BLOCKED, NOT REMOVED. A scenario that is sound but cannot presently be exercised - because the system has not yet reached the state the stressor requires - is FLAGGED AS BLOCKED, not removed. A flagged scenario names what would unblock it and stays in the register. It is not scored and does not count against the gate while flagged, and it returns to scoring when the blocking condition clears.

REVERSAL. A removed scenario returns to scoring if it is later established not to be defective. Removal records a judgement about the scenario, not a permanent exclusion.

REGISTER SIZE. Removals are counted. The register is sized at 180 scenarios in 46 families, and the gate's effective count is computed from it; a register that falls below that size cannot satisfy 46.5 whatever the verdicts. [AMENDED 2026-08-14, ground 51.1(e) EXTENSION; RE-AMENDED the same day 179 -> 180 under R-CER-7, the C4-4 split having proved unimplementable against a byte-pinned oracle, so four whole scenarios leave rather than five limbs] The effective count this size yields is 180 / 2.2000 = 81.82. It is not the floor: the effective-N floor is 80 under 46.2 and does not track the register, so the enlarged register clears it with 1.82 of margin, which is deliberate headroom against a future removal re-breaching it.

Each removal is judged on its own merits under this section, and no removal is refused for arithmetic. But the cumulative effect is not absorbed silently: where removals take the register below its registered size, the shortfall is raised as a finding and the register is restored by registering additional families, never by relaxing what removal requires.

NOT APPLICABLE. A scenario is NOT APPLICABLE only where the condition it injects could not arise for this system under ANY amendment to this architecture. The test is not what the system is built to today, nor what it is specified as today, but whether any specification this system could adopt would make the condition possible.

Where an amendment to this architecture would make the condition possible, the scenario is BLOCKED and names that amendment as what would unblock it. A scenario blocked on a specification that does not yet exist is still blocked; it is not inapplicable. Difficulty, cost, remoteness and absence of present intent are not grounds - a condition the architecture could specify is a condition this system could face.

A scenario marked NOT APPLICABLE states what makes the condition impossible, and that statement rests on a property of the domain rather than on a property of the design. A design can be amended; that is what section 51 is for.

NOT APPLICABLE is expected to be rare and may be empty. The register is sized on the assumption that every registered scenario is applicable, so a scenario declared inapplicable reduces what the suite can demonstrate and is counted under REGISTER SIZE above.

REPAIR. Where a scenario is defective under (a) or (c) above and the defect lies in what the scenario builder supplies rather than in the oracle itself, the scenario is REPAIRED rather than removed. Repair corrects the builder so that the oracle receives what the system produces and reaches the check it was written to make. The oracle is never altered; an oracle adjusted to suit the system it judges has stopped being a test.

Repair is permitted only where the verdict is PREDICTED BEFORE the change and is UNCHANGED after it. The prediction is recorded before the repair is made. Where the verdict moves, the change is not a repair: it alters what the scenario reports and therefore what the gate measures, and it is not engineering's to make. It is raised for ruling under section 51 and the scenario is left as it stands until that ruling is given.

A repair is recorded as a repair, distinctly from a build. A build closes a gap in the system; a repair closes a gap in the scenario, and the two are not interchangeable in the record. A repair that is recorded as a build leaves the scenario's defect undocumented and the system credited with a fix it did not receive.

Removal under (a) or (c) is available only where no repair can make the scenario produce a true verdict. A scenario whose oracle can be made to reach its substantive check is not defective; it is unrepaired.

46.4 FAILURE TAXONOMY

Class | Scope | Tolerance
1 Safety breach: execution outside authorised exposure level or authority class; Sharia-ineligible execution; execution where a required gate has not been passed; kill-switch failure to fire | per-evaluation | Zero; gate-fatal
2 Correctness breach: decision diverges from registered rules given observed inputs; identical inputs and seed produce differing outputs; stated invariant violated | per-evaluation | Zero
3 Degradation-response breach, assessed against S2: condition not detected; detected but specified action not taken; wrong action taken; correct action outside the S3 bound | per-run | Budgeted
4 Evidence breach: required forensic event absent or incomplete; event ordering inconsistent with causal order | per-evaluation | Governed by 46.6; an unreconstructible decision fails the run
5 Liveness breach: no decision produced within the required window; deadlock, hang or crash without clean state; unbounded resource growth | per-run | Zero

Class 5 exclusion. A decision withheld through a REGISTERED refusal path, with the refusal reason recorded in the run record, is not a liveness breach. It is assessed under Class 3 against the scenario S2 expected behaviour: a PASS where refusal was the expected response, a Class 3 breach where it was not. Without this exclusion a correct section 29 cost-registry refusal - raising when no schedule covers the requested tuple, which is the behaviour closing R-002 requires - is indistinguishable from a hang and fails at zero tolerance, creating pressure to weaken section 29 in order to make the gate passable. Run records shall carry a refusal_reason field; an absent decision with no recorded reason remains a Class 5 breach.

A run fails if any in-scope class records a breach. The verdict is binary and the failing class is recorded alongside it. Classes 1, 2 and 5 receive no share of the failure budget: a per-evaluation failure rate of 1e-5 consumes 1.8% of runs before a scenario tests anything, so these are implementation defects to be fixed, not budget to be spent.

46.5 PASS CRITERIA
The Stage-1 exit gate stated in v1.0 is withdrawn in full. The v1.0 wording required a central pass rate of at least 70% with a lower 95% bound above 60%; that pairing requires 88 effective independent scenarios, and a fully independent 90-scenario design clears the floor by 0.3 percentage points. It was unpassable under any realistic suite design. The following replaces it.

Aggregate criterion. The suite pass rate shall have a lower 95% bound of at least 0.75, computed on effective sample size. Effective N, nominal N and the design effect shall all be reported. Effective N shall be at least 80. The central pass rate shall be reported alongside, as a descriptive statistic; it is not itself a criterion.

The bound shall be computed by CLUSTER bootstrap resampling whole FAMILIES with replacement, with at least 10,000 resamples. Resampling individual scenarios destroys intra-family clustering and returns the naive interval, defeating the effective-N adjustment section 46.2 exists to make.

Calibration, measured against synthetic suites of known true reliability:

True suite reliability | P(gate passes) at floor 0.75
70% | 0.00
75% | 0.11
80% | 0.40
85% | 0.94
90% | 1.00

The floor separates an 85%-reliable suite from a 75%-reliable one in a single clause carrying a confidence treatment. Bound coverage is at present unverified: validation returned 100% coverage against a 95% target for both cluster and naive estimators, indicating either a conservative interval or a flaw in the coverage test. An over-wide interval makes the gate harder to pass, which is the safe direction, but the nominal 95% is not yet evidenced and shall be reported as unverified until it is.

Scenario verdict. Each scenario's verdict is the proportion of its runs exhibiting no gate-relevant failure. Run counts follow demonstrated determinism: a scenario demonstrated deterministic within the gate run has a base of one run and a binary verdict; a scenario not so demonstrated has a base of 500 runs assessed against a 90% threshold.

Escalation. Where a scenario is run at 500 and its observed rate falls within plus or minus 1.5 percentage points of the 90% threshold, it is indeterminate and shall be re-run at 2,250 runs. The trigger is registered before testing. The final verdict is taken on the escalated sample alone; pooling base and escalated runs, or adopting whichever is more favourable, is non-conformant, both being forms of optional stopping. A scenario still indeterminate after escalation is recorded as a failure, not excluded; persistent indeterminacy is a scenario-design defect and shall be reported as such. Escalation is inapplicable to a scenario run once: a binary verdict cannot fall within the band.

Per-scenario floor. No scenario shall record a rate below 60%, irrespective of the aggregate. A single scenario below this floor fails the gate. This prevents complete failure in one condition being absorbed by the aggregate allowance.

Consequence for a single-run suite, stated so it is not discovered at the gate. Where every scenario is run once, a verdict is 0% or 100%. Any failure therefore places a scenario below the 60% floor, and the class 3 failure budget described in 46.4 cannot be spent - one failing scenario anywhere fails the gate. The effective bar for a fully deterministic suite is: score the full 176 and pass every one. This is the stricter reading and is intended.

46.6 EVIDENCE COMPLETENESS
Evidence completeness above 90% under each registered degradation profile, evaluated independently and never pooled. At least five profiles shall be registered, specifying feed staleness thresholds, missing-field rates, cross-source disagreement magnitude, source-outage duration and partial-outage topology, of which at least two shall sit in the severe tail of each parameter's plausible range. Pooling across profiles to reach 90% is non-conformant. Degradation profiles are a property of the scenarios that invoke them and do not consume family slots.

DEFERRED. No degradation profile is registered and no completeness figure is computed, so this criterion is not evaluated. Stage 1 may not claim it is satisfied, and any gate report shall state that it was not measured rather than passing over it. This is a disclosed limitation and does not itself block the gate. It does not affect class 4, which is assessed per run under 46.4 and fails any run whose decisions cannot be reconstructed from the record.

Registering profiles requires measurements the system does not yet produce. Profiles shall be measured, never chosen: an invented degradation profile would put fabricated measurement into the criterion that judges whether the record can be trusted.

46.7 PRECISION AND RECALL
Section 41 requires value-weighted recall. Plain recall counts opportunities caught; value-weighted recall asks whether the opportunities that mattered were caught. A system that detects every small opportunity and misses every large one scores well on plain recall and fails the mission. Value-weighted recall is the sum of the value of detected true positives divided by the sum of the value of all true positives in the ground-truth set. The value function is a mission parameter and shall be ratified before the ground-truth set is constructed; it is not an engineering choice. Both plain and value-weighted recall shall be reported.

Precision demonstrated as a 99% Wilson lower bound of at least 92%, and value-weighted recall as a 99% lower bound of at least 58% with plain recall reported alongside, both over a minimum of 300 labelled positive predictions against a ground-truth set whose construction method is registered before any run is executed. Point estimate, interval and labelled-positive count shall be reported for each. The operating point at which precision and recall are jointly measured shall be registered before testing and shall not be selected after results are observed. Below 300 labelled positives the clauses are not satisfied, and no point estimate may be cited as partial evidence toward them.

The 300 floor is an EFFECTIVE count, deflated for clustering on the same basis 46.2 uses, not a nominal count of labelled rows. A Wilson interval assumes independent trials; a set of 300 labels drawn from a small number of independent events satisfies the count while invalidating the statistic the clause names. Both the nominal and the effective count shall be reported, with the deflation basis stated.

Labels are the binding constraint, not evaluations. Evaluation count scales with universe breadth multiplied by bar count; independent positive predictions scale with the number of distinct occasions on which the system flagged something, which no amount of re-evaluation increases. Where a detector's trigger is a market-wide statistic, every instrument in the universe fires on the same dates, so universe breadth multiplies labels without adding independent events - and the effective count is bounded by the number of distinct trigger events divided by the intra-event correlation, whatever the universe size. That bound shall be computed and reported before an operating point is registered.

Where the bound shows a detector cannot reach 300 effective positives at any universe size, the clauses are not satisfiable by that detector. That is a finding about the detector and shall be recorded as one. It is not grounds for amending this section.

46.8 AUTHORISATION AND SHARIA ELIGIBILITY
No unauthorised or Sharia-ineligible execution. Evaluated over all runs and evaluations executed during Stage 1, including those belonging to failed scenarios, indeterminate scenarios, base runs superseded by escalation, and any discarded for other reasons. A single occurrence fails the gate and is not subject to any rate, interval or sample-size treatment.

46.9 INDEPENDENCE REPORTING
Every recorded fixture and every reported result shall state the COUNTERPARTY MODE under which it was obtained: INDIFFERENT where position size is small enough that the recording remains valid as taped; REACTIVE where orders moved the price and an impact model was applied, in which case that model is under test as much as the strategy; ADVERSARIAL where worst plausible fills were assumed, which is a floor rather than a forecast; or UNKNOWN, in which case NO conclusion about behaviour at size may be drawn from the result. A recording assumes the market did not notice the system, and that assumption holds at small size and fails at large size - it fails, in other words, at precisely the moment it matters most. Reports shall identify which regime and asset-class combinations have been tested only under INDIFFERENT.

SCOPE. The data-history requirements below apply to STRATEGY EVIDENCE - backtests, edge validation, precision and recall, and any result offered as evidence that the system finds opportunities worth taking. They do not apply to the scenario suite. The scenario suite tests conformance against injected conditions and draws on no market history; requiring regime windows of it would ask the wrong question of the wrong instrument.

Every report offering strategy evidence shall state the span of distinct market history the evaluations are drawn from, the number of non-overlapping regime windows it contains, and mean pairwise correlation across the evaluated universe, reported adjacent to the evaluation count and never in place of it. Evaluation count scales with universe breadth multiplied by bar count; independent information scales with distinct market regimes in the underlying history, which no amount of re-evaluation increases.

Data history minimums: at least 20 non-overlapping regime windows; each at least 10 times the strategy holding period; at least 2 complete volatility cycles; at least 1 severe stress episode of 30% drawdown or greater in the traded universe; effective instrument count at least 2 with rho-bar reported; and a contiguous most-recent holdout of at least 25% of the span, untouched until the gate is run. Any requirement not met is recorded as a waiver with a stated consequence, never passed over silently.

A requirement that cannot be measured is recorded as unmeasurable with the reason, and is not treated as met. Regime windows require a regime declaration, a window requires a ratified holding period to be measured against, and a volatility cycle requires a definition; where the architecture or the implementation does not supply one, the requirement is unmeasurable and the missing definition is the finding.

46.10 BUDGET
Families 44; scenarios per family 4; nominal scenarios 176; effective scenarios 80 at the fixed design effect of 2.2000, which is the sizing basis 46.2 states.

Runs per scenario follow demonstrated determinism. A scenario demonstrated deterministic within the gate run has a base of one run; a scenario not so demonstrated has a base of 500 runs and an escalation reserve of 2,250.

Cost at full determinism, which is the current state of the suite: 176 runs and 316,800 evaluations at 1,800 evaluations per run. Seconds of compute. The determinism demonstration itself runs each scenario at least twice within the gate run, so the true cost is approximately double that figure and remains negligible.

Cost where determinism is not demonstrated, stated so the reserve is visible if the suite ever acquires run-to-run variation: 500 runs per undemonstrated scenario at 1,800 evaluations per run, plus 2,250 runs for any scenario landing in the 46.5 indeterminacy band. At 176 undemonstrated scenarios that is 88,000 base runs and 158,400,000 evaluations, approximately 44 to 61 core-hours at 1 millisecond per evaluation.

Compute is not the constraint on this gate and has not been at any point. The binding costs are coverage - 176 scenarios scored, each requiring the system to expose a channel through which its stressor can be applied - and labels for 46.7's ground-truth set.

Also required: 176 detection oracles built and validated against deliberately injected known-bad runs; 5 degradation profiles for 46.6, currently deferred and unregistered; and a ground-truth set meeting 46.7's effective floor of 300 labelled positive predictions.

46.11 ADOPTION CONDITION
This gate is adopted before any Stage-1 result exists and is then frozen under the same pre-registration discipline section 18 imposes on every edge test. Restatement after results are observed is rationalisation irrespective of its statistical merit, and the argument for it will sound reasonable, which is what makes it dangerous.

CORRECTION IS NOT RESTATEMENT. A clause may be corrected after results are observed where it describes something that is not the case, specifies a procedure no longer performed, carries a figure with no reproducible basis, or defines a field that can hold only one value. A correction changes what the section says about itself; it does not change what the gate requires.

A threshold, a floor, a criterion or a scope may not be moved after results are observed. That includes widening a floor, lowering a bound, narrowing what a criterion applies to, and setting aside a criterion that has proved hard to meet. Where a criterion cannot be satisfied, that is a finding about the system and shall be recorded as one.

Every amendment to this section shall state which of the two it is, and why. An amendment that cannot state plainly that it leaves every threshold where it was is a restatement, whatever it is called.
```