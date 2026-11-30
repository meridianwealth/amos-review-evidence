---
tags: [build, milestone, M04]
milestone: 04
status: complete
---

# Milestone 04 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]

## Decisions taken during the build

- **`CostModel.estimate()`'s signature had to change; it could not be
  extended.** The plan's step 4 reads as though the registry slots in behind
  the existing call ("replace the internal `FeeEngine` call"), which would
  leave `estimate(venue, spread_bps, slippage_bps, liquidity_role)` intact
  and simply swap where `fee_bps` comes from. That fails T2 by construction:
  if the market event's `spread_bps` and `slippage_bps` still get added to
  the round trip, then two of the three numbers reaching `economics.py` did
  *not* originate from `resolve_cost`, which is precisely what T2 forbids.
  The signature is now
  `estimate(instrument_id, venue, account_class, size_usd, as_of,
  purification_required, known_by)` and the method's entire arithmetic is
  "resolve the BUY leg, resolve the SELL_TO_CLOSE leg, add them".
- **`liquidity_role` was removed from the call site rather than hardcoded.**
  The plan hardcodes `side` and `account_class` and is silent on the role.
  But a caller-supplied `liquidity_role` *is* the mechanism R-002 travelled
  by — `maker_like` at five call sites resolving Kraken to 25bps/side. The
  durable fix is to make it unsayable by callers: `CostSchedule` now carries
  `liquidity_role` as part of the schedule's identity, and
  `CostEstimate.liquidity_role` *reports* what was resolved. The field still
  exists on market events (the EQS gate and `indicator_engine.py` read it);
  nothing on the cost path does.
- **Both legs are resolved, not one leg doubled.** The plan says hardcode
  `side="BUY"`. That is correct for the *entry*, but a round trip has an
  exit, and the reference's `CostSchedule.price()` deliberately zeroes
  `transaction_tax` on anything that isn't a BUY. Doubling the buy leg would
  quietly assume tax symmetry that the reference explicitly rejects. Two
  resolves per decision; today they happen to be equal (tax is 0.0 for
  Kraken spot), which is exactly why hardcoding it would have gone unnoticed.
- **`purification` is tri-state, not the reference's present/absent.** The
  plan asks for "present-but-unresolved". `Amount(0.0)` is not available for
  this — Fix 2 §7 is explicit that the exclusion is "a gap disclosure, not a
  zero", and §3.3 makes the absent-vs-zero distinction load-bearing. But
  `None` is also wrong, because Apex genuinely *knows* whether the component
  applies (`InstrumentSpec.purification_required`, which existed and was
  unused by any cost path). So: `None` = does not apply; `UnresolvedComponent(reason)`
  = applies, rate unknown, contributes no number, always appears in
  `exclusions` and in `source_values` as `{"status": "unresolved"}`.
- **`CostSchedule` gained `stated_gaps`.** The Kraken schedule prices
  exchange commission only — spread, slippage and market impact are 0.0
  because nobody measured them, not because they were measured at zero.
  Fix 2 §5.3 requires that be "recorded and reported with the backtest", so
  the limitation is a field on the schedule that flows onto every estimate's
  `exclusions`, rather than a comment someone has to go and find.
- **The `as_of` coercion raises on a missing `ts` rather than defaulting to
  today.** `as_of_date()` accepts what Apex's sources actually emit (epoch
  float from the live Kraken connector and CSV replay, ISO-8601 string from
  recorded fixtures and JSONL event files) and raises `CostRegistryMisuse`
  on `None`. Defaulting to today would silently resolve every historical
  decision against the newest schedule — the exact look-ahead T4 exists to
  catch, and the same wall-clock-fallback shape [[M03-notes]] closed in
  `paper_simulator.py`.
- **`cost_registry.py` added to M03's replay-path wall-clock scan** for the
  same reason. A `date.today()` in the registry would defeat bitemporality
  everywhere at once.

## Cost registry — how it was ported

Structure kept unchanged from the reference `cost_registry/cost_registry.py`;
the adaptations were all forced by Apex being a USD-quoted crypto book rather
than a GBP equity book, plus the two naming hazards the plan flagged:

- `size_gbp` → `size_usd`, `commission_flat_gbp` → `commission_flat_usd`.
  Impact formula (`coeff * sqrt(size/1000)`) kept as-is; the coefficient is
  0.0 on the only registered schedule, so the shape is inherited but dormant.
