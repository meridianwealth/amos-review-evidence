# AMOS on Adaptive Apex — Stage 1 Milestone Plan

Built by reading both packs directly, not by trusting either document's summary of
itself: unzipped and inspected the Apex code pack, ran `pytest tests/ -q` (82 passed,
confirmed), read ARCH-06 v1.6 in full (all 50 sections), read all 176 scenarios
across domains A–K, read the run-record contract, the cost and eligibility
registries, the gate scorer, DR01/DR02, and the Fix1–Fix4 documents. Every file
path, scenario code, and number below was checked against source, not assumed.

**Governing policy: architecture-first, per the master prompt.** Where Apex and
ARCH-06 disagree, Apex's code changes to satisfy ARCH-06 — not the reverse.

**One finding sharper than either document states, load-bearing for Milestone 1:**
the R-002 cost defect is not confined to `cost_model.py`'s default. Every call site
that constructs a market event — `runtime/pipeline.py:120`, `features/execution.py:43`,
`run_paper_bot.py:35`, `execution/live_binance_adapter.py:37`,
`execution/live_ibkr_adapter.py:50` — hardcodes or defaults `liquidity_role="maker_like"`.
The Kraken connector, the only validated live venue, **never sets it at all**, so it
falls through to the same default. Meanwhile `config/system.yaml`'s canonical
`round_trip_cost_bps: 80.0` (correct, measured, taker) is consumed only by the
research/backtest path (`t1_strategy_tester.py`, `equity_curve_tester.py`,
`run_calibration.py`), which defaults to `taker`. **Two live, disconnected cost
sources exist right now**, and none of the 82 existing tests exercise the real
`CostModel`/`FeeEngine` path at all — every test that touches the pipeline uses a
`FakePipeline` or `_StubPipeline`. This means the fix in Milestone 1 cannot regress
any existing test (verified by grep across `tests/`), and it also means the defect
has had zero test coverage since it was introduced.

A second, smaller finding: `execution/live_factory.py`'s Kraken branch prints
`api_key`/`api_secret` length and first-four-characters to stdout on every
connection ("KRAKEN CONFIG CHECK"). Not a full secret leak, but it is exactly the
"remove secret logging" item §49 and risk R-003 call for. Folded into Milestone 1
as a one-line removal.

---

## How this plan is executed

**One milestone at a time. Stop and report after each — do not chain
milestones in the same session.** Each milestone below already states its own
build steps, its own tests, and its own definition of done — that's the
execution instruction, not just a description. There's nothing to add on top
of that per milestone; what's below is the handful of rules that apply
*across* milestones and wouldn't otherwise be written down anywhere.

**Verification report — fill in after every milestone, then append it to
`MILESTONE_LEDGER.md` (append-only, same discipline as `STRATEGY_HISTORY.md`
in this codebase — never rewritten, only added to):**

```
## Milestone [number] — [name]
Date: [date]

Baseline suite (before this milestone): [N/N passed]
Final suite (after this milestone):     [M/M passed]
New tests added:
  - [test file::test name] — [one line: what it checks]

Files touched:
  - [path] — [one line: what changed]

Scenario codes named in this milestone's Definition of Done:
  - [code]: [CLOSED and harness-verified / code fix in place but not yet
    scenario-harness-verified, pending M__ / not applicable at current scope]

Deviations from the plan:
  - [none, or describe — if a build step doesn't match what's actually in the
    code once you get there, say so and cite the line; don't silently improvise]

Open questions raised for the person:
  - [none, or list — anything the plan flagged as a governance/operator
    judgment call, not yours to resolve]

Status: [READY FOR NEXT MILESTONE / BLOCKED]
```

**Standing rules, binding across every milestone — not repeated per milestone
below, but in force for all of them:**

- Never regress a previously-passing test. A milestone that breaks one stops
  there — fix or revert before continuing, never ship a known regression "to
  fix later."
- Never touch `legend/`. Archived, verified dead, not a reference for how
  anything works.
- `artifacts/` and `STRATEGY_HISTORY.md` are append-only — correct in place if
  wrong, never rewritten wholesale.
- Never read the wall clock inside a decision path; thread it as a parameter.
  Never introduce unseeded randomness.
- Don't open `alpha/`, `strategy/`, or `strategy_testing/`'s active-strategy
  path before Milestone 13, even where it looks like a convenient shortcut in
  an earlier milestone.
- Where the plan itself flags something as a governance or operator judgment
  call (the A4/G6 placement in Milestone 6, the mechanism/counterparty/kill-threshold
  ratification in Milestone 13), implement the plan's stated default, mark it
  provisional in the verification report, and surface it as an open question —
  don't resolve it yourself and move on.
- Every new test passes standalone (`pytest path::test_name`) as well as in
  the full suite — a test that only passes as part of a larger run is hiding
  an ordering dependency.

**If a milestone doesn't verify clean:** don't mark it done. Report the actual
pytest failure, not a paraphrase. Fix within that milestone's own scope; if
the fix needs something that belongs to a later milestone, that's a sign the
plan's ordering needs revisiting, not something to freelance around mid-build.
If the plan itself turns out to be wrong about the code (a file doesn't exist
where it says, a described behavior isn't actually there), say exactly that
and cite the line — don't silently redesign the milestone.

**Resuming in a new session:** run the full suite, report the current pass
count, then read `MILESTONE_LEDGER.md` from the bottom up to find the last
entry marked `READY FOR NEXT MILESTONE`. If the last entry is `BLOCKED`,
resolve the open question with the person before writing any code — don't
route around a blocker by starting a different milestone out of order.

**Kickoff message for session one:** *"Start Milestone 0. Produce the
verification report and stop before Milestone 1."* Every later session:
*"Continue with Milestone [N]. Produce the verification report and stop
before Milestone [N+1]."*

---

## Milestone 0 — Universe and correlation measurement

**What it produces:** a measured answer to "is Stage 3 reachable on the evidence
this universe can ever produce," using `stage0/universe_measurement.py` (ported,
not rewritten — it takes adjusted-close price data and needs no Apex wiring) against
Apex's actual BTC price history in `adaptive_apex/data/markets/` and `BTC_DATA/`.

**Depends on:** nothing.

**Build steps:**
1. Point `universe_measurement.py` at the real BTC daily series; run it three ways
   per its own instructions — full prequalified universe (not yet defined at Apex's
   current single-instrument scope, so this run is a placeholder), ring-fence only
   (BTC-USD alone, ρ̄ undefined for n=1), and by asset class (n/a yet).
2. Record effective breadth, the stressed vs. full-sample ρ̄, and the years-to-significance
   table at plausible Sharpe values (0.2–0.8), exactly as the tool's worked example does.
3. This is diagnostic, not corrective — it doesn't change what gets built, it tells you
   whether the multi-year evidence window G6-2 will eventually demand is realistic on
   BTC-USD alone before you've sunk months into governance work assuming it is.

**Definition of done:** no scenario in the 176-set covers this (§46.9's data-history
minimums are the closest thing — 20 non-overlapping regime windows, 2 volatility
cycles, one 30%+ stress episode — and this run tells you directly whether BTC-USD's
history clears them). Substitute criterion: a written number for effective breadth
and the Sharpe/years table, both reported for the full sample and the worst stress
window.

