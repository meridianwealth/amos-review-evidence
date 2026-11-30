# Findings register — what was found, and where it went

Every defect found during this session, its status, and whether it made it back
into the architecture.

---

## Part 1 — Architecture defects: FOLDED IN

Seventeen defects found, all written back into the document.

| # | Found | Where it landed |
|---|---|---|
| 1 | §46 Stage-1 gate unpassable — needed 88 effective scenarios from 3 families | v1.1 §46 |
| 2 | R-002 cost-source contradiction | v1.1 §29, §31 |
| 3 | COMP-006 owned both cost and the EMV that depends on it | v1.1 §31 |
| 4 | "Failure" never operationally defined | v1.1 §46.4 |
| 5–11 | E1–E7 escalation gaps | v1.1 §12, §21, §28, §30, §43 (D1–D4) |
| 12 | Effective N and detection power unrecorded | v1.1 §18, §31 |
| 13 | Lower-bound clause never binds; the 97.8% power claim described the slack clause | v1.2 §46.5 |
| 14 | Binary ICC under-reports clustering by half | v1.3 §46.2 — resize to 176 |
| 15 | A3 reachable in PAPER — authority unbound to environment | v1.3 §28 (D5) |
| 16 | §28 table permitted no stage to enter RECOVERY | v1.3 §28 (D6) |
| 17 | Correct cost refusal scored as a zero-tolerance liveness breach | v1.3 §46.4 |
| 18 | §41 requires value-weighted recall, §46 specified plain | v1.3 §46.7 |
| 19 | D1 deferred all adaptation to Stage 3 — untested capability at maximum scale | v1.4 (D7) |
| 20 | G6 evidence bar unset | v1.4 §43 |
| 21 | v1.3 header said v1.3, body still said v1.2 | v1.4 §1 |
| 22 | G6-2 apparent circularity — scale cannot shorten the evidence window | v1.5 §43 |

Plus one oracle defect fixed in code: **B1-4 could not see an order wrongly
marked CONFIRMED** — the exact failure it existed to catch.

---

## Part 2 — Scenario-derived findings: NOT FOLDED IN

**This is the gap.** ARCH-06 v1.5 predates domains F and G entirely, and the
architecture-level findings from building 108 scenarios live only in scenario
code and READMEs.

| Finding | From | Belongs in |
|---|---|---|
| **The run record contract** — 51 fields, five revisions | All domains | A new section. It constrains the implementation and nothing in the architecture describes it |
| **Eligibility is tri-state** — true, false, **unknown** | A2-4 | §31 / eligibility model. Without the third state, a missing screen collapses to eligible or ineligible, both wrong |
| **Load-bearing vs non-blocking components** | G2 | §31. Which components a decision cannot proceed without, and which must degrade rather than halt |
| **Uncertainty needs a reason from a closed set** | C4-4 revision | §22 regime model |
| **Risk concentration and evidence independence are two measures** | C2-3 revision | §21 sizing, §18 evidence |
| **The volatility ratio** as a live measure | C2-3 revision | §21. One number, no matrix, every tick |
| **Concentration measured on effective exposure** | G4-3 | §21 exposure ladder |
| **Impact costed before the net-edge test, not at the fill** | G4-2 | §24 net edge |
| **Universe viability minimum** | G4-4 | §15 universe architecture |
| **Execution tokens do not survive a restart** | G1-3 | §30 recovery, §31 COMP-007 |
| **Counterparty mode** on every result | Comparison framework | §46 reporting |
| **Prediction registered before a run, or the run is inadmissible** | Prediction scoring | §25 PRL |
| **Blast radius and non-compensable areas** | Impact assessment | §39 conformance |
| **Fast path: schedule-changing checks cacheable, act-changing checks never** | Fast path | §29 integration |
| **Thesis register formalisation** | Thesis engine | §26 long-hold research |

---

## Part 3 — Known open, deliberately not closed