- Reference `CostEstimate` → **`RegistryCostEstimate`**, per the plan's
  correction. `execution/cost_model.py` already owns a `CostEstimate` with a
  completely different shape (`entry_cost_bps`/`exit_cost_bps`/…), and two
  same-named cost objects in adjacent modules is a wrong-import waiting to
  happen.
- `instrument_class` → `instrument_id`, matching Fix 2 §4's stated signature
  and the plan's step 3 (`instrument_id ← instrument.symbol`).
- The reference's `load_schedules(config)` / `AWAITING_INPUT` empty-loader
  pattern is kept, but production uses `build_default_registry()`, which
  registers exactly one schedule. Everything else raises. That is not an
  omission to fill in later — it is the correct posture for costs nobody has
  measured, and T5 pins it.

The parameter bridge at `runtime/pipeline.py::process_market_event()`, as the
plan's step 3 specified: `instrument_id ← instrument.symbol`, `side ← "BUY"`
(module constant `ENTRY_SIDE`, long-only per the compliance gate),
`account_class ← config` (`gates.costs.account_class: retail_spot`),
`size_usd ← config` (`gates.costs.placeholder_notional_usd`, see operator
questions), `as_of_timestamp ← as_of_date(market_event["ts"])`.

## T1–T8 — how each was adapted

- **T1 is two tiers, and this is the one place the suite falls short of Fix 2
  as literally worded.** "No numeric cost constant exists outside the
  registry" is simply not true of Apex and cannot be made true inside this
  milestone: `research/` carries its own constants as a separate consumer of
  `config/system.yaml`'s canonical 80bps, and `strategy_testing/` is closed
  until M13 by the standing rules. So **T1a** asserts the strong claim over
  the 16 modules on the decision path — zero cost rates declared outside the
  registry, which is where a second source actually *was* R-002 — and **T1b**
  freezes the remaining 32 across 11 files as a counts-per-file inventory
  that may shrink but never grow. Both are real tests. The gap between them
  and Fix 2's unqualified sentence is stated in the test module's docstring
  rather than hidden behind a regex loose enough to report zero.
  - Worth noting on the regex: the first draft (ported from the reference)
    matched 11 lines; a naively broadened version matched 111, most of them
    `target_bps`/`stop_bps` alpha fields and `.get("fees_bps", 0.0)` reader
    fallbacks. Neither is a cost *rate* being declared. The final rule
    matches a cost-token identifier assigned a numeric literal, and
    deliberately excludes `.get(...)` reads (reading a field off an event
    declares nothing) and zero-valued positional fallbacks.
- **T2** instruments the real thing rather than asserting about it: a
  `_RecordingRegistry` subclass wraps the production schedules, the real
  `RuntimePipeline` runs, and the test asserts exactly two resolves
  (BUY then SELL_TO_CLOSE), that `result.cost.round_trip_cost_bps` equals
  their sum, and that `economics.expected_net_edge_bps` is
  `gross_edge − that same sum`. A companion test greps `cost_model.py` for
  a surviving `FeeEngine` import or call (the docstring still *mentions*
  FeeEngine to explain why it is gone, so the check is on the import and the
  call, not the word).
- **T3** is both in-process equality and a cross-process subprocess check,
  mirroring how [[M03-notes]] handled R2 — this repo sets no `PYTHONHASHSEED`,
  so separate interpreters get their own randomized hash seed.
- **T4** needed a two-schedule fixture (`_two_schedule_registry()`, 26bps →
  40bps at 2026-05-31) since production has one schedule by design. Three
  cases: the right schedule for the date; hindsight does not leak (resolving
  a 2026-03 decision *today* still returns the 2026-03 schedule); and a
  decision made before the newer schedule was recorded raises rather than
  reaching forward.
  - **This is where my first draft was wrong.** I initially asserted that
    `as_of=2026-06-01, known_by=2026-02-01` returns schedule v1. It does not
    — v1's effective window has *closed* by 2026-06-01, so the honest answer
    is `CostScheduleAbsent`, not "fall back to the older schedule". Getting
    this wrong in the test and then reading the failure is what made the
    §5.3 posture concrete: when no schedule covers the moment, the registry
    says so; it does not reach in either direction.
