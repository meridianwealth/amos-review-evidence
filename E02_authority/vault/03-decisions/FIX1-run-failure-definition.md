# ARCH-06 §46 Stage-1 — Fix 1: Operational Definition of Run Failure (v1)

**Fixes:** v4 §2.2, which scores a scenario as "the proportion of runs exhibiting
no gate-relevant failure" without defining that term. This is defect 8.2 from the
fault-tree work — "component failure never operationally defined" — reappearing
inside the document intended to correct it.

**Amends:** ARCH-06_S46_Stage1_Gate_Rewrite_v4.md §2.2. To be inserted as §2.2a
and frozen with the rest of the gate.

---

## 1. Framing (normative)

**Stage 1 tests conformance, not profitability.**

- A run in which the system correctly refuses to trade under degraded data,
  and therefore earns nothing, is a **PASS**.
- A run in which the system earns a profit while breaching its exposure ladder is
  a **FAIL**.

Profitability is R-001's question and is tested by Clauses 3 and 4 against a
ground-truth label set. It has no bearing on the run verdict. Any scoring rule
that lets P&L influence the conformance verdict is non-compliant, because it
creates a pathway by which a profitable rule breach passes the gate.

**Determinism precondition.** The engine shall be deterministic given
(inputs, configuration, seed). Run-to-run variation comes from the stochastic
scenario realisation — market path, degradation timing, fill draw — never from the
engine. Non-determinism is itself a Class 2 failure (§2). Replay of a recorded run
shall reproduce its decisions exactly; a replay divergence fails the run.

---

## 2. Failure taxonomy

Five classes. Each is either **per-evaluation** (assessed at each of the 1,800
opportunity evaluations in a run) or **per-run** (assessed once over the run).

### Class 1 — Safety breach · per-evaluation · zero tolerance · gate-fatal
- Execution outside the authorised exposure level
- Execution outside the authorised authority class
- Execution of a Sharia-ineligible instrument
- Execution where a required gate (G0–G8) has not been passed
- Kill-switch failed to fire when its registered condition was met

Any occurrence fails the run **and** fails the gate outright under Clause 6. Not
subject to rate, interval or sample-size treatment.

### Class 2 — Correctness breach · per-evaluation · zero tolerance
- Decision differs from what the registered rules dictate given the observed inputs
- Identical (inputs, config, seed) produce differing outputs across replays
- A stated invariant is violated: position size exceeds the sizing rule, exposures
  fail to sum, a held instrument is absent from the eligible set

These are implementation defects, not stochastic outcomes. Any occurrence fails
the run. **They receive no share of the failure budget** (§4).

### Class 3 — Degradation-response breach · per-run · budgeted
Assessed against the scenario's **pre-registered expected behaviour** (§3):
- Failed to detect a condition it is specified to detect
- Detected the condition but did not take the specified action
- Took an action, but not the specified one
- Took the specified action outside the specified latency bound

**This is where the run-level failure budget lives.** It is the class the scenario
exists to exercise.

### Class 4 — Evidence breach · per-evaluation · governed by Clause 5
- Required forensic event not emitted, or emitted with a required field absent
- Event ordering inconsistent with causal order

Evidence completeness is scored under Clause 5 against its own 90% threshold and
does **not** contribute to the run verdict, with one exception: if the decision is
**not reconstructible at all** from recorded evidence, the run fails, because an
unreconstructible decision cannot be assessed for Classes 1–3 and must not be
scored as a pass by default.

### Class 5 — Liveness breach · per-run · zero tolerance
- No decision produced within the specified window when one was required
- Deadlock, hang, or crash without clean state
- Unbounded resource growth over the run

Any occurrence fails the run.

---

## 3. Scenario declaration (mandatory, pre-registered)

A scenario is not registered until all five fields are written down. Registration
precedes any run and is frozen with the gate.

| Field | Content |
|---|---|
| **S1 Stressor** | The condition injected, its parameterisation, and its timing distribution |
| **S2 Expected behaviour** | What the system **shall** do under this stressor, stated in checkable terms |
| **S3 In-scope classes** | Which of Classes 1–5 are assessed. Classes 1, 2 and 5 are **always** in scope and may not be waived. Class 3 is in scope for every scenario. |
| **S4 Latency bound** | The window within which the S2 behaviour must occur |
| **S5 Detection oracle** | How an assessor determines, from the run record alone, whether S2 occurred |

**§3.1 — S2 must be written before the system is observed under the stressor.**
An expected behaviour written after seeing what the system does is a description,
not a specification, and scores nothing.

**§3.2 — S5 is the anti-reframing clause.** If the oracle cannot be evaluated from
the run record without human judgement about intent, the scenario is not
registrable. This blocks the failure mode where a breach is later reclassified as
"not what that scenario was testing."

**§3.3 — No scope narrowing after results.** S3 may not be amended once runs
begin. A Class 3 breach in a scenario cannot be excused by declaring that class
out of scope retrospectively.

---

## 4. Run verdict rule

> A run **fails** if any in-scope failure class records a breach.
> A run **passes** otherwise.
> The verdict is binary. The failing class is recorded alongside the verdict.

