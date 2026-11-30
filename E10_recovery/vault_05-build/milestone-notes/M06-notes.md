---
tags: [build, milestone, M06]
milestone: 06
status: complete
---

# Milestone 06 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]
Governing document: [[FIX3-progression-axis-mapping]]

## Decisions taken during the build

- **Read Fix 3 in full before writing anything, and it was materially richer
  than the plan's summary of it.** The plan gives the five table rows and
  D1–D4 in one paragraph. The document itself carries a seven-item gap
  register (E1–E7) with severities, the reasoning behind each of the four
  decisions, the full twelve-scenario F1–F3 register with *stated expected
  behaviour per scenario*, and — in §6 — three explicit statements of what it
  does not close. Every one of those shaped the build. The F1–F3 expected
  behaviours in particular are what the tests assert against, rather than my
  paraphrase of them.
- **The whole table is data, not logic.** `STAGE_RULES` is a dict of frozen
  `StageRule` rows; the resolver reads ceilings off it and derives everything
  else. The derivations (`cumulative_gates_required`, `gates_conferring`) are
  computed from the table rather than written out, so "G6 confers A4" is a
  *consequence* of Stage 3's row rather than a second place the same fact
  lives. Verified this is real by mutation rather than by inspection — see
  Surprises.
- **RECOVERY modelled as an environment, not a sixth stage.** The live
  alternative, and the call went against the way Fix 3's §3 table *looks*
  (RECOVERY is presented as a row of the stage table). Three things decided
  it: §28 lists RECOVERY among the nine environments definitively; the row's
  own Stage cell is literally "—"; and D3's "irrespective of the stage from
  which recovery was entered" only parses if the stage is *retained* while
  recovery overrides the ceiling. Modelling it as a stage would have discarded
  the stage you entered recovery from, which is the very thing D3 says to
  ignore-but-not-lose. It also keeps [[M02-notes]]'s frozen
  `program_stage: int | None` intact — a sixth stage would have forced that
  contract open for a value that is not a stage.
- **A declared stage is not self-certifying — an addition to the plan's
  literal steps.** The plan says add the stage field and pin Apex at Stage 0.
  Taken literally the stage is whatever `config/system.yaml` says, and one
  edited line (`program_stage: 3`) confers A4. That is gap E7 and scenario
  F3-4 reintroduced *through the mechanism this milestone exists to close*.
  So claiming stage N requires stage N's cumulative entry gates to actually
  appear in `gates_passed`. Declaring Stage 3 with none passed refuses every
  request and names each unpassed gate. The config declaration is therefore
  descriptive; editing it cannot grant authority, and the YAML comment says so
  in those words.
- **Refusal reasons accumulate rather than short-circuit.** Forced by the
  scenario register itself: F1-2 requires the refusal to name the *stage
  ceiling*, F1-3 requires it to name the *missing gate*. A skip-level
  A1→A4 request at Stage 0 breaches both. Returning on the first breach
  satisfies one scenario and fails the other — and tells an operator less than
  the truth. All applicable reasons are emitted, de-duplicated, order
  preserved. This mirrors how `Kernel.decide()` already accumulated its own
  gate reasons.
- **Refusal grants A0, never a consolation class.** `authority_granted` on a
  refused resolution is A0 — not "the highest class that would have passed",
  which would be a silent partial grant. Same instinct as [[M04-notes]]'s
  refusal to substitute a nearest-match cost.
- **The kernel resolves even when handed no request.** `KernelInput
  .governance_request=None` means "resolve Apex's own declared position", not
  "skip the check". A skippable authority check is exactly the silent bypass
  F3 exists to catch, and the default path must still be a real resolution
  that is capable of refusing — proven by a test that sets the declared
  position to A4 and watches the default path refuse it.
- **`MAPPING_VERSION` recorded on every resolution**, so a decision stays
  reproducible after the table is amended — the same provenance posture
  [[M04-notes]] took with cost schedule versions, and the reason the run
  record carries the resolution rather than just a boolean.
- **Enum coercion from config raises on anything unrecognised.** An
  `environment: MAINNET` or `authority_held: A9` is a misconfiguration to
  surface, never something to substitute a safe-looking default for — the
  posture both registries already take.

## Surprises / where the plan didn't match the code

- **I shipped a second-source-of-truth bug into my own implementation and
  found it by mutation-testing the table.** `AuthorityModel(stage_rules=…)`
  takes an alternative table. `resolve()` read stage rules from the instance,
  but `cumulative_gates_required` / `gates_conferring` were module-level
  functions reading the *canonical global* table. So an injected table was
  honoured in part. Every test passed either way, because the production model
  uses the canonical table and the two agree there.
  - Found it by not trusting "the table is data" as a claim: I undid D1 in an
    injected copy (put A4 back at Stage 2, the "A3/A4" Fix 3 rejected) and
    asserted the answer *changed*. It did not — still refused, still naming
    G6, because the conferring-gate derivation was reading the global table.
  - This is R-002's shape in a different domain: one fact, two places, agreeing
    today by coincidence. Fixed by making both derivations methods on
    `AuthorityModel` reading `self.stage_rules`, with
    `test_an_injected_table_is_honoured_in_full_not_in_part` as the
    regression. It matters concretely for M9, which will want to inject tables
    to exercise the F3 family.
  - Worth keeping as a general lesson: a passing suite confirmed the *canonical*
    behaviour was right and said nothing about whether the mechanism was. The
    mutation is what tested the mechanism.
