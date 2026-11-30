---
tags: [build, milestone, M05]
milestone: 05
status: complete
---

# Milestone 05 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]

## Decisions taken during the build

- **`eligibility_registry/eligibility_registry.py` ported unchanged in
  structure.** `Status`, `Evidence`, `Levels`, `EligibilityRecord`,
  `EligibilityAnswer`, `EligibilityRegistry`, `no_auto_exit` — same fields,
  same enum ordering, same `resolve()`/`register()`/`g1_ready()` logic. The
  one adaptation: venue strings lower-cased (`"kraken"`, not `"KRAKEN"`),
  matching every other venue identifier already in Apex
  (`InstrumentSpec.venue`, the cost registry's schedules). No naming
  collision to work around this time — unlike [[M04-notes]]'s
  `CostEstimate`/`RegistryCostEstimate` split, nothing in Apex already owns
  `Status`, `Evidence`, `Levels` or `RegistryMisuse`, so those names ported
  straight across.
- **`ShariaComplianceGate.evaluate()` gained a required `as_of: date`
  keyword.** Not in the plan's literal build steps — Milestone 2's schema
  note for `eligible` doesn't name a timing parameter — but
  `EligibilityRegistry.resolve()`'s signature requires a point-in-time date,
  same as the cost registry's `resolve_cost()`. Gave it the same shape as
  `CostModel.estimate(..., as_of=...)` rather than inventing a different
  convention for a second point-in-time gate.
- **`as_of` computed once in `RuntimePipeline.process_market_event()`,
  before the compliance call, and reused for the cost lookup** — previously
  `as_of_date(market_event.get("ts"))` was only called once, at the cost
  step. Now both gates need it, and computing it twice (once per gate) would
  mean a missing `market_event["ts"]` fails at a different point depending
  on which gate happens to run first. One computation, shared, means the
  failure point is deterministic regardless of gate ordering.
- **Eligibility resolves against `instrument.venue`, not the market event's
  `venue` — a real design choice, not a detail.** The alternative (market
  event venue, mirroring how the cost registry resolves — see [[M04-notes]])
  looked more consistent at first glance. It breaks
  `test_t5_the_raise_propagates_out_of_the_pipeline_uncaught` in
  `test_cost_registry_conformance.py`, which deliberately sets
  `market_event["venue"]="coinbase"` while `instrument.venue="kraken"`, to
  isolate a *cost*-registry failure from a *compliance* failure and prove
  the pipeline doesn't catch it. If compliance also read the market event's
  venue, that test's instrument would raise `EligibilityAbsent` before ever
  reaching the cost step it's testing. Reading `instrument.venue` (the venue
  the instrument is recorded as approved for, a comparatively static fact)
  and leaving `venue = market_event["venue"]` for cost (the venue the order
  actually executes on, which can legitimately vary event-to-event) is the
  interpretation that keeps both existing tests' intent intact.
- **`ComplianceDecision.eligible` tri-state mapping**: `True` when the
  registry's `may_open_new` is true; `None` when the effective status is
  `EXPIRED` or `REVIEW` (genuinely unresolved — AMOS §5's own framing for
  expiry, and an assessment-in-progress state); `False` for every other
  blocking status (`BLOCK_NEW`, `HUMAN_ACTION_REQUIRED`, `REJECTED`,
  `LEGAL_FREEZE` — definitive). A block from the leverage/instrument-type/
  spot-only/swap-free checks below the eligibility check reports
  `eligible=True` — those are contract-mechanics rules, not an eligibility
  question, and conflating the two axes into one boolean would have lost
  information `allowed=False` alone can't carry.
- **The DR02 interim record's status/evidence/levels chosen to match Apex's
  current behaviour, not to reflect a real screening verdict.** CONDITIONAL
  (not the reference conformance fixture's illustrative REVIEW-with-a-
  failing-`possession_rule` BTC/KRAKEN example — see Surprises), evidence
  S4 (house determination), all five tradability levels passing. Every
  existing call site and all 139 pre-milestone tests already treat BTC-USD
  as approved (`sharia_approved=True`, unconditionally, everywhere); this
  milestone's job is closing the structural gap (raise-on-absence, G1
  unpassable), not issuing a new, unrequested screening restriction on the
  one instrument Apex actually trades. Flagged as a placeholder under
  Questions, not silently presented as a real assessment.
- **`ruling_authority=None` on the interim record, per DR02 S1 — the load-
  bearing field.** This is what keeps `g1_ready()` false regardless of how
  complete the interim list becomes. `build_default_registry()`'s own
  `g1_ready()` is tested directly (not just a hand-built fixture registry),
  so the production object itself is proven G1-unpassable.
- **Six-month expiry window (2026-05-31 → 2026-11-30), picked, not
  specified.** DR02 S2 requires an expiry but not a duration. Verified the
  choice doesn't mask a coverage gap in [[M03-notes]]'s R1–R7 determinism
  harness, whose synthetic replay dates run to ~2027-01-05: those tests
  assert digest determinism and event counts, not trade outcomes, so a
  record expiring mid-replay still produces identical, correct digests
  either side of the expiry.

## Surprises / where the plan didn't match the code

- **`tests/test_paper_bot_scenarios.py::build_instrument()` had a latent
  venue mismatch, harmless until now.** Its instrument carried
  `venue="coinbase"` while the one test that runs the real pipeline
  (`test_blocked_trade_due_to_cost`) sends a market event at `venue="kraken"`
  — fine before this milestone, since `ShariaComplianceGate` never looked at
  venue at all. Once eligibility became venue-keyed, that instrument raises
  `EligibilityAbsent` before the test ever reaches the cost block it's
  actually testing. Re-venued to `"kraken"`, matching the market event and
  every other fixture in the suite — same move [[M04-notes]] made on two
  different fixtures for the same underlying reason (a registry that now
  legitimately cares about a field nothing used to check). The assertion
  under test didn't change.
