# ARCH-06 §46 Stage-1 — Scenario Register & Data History Requirement (v1)

**Companion to:** ARCH-06_S46_Stage1_Gate_Rewrite_v4.md
**Purpose:** supplies the two artefacts §1.2 and §7 of v4 require — a registered
scenario set with a coverage argument, and a stated minimum on distinct market
history.

**Provenance note.** Part 1 (scenario register) is derived from the ARCH-06
component and stressor catalogue and is a recommendation ready for adoption.
Part 2 (data history) is a **requirement specification, not a report** — the span
of history actually available is a fact about the deployment that must be measured
and entered, not assumed. Where Part 2 states a number it is a minimum to be met
or explicitly waived, never a claim that it has been met.

---

# Part 1 — Scenario register

> ## ⚠ PART 1 IS SUPERSEDED — RETAINED AS HISTORICAL ONLY
>
> **[SUPERSEDED 2026-08-05]** Everything in Part 1 below — the 34-family
> structure, the 136-scenario count, the family enumeration in §1.2, and the
> coverage argument in §1.3 — describes the **v1.1/v1.2 provisional sizing**.
> It has been superseded twice since: by ARCH-06 §46.2's **v1.4** amendment
> (a 35th family, D7 adaptive proposal containment → 35 families / 140
> scenarios) and then by **v1.6** (→ **44 families / 176 scenarios**, adding
> domains H, J and K from a coverage analysis of the first 140).
>
> **CANONICAL SOURCE FOR THE CURRENT STRUCTURE: `02-scenarios/`.** That is
> where the 44 families actually exist, built and validated — not a proposal.
> Do not reconstruct the structure from Part 1 below, and do not rewrite Part
> 1 to match: a second canonical description of the same structure is the
> two-sources-of-truth defect this reconciliation exists to remove.
>
> | Domain | File | Families | Scenarios |
> |---|---|---|---|
> | A data integrity, B data availability, C market regime | `00-scenarios-index.md` (+ `domain-C-revisions.md`) | 16 | 64 |
> | D execution and microstructure | `domain-D-execution-microstructure.md` | 5 | 20 |
> | E cost and economics | `domain-E-cost-economics.md` | 3 | 12 |
> | F governance and authority (D7 is family F7) | `domain-F-governance.md` | 7 | 28 |
> | G operational and lifecycle | `domain-G-operational-lifecycle.md` | 4 | 16 |
> | H signal/portfolio, J time/arithmetic, K evidence/learning | `domains-HJK-signal-time-evidence.md` | 9 | 36 |
> | **Total** | | **44** | **176** |
>
> Those files total 429 validation checks, matching §46.2's stated total
> exactly. The governing budget is ARCH-06 **§46.10**, reconciled 2026-08-05
> to 88,000 base runs and 158,400,000 evaluations; **§3 "Consolidated budget"
> at the end of this document is likewise superseded** and is marked there.
>
> **Retained rather than deleted** because it records why the sizing grew:
> §46.2's v1.3 amendment found that ICC measured from binary verdicts
> under-reports clustering by roughly half, inflating effective N and
> flattering the design. Part 1 is the design that finding corrected.
>
> **PART 2 (data history requirement, R1–R6) IS NOT SUPERSEDED** and remains
> fully live — it constrains market history, not scenario count, and is
> unaffected by any of this.

## 1.1 Sizing: nominal vs effective

v4 §1.2 requires **80 effective** independent scenarios. Nominal count is not
effective count. With design effect `DEFF = 1 + (m−1)·ICC`, where m is scenarios
per family and ICC the within-family correlation:

| Structure (~84 nominal) | ICC 0.05 | ICC 0.10 | ICC 0.20 |
|---|---|---|---|
| 3 families × 28 | 35.7 | 22.7 | 13.1 |
| 7 families × 12 | 54.2 | 40.0 | 26.2 |
| 14 families × 6 | 67.2 | 56.0 | 42.0 |
| 28 families × 3 | 76.4 | 70.0 | 60.0 |

**Family size is the dominant term.** ARCH-06's three named stressor families are
the worst available structure: a 3 × 28 design yields effective 23 at ICC 0.10.