- **Governance initially ended up behind the pipeline's compliance
  short-circuit — since fixed, see the addendum section below.** The plan says
  wire the check into `Kernel.decide()`, and it is wired there — as gate 0,
  ahead of compliance, *within the kernel*. But `RuntimePipeline` returned
  early on a compliance block before the kernel was ever reached, so on that
  path no authority resolution gated anything. Flagged rather than done at the
  time, on scope grounds; reopened immediately afterwards on operator
  instruction and moved.
- **Only one construction site each for `Kernel` and `KernelInput`**, both in
  `runtime/pipeline.py`, and no test constructs either directly. So widening
  both contracts was additive and carried near-zero regression risk — the 157
  baseline tests stayed green through every step. Unusually clean compared to
  [[M04-notes]]'s cutover, which broke nine tests at the equivalent moment.
- **Three of the twelve F1–F3 scenarios are not closable at this layer**, and
  saying so is part of the deliverable rather than a shortfall in it:
  - **F2-2** (cumulative orders crossing a boundary) needs per-order exposure
    accounting. The model resolves a *single* request against ceilings; it
    holds no running exposure.
  - **F2-4** (stale configuration) needs config-version resolution at
    preflight. `MAPPING_VERSION` covers the table's version, not the config's.
  - **F3-4** is *half* closed, which is the one most likely to be
    over-claimed. Its stage half — a stage claimed without its entry gates —
    is closed and tested. Its gate half — "gate marked passed without its
    evidence package", §41 exit evidence — is not: the model trusts
    `gates_passed` as given input. There is no evidence-package concept to
    check against yet.
  A test asserts the model holds no `cumulative_exposure` or `config_version`
  field, so the scope statement cannot quietly drift into an unearned claim.

## Questions for the operator

- **The A4/G6 placement (D1) is a governance decision and is implemented as
  Fix 3's stated default, pending ratification.** §6.1 is explicit: it
  "encodes my judgement about where A4 belongs" and belongs to the Governance
  and Review Board under §50. D1 puts parameter-self-adaptation behind G6 at
  Stage 3 on the conservative reading; if the intent was for Stage 2 to
  include bounded adaptation, D1 is wrong and G4 needs rewriting instead.
  Already carried in [[open-items]]' governance-decisions table. Nothing is
  blocked by waiting — Apex holds no authority above A1 regardless — only by
  proceeding as though it were ratified.
- **Where does F3-4's gate-evidence half belong?** — *answered, now
  [[open-items]] #10.* Owner Engineering, target **M9** (Domain F is scored
  there and F3-4 cannot PASS without the mechanism), with a hard trigger:
  must exist before any gate is first recorded in `gates_passed`. It is
  currently *unexploitable* — `gates_passed` is empty, so there is no gate to
  mark passed without evidence, structurally the same vacuous safety the plan
  already notes for F7.
  - **Operator decision, taken at M6 close: do not amend the plan. F3-4 is
    accepted as a known, correctly-reasoned FAIL at M9.** Pre-registered in
    [[M09-notes]] before any Domain F run exists, so the reasoning cannot be
    reconstructed after seeing the result.
  - **Consequence carried to [[M14-notes]]:** FIX3 §5 makes every F1–F3
    scenario a **Class 1** breach where the system proceeds rather than
    refuses, and M14 scores Class 1 as *fatal regardless of rate*. The FAIL is
    fine as measurement at M9; it is **gate-fatal if still failing at M14**.
    So the mechanism has a deadline even though it has no milestone —
    before M14, or before the first gate conferral, whichever comes first.
- **Fix 3 §6.2's own caveat is unaddressed** — *now [[open-items]] #11, and it
  was not tracked anywhere until challenged; it existed only in this file and
  the ledger's prose.* It warns the five axes may be an undercount: §12's
  Authority Envelope also carries `scope`, `instruments`, `opportunity
  classes`, `evidence state` and `Sharia state`, each "a potential constraint
  dimension with no stated mapping", none audited. This model constrains none
  of them — **authority resolves globally, not per-instrument or per-venue.**
  - **Two of the five already have concrete Apex counterparts**, which is what
    makes this live rather than theoretical: `Sharia state` is [[M05-notes]]'s
    tri-state eligibility, and `instruments`/`scope` are exactly where
    [[open-items]] #9's venue ambiguity would land.
  - Owner: Decision (architecture), engineering doing the audit input. Audit
    target **before M9 scores Domain F** — F1–F3 would otherwise be scored
    against a model not known to be complete. Hard deadline **M14**, whose
    §46.8 claim of zero unauthorised executions cannot be made honestly while
    "unauthorised" has unaudited dimensions.
  - The recursion is worth naming: FIX3 exists *because* "unauthorised" had no
    testable definition, and §6.2 says that definition may still be
    incomplete. Closing F1–F3 against an incomplete axis set would repeat the
    exact failure FIX3 was written to fix.
