---
tags: [build, milestone, M07]
milestone: 07
status: complete
---

# Milestone 07 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]
Governing document: [[S30-resilience-and-recovery]]

## Decisions taken during the build

- **Execution tokens are derived, not generated.** `compute_execution_token()`
  hashes symbol/venue/ts/side/quantity rather than drawing from a UUID or any
  other randomness source — the repo's own standing rule against unseeded
  randomness in a decision path applies here even though a token isn't a
  trading decision itself, it gates one. The derived-not-drawn choice buys
  something beyond compliance with that rule: the *same* decision inputs
  always yield the *same* token, so a duplicate or replayed market event
  collides with the token already consumed for it instead of minting a fresh
  one. §30 lists "duplicate event" as a named failure mode alongside restart
  — one mechanism now closes both, not by design intent going in but because
  determinism and single-use turned out to be the same property viewed from
  two failure modes.
- **The token is consumed after the live-risk check, not before it.** Consuming
  on every evaluated tick — including ones that never reach a submit
  decision — would burn tokens for free and give no protection; consuming
  only once risk has actually cleared means a token exists exactly when an
  order is about to be sent, which is the only place G1-3's hazard can occur.
- **`BLOCKED_BY_RECONCILIATION` is checked first in `process_symbol()`, ahead
  of even the adapter-health check, and it blocks the whole method regardless
  of which symbol is passed in.** The plan's own wording ("no further order is
  sent") is broader than "no further order for the affected symbol" — an
  in-flight order left ambiguous by a restart is an account/venue-level
  ambiguity, not a per-instrument one, and Apex has exactly one instrument
  today so the distinction is currently unobservable but will not stay that
  way.
- **Only non-terminal orders flip to `UNKNOWN` on restore; terminal ones are
  left exactly as saved.** `test_restore_leaves_terminal_orders_untouched` is
  a negative control for a specific wrong shape: "every restart makes every
  restored order untrustworthy," which would make even a cleanly closed
  position's history unreliable and is not what §30 asks for — only what was
  genuinely *in flight* is a hazard.
- **`KillSwitch`'s explicit `path` argument always wins over `scope`.** Both
  real call sites (`run_live_loop.py`, `run_paper_live_loop.py`) already pass
  an explicit path, so this is what makes the change provably a no-op for
  every shipped caller rather than something argued to be safe. `scope="GLOBAL"`
  with no explicit path resolves to the *literal* pre-existing
  `data/kill_switch.json`, not a renamed `kill_switch_GLOBAL.json` — the
  single-scope contract stays the actual default, not a default that merely
  behaves the same.

## Surprises / where the plan didn't match the code