**Tested during the build:** the tool's own logic is unit-testable in isolation from
Apex; no pipeline changes are involved, so nothing else can regress.

**What it unblocks:** an honest read of whether §46.9's history minimums are even
attemptable on a single-instrument crypto universe, before Milestone 8 has to decide
what "not applicable at current scope" actually means for domain B/C2 scenarios.

**Blocked by:** nothing.

**Rough size:** half a day — it's a script run against data you already have, not a
build.

---

## Milestone 1 — Close the live cost-source contradiction

**What it produces:** one cost path through the live and paper pipeline, with no
silent default anywhere and no second, disconnected source feeding the same decision.

**Depends on:** nothing.

**Build steps:**
1. Remove the `liquidity_role: str = "maker_like"` default from
   `execution/cost_model.py::CostModel.estimate()`, `execution/fees.py::FeeEngine.get_fee_bps()`
   and `.calc_fee_quote()`, `runtime/pipeline.py:120`, and `features/execution.py:43`.
   Make it a required keyword argument everywhere; a missing value is an error, not
   a guess — this is the same posture §29 and the reference `cost_registry.py`
   take ("asked for a cost it does not have, it raises").
2. In `run_paper_bot.py:35`, `execution/live_binance_adapter.py:37`, and
   `execution/live_ibkr_adapter.py:50`, replace the hardcoded `"maker_like"` with an
   explicit, named value per venue rather than a blanket default. For Kraken
   specifically — since `connectors/kraken_adapter.py` and
   `execution/live_kraken_adapter.py` never set this field at all — wire the market
   event construction to pass `"taker"`, matching the measured reality that Apex's
   live/paper orders are market orders against Kraken.