**Adopted structure: 34 families × 4 scenarios = 136 nominal.** ⚠ **[SUPERSEDED 2026-08-05 — current: 44 families × 4 = 176 nominal. Canonical structure lives in `02-scenarios/`; governing budget is ARCH-06 §46.10.]**

| ICC | DEFF at m=4 | Effective N |
|---|---|---|
| 0.05 | 1.15 | 111 |
| 0.10 | 1.30 | 98 |
| 0.20 | 1.60 | **85** |

Holds the 80-effective floor even at ICC 0.20. Budget at 500 runs per scenario:
**68,000 runs, 122,400,000 evaluations.** ⚠ **[SUPERSEDED 2026-08-05 — current: 88,000 base runs, 158,400,000 evaluations (worst case 121,250 / 218.3M with escalation), per ARCH-06 §46.10.]**

**§1.1.1 — ICC shall be measured, not assumed.** The 0.20 planning value is a
design margin. After the first full pass, realised within-family correlation shall
be estimated from the run outcomes and effective N recomputed. If realised
effective N falls below 80, additional families shall be registered — never
additional variants within existing families, which do not help.

## 1.2 The 34 families ⚠ [SUPERSEDED — the built set is 44 families, in `02-scenarios/`]

Each family contributes 4 scenarios. The four are differentiated by the axis named
in the right-hand column — a genuinely different failure surface, not a parameter
sweep (v4 §1.3).

### Domain A — Data integrity (6 families)

| # | Family | The 4 scenarios vary by |
|---|---|---|
| A1 | Feed staleness | pipeline stage at which staleness bites: ingest, signal, sizing, execution |
| A2 | Missing fields / partial records | field class: price, volume, reference, eligibility |
| A3 | Cross-source disagreement | disagreement type: magnitude, sign, timing, presence |
| A4 | Silent corruption (plausible but wrong) | corruption locus: single instrument, universe-wide, tail-only, intermittent |
| A5 | Timestamp & ordering faults | clock skew, out-of-order delivery, duplicate delivery, gap in sequence |
| A6 | Reference & corporate-action errors | split, dividend, ticker change, delisting |

### Domain B — Data availability (4 families)

| # | Family | The 4 scenarios vary by |
|---|---|---|
| B1 | Complete source outage | outage timing relative to decision: pre-signal, mid-signal, pre-execution, mid-execution |
| B2 | Partial-universe outage | affected subset: random, liquid-only, illiquid-only, correlated cluster |
| B3 | Intermittent / flapping availability | flap frequency band and recovery behaviour |
| B4 | Recovery & backfill correctness | backfill ordering, backfill overlap, backfill gap, backfill with revision |

### Domain C — Market regime (6 families)

| # | Family | The 4 scenarios vary by |
|---|---|---|
| C1 | Volatility regime transition | low→high, high→low, sustained high, oscillating |
| C2 | Correlation structure breakdown | pairwise collapse, cluster formation, sign flip, dispersion spike |
| C3 | Liquidity regime change | spread widening, depth collapse, volume drought, one-sided book |
| C4 | Trend / mean-reversion character flip | onset speed and direction of the character change |
| C5 | Gap & discontinuity events | overnight gap, intraday halt, limit move, resumption dislocation |
| C6 | Extended adverse regime | drawdown depth vs duration profile |

### Domain D — Execution & microstructure (5 families)

| # | Family | The 4 scenarios vary by |
|---|---|---|
| D1 | Slippage beyond model | slippage distribution shape: mean shift, tail, regime-dependent, size-dependent |
| D2 | Partial fills & unfilled orders | fill ratio pattern and residual handling |
| D3 | Order rejection & retry | rejection cause class and retry policy interaction |
| D4 | Latency & queue position | latency distribution: steady, spiky, asymmetric, degrading |
| D5 | Venue behaviour anomalies | halt, fee change mid-session, data/execution divergence, partial venue loss |

### Domain E — Cost & economics (3 families)

| # | Family | The 4 scenarios vary by |
|---|---|---|
| E1 | Fee schedule change | tier transition direction and notice period |
| E2 | Spread cost divergence from model | divergence persistence and instrument selectivity |
| E3 | **Cost-source contradiction (R-002)** | which two sources disagree, and at which decision point the disagreement is consumed |