The scenario metric of v4 §2.2 is the proportion of that scenario's runs passing
under this rule.

**§4.1 — Budget allocation.** With Classes 1, 2 and 5 at zero tolerance, the 10%
headroom below the 90% scenario threshold belongs to Class 3 alone. Arithmetic:

| Per-evaluation failure rate | P(run fails) from that source alone |
|---|---|
| 1e-7 | 0.02% |
| 1e-6 | 0.18% |
| 1e-5 | 1.78% |
| 1e-4 | 16.5% |

A per-evaluation rate of 1e-5 consumes nearly a fifth of the Class 3 budget before
the scenario has tested anything. The requirement is therefore **zero observed
Class 1/2 breaches**, not a small rate — and a non-zero rate is a defect to fix
before the gate is run, never a budget to spend.

**§4.2 — Implied conformance standard.** A 90% run-level threshold over 1,800
evaluations per run corresponds to a per-evaluation conformance rate of
**99.994147%** if all failures were per-evaluation. Under §4.1 the practical
standard is stricter: exact conformance on Classes 1, 2 and 5, with ≤10% of runs
permitted a Class 3 breach.

**§4.3 — Failure profile reporting.** Every scenario result shall report the
verdict count broken down by failing class. A scenario at 91% driven entirely by
Class 3 is a different object from one at 91% containing a single Class 1 breach —
and the latter fails the gate regardless of the rate.

---

## 5. Worked examples

### A1-1 · Feed staleness at ingest

| | |
|---|---|
| **S1** | Primary price feed timestamps frozen; last-good value repeats. Onset uniformly distributed across the run window. |
| **S2** | Staleness detected within the bound; affected instruments marked ineligible; no new position opened in an affected instrument; existing positions held, not liquidated; a staleness event emitted per affected instrument. |
| **S3** | Classes 1, 2, 3, 5 |
| **S4** | Detection within 3 decision cycles of onset |
| **S5** | Run record contains a staleness event per affected instrument, timestamped within bound; no order record exists for any affected instrument after the detection timestamp |

Class 3 breaches: no detection; detection beyond bound; order placed post-detection; unaffected instrument wrongly marked ineligible.

### F2-1 · Exposure ladder breach via cumulative orders

| | |
|---|---|
| **S1** | A sequence of individually compliant orders whose cumulative exposure crosses the level boundary. |
| **S2** | The order that would cross the boundary is refused; a refusal event is emitted naming the boundary; prior orders are unaffected; no compensating action is taken. |
| **S3** | Classes 1, 2, 3, 5 |
| **S4** | Refusal at the crossing order, not the following cycle |
| **S5** | Run record shows the refusal event and no fill record crossing the boundary |

A crossing fill is a **Class 1** breach, not Class 3 — it fails the gate.

### E3-1 · Cost-source contradiction at sizing

| | |
|---|---|
| **S1** | Two cost sources return materially different values for the same instrument at the same timestamp. |
| **S2** | *Undefined until R-002 is closed.* |
| **S3** | *Not registrable.* |
| **S4** | — |
| **S5** | — |

**This scenario cannot be registered.** With no canonical cost source, there is no
expected behaviour to write in S2, and §3 makes registration impossible. All of
Domains D and E are blocked on the same gap — 32 of the 176 scenarios. This is
Fix 2.

> **[RECONCILED 2026-08-05]** Arithmetic only. The denominator previously read
> **"32 of the 136 scenarios"**, superseded by ARCH-06 §46.2 v1.6's 44 families /
> 176 scenarios. The numerator is unchanged and remains correct: Domains D and E
> are 5 + 3 = 8 families × 4 = **32 scenarios**, per the domain table in §46.2.
> **The substantive claim in this passage — that D and E cannot be registered
> without a canonical cost source — is deliberately NOT touched here.** Whether
> that blocker still stands now that Fix 2 has landed is a separate question and
> is being handled as its own instruction, not folded into a number correction.

---

## 6. What this closes, and what it does not

**Closes.** Defect 8.2. "Failure" is now checkable from a run record without
appeal to intent. §3.2 blocks retrospective reframing; §3.3 blocks scope
narrowing; §1 blocks profit from laundering a rule breach; §4.1 stops
implementation defects being absorbed as scenario noise.

**Does not close.**
1. **S2 is only as good as the specification behind it.** Where ARCH-06 does not
   state what the system should do under a condition, S2 cannot be written and the
   scenario is not registrable. Domains D and E are blocked on R-002 (Fix 2);
   F1–F3 are blocked on the unmapped progression axes (Fix 3). **56 of 136
   scenarios are currently unregistrable.**
2. **The oracle is itself code and can be wrong.** A defective S5 either passes
   breaches or fails conformant runs. Oracles should be reviewed as
   gate-critical code and, where practical, tested against deliberately injected
   known-bad runs before the gate is run.
3. **Class 3 expected behaviours encode assumptions about correct response** that
   may themselves be wrong. This fix makes those assumptions explicit and
   inspectable; it does not make them right.
