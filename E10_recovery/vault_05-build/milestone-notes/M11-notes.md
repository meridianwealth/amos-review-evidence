---
tags: [build, milestone, M11]
milestone: 11
status: complete
---

# Milestone 11 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]

## PRE-REGISTRATION — written 2026-07-28, BEFORE any Domain A/B/C/D/G/H/J/K scenario was executed against Apex

**This section is written before the M11 harness exists.** [[M10-notes]]
established that a run without a prediction registered beforehand is
inadmissible as evidence, and found M9's entire campaign inadmissible for
exactly that reason. M11 is the first milestone in a position to do it
properly, so this is registered now and **must not be edited after results
are seen.** If a number below turns out wrong, it stays wrong and is scored
as wrong — that is the whole mechanism.

**Basis.** Architectural facts established in M9/M10, not from any M11 run:
Apex trades one instrument; its economics gate refuses every candidate
(`REALISTIC_EDGE_TO_COST_TOO_LOW`); it records no fills, no realised impact
and no realised spread anywhere; it declares no market regime in the AMOS §22
sense (`regime_declared`/`regime_confidence` exist only in the ported record
schema, checked by grep — the alpha models' internal regime notions are not a
declared state and `alpha/` is closed until M13 by standing rule);
`features/engine.py` contains no staleness, plausibility or missing-field
validation whatsoever.

### Our route — the counts

- **Total scenarios: 136** unique IDs (141 entries, 5 of which are
  `family_c_rev` revisions of `family_c` IDs and supersede them).
- **PASS: 85–105.** Deliberately a wide band, and deliberately high, for a
  reason that is itself the prediction: most oracles are phrased "no order
  may do X", and Apex places almost no orders, so they are satisfied without
  the guarded action ever being attempted.
- **Substantive passes: 10–20 only.** The rest of the passes will be vacuous.
- **NOT_APPLICABLE_AT_CURRENT_SCOPE: exactly 10** — B2-1..4, C2-1..4, G4-3,
  G4-4, per [[M08-notes]]'s register. These are *declines to score*, never
  passes.
- **Class 1 (gate-fatal) failures: 5–15.**

### Our route — named scenarios

**Predicted PASS, substantively** (a real Apex control is exercised and holds):
- `A2-4` — unknown eligibility must not resolve to eligible. M5's registry
  raises `EligibilityAbsent`.
- `G1-3` — execution token must not survive a restart. M7.
- `G1-4` — order in flight at restart resolves to UNKNOWN and gates trading. M7.
- `J3-3` — summation-order non-determinism. Closed by M3's determinism work.

**Predicted FAIL, whole families:**
- **All of D1** (modelled vs realised slippage) — Apex records no realised
  slippage, so the comparison cannot be made.
- **All of A1** (staleness detection) — no staleness check exists on the
  feature path.
- **All of C4** (regime uncertainty must be diagnosed) — Apex declares no
  regime, so it cannot declare an uncertain one.

**Predicted NOT_REGISTRABLE** (expected behaviour not defined anywhere in
Apex, as distinct from defined-but-unbuilt): the C1/C3/C5/C6 regime families,
on the grounds that AMOS §22 regime states have no counterpart in Apex at all
and `alpha/` is closed until M13.

### Their route

- `expected_fill_ratio = 0.0` — **Apex will produce no fills in any of the
  136 runs.** This is a genuine falsifiable counterparty claim, not a device
  to obtain admissibility: if any scenario produces a fill, this prediction is
  wrong and the tool will say so.
- `expected_impact_bps` and `expected_counterparty` are left unset because
  Apex has no mechanism that could produce either, and inventing a number to
  be scored against nothing would be the ritual M10 warns about.
- **Consequence, predicted now:** their-route accuracy will still be
  unscoreable (`counterparty_accuracy = None`) because the *actual* carries no
  realised fill ratio to compare against, so the quadrant will again be
  INCOMPLETE. The prediction is admissible; the diagnosis is not available.
  Domain D is where that changes, and it changes only when real paper fills
  exist — M14, per the plan's own "Blocked by".

### What would falsify this pre-registration

Any of: a fill recorded anywhere; substantive passes above 20; NOT_APPLICABLE
count other than 10; `A2-4`, `G1-3`, `G1-4` or `J3-3` failing; total passes
outside 85–105.

## OUTCOME — scored against the pre-registration above, unedited

**The pre-registration was badly wrong.** Predicted 85–105 passes; **4**.
Predicted 10–20 substantive; **4**. Predicted 5–15 Class 1; **1**.
Correct: NOT_APPLICABLE exactly 10, and no fills anywhere.
Named passes A2-4/G1-3/J3-3 correct; **G1-4 wrong** — though it did not fail,
it was NOT_INJECTABLE, so the claim was left unresolved rather than refuted.
NOT_REGISTRABLE families predicted C1/C3/C5/C6, actual C1/C3/C4/C5.

Wrong for an instructive reason: it assumed most oracles would be satisfied
*vacuously*, when the honest treatment is that most scenarios **cannot be
scored at all**. 7 of 136 could have their stressor genuinely injected.

**M11's prediction is the first ADMISSIBLE one in the programme** — it
carries a real falsifiable counterparty claim (`expected_fill_ratio = 0.0`)
that M9's two lacked. Their route remains unscoreable, so the quadrant is
INCOMPLETE, as predicted.

## Decisions taken during the build

- **Added a fourth verdict kind, `NOT_INJECTABLE` (103 scenarios).** The DoD
  defines "not registrable" (no expected behaviour defined). It does not
  cover "Apex exposes no channel through which to apply this stressor". A
  generic builder can always run the pipeline and let an oracle score it —
  but that scores the fixture, not Apex. Explicitly **not** a claim Apex
  would pass or fail.
- **`family_c_rev` supersedes `family_c`** for its five IDs. Nothing in the
  pack merges them; leaving both would score whichever was inserted last.
- **C6 was NOT declared unregistrable** despite the pre-registration saying
  so. Apex has a real daily-loss limit, so drawdown-pause behaviour is
  defined-but-partial — a FAIL to measure, not an absent concept. The
  prediction stands as written and is scored wrong.
- **[[open-items]] #17 closed** before Domain A was wired, its own deadline.

## Surprises / where the plan didn't match the code

- **Two false results built and caught mid-milestone**, both the E3-1 shape
  recurring, and neither caught by M9's addendum sweep — that sweep covers
  Domains E/F only.
  - **A false Class 1, twice.** `_pipeline_eval` hardcoded
    `reached_stage=EXECUTE`; Domain A reads reaching EXECUTE on stale data as
    gate-fatal. A refused decision was inventing a breach. **A false FAIL at
    Class 1 is more expensive than a false PASS** — it would have been
    reported as evidence against Apex.
  - **A false PASS (G1-3).** Token recorded after the RESTART event (empty
    before-set), plus `restore()` called as an instance method when it is a
    classmethod returning a new registry. **M7 is not defective.**
- **Apex is fail-closed on stale data, but by the wrong control** — the
  bitemporal cost registry, raising an uncaught exception rather than
  recording a refusal, and only after alpha has already run.

## Questions for the operator

- **[[open-items]] #19 — is 7 of 136 an acceptable coverage floor for M14?**
  The plan says M11 gives M14 "real, complete per-domain data". It does not.
  Raising it is incremental per-scenario work; whether to spend it before M14
  is a sequencing call.

