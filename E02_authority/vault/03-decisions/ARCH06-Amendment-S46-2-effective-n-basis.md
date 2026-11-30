# ARCH-06 §46.2 amendment: the basis of effective N, and the clustering review

**Status: RATIFIED 2026-08-07 by Hussain. IN FORCE.**
Raised under open item **#58**. Root cause is open item **#50**.

> ~~This is a draft. It is not a ratified decision, and nothing in it governs
> until the ratification block at the foot of this document is completed...~~
> **Ratified 2026-08-07. The ratification block below is complete and the
> corresponding entry is `MILESTONE_LEDGER.md` addendum 23.**
>
> Per the standing rule, **that ledger entry — not this file — is the record of
> ratification.** This document carries the reasoning; the ledger carries the
> decision. Renamed from `DRAFT-...` on ratification so that a reader cannot
> mistake an in-force amendment for a draft.

---

## 1. The defect

§46.2 requires `effective N >= 80`, computed as `nominal / (1 + (m−1)·ICC)`
with ICC **measured from the run's own verdicts**.

That number is read as *"how much independent evidence does the suite carry"* —
a coverage measure. It is not one. Holding coverage fixed at the 76 scenarios
currently scored and changing only **which** verdicts fail:

| arrangement | ICC | effective N |
|---|---|---|
| 8 failures across 8 families | 0.0000 | 76.00 |
| 2 failures inside one family (actual) | 0.3096 | **44.36** |
| 4 failures inside one family | 1.0000 | **23.00** |
| 8 failures across 2 whole families | 1.0000 | 23.00 |

Reproducible: `python scripts/icc_sensitivity.py`, production scorer, seeded.

**Three consequences.**

1. **A 3.3x range at constant coverage.** 23.00 to 76.00 with no scenario
   added or removed.
2. **It is non-monotonic in failures.** Four failures spread one-per-family
   report a *higher* effective N (76.00) than two concentrated in one (44.36).
3. **One oracle moves it 71%.** Closing open item #56 or #57 — either alone —
   would move effective N from 44.36 to 76.00.

**The estimator is not miscoded.** `gate_scorer.estimate_icc` is a correct
one-way ANOVA clipped at zero. On **binary verdicts at one run per scenario**
it is effectively two-valued: it reads 0 whenever failures are spread and 1
whenever a whole family fails. That is #50's defect — §46.2 v1.3 requires ICC
*"estimated from scenario RATES rather than from binary scenario verdicts"*, and
deterministic single-run oracles cannot produce rates — appearing as a number
rather than as an argument.

## 2. What is amended

**§46.2's effective-N criterion shall be computed on the PLANNING ICC, not on a
measured one, for as long as #50 stands.**

> Effective N shall be computed as `nominal / (1 + (m−1)·ICC_planning)`, where
> `ICC_planning` is the value at which the register was sized. At the current
> register — 44 families of 4 — `ICC_planning` is **0.40**, giving a design
> effect of 2.20 and requiring **176 nominal scenarios** to reach the floor of
> 80.
>
> The measured ICC shall continue to be computed and reported, with its
> estimation method stated, as a **diagnostic**. It shall not be an input to
> the criterion.

