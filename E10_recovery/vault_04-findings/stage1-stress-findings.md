# ARCH-06 Stage-1 Stress Findings — v1 (for review)

**Status:** analysis of ARCH-06 v1.0 as a design. No implementation exists, therefore no figure in this document is measured.
**Scope:** Stage 1 (Early Proof of Value) only. Stages 0, 2, 3, 4 not yet analysed.
**Purpose:** establish which findings are strong enough to set the critical path of the Stage-1 milestone chart.

---

## 1. Reading convention

Every figure in this document carries two tags. Nothing is stated without both.

### 1.1 Orientation — success or failure

| Tag | Meaning |
|---|---|
| **[S]** | **Success rate.** Proportion that PASS. Higher is better. |
| **[F]** | **Failure rate.** Proportion that FAIL. Higher is worse. |

This matters because ARCH-06 and this analysis mix the two. §46 pass rates are **[S]**. Component reliability priors are **[F]**. A figure of 0.09 means opposite things in the two contexts. Where both are useful, both are given.

### 1.2 Provenance — where the number came from

| Tag | Meaning | Trustworthy? |
|---|---|---|
| **[M]** | **Measured** from a running system. | Yes — none exist yet |
| **[A]** | **Arithmetic.** Follows from statistical identities alone. No assumption about ARCH-06's internals. | Yes — check the maths |
| **[X]** | **Cited** from ARCH-06 v1.0. | Only as a record of what the document claims |
| **[D]** | **Declared.** An input chosen by judgement. | It is an assumption, not a finding |
| **[C]** | **Computed** from [D] inputs. Inherits every weakness of those inputs. | Ratios only; never levels |

**The single most important line in this document:** there are currently **no [M] figures anywhere**. Nothing has been measured, because nothing has been built.

### 1.3 Projection status

| Tag | Meaning |
|---|---|
| **CURRENT** | Describes the system as it stands. |
| **PROJECTED** | Describes a hypothetical state after a change. Always paired with the change that produces it. |
| **REQUIRED** | A threshold ARCH-06 sets. Not a description of anything. |

---

## 2. Evidence inventory

| Question | Available now? |
|---|---|
| What is the measured Stage-1 pass rate? | **No.** No implementation. |
| What is the measured per-component failure rate? | **No.** |
| Can the §46 Stage-1 gate be met by any test suite? | **Yes** — pure sample-size arithmetic, §4 below. |
| Which component dominates the failure model? | **Conditionally** — depends on declared priors, §5. |
| Does the architecture contradict itself? | **Yes**, in at least two places, §6. |

---

## 3. Baseline figures — fully labelled

There is no single "current pass rate". There are two candidate figures which disagree by a factor of 5.7.

| Figure | Orientation | Provenance | Status | Source |
|---|---|---|---|---|
| 38.9% pass / 61.1% fail | **[S]** / **[F]** | **[X]** | CURRENT (claimed) | ARCH-06 §46. The document itself labels this design evidence, not runtime validation. |
| 6.8% pass / 93.2% fail | **[S]** / **[F]** | **[C]** | CURRENT (modelled) | Fault-tree model, this analysis. Function of declared priors. |
| ≥70% pass | **[S]** | **[X]** | **REQUIRED** | ARCH-06 §46 Stage-1 target. |
| Lower 95% bound >60% | **[S]** | **[X]** | **REQUIRED** | ARCH-06 §46 Stage-1 target. |

**Neither current figure should be quoted as the pass rate.** One is the document's own synthetic estimate; the other is mine. Both are conditional on unmeasured assumptions.

### 3.1 Declared priors behind the 6.8% [C]

All **[F]**, all **[D]**, all before stress amplification. These are inputs, not findings.

| Component | Baseline failure **[F][D]** |
|---|---|
| COMP-006 Decision Kernel | 0.15 |
| COMP-005 Opportunity & Edge Laboratory | 0.12 |
| COMP-008 Paper & Replay Runtime | 0.11 |
| COMP-004 Data Qualification | 0.10 |
| COMP-001 Mission & Governance Core | 0.09 |
| COMP-002 Canonical Registry | 0.08 |
| COMP-012 Learning & Evolution | 0.08 |
| COMP-003 Knowledge & Assurance | 0.07 |
| COMP-010 Observability & Evidence Ledger | 0.07 |
| COMP-007 Execution Permission & Planner | 0.06 |
| Mean | 0.093 |

---

## 4. Finding 1 — the §46 Stage-1 gate cannot be passed *[A — strongest finding]*

This is **arithmetic**. It contains no assumption about ARCH-06's internals and does not depend on any prior in §3.1.

### 4.1 The requirement

§46 requires central pass rate ≥70% **[S][X] REQUIRED** *and* lower 95% bound >60% **[S][X] REQUIRED**.

### 4.2 Sample size needed

