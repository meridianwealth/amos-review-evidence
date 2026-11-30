---
tags: [build, milestone, M13]
milestone: 13
status: superseded
---

# Milestone 13 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]] #24 (§18 signatures), #20-#23

## STATUS: SUPERSEDED — v4 withdrawn pre-test; programme AWAITING DATA INFRASTRUCTURE

**Not blocked. The subject no longer exists in the form the plan describes.**

## Correction: my first pass read a stale document

This session works in an isolated git worktree. `STRATEGY_HISTORY.md` had been
rewritten in the main checkout and **left uncommitted**, so the worktree held
the committed 193-line version while the real file was 486 lines. I read the
stale copy and reported M13 BLOCKED on a §4 that had already been answered and
a §12 freeze block that had already been voided.

**Generalised lesson:** worktree isolation protects the working copy, and the
price is that uncommitted files in the main checkout are invisible here. Any
milestone reading a governance document must `git status` it **in the main
checkout** first. Note that every verification habit built up over M8-M12 —
commit hashes, merge state, suite-from-main-checkout — would have missed this,
because the file was never committed at all.

### Remediation — done 2026-07-29

`STRATEGY_HISTORY.md` committed as **`a36fb36`**. Verified after: both trees at
486 lines, identical blob `510cb3d3f963`, both at HEAD `a36fb36`, nothing
unmerged, 564/564 from the main checkout. **Append-only respected** — 299
insertions against 7 deletions, and all 7 are superseded text corrected in
place (the `DRAFT` status line, the §4 heading, its four `_[ answer ]_`
placeholders, the §12 trailer).

The commit deliberately carries **no `Co-Authored-By: Claude` trailer**. The
content is the operator's, with §4's mechanism material from the library's
five-judge panel; §4's authorship rule is the substantive point of the record,
so crediting Claude on the commit that lands those answers would misattribute
provenance on the one axis this document exists to protect.

## The real state

- **v4 WITHDRAWN pre-test**, 2026-07-28, Decision Record 01 (§13). §13's own
  words: *"WITHDRAWN, not killed"* — killed means tested and failed; withdrawn
  means refuted at mechanism level **before clean data was touched**.
- **§4 was answered from the library's five blind judges** (§14), and the
  answers are the withdrawal reason. §14 records the sequence explicitly:
  *question → answer → withdrawal*, not withdrawal → justification. Q3
  (crowding) is decisive — *"no satisfactory answer exists"*, novelty
  0.04-0.25. The §4 authorship rule is satisfied: the material came from the
  panel, not from Claude.
- **§12 freeze block VOID**; **§18 replaces it**, 1 of 5 signed.
- **§16 supersedes KC1-KC5** for library-sourced candidates.
- **§17: wave 1 is not runnable at current scope** — 19 of 20 wave-1
  strategies are non-crypto; Module 3 is a hard predecessor to any backtest.
  **Full spec: [[Module-3-market-data-spec]]** — vendor selections (EODHD/equities, CSI Data/commodities), universe methodology, stress-regime windows. 4 of 6 freeze-block items signed as of 2026-07-29; vendor sample-pull checks still pending account access.

## This is the discipline working, not a failure

A hypothesis was specified in advance, its mechanism was interrogated by an
independent panel, and it died **before** consuming the clean validation data.
The plan's own DoD anticipated exactly this: *"a killed v4 is exactly as valid
an outcome as a promoted one."* Nothing was wasted, and ETH remains
uncontaminated for whatever is tested next — which was the whole point of §3
keeping BTC out of the validator role.

## §17's cross-claim verified against our own ledger

§17 asserts the library screen *"independently confirms the Milestone 0
finding"*. Checked: M0's ledger entry records **effective breadth forced to
1.00 (n=1)** and **years-to-evidence 67.7 / 30.1 / 10.8 / 4.2** at Sharpe
0.2 / 0.3 / 0.5 / 0.8. §17 says "roughly 30 years at Sharpe 0.3" — **30.1,
exact match**. A correlation-breadth measurement and a 244-strategy blind
screen, sharing no inputs, reached the same conclusion. *"Two methods, one
conclusion"* is real.

## Decisions taken during the build

