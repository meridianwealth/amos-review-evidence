---
tags: [build, m14, stage-1]
---

# ~~M14 / Stage-1 items~~ — SUPERSEDED

> **⚠ SUPERSEDED ON THE DAY IT WAS CREATED, 2026-09-24.**
> This file should not exist. Two turns before creating it I had concluded —
> and Hussain had chosen — that there is **ONE register with a WORKSTREAM
> column** (item 37's reversal), and that the register is `open-items.md`.
> **Creating a fourth file to fix a misfiling was the very error the reversal
> named**, committed within minutes of writing it down.
>
> **Item 38 now lives as a row in `open-items.md`'s new-schema register**,
> carrying `Workstream = m14-stage-1`. That column is what makes this file
> unnecessary. Kept on disk, struck, because the mistake is the evidence.


**Opened 2026-09-24.** Items that gate **Stage-1 exit** (§41) and the M14 gate
run — *"Full Stage-1 gate run and ground-truth pack"* per
`milestone-plan.md` line 951. **Kept separate from
`cost-and-paper-build-order.md` because the two tracks are unrelated**:
milestone-plan contains zero mentions of the cost surface, `CLASS_COST`,
NOT SURE, the relook or intraday (measured 2026-09-24, ledger addendum 392).

**Nothing here blocks cost modelling. Nothing in the cost order blocks
Stage-1 exit.** When one register with a WORKSTREAM column exists (item 37),
both files become renders of it and this separation stops needing two
documents.

---

## 🚧 ENVIRONMENT AUTHORITY CEILING — item 38, NAMED per R3, and it activates at the CURRENT milestone

Hussain, 2026-09-24, working Q5 one line at a time: *"is it specified what
the stricter terms are?"* -> yes, fully. *"is the table enough?"* -> no.
**"so than there is a gap"** -> **yes, and here it is named.**

### THE GAP — what is missing, and what the system does today without it

  **MISSING:** an ENFORCED environment authority ceiling for the eight
  non-RECOVERY environments in `adaptive_apex/governance/authority.py`'s
  resolver.

  **WHAT IT DOES TODAY INSTEAD:** environment is a MEMBERSHIP TEST, not a
  ceiling. `StageRule` declares `environments: frozenset  # permitted at this
  stage` (line 182) and `resolve()` takes `permitted_environments =
  rule.environments` — *is this environment allowed at this stage*, never
  *how much authority does this environment itself cap*. **Only RECOVERY is
  authority-bearing**, and it is handled as an explicit override (*"D3 —
  RECOVERY overrides the stage's ceilings entirely"*).

  **THE DIVERGENCE, CONCRETELY:** at **Stage 1 in LOCAL**, Apex grants **A2**
  while the scenario oracle's ceiling is **A1**. They agree at Stage 0 /
  LOCAL (both A1), which is why F1-3 passes today.

### WHY IT CANNOT STAY LATENT — IT ACTIVATES AT THE MILESTONE IN PROGRESS

open-items #16 records it as *"Latent today because Apex has passed no gate
and cannot legitimately reach Stage 1."* **True, and that is the whole
problem:** CLAUDE.md's dated note of 2026-09-11 reads *"the goal contract is
RATIFIED at v5 (addendum 262; **current milestone: Stage-1 exit per §41**)"*.

  **The divergence activates exactly when the current milestone SUCCEEDS.**
  A gap that opens on success is not a deferred gap; it is a gap with a
  delivery date. **This is the argument for ruling it now rather than at
  Stage 1**, when it would land as a surprise mid-gate.

### THE TWO COMPLETE OPTIONS — both fully specified, so neither is a blank

      STRICTER (the suite's, already written and asserted by passing tests)
        STAGE_MAX  0:A1  1:A2  2:A3  3:A4  4:A5
        ENV_MAX    LOCAL A1  DEVELOPMENT A1  TEST A1  REPLAY A1
                   SHADOW A2  PAPER A2  MICRO_LIVE A3
                   CONTROLLED A4  RECOVERY A0
        ceiling = min(STAGE_MAX[stage], ENV_MAX[env])
        -> `adaptive_apex/scenarios/family_f.py` lines 31-35, labelled
           "v1.5 ceilings", and its `ceiling()` at line 46

      LOOSER (the architecture's, FIX3 §3 as implemented)
        ceiling = STAGE_MAX[stage] alone; environment is membership only,
        RECOVERY excepted

### WHY THE STRICTER ONE IS THE RECOMMENDATION — AND IT IS NOT A PREFERENCE

  **R3 forbids the alternative outright.** *"Nothing about the check may be
  changed to accommodate the build. Not the scenario, not the threshold, not
  the criterion."* **Adopting the looser model means the oracle's ceiling
  must be raised to match Apex** — that is changing a check to suit the code,
  and R3 routes it to §51's amendment route with its own evidence and its own
  ruling, **never in the same act as a build.**

  **So the stricter model is the only one adoptable as a BUILD.** The looser
  one is adoptable only as an architecture amendment. *That is a statement
  about which route each takes, not about which is correct* — Hussain may
  still rule that FIX3 is right and the suite is a later model, and then the
  route is §51.

### AND THE TABLE IS NOT ENOUGH — `authority.py` SAYS SO ITSELF

  *"**A mapping is not an enforcement** (Fix 3 §6.3)."* So item 38 is three
  things, not one:

      38a  the ENV_MAX ceiling enforced IN `authority.py`'s resolver,
           composed with the stage ceiling as a min
      38b  a test that a breach is REFUSED, not merely recorded — the
           §6.3 distinction the module's own docstring draws
      38c  the RECOVERY override preserved and asserted unchanged, since
           it already lowers the ceiling and nothing may raise what
           recovery has lowered

  **PINNED BY:** a Stage-1-in-LOCAL request resolves to A1 and not A2; the
  RECOVERY override still wins over every other environment; and a
  Stage-0/LOCAL request still resolves A1 so F1-3's current pass does not
  move.

**RULING STILL OPEN — it is an architecture call and it is Hussain's:** adopt
the suite's nine-environment table as the governing model (build route), or
rule FIX3 correct and amend the suite (§51 route). **Recommended: adopt the
table.**

---

