---
tags: [build, milestone, M08]
milestone: 08
status: complete
---

# Milestone 08 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]

## Before closing this milestone, check [[open-items]] #11 — RESOLVED

Flagged during a staleness pass at M7-addendum close (2026-07-28), before
this milestone had started. **M8 is the last checkpoint before M9** on the
critical path (M0–M7+addendum are done). [[open-items]] #11 — FIX3 §6.2's
axis undercount (`scope`, `instruments`, `opportunity classes`, `evidence
state`, `Sharia state` unaudited by `governance/authority.py`) — is targeted
"before M9 scores Domain F," but is **not** in this milestone's own build
steps (universe/vol-ratio measurement only) and has no other milestone
between here and M9. Left alone, it slides into M9 unaudited by default, not
by decision. Either pull the audit into this milestone's scope explicitly, or
make a deliberate, recorded decision to let M9 run against an unaudited model
and report that honestly — don't let it happen by omission. [[M09-notes]]
already has a fallback ("the M9 report should say so rather than imply the
domain is fully covered") but a fallback for an unaudited model is not the
same as the audit having happened.

**Decision (2026-07-28): run the audit as a standalone step at the M8/M9
boundary, not folded into either milestone.** M8 ships exactly its own
originally-scoped build steps (vol-ratio measure, applicability register)
unchanged. The axis audit runs immediately after M8 closes, as its own
vault-only deliverable — a recommendation, not an implementation (no changes
to `governance/authority.py`, FIX3's §3 table, or config as a byproduct of
the audit; that would be the same "slides in by omission, not decision"
failure mode this item exists to prevent). Its ownership split (per
[[open-items]] #11's own row: "Decision (architecture), engineering does the
audit input") stays intact — engineering supplies the audit, the
Governance/architecture owner supplies the verdict on whether an axis is
actually needed. See `[[M08-axis-audit]]` for the audit itself once written,
and the updated #11 row in [[open-items]] for its outcome.

## Decisions taken during the build

- Open item #11's axis audit sequenced as a standalone post-M8 step, not
  folded into M8 or deferred silently into M9 — see above.
- The applicability register (build step 2) is scoped precisely per-scenario,
  not per-domain-letter. Domain B's own three non-B2 families (B1 source-dark,
  B3 flapping, B4 backfill) are single-source-outage concerns fully meaningful
  at n=1 and are recorded `APPLICABLE_AT_CURRENT_SCOPE`; only B2 ("part of the
  universe") assumes more than one instrument. Likewise for Domain C: only
  family C2 (cross-name correlation/blocs/hedges/decoupling) is
  concentration-dependent, not all of Domain C. And for G4: only G4-3
  (concentration) and G4-4 (universe-shrinks-below-viability), not G4-1/G4-2
  (single-instrument depth/impact sizing). 10 of the register's 22 assessed
  scenarios are NOT_APPLICABLE_AT_CURRENT_SCOPE; 12 are applicable but unrun
  (running them is M9/M11's scenario-harness wiring, not M8's scope).
- `vol_ratio` ported alone from the reference `stage0/universe_measurement.py`
  — the rest of that module (effective breadth, years-to-evidence) is the
  M0 research-side correlation-breadth question, already answered
  (open-items #4), not a per-decision runtime measure this milestone owns.

## Surprises / where the plan didn't match the code

- None. `PipelineResult`'s `vol_ratio`/`signal_correlation`/`universe_size`/
  `concentration` fields (reserved by Milestone 2) are still unpopulated —
  wiring them into `RuntimePipeline` is explicitly M11's job per this
  milestone's own "what it unblocks" note, not M8's.

## Questions for the operator

- None new from M8 proper. The deferred axis audit may raise its own —
  see `[[M08-axis-audit]]` once it runs.

