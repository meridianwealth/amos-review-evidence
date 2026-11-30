---
tags: [build, milestone, M03]
milestone: 03
status: complete
---

# Milestone 03 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]

## Decisions taken during the build

- **`runtime/reconcile.py::utc_now_iso()`** changed to `utc_now_iso(now:
  datetime | None = None)` — formats an injected timestamp; only reads the
  wall clock itself when no `now` is supplied (kept as a default, not
  removed outright, since nothing forced every caller of this generic
  formatter to already have a `datetime` in hand).
- **`runtime/reconcile.py::reconcile()`** gained a `now: datetime | None =
  None` parameter, threaded into both `_is_stale()` (which previously
  called `datetime.now(timezone.utc)` directly to compute broker-state
  age) and into the `ts=` field of the returned `ReconcileResult`. Same
  optional-with-fallback pattern as `utc_now_iso()` — a caller that cares
  about determinism (tests, future replay-mode reconciliation) injects
  `now`; a live caller that doesn't wire it through still works exactly as
  before.
- **Did not make `now` required.** `reconcile()`'s only live caller today
  is `legend/tools_era/run_live_guard.py` — archived, never touched per
  standing rules, not exercised by any test. Confirmed via grep this
  function has no other callers anywhere in `adaptive_apex/`; `LiveBot.reconcile()`
  calls a different class entirely (`runtime/live_reconcile.py::LiveReconciler`,
  which has no wall-clock read at all — checked, nothing to fix there).
  Making `now` required would have been a stricter change than the plan
  asked for, with a dead-code caller as the only cost/benefit trade-off, so
  kept it optional for lower-risk backward compatibility.
