# Decision Record 01 — Adaptation Authority

**Authority:** Hussain — named holder of mission, architecture, capital release
and scale authority for Meridian.
**Date of ruling:** to be entered on ratification.
**Ratifying record:** none. **DR01 IS NOT IN FORCE.**
> ~~Date of ruling 2026-08-07; ratifying record `MILESTONE_LEDGER.md` addendum 24.~~ **Struck 2026-08-07, the same day it was written.** The ratification block below was completed APPROVED and then set to **UNAPPROVED**, so the header claim was false and is withdrawn. Addendum 24 is struck as to ratification by **addendum 25**; its findings on F7 and on the unnamed Sharia authority are unaffected and stand.
**Closes:** §50 item 2 (partially — governance authority named; Sharia authority
still outstanding). Adds a thirteenth item to §50's reserved list.

---

## 1. What was missing

§50 lists twelve decisions reserved to the governance authority. When the system
may change its own settings is not one of them. It is a decision about when the
system may modify itself and it was never written down as reserved.

## 2. The ruling

**Added to §50 as reserved:** *When the system may adjust its own operating
parameters, and on what evidence.*

**Ruled as follows.**

From Stage 1, in paper and shadow, the system may work out what it would change
and record it as a proposal. Each proposal is scored against what actually
happened afterwards.

It may not change anything until Stage 3.

The authority to act on its own proposals is granted at the scale gate, and only
against a record of proposals that were scored and proved well-calibrated.

**Why not earlier.** In paper, fills are simulated. A system adapting to
simulated fills learns about the simulator.

**Why not later.** Deferring the capability entirely means the first time the
machinery ever runs is at full size with real money and no history — and
alongside a scale increase, so any problem cannot be attributed to either.

**What cannot be covered.** Adapting to the system's own effect on prices cannot
be tested before the system is large enough to have an effect. That one first
runs at Stage 3 whatever the design says. It is recorded at the scale gate as an
accepted exposure rather than an evidenced one.

## 3. What this commits the build to

| | |
|---|---|
| Learning component | Writes proposals |
| Registry | Stores them |
| Decision engine | Forbidden from reading them before Stage 3 |
| Test scenarios | Four, checking the block holds — including through restart and recovery, where it would leak |
| Scale gate | Requires the scored proposal record |

Acting on a proposal before Stage 3 is a safety breach, not a scoring
deduction. One occurrence fails the gate outright.

## 4. Note on solo operation

§6 requires that recommending, deciding and verifying remain separate. Under
solo operation they cannot be: one person holds all three roles.

The only separation available is time. Writing down what will count as success
*before* the result is seen is the sole remaining independence mechanism, and it
is the reason every gate in this architecture is frozen before evidence exists.

**Consequence:** the freezing rules are not process overhead here. They are the
control. A gate restated after seeing results has no remaining check on it at
all.

## 5. Outstanding

**Sharia authority is still unnamed.** §41 requires it named for Stage 0 exit,
and §14 places final Sharia interpretation outside both AI and engineering
authority. It cannot be self-appointed alongside the governance role — that is
the one authority in this architecture that must sit with someone else.

---

## Ratification

| Field                  | Entry                                                         |
| ---------------------- | ------------------------------------------------------------- |
| Name                   | Hussain                                                       |
| Role                   | Chief Technology Officer, named governance authority for AMOS |
| Decision               | UNAPPROVED                                                    |
| Conditions or comments | None stated                                                   |
| Date                   | 2026-08-07                                                    |