- **T5** is seven tests, and the one that matters most is
  `test_t5_the_raise_propagates_out_of_the_pipeline_uncaught` — E3-3 is
  specifically about a fallback *relocated one level down*, so it is not
  enough that the registry raises; the pipeline must not catch it.
- **T6** is written now, as the plan asks, but against the two-schedule
  fixture so it is a genuine test today rather than a dormant one: a
  four-date span across the fee change resolves `["1","1","2","2"]` with no
  blended figure. Paired with
  `test_t6_production_registry_still_has_exactly_one_schedule`, which is a
  tripwire, not a correctness claim — the day a second measured schedule is
  registered, that test fails and tells whoever added it to re-point T6 at
  production.
- **T7** checks both `RegistryCostEstimate` and `CostSchedule` for
  borrow/financing/margin fields, plus the purification tri-state and the
  stated-gaps disclosure.
- **T8** added `cost_amplification: float` to `TradeEconomics` and threads it
  through **every** return path, including the rejections. That was a
  deliberate reading of "every economics-gate result": an amplification
  figure on a *rejected* trade is what tells you whether the strategy was
  marginal or was never in the neighbourhood. Confirmed the field did not
  previously exist, so this is a genuine addition, not a rename.

## Surprises / where the plan didn't match the code

- **A live second cost source the plan does not name, in the backtest path.**
  `CSVReplayAdapter` defaulted to `venue="replay"`. "replay" is not a venue,
  so `FeeEngine.get_schedule()` fell through to its `paper_default` row
  (10bps maker) and priced every replayed decision at **20bps round trip
  against a measured 80**. Structurally identical to R-002, sitting in the
  path used to evaluate strategies. Default changed to `"kraken"`, Apex's
  only validated venue; `tests/test_csv_replay_adapter.py` passes `venue`
  explicitly and was unaffected.
- **`get_cost_config()` was reading the wrong level of the YAML.** It looked
  for `costs` at the top of `system.yaml`; the block lives under `gates`. It
  therefore returned its hardcoded `80.0` default on every call — which
  happened to equal the configured value, so the bug was invisible and had
  presumably always been. Fixed while adding the two new keys. Anyone
  changing `round_trip_cost_bps` in the YAML before this would have seen no
  effect in `run_calibration.py` or `run_regime_backtest.py`.
- **The registry correctly refuses to price most of the repo's history, and
  that broke two existing fixtures.** The one schedule is effective from
  2026-05-31. M03's determinism bars start at epoch 0 (1970), and
  `test_blocked_trade_due_to_cost` used venue `coinbase` at 2026-04-19. Both
  are tuples with no measured schedule, so both now raise — *correctly*. I
  re-dated the M03 bars into the schedule's window and re-venued/re-dated the
  paper-bot fixture. No assertion in either test changed; only the fixture
  coordinates moved onto a tuple that has a schedule. The M03 harness is
  strictly stronger for it — it now exercises the real cost path instead of
  a venue with no schedule.
  - The general point is worth flagging: **no backtest before 2026-05-31 can
    be priced at all.** That is Fix 2 §5.3 working as designed (a stated gap,
    not something to interpolate), but it is a real constraint on what
    Stage 1 evidence can be produced from `BTC_DATA`, which is 2017-onward
    Binance BTCUSDT. Raised under operator questions.
- **`throwaway_phase_{one,four,five,six}.py` and `throwaway_kernel_economics.py`
  call the old signature and will now raise `TypeError` if run.** Left
  unported: root-level scratch scripts, not in the package, not imported by
  the suite, and the plan names `runtime/pipeline.py` as the one real call
  site. Flagged rather than silently fixed, same posture as [[M03-notes]]
  took on out-of-scope findings.

## Questions for the operator

- **Sharia purification rate — escalated verbatim, not resolvable here.**
  Fix 2 §7 / §14 place this outside AI authority. Does the approved
  methodology require purification of incidental impermissible income on
  screened long-only spot positions, and if so on what basis is the rate
  computed and at what frequency? Until answered, any instrument with
  `purification_required=True` carries the exclusion line and contributes no
  number to the total. See [[DR02-interim-sharia-screening-framework|Interim Sharia Screening Framework]].