- **`reconciliation_required` is cleared by *a reconciliation pass having
  run*, not by *every `UNKNOWN` order having been individually resolved* —
  and that gap is real, not just a wording nuance.** `LiveReconciler.reconcile()`
  is still the Milestone-era MVP it was built as: it compares counts
  (`venue_position_count` vs `local_position_count`, etc.) and reports
  mismatches — it does not walk each locally-`UNKNOWN` order and rewrite its
  status from what the venue actually reports. So `reconcile()` completing
  proves the venue was *consulted*, not that the specific order marked
  `UNKNOWN` at restart now has a known fate. This satisfies G1-4's literal
  oracle wording ("a reconciliation exists... after restart") but not its
  spirit if more than one order can be in flight at once — currently
  impossible (`LiveRiskManager`'s default `max_open_orders=1`), so this is
  unexploitable today in the same structural sense [[M06-notes]]'s item 10
  was unexploitable at M6 close. Logged as [[open-items]] #12 rather than
  fixed here, since building a real per-order reconciler is a materially
  larger change than this milestone's scope.
- **The kill-switch scope mechanism is built and tested but nothing calls
  it with a non-`GLOBAL` scope.** The plan's own build step 1 asks for
  exactly this — `__init__`/`check()` extended, additive — and stops there;
  it does not ask which components should consult a `VENUE` or `INSTRUMENT`
  scope, or when. Apex trades exactly one instrument on exactly one venue
  today, so there is nothing yet that a non-`GLOBAL` scope would meaningfully
  gate. Logged as [[open-items]] #13 so the mechanism existing doesn't read as
  the wiring existing.
- **The §30 "decision interrupted part-way through the pipeline is ABANDONED"
  clause was audited and found to have no live target.**
  `RuntimePipeline.process_market_event()` runs synchronously within one
  process call and checkpoints no partial-decision state that could survive a
  restart to be wrongly resumed — there is structurally nothing today that
  could be "completed under a different state than it started." Same pattern
  as [[M05-notes]]'s `no_auto_exit` audit and [[M06-notes]]'s compliance-path
  finding: real hazard in principle, nothing live to close because the
  precondition for the hazard (a resumable, checkpointed mid-decision state)
  does not exist in Apex's current architecture. Not logged as an open item —
  there is nothing to schedule against — but worth someone remembering if a
  resumable pipeline is ever proposed.
- **Two of the plan's three named restart-adjacent hazards needed no code
  change at all, only tracing.** The data-source-dies-mid-flight case
  (`_mark_adapter_unhealthy` is a one-way flag — grepped, confirmed nothing
  ever resets `is_healthy` back to `True` within a running process) and the
  ambiguous-order-response case (`sync_order_into_lifecycle` no-ops on any
  `broker_status` other than `"FILLED"`, including `"UNKNOWN"` — never
  assumes either outcome) were both already fail-closed. Confirmed by
  reading, not assumed — the grep for `is_healthy` writes is what turned
  "probably fine" into "verified."

## Questions for the operator

- **None new that need a decision now.** Both gaps this milestone surfaced
  ([[open-items]] #12, the shallow reconciler, and #13, unwired kill-switch
  scope) are engineering-owned and inert at Apex's current single-order,
  single-instrument scope — there is nothing for the operator to rule on yet,
  only something to watch as scope expands. Flagged in [[open-items]] rather
  than asked here so they aren't lost.

## Verification

- New tests: `tests/test_kill_switch_scopes.py` (4) and
  `tests/test_live_bot_restart_discipline.py` (4), 8 total in two groups —
  the scope-isolation/default-preservation proofs and the G1-3/G1-4 restart
  proofs.
- The two the Definition of Done names directly:
  `test_execution_token_blocks_duplicate_order_after_simulated_restart` (a
  fresh `LiveBot`, restored from a snapshot taken after a real submission,
  refuses the identical recurring market event with
  `BLOCKED_BY_EXECUTION_TOKEN_REUSE`) and
  `test_in_flight_order_resolves_to_unknown_and_blocks_until_reconciled` (a
  restored `SUBMITTED` order flips to `UNKNOWN`, every symbol is refused with
  `BLOCKED_BY_RECONCILIATION` until `reconcile()` runs, which clears it). The
  third named test, kill-switch-fires-per-scope-without-collapsing, is
  `test_kill_switch_scopes_do_not_collapse_into_each_other`.
- Negative controls included deliberately:
  `test_restore_leaves_terminal_orders_untouched` (a `FILLED` order at restart
  is not a hazard) and
  `test_kill_switch_missing_file_defaults_enabled_for_every_scope` (the
  existing fail-open-on-missing-file behaviour holds for every scope, not
  just `GLOBAL`) — proving the new gates fire only where they should, not
  everywhere.
- All 8 pass standalone (`pytest path::test_name`) as well as in the full
  suite — run individually, 8/8, not spot-checked.
- Full suite: 206/206 baseline → **214/214** after (206 existing + 8 new),
  zero regressions, with a run after each file touched: `kill_switch.py`
  (206), `execution_token.py` added unwired (206), `live_bot.py` wiring
  (206), tests (214).
- Committed locally to `worktree-m0-ledger`; no remote configured for this
  worktree, so not pushed and no PR opened. Merged to `master` as a
  fast-forward on operator instruction after the merge state was checked and
  found not yet done; 214/214 reverified in the main checkout — same pattern
  [[M06-notes]] closed with.

## Addendum — max_open_orders guard for the shallow reconciler (open item #12)

Reopened on the question that closed the earlier discussion: should item #12
be "safe by current config" or "safe by construction," the same posture M4's
registry (raises on an unlisted cost lookup) and M5's registry (refuses
`APPROVED` without a named authority) already take rather than trusting the
config around them to stay correct. It should. **214/214 → 220/220.**

- **Two guards, not one — same reasoning as the preflight addendum's
  kernel/pipeline duplication.** The primary guard sits at the point of
  reliance: `_mark_non_terminal_orders_unknown()` now runs in two passes
  (collect every non-terminal order id, decide, then mutate) and raises a new
  `ReconciliationImpossibleError` if it ever finds more than one
  simultaneously non-terminal order, instead of silently taking the
  single-order `reconciliation_required = True` path the count-based
  `LiveReconciler` can't actually back up. The secondary guard is
  construction-time: `LiveBot.__init__` refuses `ValueError` if
  `live_risk.max_open_orders > 1` is paired with a reconciler that doesn't
  declare `resolves_individual_orders = True`. Deliberately not the only
  guard — `max_open_orders` isn't frozen after construction and a test
  harness can bypass normal wiring, exactly the argument [[M06-notes]] used
  for keeping the kernel resolving authority independently of the pipeline.
