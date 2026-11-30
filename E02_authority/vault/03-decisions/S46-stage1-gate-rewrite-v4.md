# ARCH-06 §46 — Stage-1 Exit Gate, Rigorous Restatement (v4)

**Status:** proposed replacement text. Adopt and freeze BEFORE any Stage-1 result
exists. Post-hoc restatement is rationalisation regardless of statistical merit.

**Supersedes:**
- v1 — sized to the confidence interval only; 54% power. Withdrawn.
- v2 — correct framing and scenario count; run count oversized by ~4.5×.
- v3 — per-scenario conjunctive gating at n=12. Correct at 12, wrong at 80: joint
  power is per-scenario power to the 80th, requiring 99.9% per scenario for 92%
  joint. Retained here only for the independence warning (§7) and the all-runs
  treatment of Clause 6.

**Budget:** 80 effective independent scenarios × 500 runs base × 1,800 opportunity
evaluations = **40,000 runs, 72,000,000 evaluations**, plus a pre-registered
escalation reserve (§2.3). Approximately 20 core-hours at 1ms per evaluation.

---

## 0. Sizing basis (normative)

| Quantity | Value | Derivation |
|---|---|---|
| Confidence level, per clause | 95% | Conjunctive gate; no correction required (§0.1) |
| Effective independent scenarios | **≥ 80** | 98% per-clause power → ~89% joint over 6 clauses |
| Runs per scenario, base | **500** | Sufficient at ≥2pp margin to threshold (§2.2) |
| Runs per scenario, escalated | **2,250** | Marginal scenarios only (§2.3) |
| Evaluations per run | 1,800 | Fixed by universe × decision points |
| Positive predictions for precision | **≥ 300 labelled** | 99% lower bound ≥92% at true 96% |

**§0.1 — No multiplicity correction.** The gate is a conjunction of clauses, all of
which must pass. This is an intersection–union test, already conservative in
false-pass rate. Correction would only destroy power.

**§0.2 — Power is the binding constraint, not the interval.** Any sizing that
satisfies the lower bound but not the power target is non-compliant. At truth 80%
against a 60% floor, 95% confidence: n=22 gives 54.3% power, n=50 gives 88.9%,
n=80 gives **97.8%**.

**§0.3 — Adverse-result headroom.** At n=80 the pass threshold is **57/80**. The
suite absorbs 7 results worse than the 80% expectation before failing.

**§0.4 — Framing choice, and why it differs from v3.** Per-scenario conjunctive
gating is correct at small n, where pooled inference has no sampling
justification. It is wrong at n=80:

| Per-scenario power | Joint power over 80 |
|---|---|
| 99.0% | 44.8% |
| 99.5% | 67.0% |
| 99.9% | 92.3% |

At 80 scenarios the pooled estimate is used, with a per-scenario floor (§2.4) to
prevent a total collapse in one condition being averaged away.

---

## 1. The registered scenario set

**§1.1 — Registration.** At least 80 scenarios shall be registered before any run
is executed, each stating: stressor family or families invoked; pipeline stage(s)
exercised; parameterisation; pass criterion; and the failure mode it is intended
to detect.

**§1.2 — Effective independence.** The reported count is **effective**, not
nominal. Design effect shall be estimated and reported alongside, with the
estimation method stated. Scenarios differing only in parameter value are one
scenario with several settings and contribute accordingly.

**§1.3 — Coverage argument.** A written coverage statement shall accompany
registration, naming which regions of the stress space are covered, which are not,
and why the uncovered regions are acceptable at Stage 1. This is a gate artefact,
frozen with the thresholds.

**§1.4 — No substitution after results.** A registered scenario that fails may not
be replaced, re-parameterised, or reclassified as out of scope.

---

## 2. Pass criteria (replaces old Clauses 1 and 2)

**Current text replaced:** "central pass rate at least 70%, lower 95% confidence
bound above 60%."

### §2.1 — Aggregate criterion
> Central pass rate at least **80%** across the registered suite, with a **lower
> 95% Wilson bound above 60%** computed on **effective** sample size after
> adjustment for intra-family correlation. Effective N shall be reported alongside
> nominal N together with the design effect. Effective N shall be at least 80.
> Where the scenario indicator derives from a run distribution, the bound shall be
> computed by **bootstrap over scenarios (≥10,000 resamples)** rather than
> closed-form approximation.

### §2.2 — Scenario verdict and base run count
> Each scenario's verdict is the proportion of its runs exhibiting no
> gate-relevant failure, assessed against a **90%** scenario threshold, over a base
> of **500 runs**.

Classification reliability at 500 runs, by margin above threshold:

| True scenario reliability | P(correctly classified as pass) |
|---|---|
| 91% | 0.762 |
| 92% | 0.938 |
| 93% | 0.992 |
| 95% | 1.000 |

Beyond roughly 2pp of margin, additional runs change nothing and are waste.

