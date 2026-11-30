---
tags: [build, milestone, M01]
milestone: 01
status: complete
---

# Milestone 01 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]

## Decisions taken during the build

- **`liquidity_role` made a required keyword-only argument** (not a
  positional default) on `CostModel.estimate()`, `FeeEngine.get_fee_bps()`,
  and `FeeEngine.calc_fee_quote()`, via a bare `*` in each signature. Every
  real call site already passed it by keyword, so this was a pure
  tightening — no call site needed reordering.
- **`runtime/pipeline.py:120`** changed from
  `market_event.get("liquidity_role", "maker_like")` to
  `market_event["liquidity_role"]` — a missing value now raises `KeyError`
  instead of silently guessing, per §29's posture.
- **`features/execution.py::ExecutionFeatureBuilder.build()`** — chose
  **delete** over **wire-through** for the redundant fee computation (step
  3 offered both). Wire-through isn't structurally possible without
  reordering the pipeline: features are built *before* `CostModel.estimate()`
  runs in `RuntimePipeline.process_market_event()`, so there's no cost
  figure yet to wire through at the point features are computed. Deleted
  the internal `FeeEngine` call entirely (confirmed unused downstream —
  `ExecutionFeatures.fees_bps` is set but never read by
  `runtime/economics.py` or anywhere else; grepped to confirm). Replaced
  with a direct `market_event.get("fees_bps", 0.0)` passthrough so the
  field keeps its shape (two existing tests construct `ExecutionFeatures`
  directly with an explicit `fees_bps=`, so the field itself couldn't be
  removed) without re-deriving a second, disconnected number from the same
  engine. This one file's change satisfies both build step 1 (no more
  default — there's no more FeeEngine call at all to default) and step 3
  (redundant computation deleted) simultaneously.
- **Every previously-hardcoded `"maker_like"` literal became an explicit
  `"taker"`** — `run_paper_bot.py`, `live_binance_adapter.py`,
  `live_ibkr_adapter.py`, plus the two Kraken connectors that had no field
  at all (`connectors/kraken_adapter.py`, `execution/live_kraken_adapter.py`).
  The plan's step 2 says "explicit, named value per venue rather than a
  blanket default" without dictating the value for the first three files.
  Chose `"taker"` uniformly because: IBKR's own `submit_order()` already
  defaults `order_type` to `"MKT"` (market = taker); Binance's
  `submit_order()` isn't wired yet so there's no established real
  behaviour to preserve; and this is consistent with the milestone's own
  headline finding that Apex's live/paper orders are market orders. Zero
  `"maker_like"` occurrences remain anywhere in `adaptive_apex/` after this
  (confirmed by grep) — stronger than the DoD's "zero as a default" bar.

## Surprises / where the plan didn't match the code

- **Found and closed one more instance of the same defect, beyond the
  plan's five named call sites: `adaptive_apex/replay/replay_runner.py`**.
  `ReplayRunner._event_to_market_event()` never set `liquidity_role`
  either, and `ReplayRunner.pipeline` defaults to the real
  `RuntimePipeline()`. No test currently exercises this path with the real
  pipeline (`tests/test_replay_runner.py` always injects a stub), so it
  wasn't a test regression risk — but a real (non-test) replay run would
  have hit a fresh `KeyError` the moment `pipeline.py:120`'s default was
  removed, where before it silently got `"maker_like"`. Added
  `"liquidity_role": "taker"` to `_event_to_market_event()`'s returned dict
  to close it, matching the same reasoning as the Kraken connectors. This
  is outside the plan's literal five-file list; flagging it as a deviation
  rather than silently expanding scope.
- **`adaptive_apex/runtime/paper_live_runner.py`** turned out fine without
  a direct edit: it sources its market event via
  `LiveEventEnricher.enrich(adapter=..., market_event=raw_event)`, which
  starts from `dict(market_event)` and never strips keys — so once
  `execution/live_kraken_adapter.py::get_latest_market_event()` carries
  `liquidity_role`, it survives unmodified all the way to the real
  pipeline. Traced this chain fully before concluding no change was needed
  here; noting it since it wasn't obvious from the plan's file list either.
- **Confirmed one real (non-stub) pipeline integration test exists**:
  `tests/test_paper_bot_scenarios.py::test_blocked_trade_due_to_cost` uses
  `build_bot_with_real_pipeline()` (no `pipeline=` override → real
  `RuntimePipeline()`). This slightly narrows the plan's own stated
  verification claim ("no test file instantiates the real ... RuntimePipeline
  directly") — one does. It already set `"liquidity_role": "maker_like"`
  explicitly in its fixture event, so it was unaffected either way; noting
  the correction for the record rather than silently trusting the plan's
  claim.
- Left five top-level `throwaway_*.py` dev scripts untouched (not in the
  plan's scope, not imported by any test, not in `legend/`). All already
  passed `liquidity_role` explicitly by keyword, so the signature
  tightening didn't break them syntactically. Ran all five manually as an
  extra sanity check: four ran clean; `throwaway_phase_five.py` fails with
  `AttributeError: 'dict' object has no attribute 'compliance'` —
  confirmed pre-existing (it calls `Kernel().decide({...})` with a raw
  dict instead of a `KernelInput`), unrelated to this milestone, not
  touched.

## Questions for the operator

- None. No governance/operator judgment call arises in this milestone.

## Verification

- Static grep: `grep -rn "maker_like" adaptive_apex/` → **zero matches**.
- New tests: `tests/test_cost_model.py` —
  `test_kraken_taker_resolves_to_measured_80bps_round_trip` (asserts
  `fees_bps == 40.0`, `round_trip_cost_bps == 80.0` at
  `venue="kraken", liquidity_role="taker"`, matching
  `config/system.yaml`'s `round_trip_cost_bps: 80.0`) and
  `test_missing_liquidity_role_raises_type_error` (omitting the kwarg
  raises `TypeError`, not a silent default). Both pass standalone and in
  the full suite.
- Full suite: 82/82 baseline → **84/84** after (82 existing + 2 new),
  zero regressions.
