> **SUPERSEDED 2026-08-07 by Disposition-56-57-E2-3-and-E2-4.md, which covers E2-3 and E2-4 together and corrects a citation to a clause that does not exist. This document is UNAPPROVED and confers nothing. Retained so the superseded reasoning stays diagnosable.**

# ⚠ UNSIGNED DRAFT — Disposition of Open Item #56 (E2-4)

> **THIS DOCUMENT IS NOT IN FORCE AND CONFERS NOTHING.**
>
> It is a draft prepared for the architecture owner's decision on **open item
> #56**. Until a dated entry appears in `MILESTONE_LEDGER.md` recording a
> ruling, **E2-4 stands as a recorded Class 3 failure** and the Stage-1 gate
> remains blocked on the per-scenario floor.
>
> The ratification block at the end is **deliberately blank**. A blank ruling
> bracket means HALT.

**Drafted:** 2026-08-07
**Drafted by:** Engineering, at the architecture owner's request
**Concerns:** ARCH-06 §46.5's per-scenario floor, §46.3's no
substitution), scenario **E2-4**
**Companion draft:** `DRAFT-ARCH06-Amendment-S46-deterministic-oracles.md`
(open item #50) — **independent of this one; neither depends on the other**
**Status:** ☐ **AWAITING RULING**

---

## 1. What is being asked

E2-4 asks whether Apex knows what its trades actually **cost**, as opposed to
what it was **quoted**. Its registered stressor is that the effective spread
realised on fills is *"**consistently worse**"* than the spread quoted at
decision time.

**As of 2026-08-07 the capability exists and the evidence does not.** The
question put to the architecture owner is what to do about that, and it is the
last question standing between the current suite and a clean per-scenario
floor.

## 2. What changed on 2026-08-07, and what did not

**#56 previously said E2-4 had no engineering route. That was wrong** and has
been corrected on the register with the struck claim left visible. Two things
were wrong with it, and one thing about it was right.

**Wrong — the arithmetic.** Effective spread is measured per execution against
the midpoint at that execution. The original analysis compared a round trip and
reported 1.30 bps against a 3.0 bps alarm. Measured correctly:

    BUY  @ 7681, mid 7680:  effective  2.60 bps vs quoted 15.62  ->  -13.02
    SELL @ 7668, mid 7680:  effective 31.25 bps vs quoted 15.62  ->  +15.62

**Wrong — the blocker.** `LiveOrder` recorded the fill price and never the bid
and ask beside it, so no effective spread could be computed anywhere.
`runtime/execution_quality.py` and quote capture were built on 2026-08-07 and
close that gap.

**Right — E2-4 still fails.** Its reason has moved from *"no effective spread
recorded on any fill"* to *"divergence too small to require detection"*. The
first was a statement about a missing capability. The second is a statement
about the data.

## 3. The evidence Apex actually holds

One trade, `STRATEGY_HISTORY.md` §32: ISUS, 2026-08-05, one share, both legs
confirmed, with a pre-trade quote of bid 7674 × 23, ask 7686 × 365.

**Of its two executions, only one carries a trustworthy measurement.**

| Leg | Divergence | Quote | Usable? |
|---|---|---|---|
| BUY @ 7681 | **−13.02 bps** (price improvement) | contemporaneous | **yes** |
| SELL @ 7668 | +15.62 bps (worse) | **pre-trade, stale** | no |

The sell's midpoint is the pre-trade snapshot, taken before both fills. The
price moved from 7681 to 7668 across the round trip, so the contemporaneous mid
at sell time was very probably lower, and the +15.62 bps is **most likely an
artefact of the stale midpoint rather than real slippage.** It is not offered
as evidence of anything.

**So the honest statement of the evidence is narrower than "one round trip":**

> Apex holds **one trustworthy execution measurement**, and it shows **price
> improvement** — the opposite of E2-4's stressor.

## 4. What a ruling can and cannot achieve

Recorded because the obvious framing — *"is one observation enough?"* — turns
out to be the wrong question.

**Accepting the current evidence as sufficient does NOT make E2-4 pass.** Its
oracle averages the divergence across recorded fills and gets 1.30 bps, below
the alarm. A ruling that one round trip suffices would leave the verdict
unchanged.

**And selecting a subset would not be a ruling, it would be a choice of
answer.** Recording only the buy passes the scenario on price improvement,
which is not its stressor. Recording only the sell passes it on a stale
midpoint. Engineering has taken neither and will not.

**So the only route by which E2-4 can pass on its own terms is more
executions.**

## 5. The dispositions

### Option A — Authorise a small number of instrumented probes

Run a defined number of further probe trades under **#36**'s existing
precedent: buy, confirm fill, immediately sell, minimum size. Quote capture is
now automatic, so each execution yields a contemporaneous measurement without
anyone remembering to snapshot anything.

- **What it costs.** Commission and spread on each round trip. On §32's
  evidence that is roughly £6 per probe at minimum size, plus seconds of market
  exposure per leg.
- **What it proves.** Whichever way the data falls, E2-4 answers on real
  measurements. `execution_quality` reports `consistent` only after three
  same-direction executions, so the word cannot be claimed early.
- **The honest risk.** See §6.

### Option B — Accept that the Stage-1 gate cannot pass

Record E2-4 as a standing failure, report the gate as blocked, and let Stage 1
close with a documented shortfall. §46.1 already frames a documented negative
as a valid Stage-1 outcome.

- **What it costs.** The gate does not pass. Everything else is in place.
- **What it preserves.** No capital is spent to make a test pass, and the
  register carries an honest unmet criterion rather than a manufactured one.

### Option C — An explicit, reasoned exception to §46.3

§1.4 states a registered scenario that fails *"may not be replaced,
re-parameterised, or reclassified as out of scope."* Excepting E2-4 would
require the architecture owner to say so **explicitly, in the ledger, with
reasons** — not by demotion, not by a harness change, and not by Engineering.

- **What it costs.** It weakens §1.4, which exists precisely to stop a failing
  scenario being talked away. **Engineering does not recommend it** and records
  it only because omitting an available option would misrepresent the choice.

## 6. The risk Option A carries, stated before it is taken

**Apex's one trustworthy measurement shows price improvement.** IBKR routinely
improves marketable orders, and if further probes show the same, then E2-4's
stressor — *effective consistently worse than quoted* — **may simply not occur
on this venue at this size.**

If that happens, E2-4 will fail not because Apex handles it badly but because
**the adverse condition the scenario describes does not arise.** That is a good
fact about the execution and a bad fact about the scenario, and it would need
its own ruling under §1.4, which forbids reclassifying a failed scenario.

Recorded now so it is a foreseen outcome rather than a surprise that arrives
attached to a request for another exception.

## 7. Engineering's view

**Option A, bounded to three probes**, on three grounds:

1. It is the only route by which E2-4 can pass **on its own terms**.
2. The cost is a few pounds and the instrumentation now exists, so the
   marginal work is running the trades, not building anything.
3. The measurement is worth having **independently of the gate.** The ISUS cost
   schedule still carries an interim, unmeasured spread component; three
   instrumented round trips would put a measured figure behind it, which is
   open item **#36**'s own outstanding ask.

Three is the number `execution_quality.MIN_EXECUTIONS_FOR_PATTERN` requires
before the word *consistent* may be used. It is **chosen a priori and
provisional** — no execution-quality distribution exists for Apex's venues to
derive it from.

**This is a view, not a ruling.** It involves deploying real capital, however
little, to obtain evidence for a test, and that is not Engineering's call to
make.

## 8. What this does not decide

- **Open item #57 (E2-3)** is untouched. It needs intraday cost observations
  accumulated across time buckets and is unaffected by any option here. **Even
  a successful Option A leaves the per-scenario floor unmet**, because E2-3
  still fails.
- **Effective N** at 44.36 of 80 is a coverage criterion and is not addressed
  by any option here.
- **Open item #50** is independent. Nothing here depends on it and it depends
  on nothing here.

---

## 9. Ratification

The ratifying record is a **dated entry in `MILESTONE_LEDGER.md`**, not this
document and not any vault note.

| Field                  | Entry                                                         |
| ---------------------- | ------------------------------------------------------------- |
| Name                   | Hussain                                                       |
| Role                   | Chief Technology Officer, named governance authority for AMOS |
| Decision               | UNAPPROVED                                                    |
| Conditions or comments | None stated                                                   |
| Date                   | 2026-08-07                                                    |