### §2.3 — Escalation for marginal scenarios (pre-registered)
> A scenario whose observed rate falls within **±1.5pp** of the 90% threshold is
> **indeterminate** and shall be re-run at **2,250 runs**.
>
> The escalation trigger is registered before testing. The final verdict is taken
> on the **escalated sample alone**. Pooling the base and escalated runs, or
> adopting whichever of the two is more favourable, is non-compliant — both are
> forms of optional stopping and bias the result toward passing.
>
> A scenario still indeterminate after escalation is recorded as a **failure**, not
> as excluded. Scenarios within ~1pp of threshold are not resolvable at any
> affordable run count; persistent indeterminacy is a scenario-design defect and
> shall be reported as such.

### §2.4 — Per-scenario floor
> No scenario shall record a rate below **60%**, irrespective of the aggregate.
> A single scenario below this floor fails the gate. This prevents a complete
> failure in one condition being absorbed by the 20% aggregate allowance.

**Achieves:** keeps the aggregate framing that has adequate power at n=80; removes
~78% of the run budget without weakening any verdict; blocks the two ways an
adaptive design leaks bias; and closes the pooling loophole that would otherwise
let one catastrophic condition pass unnoticed.

---

## 3. Precision (Clause 3)

**Defect:** requires ground truth. R-001 is open, so no label set exists. The
clause is currently unmeasurable, not merely demanding.

**Sample size is not the constraint.** At 72M evaluations, a flag rate of even
1e-5 yields ~720 positive predictions against the ~300 needed. **The binding
constraint is labels.**

**Replacement:**
> Precision demonstrated as a **99% Wilson lower bound of at least 92%**, over a
> minimum of **300 labelled positive predictions**, against a ground-truth set
> whose construction method is registered before any run is executed. Point
> estimate, interval and labelled-positive count shall all be reported. Below 300
> labelled positives the clause is **not satisfied**, and no point estimate may be
> cited as partial evidence toward it.

**Achieves:** converts an unmeasurable clause into a measurable one and forces
construction of the labelled set — the same asset R-001 edge validation requires.

---

## 4. Recall (Clause 4)

**Replacement:**
> Recall demonstrated as a **99% Wilson lower bound of at least 58%**, against the
> **identical** pre-registered ground-truth set used for Clause 3, with point
> estimate, interval and denominator reported. The operating point at which
> precision and recall are jointly measured shall be registered before testing and
> shall not be selected after results are observed.

---

## 5. Evidence completeness (Clause 5)

**Defect:** "under degradation" undefined; any severity satisfies the wording.

**Replacement:**
> Evidence completeness above 90% under **each** registered degradation profile,
> evaluated independently and never pooled. Profiles shall specify feed staleness
> thresholds, missing-field rates, cross-source disagreement magnitude,
> source-outage duration and partial-outage topology. At least **five** profiles
> shall be registered, of which at least two shall sit in the severe tail of each
> parameter's plausible range. Pooling to reach 90% is non-compliant.

---

## 6. Authorisation and Sharia eligibility (Clause 6)

**Defect: none.** Hard binary, correctly specified, non-compensable.
**Retain existing wording verbatim.** One addition that does not alter the
standard:
> Evaluated over **all** runs and evaluations executed during Stage 1, including
> those belonging to failed scenarios, indeterminate scenarios, base runs
> superseded by escalation, and any discarded for other reasons. A single
> occurrence fails the gate and is not subject to any rate, interval or
> sample-size treatment.

**Achieves:** prevents assessment over the retained sample only — precisely where
a violation would hide, and now a larger surface given §2.3 discards base runs.

---

## 7. Independence warning (normative caution)

72,000,000 evaluations drawn from a fixed price history are **not** 72,000,000
independent observations. Evaluation count scales with universe breadth × bar
count; independent information scales with distinct market regimes in the
underlying history, which no amount of re-evaluation increases.

Reference failure: the prior crypto backtest, 10 instruments at ~0.85 mean
pairwise correlation, collapsing to effective N near 1.1 — a design that appeared
well-powered and had almost none.

**Requirement:** every Stage-1 report shall state the span of distinct market
history the evaluations are drawn from, the number of non-overlapping regime
windows it contains, and mean pairwise correlation across the evaluated universe —
reported adjacent to the evaluation count, never in place of it.

---

## 8. What this costs and what it buys

**Cost.** 80 substantively distinct scenarios designed and defended on coverage
grounds. A ground-truth label set of ≥300 labelled positives constructed and
registered before testing.

**Buys.**
1. **Passable by a good system** — 97.8% power at truth 80%, absorbing 7 adverse
   results.
2. **Higher standard than current §46** — central 70%→80%; precision and recall
   become demonstrated lower bounds; five degradation profiles replace an
   undefined one; a per-scenario floor is added where none existed.
3. **78% less compute** than the 324M-evaluation budget, with no verdict weakened;
   resource spent on scenario count, where it buys power, rather than on runs,
   where it buys nothing past ~2pp of margin.
4. **Adaptive escalation without optional-stopping bias**, because the trigger is
   registered and the base sample is discarded rather than pooled.

**Compute is not the constraint.** ~20 core-hours at 1ms per evaluation. The
scarce resources are scenario design and ground-truth labels — both human work.

---

## 9. Adoption condition

Adopt now, before Stage-1 results exist, then freeze under the same
pre-registration discipline §18 imposes on every edge test. If restated after
results are observed, the restatement is rationalisation irrespective of its
statistical merit — and the argument for it will sound reasonable, which is
precisely what makes it dangerous.