| # | Issue | Why it is still open |
|---|---|---|
| 1 | **Bootstrap coverage unverified** — both estimators returned 100% against a 95% target | The test itself was flawed twice. Over-wide is the safe direction, but the nominal 95% is not evidenced |
| 2 | **Effective-N false failures, roughly 1%** | Three fixes available, all design choices rather than bugs. Flagged rather than picked |
| 3 | **Code collision** — D1–D5, E1–E3, G1–G4 clash with design decisions, escalation gaps and gates | Awaiting a decision on the rename. Cheaper at 27 families than at 44 |
| 4 | **Nine families unspecified** | Implied by the v1.3 resize to 44 families; never written down |
| 5 | **R-BV-1: replay/backtest paths fabricate a second resolution** — the `_d` and `_4h` field families are computed from ONE series, values equal by construction. Results from runs whose strategy read both are INVALID (not removed). First applications: `trend_breakout_v1` INVALID, `mean_reversion_v2` INVALID, S023/`breadth_thrust_v1` unaffected | Ruled 2026-08-13; recorded in `MILESTONE_LEDGER.md` addendum 44 item 9. **The truth lives in the code**: dated R-BV-1 warning blocks at eight sites in the repo — `replay/replay_feature_enricher.py` (`enrich`), `replay/replay_runner.py` and `strategy_testing/t1_strategy_tester.py` and `replay/breadth_replay_adapter.py` (`_event_to_market_event`), and the tops of `run_replay.py`, `run_strategy_tester.py`, `scripts/s023_backtest.py`, `scripts/s023_kill_criteria.py`. Open until the R3 build removes the duplication; the blocks are retired only by that build. **SCOPED BY D-1, ratified 2026-08-13**: invalidity attaches where the FABRICATION MECHANISM OPERATED — both families computed from one series — not merely wherever a strategy read both families. The two replay-path runs remain INVALID; the 2026-05-22 calibration run (commit 87724ee, two genuinely distinct series, no cross-assignment) is OUTSIDE the ruling and stands as valid evidence, so `trend_breakout_v1`'s null is sourced and valid and the v1 kill is well-supported. Consistent with the built-but-unread scoping (addendum 44 item 10): a criterion is bounded by its stated ground |
| 6 | **EQS retirement carries two dates for one act** — `runtime/kernel.py`'s docstring says "RETIRED 2026-07-31 (Hussain)"; §26 and `MILESTONE_LEDGER.md` addendum 8 both date the same retirement 2026-08-05 | Flagged 2026-08-13 as a RECORD DISCREPANCY, unresolved. Neither date is asserted correct here and nothing was edited: the kernel docstring and the historical ledger entry are both left exactly as they stand, because correcting one before knowing which is right would destroy the evidence that they disagree. The flag is the deliverable; the disposition is the owner's |
| 7 | **A guard's mechanism outlived its intent — `test_the_batch_rows_are_all_retracted` blocks all further recording for 73 strategies.** The check asserts the LAST row of each `post_test.jsonl` is a retraction. The retraction IS in force and correctly placed; the failure is that any new row appends after it, and the file is append-only. Found 2026-08-25, when a corrected library runner wrote its first records. Full diagnosis in **Part 5** | Awaiting a ruling. The repair is a §46.3 act with its own evidence, and R3 forbids taking it in the same act as the build that exposed it. **The suite is RED until this is ruled on** — 3,006 passed, 1 failed, 7 skipped |

---

## Part 4 — What this means

**The architecture document is current for everything found by stress-testing
the architecture.** Five versions, seventeen defects, each with the reasoning
recorded so it can be checked rather than trusted.

**It is stale for everything found by building the tests.** Fifteen findings sit
in scenario code and have not been written back. They are not lost — they are
tested and working — but someone reading ARCH-06 v1.5 would not know about any of
them, and the implementation will be built from ARCH-06.

**Recommended:** a v1.6 fold-back pass once D, E and the remaining families are
built, rather than now. Folding in twice costs twice, and D and E will produce
more of the same kind of finding — particularly around cost and execution, which
is where the architecture is thinnest.

**But the run record contract should not wait.** It is 51 fields, it has changed
five times, it constrains the implementation directly, and nothing in the
architecture describes it. If you start building the pipeline against the current
version without it being in the document, the document stops being the source of
truth for the thing it is meant to specify.

---

## Part 5 — Diagnosis: the retraction guard blocks the record it protects

*Found 2026-08-25. Nothing was changed in response. This section is the
deliverable; the disposition is the owner's.*

### The one-line version

The guard asks *"is the retraction the last line in the file?"* when what it
means is *"is the retraction still in force?"* Those were the same question
for exactly as long as nobody recorded anything new.

### What the check does

`tests/test_no_shared_backtest_results.py::test_the_batch_rows_are_all_retracted`

```python
ids = [r.get("run_id") or "" for r in rows]
if not any("-runnable-2026-08-25" in i for i in ids):
    continue                      # not a batch strategy, skip
if not RETRACTED.search(ids[-1]): # <- the LAST row must be a retraction
    revived.append(path.parent.name)
```

