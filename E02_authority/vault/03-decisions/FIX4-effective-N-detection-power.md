# ARCH-06 — Fix 4: Effective N and Detection Power as Recorded Fields — v1

**Closes:** register items B2 (detection power and effective N as mandatory §18
pre-registration fields) and B3 (effective N as a canonical object property in
COMP-002).
**Required by:** Fix 1 §1.1.1, which mandates recomputing ICC from run outcomes
and re-deriving effective N — currently with nothing to read it from.
**Rationale:** effective-N accounting is presently an analyst habit. It survives
exactly as long as someone remembers to apply it, and the one time it was
applied retrospectively it invalidated a completed backtest.

---

## 0. Correction to Fix 3's companion document

The Scenario Register and Data Requirement spec sets **R5: effective instrument
count ≥ 8**. That is unachievable and I set it without checking.

Effective N under mean pairwise correlation ρ is `n / (1 + (n−1)ρ)`, which
converges to **1/ρ** as n grows. Requiring 8 therefore requires ρ ≤ 0.125,
irrespective of universe size.

| ρ | Effective-N ceiling (any n) |
|---|---|
| 0.85 | 1.18 |
| 0.60 | 1.67 |
| 0.40 | 2.50 |
| 0.20 | 5.00 |
| 0.125 | 8.00 |

A sector-and-diversifier basket (XLK, XLE, XLV, XLU, GLD, TLT) sits near ρ≈0.35,
giving effective ≈2.2 against a ceiling of 2.9.

**R5 is amended to: effective instrument count ≥ 2, with ρ̄ reported.** The
binding constraint is correlation, not count, and no amount of universe
expansion relaxes it.

---

## 1. Three distinct quantities, currently conflated

"Effective N" is used in this programme for three different things. Conflating
them is how the accounting gets lost.

| Symbol | Quantity | Deflates by | Governs |
|---|---|---|---|
| **N_scen** | Effective independent **scenarios** in a stress suite | Intra-family ICC | The §46 gate (Fix 1, v4 §2.1) |
| **N_obs** | Effective independent **observations** within one test — instruments, trades, periods | Cross-sectional ρ̄ and serial autocorrelation | Detection power for a single hypothesis |
| **k_eff** | Effective independent **hypotheses** tested | Correlation between hypothesis signals | The multiple-testing threshold applied to all of them |

**§1.1** All three shall be computed, recorded and reported. A report stating
one without identifying which is non-conformant.

**§1.2** They deflate independently and compound. A suite with good N_scen can
still contain tests with hopeless N_obs, judged against a threshold set by an
unrecorded k_eff.

---

## 2. Detection power as a pre-registration gate

**Power is computable before the test runs.** It requires only the effective
sample size, the effect size worth detecting, and the threshold. It does not
require the result.

Power at α=0.05 one-sided, by effective trades and per-trade Sharpe d:

| N_obs | d=0.02 | d=0.05 | d=0.10 | d=0.20 |
|---|---|---|---|---|
| 30 | 0.06 | 0.09 | 0.14 | 0.29 |
| 100 | 0.07 | 0.13 | 0.26 | 0.64 |
| 300 | 0.10 | 0.22 | 0.53 | 0.97 |
| 1,000 | 0.16 | 0.47 | 0.94 | 1.00 |
| 10,000 | 0.64 | 1.00 | 1.00 | 1.00 |

Minimum effective trades for 80% power: **15,463** at d=0.02, **2,474** at
d=0.05, **619** at d=0.10, **155** at d=0.20.

### 2.1 The kill rule

> **A hypothesis whose pre-computed detection power is below 0.80 shall not be
> run as a confirmatory test.** It may be run only as registered exploratory
> work, whose result carries no confirmatory weight and cannot promote an edge
> through §19's lifecycle states.

This is the rule that would have saved the crypto backtest. Ten instruments at
ρ̄≈0.85 gave effective ≈1.16; the design could not have detected an edge that
existed, so the negative result carried almost no information. The test was
blind by construction, and that was knowable before it ran.

**§2.2 — A low-power negative result is not evidence of absence** and shall not
be recorded as one. §16 already classifies evidence by "detection power"; this
fix makes that classification computed rather than asserted.

---

## 3. Multiple-testing threshold

**§3.1** The significance threshold applied to any hypothesis shall be deflated
for **k_eff**, the effective number of independent hypotheses tested against the
same data, cumulative across the programme rather than per session.