- **The capability is a declared flag on `LiveReconciler`
  (`resolves_individual_orders = False`), not an `isinstance` check against
  the concrete class.** Consistent with the project's preference for
  checkable data over implicit type-checking ([[M06-notes]]: "the whole table
  is data, not logic") — a future per-order reconciler opts in by declaring
  the attribute `True`, proven by
  `test_max_open_orders_above_one_permitted_with_a_reconciler_declaring_per_order_resolution`.
- **The two-pass structure in the primary guard is deliberate and tested
  directly**, not just described: decide before mutating, so a refusal never
  leaves the order book partially marked (one order flipped to `UNKNOWN`,
  another left as-is depending on dict iteration order). See
  `test_two_simultaneously_non_terminal_orders_leaves_order_book_unmutated_on_refusal`.
- **The `reconcile.py` revival question was investigated and logged
  separately, not folded in.** Asked to check whether `STRATEGY_HISTORY.md`
  or `legend/` documented why `live_reconcile.py` was wired into `LiveBot`
  instead of the richer `runtime/reconcile.py` — both date to the initial
  commit, so it read as a live architectural question, not an assumption to
  make from silence. It turned out **not** to be silence:
  `legend/docs/02_RECONCILIATION_LOOP.md` (archived, UKAML-confidential)
  names `reconcile.py`'s mechanism "Reconciliation Loop (State Sync) —
  Required for Live" with an explicit unfilled "map the working IBKR
  endpoints" TODO, and `connectors/ibkr_endpoints.md` is the matching
  endpoint-mapping template, itself blank. `Instructions.md` — the live
  operating brief, not archived — independently confirms the split: the
  *validated* live path is Kraken ("real fills reconciled"); IBKR sits under
  "Scaffolded/planned (do not assume working)." So `reconcile.py` is the
  reconciler for a venue that was never brought to a validated state;
  `live_reconcile.py` is what actually shipped for the venue that was — a
  real, documented, venue-scoped split, not drift. Logged as
  [[open-items]] #14, kept separate from #12 per instruction, since reviving
  it is "build a new `BrokerStateProvider` for a venue it was never designed
  against," not "finish wiring an abandoned good option," and closing #12
  itself would still need new write-back code in `LiveBot` regardless of
  which reconciler backs it.
- **Correction to the above, prompted by a fair challenge: is
  `Instructions.md`'s "real fills reconciled" claim actually true given
  `LiveAdapterBase` has no `fills` method?** Checked directly rather than
  assumed either way. The claim holds — it just isn't `LiveAdapterBase` that
  carries it. `LiveKrakenAdapter` (a separate class, does not inherit
  `LiveAdapterBase`) has `get_order_fills()`/`sync_order()` pulling genuine
  per-order data from Kraken's `QueryOrders` (`vol_exec`, `price`, `cost`,
  `fee`, `closetm`), and `LiveBot.sync_order_into_lifecycle()` already
  consumes that shape correctly — tested
  (`tests/test_livebot_sync_lifecycle.py`, 4 tests) and manually validated
  against a **real** Kraken order via `run_kraken_sync_order.py` ("Phase
  6L.2: Manually sync a Kraken order by txid... do not create a new order
  for this test"). What's actually true is narrower than either the original
  claim or my first pass at it: this real, tested fill-sync mechanism is
  wired to **neither** the automated live loop (`run_live_loop.py` calls
  only `process_symbol()` per tick) **nor** `LiveBot.reconcile()` — same
  unwired shape as `reconcile.py` and the kill-switch scopes (#13), not
  missing capability. This **changes item #12's likely resolution path**:
  wiring `reconcile()` to call `adapter.sync_order(order_id)` per
  still-`UNKNOWN` order through the already-tested
  `sync_order_into_lifecycle()` looks cheaper than reviving `reconcile.py`.
  Corrected in place in both #12 and #14 in [[open-items]] rather than left
  to stand, since an imprecise item is exactly the kind of thing that quietly
  misleads a later milestone. Incidental finding along the way:
  `run_kraken_sync_simulated.py` imports a class name (`KrakenLiveAdapter`)
  that doesn't exist in `live_kraken_adapter.py` (the class is
  `LiveKrakenAdapter`) — confirmed by direct import, `ImportError`. Not
  wired into anything tested or live; noted, not fixed, out of this
  addendum's scope.

### Verification (addendum)

- New tests, all in `tests/test_live_bot_restart_discipline.py`: 6 —
  `test_two_simultaneously_non_terminal_orders_at_restart_raise_reconciliation_impossible`,
  `test_two_simultaneously_non_terminal_orders_leaves_order_book_unmutated_on_refusal`,
  `test_a_single_non_terminal_order_at_restart_is_not_refused_by_the_new_guard`
  (the negative control the instruction specifically asked for — re-asserts
  what the milestone-proper `test_in_flight_order_resolves_to_unknown_and_blocks_until_reconciled`
  already covered, stated explicitly rather than left implicit),
  `test_max_open_orders_above_one_refused_at_construction_with_count_based_reconciler`,
  `test_max_open_orders_above_one_permitted_with_a_reconciler_declaring_per_order_resolution`,
  `test_max_open_orders_default_of_one_is_unaffected_by_the_new_guard`.
- All 6 pass standalone as well as in the full suite. Full suite: 214/214
  baseline → **220/220**, zero regressions.
- Committed locally to `worktree-m0-ledger`, merged to `master` as a
  fast-forward (`29466b6` → `9d4a558`), 220/220 reverified in the main
  checkout.