**Provenance.** 0.40 is not chosen here. It is §46.2 v1.3's own sizing basis —
*"The provisional registration target is 176 nominal scenarios in 44 families of
4, sized to hold 80 effective at ICC 0.40"* — and the row `0.40 | 2.20 | 176 |
44` in the section's sizing table. The criterion and the register's size then
agree **by construction rather than by measurement**.

**Effect.** Effective N becomes a pure function of coverage. It cannot be moved
by fixing an oracle, and it reaches the floor exactly when the suite the section
specified is fully scored.

| nominal | families | effective N | clears 80? |
|---|---|---|---|
| 76 (today) | 19 | 34.55 | no |
| 155 | 39 | 70.45 | no |
| **176 (full)** | **44** | **80.00** | **yes** |

**This is a tightening, not a relaxation.** Today's published figure falls from
44.36 to 34.55, and the floor becomes unreachable by any route except scoring
all 176 scenarios.

## 3. The clustering review

Fixing the ICC removes the criterion's sensitivity to clustering, so the
condition §46.2 v1.3 was watching for must be watched somewhere. It is moved
from the criterion to a review.

> **Trigger.** A clustering review is raised when **any family fails in its
> entirety**.
>
> **Effect.** A raised review **flags** by default: the gate verdict is
> unchanged and the report carries the review, which must be dispositioned. A
> review **blocks** where a family it names is declared as needed by a
> milestone or work-order step that is **not yet complete**.
>
> **Reporting.** Failure concentration — failures divided by the number of
> families containing a failure — shall be reported on every gate run,
> alongside the measured ICC.

**Why whole-family failure is the trigger, and why it needs no threshold.** A
family that fails entirely has delivered **one** piece of evidence, not four.
That is precisely the quantity the design effect models, so the sizing that
assumed four is void for that family *by definition*. No number is selected, so
under standing rule R1 there is no threshold requiring provenance.

**Why concentration rather than ICC.** Concentration moves monotonically with
clustering — 1.0 fully spread, 4.0 whole families — where the ANOVA jumps
between two values. It uses no distributional assumption and needs no rates.

**Deliberately rejected: an early-warning tier at concentration >= 2.0.** It
would fire today on family E2, where the two real failures sit, so it would
earn its keep immediately. It is rejected because **2.0 is chosen a priori** —
no measurement supports it over 1.8 or 2.5 — and every other figure in this
amendment is sourced. *(Ruled by Hussain, 2026-08-07: structural trigger only.)*

## 4. What this does NOT claim

- **Not that §46.2's criterion is wrong.** A floor on effective independent
  evidence is right. This concerns what may be fed into it.
- **Not that the scorer is miscoded.** The ANOVA behaves as an ANOVA must on
  this input.
- **Not permanent.** If #50 is resolved and the oracles gain genuine
  run-to-run variation, the measured estimator becomes meetable and **should be
  restored deliberately**, not left superseded by default.
- **Not a route to passing the gate.** It makes the gate harder today.

## 5. What is built — IN FORCE as of 2026-08-07

`adaptive_apex/scenarios/gate_review.py` (19 tests) and
`adaptive_apex/scenarios/apex_gate.py` (15 tests). `scripts/m14_gate_score.py`
now reports the amended basis as the governing figure, with the superseded
measured-basis figure printed beside it and labelled superseded.

**The ported scorer was NOT edited.** Applying the amendment inside
`scenarios/gate_scorer.py` was attempted and three fidelity tests refused it —
that file is pinned byte-for-byte against `meridian-reference/`, and
`test_gate_scorer_was_not_rewritten_at_all` fails the moment its body mentions
`adaptive_apex`. The guard was right: the port's value is being verifiably
unchanged, and an amendment is Apex policy rather than a defect in the port. The
edit was reverted and `apex_gate.py` wraps the port instead, substituting only
effective N and the design effect and adding the review.

**Effective N is now 34.55 against the previous 44.36**, and the gate fails on
it. `m` is fixed at the register's family size of 4 rather than the scored
subset's mean of 3.45, so the design effect cannot drift with harvest progress.

`scripts/extract_milestone_dependencies.py` derives the milestone-to-family
declaration from the plan into `artifacts/`, so the blocking rule reads a
derived artifact rather than a second copy of the plan.

**One gap, stated.** Milestones 13 and 14 declare no scenario dependency in the
plan's text, so under this amendment no review could block them. That is a fact
about the plan's wording, not a finding that they are independent of the suite,
and it is why `review_clustering` reports "NOT KNOWN" rather than "does not
block" when no declaration is supplied.

---

## Ratification

**Decision:** [ ratified]

**Ruled by:** [Hussain ]

**Date:** [ 07/08/2026]

**Ledger entry:** [`MILESTONE_LEDGER.md` — Milestone 14 addendum 23, dated 2026-08-07]

> ~~A blank bracket means HALT.~~ **No bracket is blank. Every one is
> completed and the dated entry exists in `MILESTONE_LEDGER.md` (addendum 23,
> 2026-08-07), so this amendment GOVERNS.**
>
> **It is interim.** If open item #50 is resolved and the oracles gain genuine
> run-to-run variation, the measured estimator becomes meetable and shall be
> restored **deliberately**, by a further amendment — not left superseded by
> default.