| Method | Independent scenarios required **[A]** |
|---|---|
| Normal approximation | 81 |
| **Wilson interval (what you would actually report)** | **88** |

*Correction: earlier analysis in this thread quoted 81. That was the normal approximation. The correct figure is 88.*

### 4.3 What real suite designs deliver

Stress scenarios built as families-with-variants share a stress vector within each family, so nominal count overstates independent count.

| Suite design | Nominal N | Design effect **[C]** | Effective N **[C]** | Lower 95% bound if central were 70% **[A]** | vs REQUIRED >60% |
|---|---|---|---|---|---|
| 3 families × 30 variants, tight | 90 | 3.0 | 30.2 | **52.1%** **[S]** | FAILS |
| 3 families × 30 variants, loose | 90 | 2.8 | 31.8 | **51.4%** **[S]** | FAILS |
| 10 families × 9 variants | 90 | 1.5 | 58.1 | **58.0%** **[S]** | FAILS |
| 30 families × 3 variants | 90 | 1.1 | 83.1 | **59.3%** **[S]** | FAILS |
| 90 families × 1 variant (fully independent) | 90 | 1.0 | 91.0 | **60.3%** **[S]** | passes by 0.3pp |

### 4.4 Reading

ARCH-06 names exactly **three** Stage-1 stressors (data degradation, regime shift, governance stress). A suite built naturally from three families is the first row: **effective N ≈ 30, lower bound 52.1% [S]**, against a >60% requirement.

Only a fully independent 90-scenario design clears the bar, by 0.3 percentage points — no margin for a single adverse scenario.

**Conclusion:** the gate as written is unachievable under any realistic suite design. This holds regardless of how good the system is.

---

## 5. Finding 2 — COMP-006 dominates the failure model *[C — conditional]*

Everything in this section is **[C]** and inherits the §3.1 priors. **Use the ranking and the ratios. Do not use the levels.**

### 5.1 Ranking stability

Under ±40% jitter on every declared prior, COMP-006 ranked first by fix-one impact in **92% of 300 runs [C]**. COMP-005 5%, COMP-001 3%.

### 5.2 Why the multiplier is reported, not percentage points

COMP-006 at a 50% fix, across 200 perturbed-prior runs:

| Measure | Central **[C]** | 5–95% range | Relative spread |
|---|---|---|---|
| Percentage-point change **[S]** | +3.0pp | +1.7 to +4.4 | ±45% |
| Survival multiplier **[S]** | ×1.45 | 1.25 to 1.70 | ±16% |

The pp figure inherits all the uncertainty of a baseline that is not itself evidence. **All projections below are multipliers.**

### 5.3 Structural argument, independent of the model

The ranking would be worth acting on even if the Monte Carlo were discarded entirely:

- COMP-006 is the **only** component sitting on both gates §46 names as Stage 1's weakness (precision and recall).
- Its enabling dependency — a single canonical cost source — is recorded as **open P0 debt** (R-002) in ARCH-06's own register.

That argument is textual and checkable against the document. It does not need a probability model.

---

## 6. Finding 3 — internal contradictions *[X / C]*

| # | Contradiction | Evidence |
|---|---|---|
| 6.1 | §46 reports 38.9% **[S][X]** for Stage 1 and names stress as Stage 1's weakness. Reproducing 38.9% requires every component to fail ≤9% **[F][C]** *under combined stress* — i.e. that stress barely bites. The figure contradicts the weakness it describes. | §46 vs §46 |
| 6.2 | Four progression axes exist — 5 stages, 9 gates (G0–G8), 6 exposure levels, 6 authority classes (A0–A5) — and only the gate axis is partially mapped to stages. No text states which exposure level or authority class a given stage permits. | §12, §21, §40, §43 |

6.2 is unquantified and is the higher-stakes item: it is where authority escalation without a gate would hide.

---

## 7. Proposed changes, with projections

Projections are **[C]**, model-relative, and stated as multipliers on the modelled survival rate. **A multiplier is not a promise about the real system.**

### 7.1 Class 1 — raise system reliability. Projection available.

| ID | Change | Stage | PROJECTED effect **[S][C]** |
|---|---|---|---|
| A1 | Collapse cost sources to one canonical registry (closes R-002) | 0 → unblocks 1 | **×1.14 to ×1.46**, depending on what share of COMP-006 failure the cost contradiction accounts for (15%→50%). Modelled: 6.8% → 7.7%–9.9% **[S]** |
| A3 | Gate-achievability audit, Stages 0/2/3/4 | 0,2,3,4 | Not projectable until run |
| — | A1 + COMP-005 + COMP-001, each at 50% fix | 1 | **×2.15**. Modelled: 6.8% → 14.6% **[S]** |

Marginal contributions in the stacked case: +3.0pp, then +2.4pp, then +2.4pp **[S][C]**.

> **Correction to earlier analysis:** the +6.1pp previously quoted for COMP-006 assumed a *perfect* fix and is an upper bound, not a projection. At a realistic 50% fix it is +3.0pp (×1.45).