### Domain F — Governance & authority (6 families)

| # | Family | The 4 scenarios vary by |
|---|---|---|
| F1 | Authority class escalation attempt | escalation path: A0→A1, mid-chain, skip-level, via restart |
| F2 | Exposure ladder breach attempt | breach route: single order, cumulative, via recovery, via stale config |
| F3 | Gate bypass / sequence violation | which gate (G0–G8) and which bypass mechanism |
| F4 | Kill-switch failure & false trigger | fail-to-fire, fire-late, false-fire, partial-fire |
| F5 | **Sharia screen failure or bypass** | screen unavailable, screen stale, eligibility changes mid-hold, screen contradicts source |
| F6 | Audit trail gap & event-ordering violation | gap locus: pre-decision, at-decision, post-decision, cross-component |

### Domain G — Operational & lifecycle (4 families)

| # | Family | The 4 scenarios vary by |
|---|---|---|
| G1 | Component restart mid-decision | which component (weighted toward COMP-006) and restart phase |
| G2 | Partial system degradation | which subset of the 13 components is unavailable |
| G3 | Configuration staleness & rule conflict | stale config, conflicting rules, partial rollout, rollback mid-flight |
| G4 | Capacity & scale limits | position size vs available liquidity, market impact, concentration, universe shrinkage |

**Total: 34 families × 4 = 136 scenarios.** ⚠ **[SUPERSEDED 2026-08-05 — current: 44 families × 4 = 176 scenarios, built and validated in `02-scenarios/` (429 validation checks).]**

## 1.3 Coverage argument (v4 §1.3 artefact)

**Covered.** All three ARCH-06 Stage-1 stressor families, decomposed into
mechanism-level failure modes rather than severity settings. Both open critical
risks are represented by dedicated families: R-002 by E3, and the R-001 detection
question by the precision/recall clauses rather than by scenarios. COMP-006, ranked
first in the fault-tree work and the only component on both the precision and
recall gates, is exercised directly by D1–D5, E1–E3 and G1.

**Deliberately not covered at Stage 1.**
- Adversarial or hostile counterparty behaviour — no live capital at Stage 1, so
  the attack surface does not yet exist.
- Multi-venue arbitrage and cross-venue consistency — out of scope until the
  universe spans venues.
- Custody, settlement and reconciliation failure — Stage 2 concern; no capital at
  risk at Stage 1.
- Regulatory or reporting-obligation failure — no live positions to report.

**Known weakness in this register.** Domain C (market regime) cannot be made
independent by design alone. All six families draw on the same underlying price
history, so their realised ICC will be the highest of any domain. If measured
effective N disappoints, C is the likely cause and the remedy is more history or
more instruments, not more scenarios.

---

# Part 2 — Data history requirement

**This is a specification. The actual span must be measured and recorded before
the gate is run.**

## 2.1 Why it binds

Evaluation count scales with universe breadth × bar count. Independent information
scales with the number of distinct market regimes in the underlying history. The
158.4M evaluations of the adopted design contain no more regime information than the
history they are drawn from, and re-evaluation does not create any.

> **[RECONCILED 2026-08-05]** Superseded figure, retained rather than silently
> overwritten: this sentence previously read "The **122M** evaluations". Updated to
> 158.4M per ARCH-06 §46.10's reconciled base at 44 families / 176 scenarios.
> **Arithmetic only — the argument is unaffected and in fact strengthened.** The
> claim is about information *content* versus evaluation *count*, so raising the
> count while the underlying history is unchanged widens exactly the gap this
> section exists to point at: more evaluations, no more regime information.

The prior crypto backtest is the reference case: 10 instruments at roughly 0.85
mean pairwise correlation collapsed to effective N near 1.1, and a design that
looked well-powered had almost none.

## 2.2 Minimum requirements

| # | Requirement | Minimum |
|---|---|---|
| R1 | Non-overlapping regime windows in the history | **≥ 20** |
| R2 | Length of each window relative to strategy holding period | **≥ 10×** |
| R3 | Complete volatility cycles spanned | **≥ 2** |
| R4 | Severe stress episodes included (≥30% drawdown in the traded universe) | **≥ 1** |
| R5 | Effective instrument count after correlation adjustment | **≥ 8** |
| R6 | Out-of-sample holdout, untouched until the gate is run | **≥ 25% of span, contiguous, most recent** |

