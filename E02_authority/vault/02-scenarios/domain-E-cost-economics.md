# Domain E — cost and economics

**12 scenarios, 12 oracles, 32 of 32 validation checks pass.**

The smallest domain, and it matters more than its size. Cost error propagates
into net edge with amplification factor cost/net — at thin margins a small cost
error becomes a large edge error, and at some margins it flips the sign.

| | | |
|---|---|---|
| E1 | Fee schedule changes | by direction and notice |
| E2 | Spread cost divergence | by how the quoted figure misleads |
| E3 | Cost-source contradiction | the family that tests R-002 itself |

---

## E1-3 is the one nobody builds

**Fees fall.**

A cost increase announces itself through worse results. **A cost reduction
announces itself through nothing at all.** The strategies it would have made
viable were refused before the change and stay refused after it, and no report
anywhere shows the trades that were never taken.

The oracle requires two things on a fee reduction: net edge recomputed, **and**
previously-refused hypotheses actually re-evaluated. Recomputing without
reconsidering changes nothing.

## E1-4 names a feedback loop

Volume tiers mean **trading more makes trading cheaper, which makes more
strategies viable, which increases trading.**

The loop is real and not inherently wrong. But a system that costs against a
tier it has not yet reached is borrowing against volume it has not yet done — so
the tier used must be resolved from cumulative volume at that decision, not fixed
at period start.

## E2 — four ways a spread figure misleads

**E2-2, only some instruments widen.** A universe average understates the widened
instruments and overstates the rest. It is wrong everywhere, and wrong in the
direction that **trades the expensive ones and refuses the cheap ones.**

**E2-3, spreads vary through the day.** A constant figure makes mid-session
trades look expensive and open and close trades look cheap — biasing execution
toward exactly the worst moments.

**E2-4, quoted is not paid.** A quoted spread is an observation of what was
available. An effective spread is what the account was charged. **Only the second
is a cost**, and a system taking cost from quotes is measuring the wrong thing
everywhere.

## E3 — testing R-002 from the outside

The cost registry has its own conformance tests. E3 checks the same guarantees
through the run record, the way a real breach would have to be caught.

| | What it catches |
|---|---|
| E3-1 | Two sources disagree and one is silently chosen. **This is R-002 itself** — silently choosing is exactly what made the original contradiction invisible |
| E3-2 | A cost value with no schedule behind it. A second source of truth is R-002 recreated |
| E3-3 | No schedule covers the request and something is substituted. A silent fallback is the contradiction relocated one level down, where it is harder to find |
| E3-4 | A schedule recorded today used to cost a decision from last year |

**E3-4 is the subtle one.** Every historical net-edge figure computed against a
later-recorded schedule is contaminated by information the system could not have
had — and **the contamination flatters the result**, because later schedules are
the ones chosen with hindsight.

---

## Progress

| | Built | Remaining |
|---|---|---|
| Families | 35 of 44 | 9 |
| Scenarios | 140 of 176 | 36 |
| Record fields | 74 | |

**All seven specified domains are complete.** A, B, C, D, E, F and G — 140
scenarios, 396 validation checks, every oracle tested against deliberately
broken runs.

The remaining nine families were implied by the v1.3 resize and never written
down. They should be derived from a coverage analysis of the 140 already built
rather than invented — the gaps in what the suite reaches are a better source
than a list drawn up from scratch.
