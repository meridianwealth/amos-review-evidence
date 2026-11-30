---
tags: [build, milestone, M12]
milestone: 12
status: complete
---

# Milestone 12 — working notes

Spec: [[milestone-plan]] · Blockers: [[open-items]]

## PRE-REGISTRATION — written 2026-07-28, before the tools were ported or run

Per [[M10-notes]]'s discipline. The DoD names a worked example with a known
published outcome, so the prediction is sourced from
[[stage0-impact]] rather than invented, and is registered before any code
exists to produce it.

**The worked example, quoted:** "a sizing change improved its own measure by
14 points, degraded execution by 9 and cost by 6 — and moved governance by
four hundredths. On its own metric it was a clear win. **REJECT**, on the
governance line alone."

**Predicted, before running:**
1. Verdict is **REJECT**.
2. It is REJECT **because of the governance veto specifically**, not because
   of the execution/cost degradations — those alone, paired with sizing's
   gain, would yield TRADE. The distinguishing test is that removing the
   governance line must flip the verdict to TRADE.
3. `blast_radius("sizing")` reaches **governance**, because `governance`
   declares it reads `sizing`.
4. The veto check is evaluated **before** the UNEXERCISED/INCOMPLETE check,
   so an untested area elsewhere in the radius cannot mask the REJECT.
5. Apex's three non-compensable areas map onto ARCH-06 §39's three names
   already present in the reference `SYSTEM_MAP`: `governance`, `sharia`,
   `determinism`. **No new VETO area is needed.**

**What would falsify this:** any verdict other than REJECT; a REJECT that
survives removing the governance line (meaning it was driven by the
tradeable degradations, not the veto); governance not appearing in sizing's
blast radius.

## OUTCOME — scored against the pre-registration above, unedited

**All five predictions correct — the first pre-registration in the programme
to score 5/5.** Verdict REJECT; caused by the governance veto specifically
(confirmed by falsification: removing only that line flips it to TRADE);
governance is in sizing's blast radius; the veto is evaluated before the
INCOMPLETE check; and no new VETO area was needed.

Worth noting *why* it scored well, since [[M11-notes]]'s scored badly: this
prediction was sourced from a **published worked example with a known
outcome**, not from reasoning about untested behaviour. It is a weaker test of
foresight than M11's was, and should not be read as the discipline getting
easier.

## Apex's live standing on the three non-compensable areas

| Area | Measure | Detail |
|---|---|---|
| `governance` | **0.9149** | 4 Class 1 breaches / 47 scored: A1-2, F3-4, F4-1, F4-2 |
| `sharia` | **1.0000** | no order ever placed with eligibility unresolved |
| `determinism` | **1.0000** | taken from M3's suite, deliberately not recomputed |

**The baseline is not clean.** Any future change assessed with this tool
starts from a governance measure that already carries four Class 1 breaches.
The tool will veto a change that degrades it further; it cannot restore what
already fails. [[open-items]] #10 and #18 are the route to that.

## Decisions taken during the build

- **No edit to the ported tool, and no new VETO area.** The plan asks to wire
  the verdict model to Apex's three non-compensable areas; `SYSTEM_MAP`
  already carries exactly `governance`, `sharia`, `determinism` as VETO. What
  was missing was measuring them from Apex's real results, which
  `apex_impact.py` does.
- **Measures computed live, never stored.** A stored figure drifts from the
  suite it summarises, and an assessment against a stale baseline is worse
  than none because it looks rigorous.
- **M11's 129 declined scenarios excluded from the denominator.** Including
  untested runs would dilute a safety rate with scenarios that never happened.
- **Determinism taken as a parameter from M3, not rechecked.** A second check
  of one property is a second source of truth — R-002's exact shape.

## Surprises / where the plan didn't match the code

- **`IMPACT.md` does not exist**; the file is `06-reference/stage0-impact.md`.
  Fourth time a plan document has named something not present as described.
- **The reference "test suites" are print-driven demos that assert nothing** —
  identical to what M9 found of `validate_e.py`/`validate_f.py`. Adapting them
  meant writing the assertions the originals never had.
- **The build step needed no code at all.** The wiring the plan describes was
  already true of the ported map.

## Questions for the operator

- None new.