Years of data required for t=2, by annualised Sharpe and k_eff:

| SR | k=1 | k=5 | k=20 | k=100 |
|---|---|---|---|---|
| 0.25 | 61.5y | 106y | 146y | 194y |
| 0.50 | 15.4y | 26.5y | 36.6y | 48.5y |
| 0.75 | 6.8y | 11.8y | 16.2y | 21.5y |
| 1.00 | 3.8y | 6.6y | 9.1y | 12.1y |
| 1.50 | 1.7y | 2.9y | 4.1y | 5.4y |

**§3.2 — k_eff is cumulative and monotonic.** It never resets. A hypothesis
tested in month one and a hypothesis tested in month twelve against the same
history contribute to the same k_eff. Resetting k_eff between sessions,
projects or analysts is the mechanism by which multiple-testing correction
silently disappears.

**§3.3 — This prices the throughput lever.** Register item B4 proposes a
Stage-1 exit criterion in effective hypotheses per month. §3.1 is the cost of
that lever: raising k raises the bar for every hypothesis including the ones
already tested. Throughput without deflation manufactures false positives
faster; the pair (k_eff, deflated threshold) is the metric, never k alone.

---

## 4. Canonical object property (B3)

**§4.1 — COMP-002 (Canonical Registry) owns `effective_sample`** as a property
attachable to any object carrying a sample: scenario suites, test runs, evidence
records, edge candidates.

Fields:

| Field | Content |
|---|---|
| `nominal_n` | Raw count |
| `effective_n` | Deflated count |
| `deflation_basis` | `icc` \| `cross_sectional_rho` \| `serial_autocorrelation` \| `hypothesis_correlation` |
| `deflation_estimate` | The ICC or ρ̄ value used |
| `estimation_method` | How it was estimated, named and versioned |
| `quantity_type` | `N_scen` \| `N_obs` \| `k_eff` (per §1) |
| `computed_at` | Timestamp |

**§4.2 — Nominal count may not be stored without its effective counterpart.**
An object carrying `nominal_n` and no `effective_sample` is invalid at the
registry boundary, not merely incomplete. This is what converts effective-N
accounting from a habit into a property.

**§4.3 — Post-hoc recomputation is mandatory, not optional.** Fix 1 §1.1.1
requires ICC to be re-estimated from realised run outcomes. The recomputed value
supersedes the planning value, and both are retained — the planning value is the
prediction, and §25's Predict-React-Learn contract applies to it like any other.

---

## 5. §18 amendment (B2)

§18 currently requires pre-registering "outcome, horizon, data, costs, benchmark
and failure criteria". Add four mandatory fields:

| Field | Content |
|---|---|
| `effective_n_planned` | N_obs expected, with deflation basis and estimate |
| `detection_power` | Computed power at the registered effect size and threshold |
| `k_eff_at_registration` | Cumulative effective hypothesis count at the moment of registration |
| `deflated_threshold` | The significance threshold after §3.1 deflation |

**§5.1** A hypothesis is not registered until all four are populated. This is a
hard blocker, not a warning.

**§5.2** Where `detection_power` < 0.80, registration is permitted **only** as
exploratory, and the record carries that classification permanently. It cannot
be reclassified as confirmatory after the result is seen.

---

## 6. What this closes and what it does not

**Closes.** Effective N becomes a stored property rather than a remembered
practice. Detection power becomes a gate rather than a retrospective
explanation. k_eff becomes cumulative rather than per-session. Fix 1's ICC
recomputation acquires a field to write to.

**Does not close.**

1. **The deflation estimate is itself estimated.** ρ̄ and ICC come from finite
   samples and carry their own error. A ρ̄ underestimate inflates effective N
   and restores exactly the false confidence this fix targets. Estimation method
   is a recorded field (§4.1) so that it can be challenged, but recording it does
   not make it right.

2. **k_eff across a programme is genuinely hard to estimate.** Hypothesis
   correlation is not directly observable the way return correlation is. A
   defensible fallback is to treat k_eff as the nominal hypothesis count —
   conservative, and wrong in the safe direction.

3. **This makes tests honest, not powerful.** §2 and §3 together will disqualify
   most short-horizon hypotheses on this data. That is the correct outcome and
   also an uncomfortable one: the effect of adopting this fix is that fewer
   hypotheses become testable, not more. The gain is that the ones that survive
   mean something.
