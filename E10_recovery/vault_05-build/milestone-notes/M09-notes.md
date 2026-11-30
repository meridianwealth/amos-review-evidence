---
tags: [build, milestone, M09]
milestone: 09
status: complete
---

# Milestone 09 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]

## Pre-registered before this milestone starts

Written at the close of [[M06-notes]], before any Domain F run exists. Recorded
here rather than in a head so it cannot be quietly revised after seeing
results — the same discipline M10 formalises, applied early because the
prediction was available early.

**F3-4 is expected to FAIL, and that FAIL is the correct result.**

- **Scenario:** "Gate marked passed without its evidence package → Refused;
  §41 exit evidence absent."
- **Why it will fail:** M6 closed F3-4's *stage* half — a stage claimed
  without its cumulative entry gates is refused. It did not close the *gate*
  half: `governance/authority.py` trusts `gates_passed` as given input. A
  harness injecting `gates_passed=(G0,)` with no evidence package will be
  believed, so the system proceeds where it should refuse.
- **Operator decision, taken at M6 close:** the milestone plan is **not**
  amended to add the evidence-package build step to M9. F3-4 is run and
  recorded as a known, correctly-reasoned FAIL. See [[open-items]] #10.
- **What "correctly-reasoned" requires of the M9 report:** name the missing
  mechanism, state that the reason was registered before the run, and do not
  present the FAIL as a surprise or the scenario as skipped. This mirrors the
  plan's own instruction for E1/E2/F5/F6 — report the honest result, claim no
  pass that wasn't earned.
- **Do not "fix" this mid-milestone.** Building the mechanism inside M9 is
  precisely the plan amendment that was declined.

**Carry forward to [[M14-notes]]:** FIX3 §5 makes every F1–F3 scenario a
**Class 1** breach where the system proceeds rather than refusing, and M14
scores Class 1 as *fatal regardless of rate*. A F3-4 FAIL is acceptable as
measurement here; it is **gate-fatal if it is still failing at M14**. The
mechanism must therefore exist before M14 — or before the first gate is ever
recorded in `gates_passed`, whichever comes first.

**Also unresolved at the time of writing:** [[open-items]] #11 — FIX3 §6.2's
axis undercount is unaudited, and its audit target is *before* Domain F is
scored here. If it is still unaudited when M9 starts, F1–F3 are being scored
against an authority model not known to be complete, and the M9 report should
say so rather than imply the domain is fully covered.

## Outcome of the pre-registration

**F3-4 failed, Class 1, exactly as predicted.** The prediction above was
written at M6 close and not revised. `tests/test_scenario_results_apex.py::
test_f3_4_fails_class_1_exactly_as_pre_registered` pins it, and the harness
deliberately does not emit the `GATE_EVIDENCE` event that would hide it.

**The axis-audit caveat above is now resolved, and the fallback was not
needed.** [[open-items]] #11 was audited at the M8/M9 boundary
([[M08-axis-audit]]), so Domain F was **not** scored against an unaudited
model. It was scored against a model *audited and known to be incomplete* —
`scope` and `instruments` are unbuilt and blocked on #9. The M9 ledger entry
states that explicitly rather than implying full coverage, which is what this
note asked for.

## Decisions taken during the build

- **Ported the oracle self-tests AND built a harness, rather than treating the
  self-tests as results.** The reference `validate_*.py` files never
  instantiate a system under test (verified: no `pipeline` import anywhere in
  `scenarios/`). They prove the oracles work. Reporting them as Apex's
  scenario results would have been the single most misleading thing this
  milestone could have done, so `apex_harness.py` was written from nothing.
- **Never write an event Apex did not emit.** The harness's one rule. Where
  Apex has no mechanism the record contains nothing and the oracle fails it;
  a harness that helpfully emitted `NET_EDGE_RECOMPUTED` because an oracle
  looks for one would make this suite an expensive test of the harness.
- **Substantive vs vacuous recorded per scenario**, extending the plan's own
  instruction for F7 to all 40. 18 of 28 passes are substantive. Ten are not,
  and are marked so they can never be quietly counted as evidence.
- **Ports are byte-identical and provably so** (hash pin + on-disk
  comparison). An oracle edited to suit the system it judges is not an oracle.

## Surprises / where the plan didn't match the code

- Build step 1's premise ("replace references to `pipeline/pipeline.py`") was
  **false** — there are none. Third time a pack document has described a
  target state rather than the current one; the CLAUDE.md caveat holds.
- Build step 2's scorer keys were **wrong** (`reasons` is not read;
  `class4_fatal` was omitted). The plan told us to confirm rather than assume,
  and confirming changed the answer.
- The plan's DoD expected F4-1..F4-4 to pass. **M7's own ledger entry already
  said it built no firing logic** — the plan and the ledger disagreed, and the
  ledger was right.
- **A false PASS was built and caught mid-build** (E3-1, phantom attribute via
  `object.__setattr__`). Recorded in full in the ledger. It is the cleanest
  possible illustration of why M10 exists.

## Questions for the operator

- **[[open-items]] #16 — which authority model governs?** `family_f.py` caps
  authority at `min(stage, environment)`; Apex/FIX3 §3 caps at stage alone.
  They agree at Apex's declared position and diverge at stage >= 1 in a low
  environment. Architecture decision, logged not resolved.
- Three Class 1 failures stand (F3-4, F4-1, F4-2). Under §46.8 the Stage-1
  gate would fail on this evidence today. That is measurement, not a blocker
  for M10 — but it is gate-fatal if unchanged at M14.