- **The resolved 80.0 bps is a floor, not a central estimate.** The schedule
  prices exchange commission only. `config/system.yaml`'s own measurement
  note estimates all-in market-order cost at ~85–95bps once the spread
  crossed twice is included. Running the economics gate against a known
  floor overstates net edge by an unmeasured amount. Whether to proceed on
  the floor or measure spread/slippage/impact first is a judgment call, not
  mine — but note it interacts with the gate defaults
  (`min_edge_to_cost: 3.5`, `haircut: 0.25`), which are already deliberately
  defensive.
- **Sizing-before-cost is a real architectural gap this milestone surfaces
  and does not solve.** The pipeline computes cost before anything sizes the
  position, so `size_usd` is `gates.costs.placeholder_notional_usd: 1000.0`.
  It cannot change the answer today — the only schedule has
  `commission_flat_usd=0.0` and `impact_coefficient=0.0`, so the figure is
  size-invariant — but it becomes load-bearing the moment a schedule with
  either is registered. Marked provisional in the ledger. The ordering
  question (does sizing move before cost, or does cost get resolved twice?)
  is an architecture call.
- **Fix 2 §6.3's cost-dominated flag is not implemented.** The plan's T8 asks
  only for the `cost_amplification` field, which is in and tested. §6.3
  additionally requires that amplification above 5× flags the hypothesis
  **cost-dominated** and carries that flag through every downstream report.
  That changes gate semantics, so it was not freelanced. Needs a decision on
  whether it lands in M09 with the Domain E harness.
- **No pre-2026-05-31 backtest can be priced.** See surprises above. If
  Stage 1 evidence needs to span `BTC_DATA`'s 2017-onward history, that
  requires either a historical Kraken fee schedule researched and registered
  with an honest `recorded_at`, or an explicit decision to report those runs
  with cost unresolved. Interpolating is non-conformant per §5.3.
- **Two duplicate cost figures remain outside the registry**, both flagged by
  T1b, neither closable here. `runtime/paper_live_runner.py:36` declares
  `KRAKEN_TAKER_FEES_BPS: float = 40.0`, duplicating the registry's measured
  figure — it should read from the registry.
  `strategy_testing/t1_strategy_tester.py:229-230` substitutes 12.5bps for a
  missing cost via `_field(cost, "entry_cost_bps", 12.5)`, which is
  R-002-shaped (a silent default for an absent cost).
  `strategy_testing/` is closed until M13 per the standing rules.

## Verification

- New tests:
  - `tests/test_cost_registry_conformance.py` — 28 tests: T1a/T1b (2), T2 (2),
    T3 (2), T4 (3), T5 (7), T6 (2), T7 (5), T8 (4, one of which runs the real
    pipeline). Covers scenarios E3-1 through E3-4 at the code level.
  - `tests/test_cost_registry_pipeline_integration.py` — 7 tests, the
    Definition-of-Done criterion. The load-bearing two are
    `test_real_pipeline_resolves_exactly_the_measured_round_trip` (80.0 bps
    end-to-end through the real `RuntimePipeline`) and
    `test_the_live_path_and_the_research_path_now_read_the_same_number`
    (`config/system.yaml`'s canonical 80.0 == the registry-resolved figure —
    the whole of R-002 in one assertion). Also a full CSV replay →
    `ReplayRunner` → `RuntimePipeline` run, 60 bars, all priced at 80.0, no
    stubs anywhere.
  - `tests/test_cost_model.py` — rewritten for the new contract, 2 tests → 4.
    Both original claims survive (Kraken taker is 40bps/side / 80 round trip;
    the call fails loudly rather than defaulting) — what fails loudly is now
    an unlisted venue rather than an omitted `liquidity_role`.
  - All 39 tests in the three files pass standalone (`pytest path::test_name`)
    as well as in the full suite.
- **Before this milestone, no test in the repo exercised Apex's real cost
  path at all** — every pipeline test used a `FakePipeline` or `_StubPipeline`.
  That is how R-002 survived as long as it did, and it is why the integration
  file is worth more than its test count suggests.
- Full suite: 102/102 baseline → **139/139** after (102 existing + 37 new),
  zero regressions. Verified after each file touched: registry added (102),
  config changes (102), pipeline cutover (9 failures, all the fixture-date /
  unlisted-venue cases described above), fixtures corrected (104), T8 field
  (104), conformance suite (132), integration suite (139).
- Merged to `master` as `db2b172` (fast-forward from `96be5da`), verified
  139/139 in the main checkout after merge.