- **`runtime/paper_simulator.py::PaperBrokerSimulator._extract_ts()`** — the
  audited-for-the-same-pattern check on `paper_bot.py` didn't find a direct
  wall-clock read in that file itself, but traced one hop further into
  `PaperBrokerSimulator.simulate_entry()`/`simulate_exit()` (both called
  directly from `paper_bot.py`'s decision path) and found `_extract_ts()`
  fell back to `datetime.now(timezone.utc).isoformat()` when a market
  event's `ts` field was missing. Changed the fallback to raise `KeyError`
  instead — matching Milestone 1's "asked for a cost it doesn't have, it
  raises" posture applied to timestamps instead of costs. Confirmed no
  current caller (CSV replay, live Kraken adapter, `LiveEventEnricher`) can
  actually omit `ts`, so this closes a latent hazard rather than fixing a
  live one — same shape as the `replay_runner.py` finding in Milestone 1's
  notes.
- **`live_lifecycle.py`'s `time.time()` fallbacks left untouched.**
  `on_entry_filled(entry_ts=None)` and `evaluate_exit(now_ts=None)` both
  already accept an injected value and only read `time.time()` when the
  caller omits it — this is the parameterized pattern the plan asks for,
  already in place, not a violation to fix. It's also outside the plan's
  named scope (`live_bot.py`/`paper_bot.py`/`replay_runner.py`/`reconcile.py`)
  and not on the replay/decision path at all — `LiveLifecycleManager` is
  only constructed by `LiveBot`, never by `ReplayRunner` or `PaperBot`.
- **`paper_live_runner.py`'s `_utc_date_str()` left untouched** for the same
  reason: it already has a `_clock: Callable[[], str] | None = None`
  injection point on `PaperLiveRunner.__init__`, defaulting to
  `_utc_date_str` only when the caller doesn't override it. Already correct
  per this milestone's own standard; also live-operator orchestration, not
  the replay/decision path.

## R1–R7 harness — how it was ported

Ported the *acceptance criteria* from `stage0/replay_harness.py`'s
`REPLAY_ACCEPTANCE` table, not its `Recorder`/`RunCapture` classes verbatim
— those are built around wrapping arbitrary live boundary crossings one
input at a time, which doesn't fit Apex's actual replay path (`CSVReplayAdapter`
→ `ReplayRunner` → `RuntimePipeline`, where the full decision sequence for
a run is already the natural unit to hash). Instead, `tests/test_determinism_harness.py`
runs the *real* `RuntimePipeline` (no `FakePipeline`/stub anywhere in this
file) against a procedurally-generated OHLCV CSV (`math.sin`-based, not
random — deterministic by construction, so the fixture itself needs no
seed) and hashes the serialized decision list `ReplayRunner.run()` returns.

- **R1** (same process twice): two `ReplayRunner.run()` calls against the
  same CSV in one pytest process, same digest.
- **R2** (separate process, catches hash randomization): the same replay
  run twice via `subprocess.run([sys.executable, ...])` — this repo has no
  `PYTHONHASHSEED` set anywhere (checked: no `pytest.ini`/`conftest.py`/env
  file sets it), so each subprocess gets its own randomized hash seed by
  default; a third digest computed in-process is compared against both.
  All three match.
- **R3** (a week later / wall-clock independence): two-part check —
  (a) a static scan asserting none of the 15 modules on the real replay
  decision path (`replay/*`, `runtime/pipeline.py`, `features/*`,
  `execution/cost_model.py`, `runtime/economics.py`, `runtime/kernel.py`,
  `compliance/sharia.py`, all three `alpha/*.py` files) contain
  `datetime.now(`, `time.time()`, or `date.today(` — this is the actual
  mechanical guarantee, since none of those modules import `datetime` at
  all, monkeypatching `datetime.datetime.now` globally wouldn't intercept
  anything inside them (a module holding its own `from datetime import
  datetime` binding isn't affected by patching the `datetime` module's
  attribute); (b) a dynamic check that patches `time.time()` forward by
  seven days and reruns the replay, confirming the digest is unaffected —
  real defense-in-depth for any future code that calls `time.time()`
  directly rather than via a `datetime` import.
- **R4** (network disabled): monkeypatches `socket.socket.connect` and
  `socket.create_connection` to raise if called, then runs the replay and
  confirms it completes — a genuine proof, not a vacuous one, since the
  patch would fail the test if anything in the path tried to open a socket.
- **R5** (different seed → different digest) — **adapted**. Apex's replay/decision
  path has no RNG anywhere (confirmed by the new
  `test_alpha_models_have_no_unseeded_randomness` static check, build step
  3), so "seed" doesn't map onto anything real here. Substituted: two
  genuinely different input CSVs produce different digests — the same
  proof-of-non-vacuousness the reference R5 exists for, adapted to a
  system with no seed concept. Documented in the test file's module
  docstring, not silently substituted.
- **R6** (one input byte altered → divergence at the correct index): two
  CSVs identical except one row's `close` value 250 bps higher at a known
  index; a `_first_divergence()` helper (ported in spirit from the
  reference `compare()`, adapted to compare `ReplayRunner.run()`'s
  dict-list output instead of a `RunCapture`) finds the first differing
  index. Confirmed it lands exactly on the altered row, not before (rows
  before it are byte-identical since the feature enricher's rolling state
  only depends on bars seen so far) and not after (everything from that
  bar onward differs, since `ReplayFeatureEnricher` carries state forward
  cumulatively).
- **R7** (different input count consumed → detected): same CSV replayed
  full (220 bars) vs. truncated (`max_events=200`); `_first_divergence()`
  correctly reports the divergence at index 200 — the length mismatch
  point — rather than raising or silently truncating the comparison.

## Alpha randomness audit (build step 3)

Read all three strategy files
(`trend_breakout_v1.py`/`mean_reversion_v2.py`/`ema_regime_v3.py`) in full:
every one is a pure function of `FeatureBundle` → arithmetic → `AlphaForecast`,
no RNG, no I/O, no clock reads. Confirmed rather than assumed, per the
plan's own instruction — backed by a permanent static-scan test
(`test_alpha_models_have_no_unseeded_randomness`) rather than a one-time
manual read, so a future strategy addition that imports `random` fails the
suite instead of relying on someone remembering to re-check.

## Surprises / where the plan didn't match the code

- The plan names `replay/csv_replay_adapter.py` in its "Depends on" prose
  as something to port R1–R7 against; it already existed (ported in a
  prior, unlogged pass — `tests/test_csv_replay_adapter.py` already covers
  its basic parsing behaviour) and needed no changes for this milestone.
  Nothing to correct here, just noting it was already in place rather than
  something this milestone built.
- Found one more instance of the wall-clock-fallback pattern beyond the
  plan's named file (`reconcile.py`) and its named audit targets
  (`live_bot.py`, `paper_bot.py`, `replay_runner.py`): `paper_simulator.py`,
  one hop downstream of `paper_bot.py`. Closed it (see above) rather than
  leaving it as a known gap, matching how Milestone 1's notes handled an
  equivalent one-hop-downstream finding (`replay_runner.py` there).
  Flagging as a deviation from the plan's literal four-file list, not a
  silent scope expansion.

## Questions for the operator

- None. No governance/operator judgment call arises in this milestone.

## Verification

- New tests:
  - `tests/test_determinism_harness.py` — 9 tests: `test_r1_same_process_twice_identical_digest`,
    `test_r2_separate_process_identical_digest`,
    `test_r3_replay_decision_path_reads_no_wall_clock`,
    `test_r3_replay_digest_unaffected_by_shifted_wall_clock`,
    `test_r4_replay_completes_with_network_disabled`,
    `test_r5_different_input_produces_different_digest`,
    `test_r6_one_input_value_altered_detected_at_correct_index`,
    `test_r7_different_input_count_detected`,
    `test_alpha_models_have_no_unseeded_randomness`.
  - `tests/test_reconcile_clock_injection.py` — 4 tests proving `now` is
    genuinely threaded through `reconcile()`/`utc_now_iso()` rather than
    read internally, plus one confirming the no-`now` legacy path still
    works.
  - `tests/test_paper_simulator_ts_required.py` — 3 tests: a normal fill
    uses the market event's `ts`; missing `ts` raises `KeyError` on both
    `simulate_entry` and `simulate_exit` rather than reading the wall clock.
  - All 16 new tests pass standalone (`pytest path::test_name`) as well as
    in the full suite.
- Full suite: 86/86 baseline → **102/102** after (86 existing + 16 new),
  zero regressions. Verified after each file touched (`reconcile.py` at
  86/86, `paper_simulator.py` at 86/86, then each new test file added).
