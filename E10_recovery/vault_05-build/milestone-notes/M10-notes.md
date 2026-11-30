---
tags: [build, milestone, M10]
milestone: 10
status: complete
---

# Milestone 10 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]

## The verdict, up front

**Milestone 9's campaign is INADMISSIBLE as evidence under §25.** All 40
runs: 24 `PREDICTION_TOO_VAGUE` (a prediction exists, but covers only our
route), 16 `NO_PREDICTION` (never predicted at all). The M9 *results* are
unchanged and still stand — what is inadmissible is treating them as
**evidence**, because the discipline was not in force when they were made.

## Decisions taken during the build

- **No prediction was authored for M9's already-known results.** Anything
  written now is `PREDICTION_AFTER_RUN` by the tool's own definition. Only
  two genuine pre-registrations exist and only those were scored: the plan's
  M9 Definition of Done, and [[M09-notes]]'s F3-4 pre-registration.
- **Both are transcribed with their source quote** so admissibility is
  checkable against this vault rather than asserted in code — the same
  posture as M9's port-fidelity hashes.
- **`is_falsifiable()` was not relaxed**, though doing so would have made the
  campaign admissible and the milestone look better. It is a verbatim,
  hash-pinned port. Loosening the one tool built to catch self-congratulatory
  testing would make it an instrument of it.
- **Our-route figures are reported but labelled DIAGNOSTIC, NOT EVIDENCE**,
  and computed with the tool's own `_seq_accuracy`/`_count_accuracy` so they
  cannot be a friendlier calculation than the tool would have applied. The
  report leads with the verdict; a reader who sees "79%" before
  "INADMISSIBLE" has been told the opposite of the finding.

## Surprises / where the plan didn't match the code

- **The two pre-registrations contradict each other on F3-4, and the specific
  one won.** The plan expected F3-4 to pass; [[M09-notes]] predicted it would
  fail *and named the mechanism*. The reasoned prediction was right. That is
  the argument for §25 in one data point.
- **The real campaign shows the INVERSE of the aggregate-right-sequence-wrong
  trap.** Sequence 79% sits far above aggregate 40%, because the plan
  predicted zero failures and got five. The plan was much better at naming
  which scenarios would pass than at allowing that any might not.
- **F3-4 is the only scenario with two pre-registrations** — found via a
  coverage-arithmetic mismatch (sum 25, union 24). The double-count *is* the
  disagreement; now pinned by test.
- **The DoD is not fully met and is reported unmet.** It asks that *every*
  M9 family have a pre-dating prediction; four of ten (E1, E2, F5, F6) have
  none, because the plan declined to predict them. That cannot be fixed
  retroactively without forging predictions for known results.

## Questions for the operator

- None blocking. **Sequencing note for [[M11-notes]]:** the four unpredicted
  families can only become admissible evidence by being **re-run** under a
  prediction registered beforehand. Whether to re-run them is an M11 choice.
- **Their route stays unmeasurable until Domain D.** All three diagnostic
  quadrants need a counterparty accuracy; Apex records 0 fills and 0 realised
  impact across all 40 scenarios. M11's Domain D is where this changes.

