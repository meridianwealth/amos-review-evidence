# DR03 — Value Function for Value-Weighted Recall (§46.7)

**Ratified:** 2026-07-29. **Countersigned 2026-08-06 — see the Ratification block at the end of this document.**

## Formula

value(opportunity) = log(1 + magnitude) × capacity

- **magnitude** — theoretical return, net of the M4 cost registry (reusing the
  existing measured cost schedule, not a separate assumption).
- **capacity** — realistic deployable size at the decision timestamp, derived
  from available liquidity/volume in the existing pipeline data, not a
  newly invented metric.

## Rationale for the log-transform

Deliberate, not cosmetic. An unbounded value function risks one outlier
opportunity dominating the entire value-weighted recall score — the same
saturation risk M10 found in the prediction-scoring aggregate (predicting
zero failures and getting five capped the score identically regardless of
magnitude of miss). Logging magnitude bounds this while still rewarding
larger genuine opportunities over smaller ones.

## Ground-truth eligibility — mandate-gated

Extends the mandate gate §17 already applies at strategy-selection down to
individual detected opportunities. An opportunity counts as a true positive
toward the ≥300-labelled-positive set (§46.7) only if executable under
AMOS's actual constraints: long-only, spot-only, no leverage, no shorting.

## Mandate-ineligible-but-real opportunities

Not penalized against AMOS's recall. Logged separately as counterparty-act
observations in the Strategy Library scorecard (col 17: predicted
counterparty story, vs. observed outcome) — preserving informational value
for future candidate mechanism/counterparty analysis without penalizing
AMOS for not acting on trades it was never built to take.

Correction, appended 2026-07-30: as of ratification, col 17 holds only the
predicted counterparty story. The observed-outcome side (col 20/25) does not yet
exist — deferred per the "Counterparty-act field" section above. This document
describes the target state for the predicted-vs-observed comparison, not the
sheet's current population.

## Counterparty-act field — scope, as of this ratification

Run-level only, via the existing `run_id` field on Post-test outcomes.
**No trade-level pointer** — deferred pending resolution of the open item
below (decisions.jsonl / trade_id collision). Do not invent a field name
for trade-level linkage until that item is resolved and a real per-record
key exists to reference.

### Finalized schema, appended 2026-07-30

The field is now built, at two grains, and this is the settled shape:

- **`Post-test outcomes` col T (20) — "Counterparty act — observed (vs col-17
  predicted)".** The log itself, at the sheet's existing
  (`Strategy ID` × `run_id`) grain. Controlled prefix so the field is gradeable
  rather than free text: `confirmed` / `partial` / `contradicted` /
  `not-observed`, then a one-line note and an evidence_id.
- **`Strategy scorecard` col 25 — "Counterparty act — observed ▸ operational".**
  A rollup pointer only. The scorecard is one row per strategy and cannot hold a
  growing observation history; the detail lives at the grain above. Marked as a
  third fill stage — neither pre-populated nor filled-at-screen — because it is
  written from running, not from screening.

Col 17 remains the predicted read and is unchanged; the two are deliberately
separate fields. Merging predicted and observed into one cell would be the same
two-meanings-in-one-field defect as R-002.

**Exclusion is structurally verified, not merely documented.**
`tests/test_counterparty_column_excluded.py` mutates col 25 across all 244 rows
and requires every derived quantity — R_raw, R, arena, V, verdict, U_testable,
wave-1 membership — to come out unchanged, and separately confirms the judgments
sheet carries no such column, so T and U cannot see it either. R's inputs were
pre-registered before any result existed; admitting a post-hoc observational
field would void that pre-registration.

**Trade-level linkage remains deferred**, unchanged from the section above.
Open item #30's `trade_id` was made collision-resistant on 2026-07-30
(`{symbol}:{entry_ts}:{bar_index}:{mode}`, commit `c9d6c09`), but that is a
forward fix: it does not retro-key the 110 existing duplicate records, and no
post-fix trade data exists yet. The question #30 raises — whether those 110 rows
are one trade re-logged or distinct trades stamped alike — is still open. A
trade-level pointer waits on real post-#30 trade data, not merely on the fix
having landed.

---

## Ratification

Ruled by: Hussain — named governance authority for AMOS
Date: 2026-07-29, countersigned 2026-08-06
Signature/record: recorded in `MILESTONE_LEDGER.md` by pointer to this record
rather than by restatement, so the two cannot drift.

**Why a ratification block was added on 2026-08-06 to a document ratified on
2026-07-29.** Open item #5's disposition found that this document's only
evidence of ratification was its own header line — self-declared, with no
ruling authority named and no dated entry anywhere outside the file. That is
the same shape open item #46 found in DR02, and finding it twice made it a
pattern rather than an oversight. **The ratification date is unchanged at
2026-07-29**; what changed is that the record of it now exists in two places
that can be checked against each other.

**The §46.7 sequencing this document exists to protect is intact, and by the
strongest available margin.** The value function had to be ratified *before*
the ground-truth set was built, or it would be post-hoc rationalisation. The
set has never been built — M14 records its construction NOT DONE, blocked on
labels (n=16 against a 300 floor). A function cannot be fitted to a set that
does not exist.