- **`run_paper_bot.py` was already broken, from Milestone 4, before this
  milestone touched anything.** Its `build_instrument()` sets
  `venue="coinbase"` and its fixture events are dated April 2026 — before
  the Kraken cost schedule's 2026-05-31 effective date. Running it has
  raised `CostScheduleAbsent` since M4 landed (no schedule for "coinbase",
  and the dates predate the one schedule that exists). This milestone
  doesn't cause the breakage, it just moves the failure earlier —
  `EligibilityAbsent` at the compliance step now fires first, since
  compliance also has no record for "coinbase". Not fixed: this script
  isn't imported by the test suite and isn't in this milestone's build
  steps, unlike the paper-bot-scenarios fixture above, which the DoD
  requires stay green. Confirmed by actually running it
  (`python -m adaptive_apex.run_paper_bot`) rather than reasoning about it
  from the code alone.
- **The reference conformance fixture's own worked example for BTC would
  have been a regression if ported literally.** `eligibility_registry/
  test_eligibility.py`'s BTC/KRAKEN record uses `Status.REVIEW` and
  `Levels(True, True, True, True, False)` — `possession_rule` failing. That
  fixture exists to exercise the registry's mechanics (a status that *can*
  block), not as Apex's real interim assessment. Porting it as the
  production record would have made `may_open_new` false and newly stopped
  BTC-USD from trading in every test and run script that currently assumes
  it can — a functional change well outside "port the registry, wire the
  gate, populate one interim record per DR02."
- **Follow-up, checked before starting M6: no invariant enforces
  `instrument.venue == market_event["venue"]`, anywhere.** The
  `instrument.venue`-vs-market-event-venue split above (compliance reads the
  former, cost reads the latter) was a deliberate test-isolation choice, but
  it left open whether the two can actually diverge in a real run. Traced
  every live/replay path: `InstrumentSpec` has no venue validation
  (`compliance/universe.py`); each live adapter hardcodes its own venue
  literal into the event, independent of the `InstrumentSpec(venue=...)`
  literal in the entry script and of `live_factory.py`'s separate
  config-driven adapter choice; `CSVReplayAdapter` allows a per-row venue
  override, still paired with one fixed instrument for the whole replay run.
  They agree today only because every entry script's hardcoded values happen
  to match. Not a defect to fix inside this milestone's scope — logged as
  open-items #9, most relevant to M6 since it's exactly the kind of ambiguity
  a governance/authority placement should not silently inherit.

## Questions for the operator

- **The interim BTC-USD/kraken record's status, evidence tier and
  tradability levels are a placeholder screening verdict, not a ruling.**
  Set to CONDITIONAL / S4 (house determination) / all five levels passing,
  chosen specifically to preserve Apex's current behaviour rather than as an
  actual assessment. [[DR02-interim-sharia-screening-framework|Interim Sharia Screening Framework]] item 5 ("ratify the
  screening basis... which standard, which ratios, which thresholds") and
  item 3 (possession/custody questions specific to crypto, which is exactly
  what the reference fixture's failing `possession_rule` gestures at) are
  both still open and carried to the Sharia authority on appointment.
- **The interim record's six-month validity window is a provisional
  engineering choice, not a ruling on re-screening cadence.** DR02 requires
  an expiry but doesn't set a duration; flagged for the appointed authority
  per DR02's carried item 5.
- **`run_paper_bot.py`'s stale venue/date mismatch, found above, is
  unresolved.** Small, low-risk fix (re-venue to "kraken", re-date on/after
  2026-05-31) but outside this milestone's build steps — deferred rather
  than freelanced.

## Verification

- New tests: `tests/test_eligibility_registry.py` — 18 tests. E1–E10 port
  the reference conformance suite into pytest style (unknown asset raises;
  APPROVED unreachable without a ruling authority; expiry outranks stored
  status; S5 evidence blocks regardless of status; failing tradability
  levels block; hold-and-flag disposal stays open when new exposure is
  blocked; auto-exit never permitted, including `no_auto_exit()`'s escalate
  flag on hard-stop statuses; S2/S3 requires a stored source; G1 unpassable
  with records present *and* with none at all; missing-authority declared
  in `exclusions`, not omitted). Five more wire `ShariaComplianceGate`
  itself: the interim record resolves allowed/eligible True; an unlisted
  venue raises `EligibilityAbsent` uncaught through the gate (A2-4); a
  leverage block still reports `eligible=True` (independent axes); the
  interim record's own expiry flips `eligible` to `None`; the shipped
  `build_default_registry()` is G1-unpassable. All pass standalone
  (`pytest path::test_name`) and in the full suite; spot-checked four of the
  DoD-critical ones individually rather than trusting the batch run alone.
- Full suite: 139/139 baseline → **157/157** after (139 existing + 18 new),
  zero regressions.
- Committed to a worktree branch first (`worktree-m0-ledger`, not entered by
  this session — flagged to the operator before committing, per the
  worktree-ownership rule, rather than assumed). Fast-forwarded into
  `master` as `461fabd` (from `db2b172`) once the operator confirmed the
  ledger wasn't visible from the main checkout; 157/157 reverified in
  `master` after the merge. Pre-existing, unrelated dirty state in
  `artifacts/paper/*.jsonl` (stale pre-M1 data — `liquidity_role:
  "maker_like"`, venue `"coinbase"` — present in the worktree before this
  session started) was left untouched in both locations, per the operator's
  explicit choice.

