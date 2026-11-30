---
tags: [build, milestone, M02]
milestone: 02
status: complete
---

# Milestone 02 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]

## Decisions taken during the build

- **No `refusal_reason` field added.** The plan's own "Correction from
  source verification" section already flagged the original draft as
  wrong on this — `KernelDecision.reasons: tuple[str, ...]` already exists
  and is populated on every `NO_TRADE` path (`compliance.reason` on the
  compliance short-circuit; `TRADEABILITY_BLOCK` / `EQS_BLOCK` /
  `economics.reason` inside `Kernel.decide()`). Confirmed this directly in
  `runtime/kernel.py` and `runtime/pipeline.py` before writing anything.
  Closed the actual gap instead — an unenforced invariant — by adding
  `KernelDecision.__post_init__`: `action == "NO_TRADE"` requires a
  non-empty `reasons` tuple; `action == "TRADE"` requires `reasons ==
  ("PASS",)` exactly. Both real call sites in `kernel.py` and
  `pipeline.py` already satisfy this, so the new validation is strictly
  descriptive of existing behaviour, not a new restriction on it.
- **No second `stage` field added.** `PipelineResult.stage: str` already
  exists and holds the pipeline-step marker (`"COMPLIANCE"` / `"COMPLETE"`).
  The new gate-model field is named **`program_stage`** specifically to
  avoid colliding with it, per the plan's own instruction.
- **`ComplianceDecision.eligible: bool | None = None`** added alongside
  the existing boolean `allowed` field, additive, not read by
  `ShariaComplianceGate.evaluate()` yet — Milestone 5 wires the real
  tri-state resolution through `EligibilityRegistry`.
- **`PipelineResult`** widened in three field groups, one full-suite run
  after each rather than one batch: authority/stage/environment fields
  (`authority_held="A1"`, `authority_requested=None`, `gates_passed=()`,
  `program_stage=0`, `environment="LOCAL"` — Apex's honest current
  position, since it has passed no gate); cost-provenance fields
  (`cost_source_values`, `cost_resolved_bps`, `schedule_effective_from`,
  `schedule_recorded_at`, all `None` — Milestone 4's registry populates
  these); concentration/universe fields (`vol_ratio`, `signal_correlation`,
  `universe_size`, `concentration`, all `None` — Milestone 8 populates
  these).
- **`decision: dict` corrected to `decision: KernelDecision`** — confirmed
  both branches of `runtime/pipeline.py::process_market_event()` (lines
  85–105 and 141–153) always construct and assign a real `KernelDecision`
  instance, never a dict. Checked for circular imports first:
  `runtime/kernel.py` and `runtime/economics.py` import neither
  `runtime.types` nor each other in a way that would cycle back, so
  `types.py` importing `KernelDecision` from `kernel.py` is safe.
- **`EvidenceRow` left untouched.** Its `payload: dict[str, Any]` is
  already free-form; the plan's own build step 7 says new
  governance/cost/eligibility context belongs as new dict keys at
  whichever `record_candidate_decision()` call site needs them once
  Milestones 4/5/6 have real values to write — not as new typed
  dataclass fields now. Nothing to build in M2 for this step.

## Surprises / where the plan didn't match the code

- None. Every correction the plan itself flagged in its "Correction from
  source verification" section (no `refusal_reason`, no duplicate
  `stage`, `EvidenceRow` needing no dataclass surgery) held exactly as
  stated once checked against the actual code — no further gap between
  the plan and `runtime/kernel.py` / `runtime/types.py` / `sharia.py` was
  found beyond what the plan had already corrected for itself.

## Questions for the operator

- None. No governance/operator judgment call arises in this milestone —
  the new authority/stage/environment defaults are Apex's already-true
  current position (Stage 0, A1, no gates passed), not a decision being
  made here.

## Verification

- New tests: `tests/test_kernel_decision.py` —
  `test_no_trade_with_empty_reasons_raises` (constructing
  `KernelDecision(action="NO_TRADE", reasons=())` raises `ValueError`) and
  `test_trade_with_pass_reason_constructs` (`KernelDecision(action="TRADE",
  reasons=("PASS",))` still constructs successfully, matching both real
  call sites in `kernel.py`). Both pass standalone and in the full suite.
- Full suite: 84/84 baseline → **86/86** after (84 existing + 2 new),
  zero regressions. Verified after each field/field-group added, not in
  one batch.