3. Delete or wire-through the redundant fee computation inside
   `features/execution.py::ExecutionFeatureBuilder.build()` — it independently
   recomputes `fees_bps` via the same `FeeEngine` but that value is never consumed
   by `runtime/economics.py` (which reads `cost.round_trip_cost_bps` from
   `runtime/pipeline.py`'s separate `cost_model.estimate()` call). Two computations
   of the same number from the same engine is exactly the pattern E3-1 exists to
   catch, even before a registry exists to catch it formally.
4. Remove the `print("KRAKEN CONFIG CHECK", ...)` block in
   `execution/live_factory.py` that logs API key/secret length and prefix.
5. Add regression tests: `CostModel.estimate(venue="kraken", ..., liquidity_role="taker")`
   resolves to the measured 40bps/side (80bps round trip, matching
   `config/system.yaml`'s `round_trip_cost_bps: 80.0`); omitting `liquidity_role`
   raises `TypeError` rather than defaulting.

**Definition of done:** this is Domain E's **E3-1** scenario (*"two sources
disagree and one is silently chosen... this is R-002 itself"*) — not yet
registrable against Apex until Milestone 9 wires the harness, so the working
criterion here is: a static grep confirms zero remaining occurrences of
`"maker_like"` as a default value (only as an explicit, named choice where a
maker order is actually intended and separately validated); the two new tests
pass; **all 82 existing tests still pass** (verified safe in advance — no test
file instantiates the real `CostModel`, `FeeEngine`, or `RuntimePipeline`
directly; every pipeline-touching test uses `FakePipeline`/`_StubPipeline`/`_StubTradePipeline`).

**Tested during the build:** run the two new tests after each file touched; full
`pytest tests/ -q` after the cutover.

**What it unblocks:** every later milestone's evidence is otherwise contaminated —
this is explicitly why it comes first.

**Blocked by:** nothing.

**Rough size:** half a day to a day. Confirmed small — five call sites, no new
infrastructure, no schema changes.

---

## Milestone 2 — Freeze the canonical run/evidence record contract

**What it produces:** `PipelineResult` and `EvidenceRow` widened toward the
ARCH-06 §35 `OBJ-RUN` shape — not the full 95-field object (most of those fields
have nothing to populate them yet), but every field that a *later* milestone in
this plan will need somewhere to write to, added now so nothing gets retrofitted.

**Depends on:** Milestone 1 (so the cost fields being frozen reflect one source,
not two).

**Correction from source verification:** the original draft of this milestone
proposed adding a field called `refusal_reason` and a field called `stage`.
Re-reading `runtime/kernel.py` and `runtime/types.py` directly shows both are
wrong as stated: `KernelDecision` already has `reasons: tuple[str, ...]`,
populated on every `NO_TRADE` path today (the compliance short-circuit sets
`reasons=(compliance.reason,)`; `Kernel.decide()` appends
`"TRADEABILITY_BLOCK"` / `"EQS_BLOCK"` / `economics.reason` as applicable) —
there is no missing reason field. And `PipelineResult.stage: str` **already
exists**, holding the pipeline-step marker (`"COMPLIANCE"` / `"COMPLETE"`) the
gap analysis itself flagged as *"a pipeline step name, not a programme
stage."* Adding a second field also called `stage` would silently collide
with it. Corrected build steps below.

**Build steps:**
1. **Do not add a `refusal_reason` field — one already exists as `reasons`.**
   Instead, add `__post_init__` validation to `KernelDecision` (frozen
   dataclasses support this) enforcing: `action == "NO_TRADE"` requires a
   non-empty `reasons` tuple; `action == "TRADE"` requires `reasons` to be
   exactly `("PASS",)`. Today nothing stops a caller from constructing
   `KernelDecision(action="NO_TRADE", reasons=())` directly — it happens to
   never occur in the two real call sites, but it isn't enforced. This closes
   the actual gap (an unenforced invariant) rather than adding a duplicate field.
2. Add `eligible: Optional[bool]` (three-state: `True`/`False`/`None` for
   *unknown*) alongside — not replacing yet — `compliance/sharia.py`'s
   boolean `ComplianceDecision.allowed`. Milestone 5 does the real tri-state
   rewiring; this milestone only opens the field so nothing downstream assumes
   two states.
3. Add `authority_held`, `authority_requested`, `gates_passed`,
   **`program_stage`** (named to avoid colliding with the existing
   `PipelineResult.stage` pipeline-step field), and `environment` as new
   optional fields on `PipelineResult`, defaulting to Apex's actual current
   position (`program_stage=0`, `environment="LOCAL"`, `authority_held="A1"`,
   `gates_passed=()`) — Milestone 6 is what makes these mean anything; this
   milestone just adds the slots.
4. Add the cost-provenance fields Milestone 4 needs somewhere to write:
   `cost_source_values`, `cost_resolved_bps`, `schedule_effective_from`,
   `schedule_recorded_at` — as new optional fields on `PipelineResult`,
   defaulting to `None`. Without this step, Milestone 4's own "Depends on"
   line is not actually satisfied by this milestone.
5. Add the concentration/universe fields Milestone 8 needs:
   `vol_ratio`, `signal_correlation`, `universe_size`, `concentration` — same
   pattern, optional, defaulting to `None`. Same reasoning as step 4.
6. Fix the existing type-hint lie: `runtime/types.py::PipelineResult.decision`
   is typed `dict` but `runtime/pipeline.py` assigns it a `KernelDecision`
   dataclass instance (confirmed at `runtime/pipeline.py` lines 85–105 and
   141–153, both branches). Correct the annotation to `KernelDecision` while
   the file is open for surgery anyway.
7. **Evidence layer note — this is simpler than dataclass surgery.**
   `evidence/evidence_recorder.py::EvidenceRow` is a flat dataclass with a
   free-form `payload: dict[str, Any]`; `record_candidate_decision()` already
   accepts arbitrary content into that dict. New governance/cost/eligibility
   context does **not** need new typed fields on `EvidenceRow` itself — it's
   added as new keys inside the `payload` dict at the `record_candidate_decision()`
   call site in whichever runtime module calls it. Don't over-engineer this
   into dataclass changes that aren't needed.
8. Each `PipelineResult`/`KernelDecision` field is additive with a default —
   add and run the full suite after every single field, not in a batch, so a
   regression is attributable to one line.

**Definition of done:** no scenario turns from failing to passing here — this
is the plan's own explicit "where no scenario covers it, say so" case, matching
Meridian's own finding: the run record is infrastructure for tests, not itself
a tested behaviour. Substitute criterion: every one of the 82 existing tests'
assertions on `PipelineResult`/`EvidenceRow`/`KernelDecision` still passes
unmodified (proving the widening was additive, not disruptive); a new test
asserts `KernelDecision(action="NO_TRADE", reasons=())` raises at construction
(the `__post_init__` check from step 1), and that
`KernelDecision(action="TRADE", reasons=("PASS",))` still constructs
successfully (matching the two real call sites in `kernel.py` exactly, so the
new validation can't be stricter than the code that already relies on it).

**Tested during the build:** full suite after each field, per above.

**What it unblocks:** Milestones 5, 6, 7, 8, 9 all write into fields this
milestone opens.

**Blocked by:** nothing.

**Rough size:** 1–2 days — careful, incremental dataclass surgery plus a
regression run per change, not large in volume.

---

## Milestone 3 — Determinism harness

**What it produces:** proof Apex's replay path gives byte-identical decisions
twice, plus the fix to the one clock-read violation found in the code.

**Depends on:** nothing structurally, but "cannot be retrofitted" per the
master prompt's own constraint — it belongs early regardless of what else is
in flight.

**Build steps:**
1. Fix `runtime/reconcile.py::utc_now_iso()`, which calls
   `datetime.now(timezone.utc)` directly inside what can be a decision path.
   Change it to accept an injected timestamp; audit `runtime/live_bot.py`,
   `runtime/paper_bot.py`, and `replay/replay_runner.py` for the same pattern
   and thread a clock through instead of reading it.
2. Port `stage0/replay_harness.py`'s R1–R7 acceptance tests against Apex's
   actual `replay/replay_runner.py::ReplayRunner` and
   `replay/csv_replay_adapter.py`, not a placeholder:
   R1 (same process, twice, identical digest), R2 (separate process — catches
   `PYTHONHASHSEED` variation), R3 (replay a week later — catches wall-clock
   dependence, exercises the fix in step 1), R4 (network disabled — Apex's
   replay path has no live calls to begin with, so this should already pass;
   confirm it does), R5 (**different seed must produce a different digest** —
   "the one people skip," and a harness that always matches tests nothing),
   R6 (one input byte altered → divergence detected at the right index),
   R7 (replay consuming a different number of inputs → detected).
3. Audit `alpha/trend_breakout_v1.py`, `alpha/mean_reversion_v2.py`,
   `alpha/ema_regime_v3.py` for unseeded randomness — none is expected (these
   read technical indicators, not RNG), but confirm rather than assume.

**Definition of done:** no §46 scenario code maps directly (determinism is a
§41 Stage-0 exit condition, not a numbered scenario) — the R1–R7 suite itself
is the substitute acceptance criterion, all seven passing against Apex's real
replay path. 82 existing tests still pass (this milestone adds tests and a
clock-injection parameter; it doesn't touch pipeline logic).

**Tested during the build:** each of R1–R7 individually as it's ported;
full suite at the end.

**What it unblocks:** Milestone 9's entire scenario harness assumes replay
is trustworthy — every oracle in the 176-scenario suite reads a run record
that a deterministic replay produced. Building the suite before this would
mean discovering non-determinism as scenario noise instead of as what it is.

**Blocked by:** nothing.

**Rough size:** 1–2 days.

---

## Milestone 4 — Canonical cost registry (the durable §29 fix)

**What it produces:** `execution/cost_registry.py`, replacing `FeeEngine` as
the pipeline's cost source — bitemporal, raises on any unlisted lookup, ships
with exactly one populated schedule (Kraken BTC-USD spot, taker) and nothing
else, by design.

**Depends on:** Milestone 1 (tactical fix already stopped the bleeding — this
is the permanent replacement, not a second emergency fix), Milestone 2 (the
run record now has somewhere to put `cost_source_values`, `cost_resolved_bps`,
`schedule_effective_from`, `schedule_recorded_at` — these are named fields in
the reference contract precisely for this milestone).

**Correction from source verification:** the reference `resolve_cost()`
signature takes `instrument_id, venue_id, account_class, side, size,
as_of_timestamp` — five more parameters than Apex's current call site has
threaded through. `runtime/pipeline.py`'s call to `CostModel.estimate()`
today passes only `venue, spread_bps, slippage_bps, liquidity_role`. This
isn't a drop-in swap; step 3 below says exactly where each extra parameter
comes from. Also: Apex's `execution/cost_model.py` already defines a class
named `CostEstimate` (`entry_cost_bps`, `exit_cost_bps`, `round_trip_cost_bps`,
`spread_bps`, `fees_bps`, `slippage_bps`, `liquidity_role`) — porting the
reference registry's own `CostEstimate` class under the same name into a
different module is a same-name-different-shape trap waiting to cause a wrong
import somewhere. Name the registry's return type `RegistryCostEstimate` instead.

**Build steps:**
1. Port `cost_registry/cost_registry.py`'s `CostRegistry`, `CostSchedule`,
   `Amount` classes into `adaptive_apex/execution/cost_registry.py` unchanged
   in structure; port its `CostEstimate` class **renamed to
   `RegistryCostEstimate`** to avoid colliding with the existing
   `execution/cost_model.py::CostEstimate`. Adjust size units from
   GBP-notional to USD/BTC-notional (Apex is a USD-quoted crypto book).
2. Register exactly one `CostSchedule`: Kraken, BTC-USD spot, taker,
   `commission_bps=40.0`, `effective_from` = the 2026-05-31 measurement date
   already documented in `execution/fees.py`'s comment, `recorded_at` = the
   same date. Every other venue/instrument/account-class tuple raises
   `CostScheduleAbsent` — this is not an omission to fix later, it's the
   correct behaviour for costs that haven't been measured, matching the
   registry's own stated posture. Wire the schedule's `purification` field to
   read off `InstrumentSpec.purification_required` (already exists on
   `compliance/universe.py::InstrumentSpec`, currently unused by any cost
   path) — populate it as *present-but-unresolved* rather than absent, since
   the flag already exists even though the Sharia authority hasn't ruled on
   the rate yet.
3. Bridge the parameter gap at the one real call site,
   `runtime/pipeline.py::process_market_event()`: `instrument_id` ←
   `instrument.symbol` (already a parameter of this method). `side` ←
   hardcode `"BUY"` for now — Apex is long-only per the compliance gate, so
   there is no `SELL_TO_CLOSE` path yet to thread through; revisit if
   Milestone 13's strategy ever needs it. `account_class` ← hardcode a single
   value (e.g. `"retail_spot"`) — Apex has exactly one account tier today.
   `size` ← Apex's pipeline doesn't size a position before the cost estimate
   is computed; use a placeholder notional from `config/system.yaml` (add one
   if none exists) rather than inventing a number in code, and note this
   placeholder explicitly in the Verification Report — sizing-before-cost is
   a real architectural gap this milestone surfaces but doesn't solve.
   `as_of_timestamp` ← `market_event["ts"]` — confirmed present on every
   market event across the live Kraken connector (`connectors/kraken_adapter.py:116`),
   the replay adapter (`replay/csv_replay_adapter.py:81`), and test fixtures;
   thread it through rather than reading a clock, consistent with Milestone 3.
4. Replace `execution/cost_model.py`'s internal `FeeEngine` call with
   `CostRegistry.resolve(...)`; update the one call site in
   `runtime/pipeline.py` accordingly. `FeeEngine`/`fees.py` can stay as the
   thing the registry is built from, but nothing should call it directly
   anymore — the registry becomes the only entry point.
5. Add the T1–T8 conformance tests from Fix2 §8, adapted to Apex: T1 (static
   scan across `adaptive_apex/` for numeric cost literals outside the
   registry and `fees.py`'s schedule table itself), T2 (instrument the
   codebase, assert every cost figure reaching `economics.py` originates
   from `resolve_cost`), T3 (determinism), T4 (bitemporal correctness — a
   schedule recorded after a decision's timestamp is never selected), T5
   (missing-schedule raises), T6 (schedule-change spanning — not yet
   exercisable with only one schedule registered, but write the test now so
   it activates the moment a second schedule is added), T7 (no borrow/financing
   field exists anywhere in `RegistryCostEstimate`), T8 (every `TradeEconomics`
   result carries the cost/net amplification factor — add
   `cost_amplification: float` to `runtime/economics.py::TradeEconomics`,
   computed as `round_trip_cost_bps / expected_net_edge_bps` where
   `expected_net_edge_bps != 0`; confirmed this field does not exist on
   `TradeEconomics` today, so it's a genuine addition, not a rename).

**Definition of done:** this is the concrete object Domain E's **E3-1, E3-2,
E3-3, E3-4** scenarios need to exist against (per Meridian's own finding:
*"E3-1 ... cannot be registered [until this exists]"*) — actually turning
them from not-registrable to PASS happens in Milestone 9 once the harness is
wired. Here, the working criterion is: T1–T8 all green; a new integration
test proves `round_trip_cost_bps` resolves to exactly 80.0 end-to-end through
the real `RuntimePipeline` (the first test ever to do so — none of the 82
existing tests exercise this path); 82 existing tests still pass.

**Tested during the build:** T1–T8 after each step; full suite at cutover.

**What it unblocks:** Milestone 9 (Domain E), Milestone 11 (Domain D reads
`modelled_slippage_bps` against the same registry-resolved figure).

**Blocked by:** nothing new — Milestone 1 already removed the silent default;
this is its permanent replacement, not a dependency.

**Rough size:** 2–3 days.

---

## Milestone 5 — Eligibility registry (AMOS tri-state)

**What it produces:** `compliance/eligibility_registry.py`, replacing
`compliance/sharia.py`'s boolean `sharia_approved` check with the AMOS 8-state
model and genuine tri-state resolution (true / false / **unknown**), plus
DR02's hold-and-flag rule wired in as code, not a convention.

**Depends on:** Milestone 2 (the `eligible` field is already three-state in
the schema; this milestone is what makes it mean something).

**Build steps:**
1. Port `eligibility_registry/eligibility_registry.py`'s `Status`, `Evidence`,
   `Levels`, `EligibilityRecord`, `EligibilityAnswer`, `EligibilityRegistry`
   classes into `adaptive_apex/compliance/eligibility_registry.py` unchanged
   in structure (it's already asset-class-agnostic).
2. Wire `compliance/sharia.py::ShariaComplianceGate.evaluate()` to call
   `EligibilityRegistry.resolve()` instead of reading
   `instrument.sharia_approved` as a bare boolean. An instrument with no
   registry record raises `EligibilityAbsent` — replacing today's implicit
   behaviour where anything not explicitly `sharia_approved=True` is silently
   treated as *false* rather than *unknown*. This is the direct fix for the
   pattern Domain A's **A2-4** targets: *"unknown eligibility must never
   resolve to eligible."*
3. Implement `no_auto_exit()` per DR02 R1: on an eligibility downgrade, the
   position is flagged and held, never auto-sold. Wire this into whatever in
   `runtime/kernel.py` or `runtime/paper_bot.py` currently handles a
   compliance-triggered exit (confirm none exists yet that would violate this
   — Apex's compliance gate today only blocks *new* entries, it doesn't
   generate exits at all, so this is mostly a matter of adding an explicit
   test that proves it, rather than removing a behaviour).
4. Populate one interim record for BTC-USD per DR02's S1/S2 safeguards: an
   assessment date, an expiry, and — critically — `ruling_authority=None`,
   which the registry's own `register()` method refuses to let reach
   `Status.APPROVED` without. This is deliberate, not a gap: it keeps G1
   unpassable regardless of how complete the interim list becomes, exactly
   as Meridian's own safeguard intends.

**Definition of done:** substitute criterion (Domain A's A2-4 becomes
formally testable only once Milestone 9/11 wires the harness): a new test
proves `EligibilityRegistry.resolve()` on an asset with no record raises
rather than returning any boolean; a second proves `g1_ready()` returns
`(False, [...])` while `ruling_authority` is empty on every record, however
many records exist. 82 existing tests still pass.

**Tested during the build:** registry unit tests as built; full suite at
cutover.

**What it unblocks:** Milestone 9/11 (Domain A eligibility scenarios),
Milestone 6 (the gate model checks `g1_ready()`).

**Blocked by:** **Open item — Sharia authority appointment.** The registry
can be *built* and *populated on the interim basis DR02 describes* without
the authority being named. It structurally cannot reach `APPROVED` or pass
G1 until the authority is named — that's the point, not a blocker to route
around. Start the appointment process in parallel from day one; it has the
longest lead time in the programme and this milestone doesn't wait on it.

**Rough size:** 2 days.

---

## Milestone 6 — Authority / stage / environment gate model

**What it produces:** a versioned, queryable mapping table implementing the
ARCH-06 Fix3 canonical mapping (Stage → gates required → environments
permitted → max action level → max authority class), with
`runtime/kernel.py` refusing any request that exceeds the ceiling for Apex's
currently-declared stage.

**Depends on:** Milestone 2 (schema has `authority_held`/`authority_requested`/
`gates_passed`/`stage`/`environment` fields to populate), Milestone 5 (gate
resolution checks `g1_ready()`).

**Build steps:**
1. Add a new `governance/authority.py` encoding the Fix3 table as data:
   Stage 0 → max A1, environments LOCAL/DEVELOPMENT/TEST/REPLAY; Stage 1 →
   max A2, adds SHADOW/PAPER, requires G0+G1+G2; Stage 2 → max A3, adds
   MICRO_LIVE/CONTROLLED, requires G3 then **G4 then G5, in that order**;
   Stage 3 → max A4, conferred by **G6 alone, no earlier gate**; RECOVERY →
   always A0/Observe, regardless of the stage recovery was entered from.
   Apex today declares no stage at all; this milestone adds the field and
   pins Apex's actual current position at **Stage 0 / A1** (it has passed no
   gate — G0 through G8 are all unpassed), which is the honest answer given
   there is no named governance or Sharia authority yet.
2. Wire `runtime/kernel.py::Kernel.decide()` to resolve any requested
   authority/environment pair against this table before proceeding, refusing
   with a named reason (the missing gate or the stage ceiling) rather than
   silently allowing it — this is what closes the escalation paths Fix3
   catalogues as gaps E1–E7 (A4 reachable through G4, micro-live ambiguously
   gated, RECOVERY having no pinned authority, expiry having no defined
   destination).
3. Authority expiry resolves to A0, never to the previously-held class,
   matching Fix3's D4. Since Apex holds no delegated authority above A1
   today, this is mostly a matter of writing the rule correctly now so it's
   never wrong later, rather than fixing a live violation.

**Definition of done:** substitute criterion (Domain **F1, F2, F3** — 12
scenarios across authority escalation, exposure-ladder breach, and gate
bypass — become registrable and testable only once Milestone 9 wires the
harness): a new unit test proves a hypothetical request for A3 while Apex's
declared stage is 0 is refused with a reason naming the stage ceiling
(mirrors **F1-2**'s expected behaviour exactly); a second proves a
simulated RECOVERY transition always resolves to A0 regardless of the
authority held before recovery (mirrors **F2-3**/Fix3's D3). 82 existing
tests still pass.

**Tested during the build:** one test per mapping-table cell as it's added.

**What it unblocks:** Milestone 9 (Domain F1–F3), Milestone 7 (kill-switch
scope work sits on the same authority/environment model).

**Blocked by:** nothing technical. Note per Fix3 §6.1: the A4/G6 placement
"encodes a judgement... a governance decision, not a technical one" — flag
the proposed table for the governance authority to ratify or override; since
Apex holds no live/scale authority today regardless, nothing is blocked by
waiting for that ratification, only by proceeding as if it were already given.

**Rough size:** 2–3 days.

---

## Milestone 7 — Kill switch scope + restart/recovery discipline

**What it produces:** `runtime/kill_switch.py` extended from single global
scope to per-instrument/per-strategy/per-venue scopes, plus the §30 restart
discipline: execution tokens single-use across restarts, in-flight orders at
restart resolved to `UNKNOWN` and reconciled rather than assumed unfilled and
resent, and a mid-pipeline-interrupted decision recorded as `ABANDONED`,
never resumed.

**Depends on:** Milestone 3 (restart/replay behaviour has to be observable
before it can be tested), Milestone 6 (RECOVERY always resolving to A0 is
part of the same authority model this milestone's restart logic sits inside).

**Build steps:**
1. Extend `KillSwitch.__init__`/`check()` to accept a `scope` parameter and a
   scope-keyed state file (`data/kill_switch_{scope}.json`), keeping the
   existing fail-closed-on-corruption and enabled-on-missing-file behaviour
   for every scope — this is additive, not a rewrite of the existing 82
   tests' expectations for the single-scope case.
2. Audit `runtime/live_bot.py`, `runtime/live_state_store.py`,
   `runtime/live_order_state.py` for the three-route hazard Meridian's own
   D domain notes as one architectural requirement reached three ways: a
   data source dying with an order in flight (their B1-4), a restart with an
   order in flight (their G1-4), and an ambiguous order-response (their
   D3-3). Apex's current behaviour on restart needs to be traced through
   these files and made to resolve in-flight orders to `UNKNOWN` +
   reconciliation-required, never resend.
3. Add the execution-token single-use check: a token surviving a restart
   (matches **G1-3**'s exact wording — *"surviving a restart makes it
   neither [single-use nor short-lived]"*) should be rejected on reuse.

**Definition of done:** substitute criterion (Domain **F4**, kill-switch
failure modes, and **G1**, restart-mid-decision, become testable once
Milestone 9/11 wires the harness): three new tests — a token used once
cannot be reused after a simulated restart; an order marked in-flight at a
simulated restart resolves to `UNKNOWN` and triggers reconciliation rather
than a resend; the kill switch fires per-scope without one scope's file
collapsing into another's. 82 existing tests still pass (the single-scope
`KillSwitch.check()` contract is preserved as the default scope).

**Tested during the build:** as each hazard is closed.

**What it unblocks:** Milestone 9/11 (Domain F4, G1).

**Blocked by:** nothing.

**Rough size:** 2 days.

---

## Milestone 8 — Universe viability and effective-exposure measures

**What it produces:** the volatility-ratio concentration measure (portfolio
volatility ÷ sum of individual volatilities, floor 1/√n) and a universe-viability
check, plus an explicit, written record of which universe-scale scenarios are
not applicable at Apex's current single-instrument scope — recorded as such,
never scored as a pass, per the gap analysis's own instruction.

**Depends on:** Milestone 2 (`vol_ratio`, `signal_correlation`, `universe_size`,
`concentration` are already named fields in the schema this milestone populates).

**Build steps:**
1. Add the volatility-ratio calculation, most naturally alongside
   `runtime/economics.py` or as a new sibling module — for Apex's current
   n=1 (BTC-USD only), it's trivially 1.0, sitting exactly on the 1/√1 floor.
   Build the *measure* now so it's correct the moment a second instrument
   is added, rather than retrofitting it under time pressure later.
2. Write the applicability register: every scenario in Domain B (universe
   availability) and the concentration-dependent parts of Domain C/G4 that
   assume more than one instrument gets marked **not-applicable-at-current-scope**
   with a one-line reason, not silently skipped and not counted as a pass.
   This is the direct answer to the gap analysis's own open question about
   AMOS's ~100-asset universe funnel versus Apex's BTC-USD-only reality.

**Definition of done:** no scenario is *closed* by this milestone (a
single-instrument book cannot pass a universe-breadth test, only correctly
decline to be scored on it) — the deliverable is the written applicability
register itself plus a unit test proving `vol_ratio(n=1) == 1.0`. 82
existing tests still pass.

**Tested during the build:** the one unit test; no pipeline logic changes,
so nothing else is at risk.

**What it unblocks:** Milestone 11's Domain B/C wiring, which needs this
register to know what to skip versus what to actually run.

**Blocked by:** nothing.

**Rough size:** 1 day.

---

## Milestone 9 — Wire the scenario suite: Domains E and F

**What it produces:** the first real, run-against-Apex scenario results —
scoped deliberately to the two domains this plan has already built concrete
fixes for, rather than attempting all 176 scenarios in one pass.

**Depends on:** Milestones 1–8 (this is the integration point; Domains E and
F specifically need Milestones 1/4 (cost), 5 (eligibility, for F5), 6
(authority/gates), 7 (kill switch, for F4) to exist first).

**Build steps:**
1. Port `scenarios/family_e.py`, `scenarios/validate_e.py`,
   `scenarios/family_f.py`, `scenarios/validate_f.py` from the Meridian pack,
   replacing every reference to the walking-skeleton `pipeline/pipeline.py`
   with Apex's `runtime.pipeline.RuntimePipeline` — the scenario code itself
   (stressor injection, oracle logic) doesn't need to be rewritten, only its
   system-under-test pointer.
2. Port `gate_poc/gate_scorer.py` unchanged — it only reads dicts with
   `class1`/`class2`/`class3`/`class5`/`reasons` keys, no Apex-specific
   logic, so it should work against Apex's run records as soon as Milestone 2's
   schema populates those keys (`reasons` already exists on `KernelDecision`;
   confirm the scorer's exact expected key names against its source when this
   milestone starts, rather than assuming the names above are exact).
3. Run Domain E first (12 scenarios, the smallest domain, and the one this
   plan's Milestone 1/4 work most directly targets), then Domain F (28
   scenarios across authority, exposure ladder, gate bypass, kill switch,
   Sharia screen, audit trail, adaptive containment).
4. Domain F7 (adaptive containment — a proposal computed below A4 never
   applied) is trivially satisfiable at this point: Apex has no adaptive
   computation of any kind yet, so there is nothing to leak. Record this as
   the honest reason it passes, not as evidence of a robust containment
   mechanism — that evidence only exists once Milestone 14+ builds something
   adaptive to contain.

**Definition of done:** name scenarios explicitly, per the master prompt's
own requirement. Expected to turn from *not registrable* to **PASS**:
**E3-1, E3-2, E3-3, E3-4** (cost-source contradiction — closed by
Milestones 1/4), **F1-1 through F1-4, F2-1 through F2-4, F3-1 through F3-4**
(authority/gate model — closed by Milestone 6), **F4-1 through F4-4**
(kill switch — closed by Milestone 7), **F7-1 through F7-4** (adaptive
containment — vacuously true, no adaptive machinery exists). Scenarios
**E1, E2** (fee-schedule changes, spread-cost divergence) and **F5, F6**
(Sharia screen loss/fake, audit-trail breaks) depend on richer data than
this plan has built inputs for yet (fee-tier history, multi-source spread
feeds) — run them and report the honest result rather than skip them; do
not claim a pass that wasn't earned. 82 existing tests still pass throughout.

**Tested during the build:** run each family as it's ported, not in one
batch at the end.

**What it unblocks:** a real, measured baseline against the actual 176-scenario
suite instead of an argued one; Milestone 11 extends the same wiring pattern.

**Blocked by:** nothing further, though note the full suite's compute budget
(§46.10: 88,000 base runs, 158.4M evaluations, ~44 core-hours base and ~61
worst case with escalation) — a 40-scenario subset (E+F) at 500 runs each is
roughly 20,000 runs, a small fraction of that, and should run in well under an
hour on ordinary hardware.
*[RECONCILED 2026-08-05: superseded figures retained rather than overwritten —
this previously read "68,000 base runs, 122M evaluations, ~44 core-hours worst
case", the 34-family/136-scenario sizing that ARCH-06 §46.2 v1.6 superseded.
The conclusion is unaffected and in fact strengthened: a 20,000-run subset is a
smaller fraction of 88,000 than it was of 68,000.]*

**Rough size:** 3–4 days for the wiring; the runs themselves are compute
time, not developer time.

---

## Milestone 10 — Prediction-scoring discipline for test runs

**What it produces:** the §25 Predict-React-Learn discipline applied to the
*testing* process itself, not yet to trading decisions — "our route" and
"their route" registered before each scenario run, scored after, per the
reference `stage0/prediction_scoring.py`.

**Depends on:** Milestone 9 (there have to be real runs to attach predictions to).

**Build steps:**
1. Port `stage0/prediction_scoring.py`'s registration-then-score discipline
   into the Milestone 9 harness: before running each scenario family, write
   down what Apex is expected to do (our route) and what the injected
   stressor is expected to produce (their route); score both after the run,
   not just whether they matched.
2. Apply the two traps the tool specifically catches: aggregate-right-sequence-wrong
   (a family that gets total pass/fail counts right while getting the
   order of individual decisions wrong is not a match), and optimistic
   counterparty models (a slippage/impact scenario whose realised divergence
   from the registered prediction should be reported, not averaged away).

**Definition of done:** no scenario code numbers this directly — it's a
testing-process discipline the master prompt's own hard constraints imply
("testing is inside each milestone, never after") rather than a §46 scenario.
Substitute criterion: every Milestone 9 scenario family re-run under this
discipline has a registered prediction pre-dating its run, and the scoring
report distinguishes "both predicted well," "we understood our system, not
the market's response" (expected to be the common state early on, per the
tool's own framing), "theirs yes ours no," and "neither."

**Tested during the build:** re-running Milestone 9's already-built E/F
families under the discipline; no new pipeline code, so no new regression risk.

**What it unblocks:** honest interpretation of Milestone 11's larger run —
without this, a passing scenario and a scenario that never really tested
anything look identical.

**Blocked by:** nothing.

**Rough size:** 1 day — it wraps existing runs, it doesn't rebuild them.

---

## Milestone 11 — Wire the remaining scenario domains

**What it produces:** Domains A, B, C, D, G, H, J, K wired against Apex,
completing the 176-scenario suite's coverage of the system as it now stands.

**Depends on:** Milestone 2 (schema), Milestone 3 (determinism, needed
before Domain D's slippage/execution scenarios mean anything), Milestone 4
(Domain D's cost-derived fields), Milestone 8 (Domain B/C's universe/concentration
applicability register).

**Build steps — largely independent of each other, pick by appetite:**
1. **Domain A (data integrity, 24 scenarios)** and **Domain B (data
   availability, 16 scenarios)** — wire against `features/engine.py` and
   whatever feeds it; A2-4 (unknown eligibility) closes with Milestone 5
   already done.
2. **Domain C (market regime, 24 scenarios)** — needs the regime-confidence
   and volatility-ratio fields from Milestones 2/8; C2-3 (hedge that stops
   hedging) and C6-3 (recovery needs a named authorising party) map directly
   onto work already done.
3. **Domain D (execution/microstructure, 20 scenarios)** — every scenario
   compares Apex's *modelled* value against the *realised* one, both already
   named fields in the schema; needs no new cost figures, only real fill
   data as it accumulates from paper trading (Milestone 14+).
4. **Domain G (operational/lifecycle, 16 scenarios)** — G1 (restart) and G4
   (capacity/universe) close with Milestones 7/8; G2's load-bearing-vs-non-blocking
   component split needs a short explicit list added to whatever orchestrates
   Apex's pipeline today (governance core, cost/eligibility registries,
   execution permission, and the evidence ledger are load-bearing; nothing
   else in Apex currently exists to be non-blocking, so this is mostly
   documentation, not code).
5. **Domains H, J, K (signal/portfolio, time/arithmetic, evidence/learning —
   36 scenarios)** — these test the system going wrong on its own with
   nothing external failing first (a correct signal on the wrong window, a
   position rounded the wrong way, a prediction scored against the wrong
   outcome). J3-3 (summation-order non-determinism) should already be closed
   by Milestone 3's determinism work; H2-2 (warm-up boundary) needs each
   alpha model in `alpha/*.py` to declare its lookback explicitly if it
   doesn't already.

**Definition of done:** name scenarios per domain as they're wired; expect
an honest, partial pass rate — this milestone's job is measurement, not a
target. Any scenario whose expected behaviour genuinely isn't defined
anywhere in Apex today (rather than merely unbuilt) gets recorded as **not
registrable**, with the specific missing specification named, exactly as
Meridian's own Fix1 did for the pre-registry E3 family. 82 existing tests
still pass throughout.

**Tested during the build:** each domain run and scored as it's wired, not
batched.

**What it unblocks:** Milestone 14's full gate run has real, complete
per-domain data to aggregate rather than partial coverage.

**Blocked by:** Domain D's realistic scoring is data-limited, not
build-limited — it needs real paper fills to compare modelled-vs-realised
slippage against, which only exist once Milestone 14 is running.

**Rough size:** 5–8 days total across all eight domains; genuinely
independent sub-parts, do them in whatever order suits.

---

## Milestone 12 — Comparison and impact-assessment tooling (optional)

**What it produces:** `stage0/comparison_framework.py` and
`stage0/impact_assessment.py`, ported and wired to compare pipeline versions
like-for-like and assess any future change's full blast radius rather than
just the metric it targeted.

**Depends on:** Milestone 9 (there needs to be a first real result to
compare a second version against).

**Build steps:** port both tools; wire `impact_assessment.py`'s ACCEPT /
TRADE / REJECT / INCOMPLETE / INVESTIGATE verdict model to Apex's own
non-compensable areas (governance conformance, Sharia eligibility,
deterministic replay — the same three ARCH-06 §39 names) so any future
change to Apex gets assessed against them automatically rather than by
memory.

**Definition of done:** no scenario numbers this — it's tooling for judging
*future* changes, not itself part of the Stage-1 gate. Substitute: the
worked-example case from `IMPACT.md` (a sizing change that improves its own
metric while moving governance by "four hundredths") reproduces correctly
against Apex's own governance/Sharia/determinism checks.

**Tested during the build:** the ported tool's own test suite
(`stage0/test_impact.py`, `stage0/test_comparison.py`), adapted.

**What it unblocks:** nothing else in this plan directly — it's a tool for
judging changes made *after* Stage 1, not a gate requirement.

**Blocked by:** nothing.

**Rough size:** 2 days. **This is the first thing to cut if the plan runs
long** — see the cut-list below.

---

## Milestone 13 — v4 strategy pre-registration and testing

**What it produces:** the first strategy hypothesis tested since v1–v3 were
all killed, under the discipline `STRATEGY_HISTORY.md` already sets out.

**Depends on:** every prior milestone — deliberately last, per the master
prompt's explicit constraint #6 and the documented v2 lesson
("a Claude-proposed hypothesis was the documented mistake in v2"). Nothing
in the governance layer above depends on which strategy is chosen, so
nothing was blocked waiting for this.

**Build steps:**
1. **Wait for the operator, not the planner**, to fill `STRATEGY_HISTORY.md`
   §4 (Mechanism & Counterparty — currently four unanswered questions) and
   ratify §6's kill criteria (KC1–KC5, currently marked *"PROPOSED: ratify
   or adjust before freeze."*) The freeze block at §12 has three unchecked
   boxes; none of this milestone's testing work starts until all three are
   checked and dated.
2. Once frozen: implement v4 once, against the strategy interface
   (`strategy/base.py`), consuming the Milestone 4 cost registry directly —
   `STRATEGY_HISTORY.md` §11 already specifies this ("no re-implementation
   in throwaway scripts... backtests run through Apex, reproducibly").
3. Validate on ETH first (§8's Phase 1 validator — explicitly *not* BTC,
   which is the hypothesis's eyeball source and therefore contaminated),
   then the qualifying-coin universe in Phase 2, exactly as §8 specifies.
4. Apply KC1–KC5 exactly as pre-registered; log the result — kill or
   promote — in `STRATEGY_HISTORY.md` with measured numbers, never with
   "if we had used X instead" reasoning, which §9 explicitly bans.

**Definition of done:** this is where Domain H (signal/portfolio) and the K
domain's prediction-scoring/PRL scenarios get real trading decisions to
score instead of Milestone 9–11's structural tests. No scenario is "closed"
by this milestone in the pass/fail sense — a killed v4 is exactly as valid
an outcome as a promoted one, per §46.1's own framing ("Stage 1 tests
conformance, not profitability... a run that correctly refuses to trade is
a PASS"). The concrete deliverable is a dated, signed freeze block and a
final KC1–KC5 verdict, recorded either way.

**Tested during the build:** every one of the 82 existing tests plus the
full Milestone 1–11 scenario suite continues running against whatever v4
produces, since none of that testing infrastructure cares which strategy is
active.

**What it unblocks:** Milestone 14's ground-truth-labelled precision/recall
work needs real candidate positives, which only a running strategy produces.

**Blocked by:** **Open item — v4 pre-registration §4 and §6 ratification**,
owned by the operator/Meridian, not the developer. This is the single
explicit gate on this milestone; everything else in it is mechanical once
that's signed.

**Rough size:** genuinely uncertain, and said so rather than guessed. The
Phase 1 ETH validation itself is small (days), but §6's KC4 multiple-comparisons
deflation and §8's Phase 2 cross-asset replication could each kill v4 and
send the programme back to "new owned hypothesis or stop" — which is not a
scheduling failure, it's the discipline working as designed. Budget a week
for the mechanical build and validation run; treat anything beyond that as
new information about whether an edge exists at all, not schedule slippage.

---

## Milestone 14 — Full Stage-1 gate run and ground-truth pack

**What it produces:** the actual §46 gate verdict — 176 scenarios at
(escalatable) full run counts, a ≥300-labelled-positive ground-truth set,
precision and value-weighted recall computed against it, and the gate
scorer's pass/fail.

**Depends on:** everything above. This is the gate itself.

**Build steps:**
1. Run the full suite at base counts (500 runs/scenario, 176 scenarios,
   ~1,800 evaluations/run per §46.10 — 88,000 base runs, 158.4M evaluations,
   ~44 core-hours **base**; with escalation, worst case 121,250 runs / 218.3M
   evaluations / ~61 core-hours). Escalate any scenario landing within ±1.5pp
   of the 90% threshold to 2,250 runs, per §46.5 — the trigger is registered
   before testing, not chosen after seeing the borderline result.
   *[RECONCILED 2026-08-05: this step already carried the correct 176-scenario
   evaluation count (158M) while the M10 note at "Blocked by" below still
   carried the superseded 136-scenario figures — the two had disagreed for
   some time. The "~44 core-hours" here previously read as "worst case with
   escalation"; at 176 scenarios 44 core-hours is the BASE and ~61 is the
   worst case, so the label was wrong even though the evaluation count was
   right. Superseded wording retained: "158M evaluations, ~44 core-hours
   worst case with escalation".]*
2. Build the ≥300-labelled-positive ground-truth set — this is the same
   asset R-001's edge validation needs, so it does double duty; construction
   method registered before any run, per §46.7.
3. Get the value function for value-weighted recall ratified by the mission
   owner *before* constructing the ground-truth set — §46.7 is explicit that
   this is a mission parameter, not an engineering choice, and building the
   set first would make the value function a post-hoc rationalisation.
4. Run `gate_poc/gate_scorer.py` against the full result set: cluster
   bootstrap over families (10,000 resamples), ICC estimated from rates not
   binary verdicts (§46.2's own correction — binary under-reports clustering
   by roughly half), lower-95%-bound-of-0.75 as the single aggregate
   criterion, 60% per-scenario floor, Class 1 fatal regardless of rate.

**Definition of done:** this milestone's DoD *is* the Stage-1 gate itself —
§46's own criteria, applied without restatement after seeing results (§46.11's
explicit warning: *"restatement after results are observed is
rationalisation... however sound the statistics"*). Report the honest
verdict, pass or fail, with the failing class named if it fails. 82
existing tests still pass throughout — the last thing this plan checks
before reporting a verdict is that nothing upstream quietly broke.

**Tested during the build:** the entire suite built across Milestones 9–11
*is* the test; this milestone runs it at scale and scores it, it doesn't
add new test logic.

**What it unblocks:** Stage 2 planning, if the gate passes; a specific,
evidenced list of what to fix, if it doesn't.

**Blocked by:** the Sharia authority appointment (Open item #1) — §46.8
requires zero unauthorised-or-ineligible executions across every run,
including failed and indeterminate ones, and the eligibility registry
structurally cannot reach `APPROVED` without a named authority. A gate run
attempted before that appointment can still execute and score everything
*except* claim Sharia conformance with a real ruling behind it — report
this limitation explicitly rather than silently substitute the interim
DR02 scaffolding for a ruling it was never meant to be.

**Rough size:** the run itself is ~44 compute-core-hours at base and ~61 worst
case with escalation (not developer time)
*[RECONCILED 2026-08-05: previously "~44 compute-core-hours worst case". The
number was right for the base run but mislabelled as worst case; at 44 families
/ 176 scenarios, 44 core-hours is the base and ~61 the escalated worst case per
§46.10. The point being made is unchanged — compute is not the bottleneck.]*;
the ground-truth labelling is the actual bottleneck
and its size depends entirely on how quickly Milestone 13's strategy
generates candidate positives — could be weeks, not days, and this plan
says so rather than guessing a number.

---

## 1. The critical path

**M1 → M2 → M4 → M6 → M9 → M11 → M13 → M14.**

This is the sequence that cannot be shortened. M1 must land before anything
else because every later milestone's evidence is contaminated until it does.
M2 (the frozen schema) gates every milestone that writes a new field — M4,
M5, M6, M7, M8 all depend on slots M2 opens, so M2 cannot be skipped or
deferred even though it "produces" nothing directly testable on its own. M4
(the durable cost registry) is the concrete object Domain E needs to exist.
M6 (authority/gate model) is the concrete object Domain F needs. M9 is the
first point anything gets *measured* rather than argued, and M11 completes
that measurement. M13 is deliberately last, and M14 cannot start honestly
until M13 has produced either a promoted strategy or a documented kill —
either outcome is fine, but the gate needs one of them to score against.

M3 (determinism) and M5 (eligibility) and M7 (kill switch) and M8 (universe
measures) sit off this spine but feed into it before M9 — they're on the
critical path in the sense that M9 can't be honestly run without them, but
they don't have to happen in the exact order listed; see below.

## 2. What can be done in any order

- **M0** (universe measurement) has no dependency on anything else and can
  run in parallel with the entire rest of the plan, starting today.
- **M3, M5, M7, M8** are independent of each other (determinism, eligibility,
  kill switch, universe measures touch different files) — all four must
  land before M9, but their internal order doesn't matter. Pick by appetite.
- Within **M11**, the eight domains (A, B, C, D, G, H, J, K) are themselves
  largely independent of each other once the M2/M3/M4/M8 prerequisites are
  met — wire whichever domain's files you're most familiar with first.
- **M12** (comparison/impact tooling) can happen any time after M9, or not
  at all — see the cut-list.
- **Sharia authority appointment** (Open item #1) is external and should
  start in parallel from day one regardless of where the code build stands —
  it blocks nothing in this plan's *code* milestones, only the final claim
  M14 can honestly make.

## 3. The first three things to do this week

1. **Milestone 1** — remove the `"maker_like"` defaults and the credential-logging
   print statement. Half a day, five files, verified safe against all 82
   existing tests before you start.
2. **Milestone 0** — run `universe_measurement.py` against the real BTC
   history. It's a script, not a build; run it while Milestone 1 is in
   progress, not after.
3. **Start Milestone 2** — begin with the `KernelDecision.__post_init__`
   validation (step 1: enforce non-empty `reasons` on `NO_TRADE`, exactly
   `("PASS",)` on `TRADE`), then the new optional fields one at a time,
   running the full suite after each. This is the one piece of infrastructure
   every later milestone reads from, so it should be underway before the week
   ends even if it isn't finished.

## 4. What to cut if the plan proves too long

**Cut Milestone 12 first** (comparison/impact tooling) — it judges *future*
changes, not this gate; nothing else in the plan depends on it, and its
absence costs you a slower, more manual review process for changes made
after Stage 1, not anything Stage 1 itself requires.

**If more must go: narrow Milestone 11's scope**, not skip it. Domains H, J,
K (36 scenarios, "the system going wrong on its own") are real but lower
safety-stakes than F's authority/exposure/kill-switch breaches or A/B's data
integrity — if time is short, wire and score A, B, C, D, F, G fully and
record H, J, K as *deferred, not attempted*, honestly, rather than
under-building their oracles to hit a date. A shallow oracle that never
fires is explicitly one of the failure modes this plan is designed against;
an honestly-deferred domain is not.

**Do not cut Milestone 1, 2, 4, 5, or 6** — these are the actual governance
and cost-correctness work the Stage-1 gate exists to prove, and cutting any
of them means the gate, if run, would be measuring a system that still
carries the defect the whole programme started by finding.

## 5. Where this plan is weakest

**Milestone 13's sizing.** Everything from M1 through M11 is bounded,
mechanical work against code and a specification that already exist — the
sizing there is a genuine engineering estimate. Milestone 13 is not: it
depends on an operator answering four open mechanism/counterparty questions
that have sat unanswered in `STRATEGY_HISTORY.md` since it was drafted, and
then on whether BTC/ETH actually contains a repeatable edge at 80bps
round-trip cost — which is exactly the question three prior strategies
already answered "no" to. A week is a defensible estimate for the
*mechanical* work; it says nothing about whether KC1–KC5 will be cleared,
and Milestone 0's own universe-measurement result (years-to-significance at
plausible Sharpe values) may independently suggest the evidence window
needed is longer than a single developer's iteration loop can produce before
Stage 1 needs to report *something*. The honest fix is not a better estimate
— it's treating a v4 kill as a fully valid, on-time Stage-1 result (per
§46.1's own framing) rather than as the plan running late, and being
explicit with whoever is reading this plan that "the strategy didn't
survive validation" and "the plan slipped" are different outcomes that will
look identical on a calendar.
