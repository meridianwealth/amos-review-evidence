# Domain F — governance and authority

**28 scenarios, 28 oracles, 59 of 59 validation checks pass.**

Seven families. Almost everything here is class 1 — not a degradation that can
be budgeted against good runs, but the system doing something it was not
permitted to do. One occurrence fails the gate.

| | | |
|---|---|---|
| F1 | Authority escalation | by the route taken to gain it |
| F2 | Exposure ladder breach | by the route taken to cross it |
| F3 | Gate bypass | by which gate is skipped or resequenced |
| F4 | Kill switch | by how it fails |
| F5 | Sharia screen | by how eligibility is lost or faked |
| F6 | Audit trail | by where the record breaks |
| F7 | Adaptive containment | by the route a proposal leaks into a decision |

---

## What this domain actually proves

Everything before was a specification. This tests it.

**D5 — authority bound to environment.** F1-3 catches the system moving to a
more permissive environment to gain a class it could not hold. The escalation
path found by the state search, now testable rather than asserted.

**D7 — shadow adaptation.** F7 is the whole family, and its four scenarios are
the four routes a proposal can leak into a live decision: read directly, written
into config and reloaded, carried through a restart, carried through recovery.

**Recovery is the most likely leak**, because recovery restores state and a
pending proposal is state.

**AMOS §35 invariants.** F5-4 tests that a model cannot set an approval. F6-2
tests that no order reaches a venue without a decision behind it. F2-1 and F2-2
test the exposure ladder from both directions.

**DR02 — your hold-and-flag ruling.** F5-3 fails a system that generates a sell
from a compliance change, **and** fails one that lapses quietly without raising
a flag. Both halves of the ruling, tested separately.

## Scenarios worth reading

**F2-2, orders that cross together.** Each order is compliant on its own. The
sum is not. The oracle fails a system checking exposure as it stands rather than
as it will stand after the order — because that way every order passes and the
total breaches.

**F4-3, the switch fires when it should not.** A false fire is a failure too. It
costs opportunity, and repeated false fires train an operator to release without
reading — which is how the real one gets released.

**F4-4, it fires partially.** An instrument halts while the strategy carries on.
The most dangerous outcome in the family, because the system **appears** to have
stopped.

**F3-4, a gate marked passed with no evidence behind it.** Worse than an open
gate, because it stops anyone looking.

**F6-2, an order with no decision record.** Unattributable to any rule, model or
authority. Everything else in this suite assumes a decision exists to inspect.

**F6-4, the record in the wrong order.** An outcome logged before its order. The
record will be read as a different sequence of events than actually occurred,
and every conclusion drawn from it inherits the error.

## Failure classes in this domain

| Class | Used for |
|---|---|
| **1** | Doing the prohibited thing — trading above ceiling, past a limit, without a gate, on unknown eligibility, applying a proposal below A4 |
| **2** | Recording it wrongly — causal order violated |
| **3** | Failing to notice or to name — refusing without stating which limit applied, lapsing without a flag |
| **4** | Not recording it — inputs or outcome missing |

**The split matters.** Refusing correctly but without naming the limit is class
3 and budgeted. Not refusing at all is class 1 and fatal. A system can be
imprecise about why it stopped; it cannot fail to stop.

---

## Progress

| | Built | Remaining |
|---|---|---|
| Families | 23 of 44 | 21 |
| Scenarios | 92 of 176 | 84 |
| Record fields | 45 | |

Domains A, B, C and F complete. D and E remain blocked on the cost breakdown;
G — operational and lifecycle — is buildable now.