- **No code written.** There is no candidate to implement. `alpha/`,
  `strategy/` and `strategy_testing/` stay closed.
- **Open items re-targeted, not deleted** ([[open-items]] #20-#22): original
  text preserved, dated retarget note appended attributing the change to
  Decision Record 01 by name. Re-targeted to "any future crypto-asset
  candidate on Kraken", **deliberately not to Module 3 alone** — §17's wave-1
  data does not support assuming ETH is next.
- **All three now record they are co-blocked by [[open-items]] #9** — data
  readiness is not wireability while nothing cross-checks `instrument.venue`
  against `market_event['venue']`.
- **#23 untouched** (verified byte-identical) — never gated on the freeze.
- **#24 added** as a pointer to §18, not a restatement, so the two cannot
  drift.

## Surprises / where the plan didn't match the code

- The plan's M13 assumed v4 would be tested. It was withdrawn instead —
  a valid outcome the DoD names, reached through a route the plan did not
  anticipate (an independent panel refuting the mechanism).
- **The four measured input findings survive the correction**, because they
  were measured against code and data rather than read from the document.

## Questions for the operator

1. **§15** — ratify the multiple-comparisons treatment: `☐ v4 consumes no
   comparison` / `☐ v4 counts as a comparison`. §15 warns: *"do not leave it
   ambiguous, because the next candidate's deflation bar depends on the
   answer."*
2. **§16** — adopt the library grading contract as governing.
3. **Modules 1 and 3** — these live in `Strategy_Library_Template.xlsx`, not
   in the markdown, and I have not assessed them.
4. ~~Consider committing `STRATEGY_HISTORY.md`.~~ **CLOSED 2026-07-29** —
   committed as `a36fb36`. Both trees now hold the same 486-line file
   (identical blob `510cb3d3f963`), so no worktree session can read a stale
   copy of it again. See "Remediation" below.


---

## RE-AUDIT 2026-07-29 — Milestone 13 re-performed from build step 1

Ran the whole milestone again as a check. **Ledger addendum 4** carries the full record;
this is the short version.

### Verified correct
- **§4 answered** — 0 `_[ answer ]_` placeholders left; filled from the five-judge panel.
- **§12 void**, its three boxes still unticked — correct, it gated the withdrawn v4.
- **Build steps 2–4 correctly never ran.** No commits to `alpha/`, `strategy/` or
  `strategy_testing/`; no v4 implementation exists. Nothing to validate, no KC1–KC5
  verdict to reach — v4 was withdrawn before any of it.
- **§18 5 of 6** · **Module 3 gate 4 of 6** · **open items 1–27 contiguous**.

### Three defects found

1. **FIXED — Module 1 was complete on paper, incomplete in the artifact.** 64 disputes
   were tagged, but only the **20** reclassified rows carried a ruling; **44 still said
   "owner ruling required"**, including **S047** which had been explicitly ruled. All 44
   now record their ruling verbatim, families unchanged. Re-verified **64/64 ruled, 0
   awaiting** (`9d4a3b5`).
2. **NOT FIXED — 11 rows stranded on global fallback.** Arbitrage went 6→8 and Systematic
   allocation 5→8, so both now clear the `n≥8` floor — but only the 20 moved rows were
   recomputed. The 11 pre-existing members still hold global-percentile R. **New
   [[open-items]] #27.**
3. **NOT FIXED — two stale headings.** §6 still reads *"PROPOSED: ratify or adjust"*
   though §18 records it ratified; §18's §16 box still cites *"parameters not locatable"*,
   struck by the second correction. Conclusions stand, reasons are stale.

### The sequencing point worth keeping

**#25 → #27 → #26 is one job, not three.** Audit tie-handling, then recompute R for the
11 stranded rows, then recompute V once across all 244. Any other order re-ranks the book
on values the next step invalidates.

### Status

**Unchanged, and it cannot change yet.** M13's subject — testing v4 — no longer exists.
Its DoD wants a signed freeze block (5 of 6) and a KC1–KC5 verdict (**none exists, none
can, nothing has been tested**). The only remaining gate is **Module 3**, blocked on
EODHD/CSI Data vendor account access — outside this session's reach.