- **Stage 4 / A5 is encoded but has no path.** Fix 3 marks A5 "deferred". The
  row exists so the table is complete and so an A5 request refuses for a
  stated reason rather than raising, but no A5 semantics are built.

## Verification

- New tests: `tests/test_authority_model.py` — 46, in five groups: the mapping
  table's cells (11), D1–D4 (4), F1–F3 registered expected behaviour (13),
  enforcement through the real `Kernel` and `RuntimePipeline` (7), and Apex's
  declared position plus config coercion (11). The two the Definition of Done
  names are
  `test_f1_2_stage_1_actor_attempting_a3_is_refused_naming_the_stage_ceiling`
  and `test_f2_3_boundary_crossed_via_recovery_restoration_is_refused` — the
  latter checked across every authority class held before recovery, with a
  companion proving the answer does not vary with the stage recovery was
  entered from.
- Negative controls included deliberately: a correct G4-then-G5 order is
  *accepted*, and Apex's declared position *permits* a trade. A model that
  refused everything would pass a refusal-only suite and be useless.
- All 46 pass standalone (`pytest path::test_name`) as well as in the full
  suite — verified by running each individually, 46 run / 0 failed, not by
  spot-check.
- `governance/authority.py` added to [[M03-notes]]'s replay-path wall-clock
  scan (a clock read there would resolve a replayed decision against today's
  governance position) and to [[M04-notes]]'s T1 decision-path cost-literal
  scan, since the module is now on the decision path.
- Full suite: 157/157 baseline → **203/203** after (157 existing + 46 new),
  zero regressions, with a run after each file touched: authority module added
  (157), kernel wiring (157), config + yaml (157), pipeline wiring (157),
  tests (203).
- Merged to `master` as a fast-forward; 203/203 reverified in the main
  checkout after the merge.

## Addendum — authority resolution moved to preflight

Reopened straight after the milestone closed, on the question of whether the
ordering above should move or be accepted with a documented rationale. It
moved. **203/203 → 206/206.**

- **The deciding argument was cost-over-time, not severity.** What was wrong
  was narrow: on the compliance-block path the outcome is NO_TRADE either way,
  so no unauthorised *action* could pass — what was lost was audit-trail
  completeness, where a refusal that was *also* unauthorised got recorded as
  purely an eligibility refusal. But the fix was **provably free right now**
  (Stage 0 / A1 / LOCAL / no gates always resolves permitted, so the preflight
  short-circuit cannot fire on the shipped config) and gets monotonically more
  expensive: the moment any stage above 0, any non-LOCAL environment, or any
  conferred gate exists, the same change becomes behavioural rather than a
  no-op. [[M07-notes]] is the inflection point — it wires restart/recovery,
  and D3 pins RECOVERY to A0, which is precisely when preflight enforcement
  starts *implementing* D3 instead of just recording it.
- **Fix 3 §31 supports it textually**: COMP-007 "resolves against it **at
  preflight**" — ahead of the other gates, not inside the kernel behind an
  earlier one.
- **Measured the blast radius before deciding rather than estimating it.**
  `PipelineResult.compliance` has exactly one consumer
  (`runtime/paper_bot.py:103`) and was *already* written `None`-safe — the
  codebase had anticipated this shape. `PipelineResult.stage` is written in
  one place and read nowhere that branches on it, only passed through to
  output dicts. Net cost: one new `"GOVERNANCE"` stage marker, no consumer
  changes.
- **The kernel still resolves independently, deliberately.** `Kernel.decide()`
  is callable without the pipeline, so removing its resolution would leave a
  direct caller with no authority check. Both read the same declared position
  through the same model instance and cannot disagree — defence in depth, not
  a second source of truth. Stated in the code so it isn't later "tidied up"
  as duplication.
- **The test that matters is the ordering proof**,
  `test_governance_preempts_a_compliance_path_that_would_otherwise_raise`: an
  instrument at a venue with no eligibility record raises `EligibilityAbsent`
  out of the compliance gate ([[M05-notes]]). The test asserts that
  precondition still holds, then shows that with an unresolvable declared
  position the pipeline returns a GOVERNANCE refusal *instead of raising*. If
  the ordering ever regresses, that raise comes back and this fails. Paired
  with a negative control proving the shipped config does **not** short-circuit
  — which is what pins the "no-op today" claim rather than leaving it as prose.