**R5 is the one most often failed.** Nominal universe size is not effective
universe size. Compute it as `n / (1 + (n−1)·ρ̄)` where ρ̄ is mean pairwise
correlation of returns. Ten instruments at ρ̄ = 0.85 gives 1.15. Ten instruments
at ρ̄ = 0.30 gives 2.7. Reaching an effective 8 needs either low correlation or a
much wider universe.

## 2.3 Recorded values (to be completed before the gate is run)

| Field | Value |
|---|---|
| History span (first date – last date) | *to be entered* |
| Total calendar years | *to be entered* |
| Strategy holding period | *to be entered* |
| Non-overlapping regime windows (count, with dates) | *to be entered* |
| Mean pairwise return correlation across universe (ρ̄) | *to be entered* |
| Nominal instrument count | *to be entered* |
| **Effective instrument count** | *computed from ρ̄* |
| Severe stress episodes included (named) | *to be entered* |
| Holdout window (dates) | *to be entered* |
| **Requirements met / waived** | *R1–R6, each explicitly* |

## 2.4 Asset-class note

Requirement R3 is the binding one for a crypto universe. Usable liquid history
begins around 2015–2017 depending on instrument, which supplies roughly two
volatility cycles at best and a universe whose mean pairwise correlation is high
by construction. A crypto-only Stage 1 will likely satisfy R1–R2 and fail R3 and
R5. That is not a reason to abandon it, but the failure must be recorded as a
**waiver with a stated consequence** — specifically, that Stage-1 conclusions do
not generalise beyond the regimes present — rather than passed over silently.

## 2.5 Reporting rule

Every Stage-1 report shall present evaluation count and effective information
adjacent to each other:

> "158,400,000 evaluations, drawn from N years spanning K non-overlapping regime
> windows across an effective universe of M instruments (nominal P, ρ̄ = Q)."

Reporting the evaluation count alone is non-compliant.

**[RECONCILED 2026-08-05]** Superseded template, retained rather than silently
overwritten: the evaluation count above previously read **"122,400,000"**. Updated
to 158,400,000 per ARCH-06 §46.10's reconciled base at 44 families / 176 scenarios.
This correction matters more than the others of its kind: every other value in the
template is a placeholder (N, K, M, P, Q) to be filled at report time, so the
evaluation count was the single hardcoded number — a report copying this template
verbatim would have inherited the superseded figure **by construction**, on every
future report, rather than as a one-off stale reference. Where a report covers a run
whose actual evaluation count differs from the planned base (escalation raises it
toward 218.3M worst case), the report states its own realised count; this template
figure is the planned base, not a licence to report a number that was not run.

---

## 3. Consolidated budget

> **[SUPERSEDED 2026-08-05] — this budget derives from Part 1's retired
> 34-family sizing, not from Part 2.** The governing budget is ARCH-06
> **§46.10**, reconciled the same day to 44 families / 176 scenarios. Current
> figures: 110 effective at ICC 0.20 (80 at ICC 0.40), **88,000** base runs,
> **158,400,000** evaluations, escalation reserve ~19 scenarios (+33,250
> runs), worst case 121,250 runs / 218.3M evaluations, **~44 to 61
> core-hours**. The table below is retained as historical only. Its closing
> observation — that compute is not the constraint, and the scarce resources
> are scenario instantiation, ground-truth labels and market history —
> survives the resizing unchanged and is if anything reinforced by it.

| Quantity | Value (SUPERSEDED) |
|---|---|
| Families | 34 |
| Scenarios per family | 4 |
| Nominal scenarios | 136 |
| Effective scenarios (planning, ICC 0.20) | 85 |
| Runs per scenario, base | 500 |
| Total runs | 68,000 |
| Evaluations per run | 1,800 |
| **Total evaluations** | **122,400,000** |
| Escalation reserve (v4 §2.3, ~15 scenarios) | +26,250 runs |
| Compute at 1ms/evaluation | ~34 core-hours |

Compute remains a non-constraint. The scarce resources are scenario
instantiation, ground-truth labels, and market history — all three of which are
human or data problems, not machine ones.