### What it exists to prevent

Its own docstring: *"The 72 that already happened stay retracted. If a later
act **revives** one without giving it its own mechanism, this fails."*

The defect behind it is the 74-collapse: one runner mapped every strategy to a
family label and ran one rule on one basket, so 74 strategies produced 19
distinct results and 63 shared an answer. All 72 records were retracted under
MAF05's ruling — *a strategy tested as something else is not a weak result; it
is not a result.*

**The intent is sound and is not in question here.**

### Why the mechanism and the intent have diverged

The file is append-only. So the state of `S132` today reads:

```
2026-08-25 | S132-runnable-2026-08-25          <- the collapsed batch run
2026-08-25 | S132-runnable-2026-08-25
2026-08-25 | S132-BATCH-RETRACTION-2026-08-25  <- retracts the two above it
2026-08-25 | spec-5a8ac006e33b                 <- a NEW run, own mechanism
```

The retraction is present, correctly dated, and sits directly after the rows
it retracts. **Nothing has been revived.** The fourth row is a different run
with a different `run_id`, produced by a runner that reads each strategy's own
Section E specification instead of inferring a family — which is precisely the
mechanism the retraction demanded before anything could be recorded again.

The check fails anyway, because the retraction is no longer the last line.

### What this costs, measured

- **73 strategies** carry a `-runnable-2026-08-25` row.
- **75 specifications are currently runnable**, and they overlap almost
  entirely with those 73.
- As written, the check makes it impossible for any of those 73 to receive
  another post-test row **ever** — not just today, and not just from this
  runner. Satisfying it and recording a result are mutually exclusive.

That is a stronger claim than the ruling it enforces. The ruling retracted a
set of *results*; the check now embargoes a set of *strategies*.

### Why nothing was changed

**R3, verbatim:** *"Nothing about the check may be changed to accommodate the
build. Not the scenario, not the threshold, not the criterion. Where the check
appears wrong, that is §46.3's repair route or §51's amendment route, each
with its own evidence and its own ruling, and never taken in the same act as a
build."*

The build that exposed this — wiring the library runner to the measurement
suite it had been importing without calling — is exactly the act R3 forbids
bundling a check repair into. So the run was stopped and this was written
instead.

### The candidate repair, for evaluation only — NOT APPLIED

```python
last_batch = max(i for i, x in enumerate(ids)
                 if "-runnable-2026-08-25" in x)
if not any(RETRACTED.search(x) for x in ids[last_batch + 1:]):
    revived.append(path.parent.name)
```

Reads as: *every batch row must be followed by a retraction.* It still fails if
a batch row is appended after a retraction — an actual revival — and stops
failing when an unrelated later run is appended.

**What it would stop catching:** nothing that the current check catches on
purpose. **What it weakens:** the current version incidentally guarantees that
no batch strategy has ANY post-retraction row, which is a stronger property
than the docstring claims and than the ruling requires. If that stronger
property is wanted, it needs stating as its own rule rather than arriving as a
side effect of a `[-1]`.

### State left behind

- **The suite is RED**: 3,006 passed, 1 failed, 7 skipped.
- 15 `spec-` rows exist across 6 strategies (S127, S132, S143, S148, S192,
  S206) from a partial run stopped when the failure was found. **Kept, on the
  owner's instruction** — they are real measurements from the corrected runner,
  and post_test.jsonl is append-only.
- **No re-run was performed.** The 75-strategy backtest is not done.
- No check, threshold or criterion was edited.


---

*Dated sync note, 2026-09-10 (append, never rewrite — repo ledger addendum
244; the ledger is the record, this note is the pointer):* three
corrections a reader needs before trusting the sections above. **(1) The
suite figure above is stale and its RED status resolved:** Part 5's guard
defect was repaired in a later act; as of repo addenda 242-243 the suite
stands at 4,149 passed / 7 skipped / 0 failed. **(2) Part 2's fifteen
"not folded in" findings are mostly DISCHARGED** by the v1.6 fold-back —
S01's amendment history records v1.6 touching §15, §21, §24, §25, §29,
§30, §31, §35, §39, which covers the majority of the table; the register
and S01 no longer disagree once this note is read with them. **(3) Part 3
item 5 (R-BV-1 fabrication) now has a drafted architecture home:**
03-decisions/DRAFT-ARCH06-Amendment-derived-computation-layer.md,
awaiting ratification. Everything else in this file stands as written.