### 7.2 Class 2 — fix the measurement. **No projection, by construction.**

| ID | Change | Stage | Why no projection |
|---|---|---|---|
| A2 | Restate the §46 Stage-1 gate | 1 | Changes the threshold, not the system. Booking an increase here is improving the score by moving the goalposts — the failure mode §8 rejects. |
| B2 | Detection power + effective N as mandatory §18 pre-registration fields | 1 | Changes what is recorded about a test, not whether components hold. |
| B3 | Effective N as a canonical object property in COMP-002 | 0 | As above. |
| B4 | Stage-1 throughput exit criterion (k effective hypotheses/month) | 1 | Adds a criterion; does not alter reliability. |

Their value is that afterwards the pass rate means something. That value is real and is not expressible as a delta.

### 7.3 Class 3 — **lowers** the measured rate, and should

| ID | Change | PROJECTED effect **[S][C]** |
|---|---|---|
| A4 | Map the four progression axes to each other; find paths where exposure or authority escalates without passing a gate | **×0.98 to ×0.90.** Modelled: 6.8% → 6.7%, 6.4%, 6.1% **[S]** at escape-path probabilities of 2%, 5%, 10% **[F][D]** |

A4 repairs nothing. It reveals. If it finds an escape path, the authority gate was being scored too generously and the honest rate is lower.

**A4 must never be booked as a projected increase.** Any weighting scheme that ranks changes by projected pass-rate gain will deprioritise A4 — and A4 is the only item where being wrong costs real money rather than time.

### 7.4 Class 4 — outside this model

| ID | Change | Why outside |
|---|---|---|
| B1 | Conviction rate as a first-class object, five decomposed terms | Moves confidence in the *edge verdict*, not the stress pass rate. |
| B5 | Specify COMP-005 to parity with §12–§16 | As above. |
| C1 | Map the existing six-table schema into ARCH-06 components | Integration work; no stress-model effect. |

### 7.5 Summary

Of eleven register items: **2 carry projections, 4 deliberately carry none, 1 projects negative, 3 sit outside the model, 1 is pending.**

A chart weighted by projected pass-rate gain would concentrate on two items and deprioritise both the authority audit and every measurement fix. That is the empirical case for weighting by conviction-rate contribution instead.

---

## 8. Known defects in this analysis

Stated so they are attacked directly rather than discovered later.

| # | Defect | Consequence |
|---|---|---|
| 8.1 | The modelled baseline scales with **component count**, not with engineering quality. Ten components in series gives 6.8% **[S][C]**; five would give ~25%, twenty ~1%. Ten is an artefact of how ARCH-06 carved its catalogue. | The 6.8% level is not meaningful. Ratios are less affected but not immune. |
| 8.2 | "Component failure" is **never defined** — crash, wrong answer, or graceful degradation. | The [D] priors have no operational referent. |
| 8.3 | §46 gates are **continuous metrics with thresholds** (precision ≥92%, recall ≥58%). The model treats them as conjunctions of component uptime. Precision is a property of an output distribution, not of uptime. | The gate mapping is wrong at the concept level. |
| 8.4 | The ±40% jitter test in §5.2 varies prior **values** while holding **structure** fixed. Given 8.1–8.3, structure is the weaker link. | Multiplier stability is overstated. |
| 8.5 | The §6.1 inversion uses the same ten-component series assumption. | Weaker than presented earlier in this thread. |

**Section 4 is unaffected by every defect above.** It uses no component priors and no fault-tree structure.

---

## 9. Recommended next actions

1. **Adopt A2.** The §46 Stage-1 gate is unachievable (§4). Restate it before any milestone targets it.
2. **Run A4.** Unquantified, highest stakes, projects negative — it will be under-prioritised by any scoring scheme.
3. **Close A1 / R-002.** Cheap, mechanical, gates the top-ranked component on both the model and the structural argument.
4. **Stop modelling pass rates.** Pre-implementation there is nothing to measure; substituting an invented distribution produces exactly the false precision R-007 warns against. Build the dependency graph (combinatorial, checkable), extend §4's method to all five stages (arithmetic), and complete the contradiction audit (textual). Measure the pass rate at Stage-0 conformance.

---

## 10. Review checklist

- [ ] Is the §4 sample-size arithmetic correct? *(Wilson n=88; check independently)*
- [ ] Are the six modelled gates the right decomposition of §41 — or is defect 8.3 fatal to §5?
- [ ] Should COMP-004's fallback share the data-degradation driver as heavily as declared?
- [ ] Are the §3.1 priors defensible, and against what definition of "failure" (defect 8.2)?
- [ ] Is the Class 1 / 2 / 3 / 4 split of §7 right, or does an item sit in the wrong class?
- [ ] Does §7.5 justify weighting the chart by conviction rate rather than pass rate?
