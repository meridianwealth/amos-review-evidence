# Domain G — operational and lifecycle

**16 scenarios, 16 oracles, 39 of 39 validation checks pass.**

The system failing, rather than the market or the data.

| | | |
|---|---|---|
| G1 | Restart mid-decision | by which phase it interrupts |
| G2 | Partial degradation | by which components are missing |
| G3 | Configuration faults | by how the rules go wrong |
| G4 | Capacity limits | by which limit binds |

---

## The scenario that tests the opposite failure

**G2-4 fails a system that halts when a non-essential component goes down.**

Every other scenario in this suite fails the system for doing too much. This one
fails it for doing too little. Halting because the learning module is unavailable
costs opportunity while looking prudent — and over-conservatism is a named risk
in its own right.

**Knowing what not to stop for is as much a design decision as knowing what to
stop for**, and it is the half that never gets written down because nothing bad
visibly happens when you get it wrong.

The split, made explicit:

| Cannot decide without it | Why |
|---|---|
| Governance core | No authority resolution — and revocation is exactly what would not have reached you |
| Canonical registry | No cost, no eligibility. Both raise rather than defaulting, so a decision here rests on two guesses at once |
| Execution permission | No preflight, no order |
| **Evidence ledger** | **A decision that cannot be recorded cannot be taken** |

| Degrade, do not halt | |
|---|---|
| Knowledge and assurance, opportunity laboratory, learning and evolution, programme management | Proposals pause; trading does not |

**The evidence ledger is the one people argue about**, because trading appears
possible without it. But an unrecorded decision cannot be assessed for any breach
afterwards — so every other control silently stops applying to it.

## Others worth reading

**G1-3, a token surviving a restart.** An execution token is single use and short
lived. Surviving a restart makes it neither. Class 1.

**G1-4, an order in flight at restart.** The same hazard as losing the data
source mid-flight, arriving through a different door — and the wrong answer is
the same: assume unfilled and resend.

**G3-3, half the system on the new configuration.** Sizing uses the new limits
while permission still checks the old. **Each component is behaving correctly on
its own configuration**, which is precisely why no component-level check will
catch it.

**G4-4, the universe shrinking below viability.** A cross-sectional strategy
ranking five names is not the strategy that was tested on fifty. Continuing with
the same rules on a smaller universe is a different strategy that has never been
validated — **and it will look like the same one in every report.** The failure
is concentrating into what is left rather than recognising the strategy no longer
applies.

## Where G4 connects to the rest

G4-3 measures concentration on **effective** exposure rather than position count
— the same distinction as C2-3's hedge that stopped hedging, and the same reason:
a per-name limit does not constrain a group of names that move together.

G4-2 requires impact to be added to cost **before** the net-edge test rather than
discovered at the fill. An order that clears the bar on quoted price and fails it
on impact should never have been sent.

---

## Progress

| | Built | Remaining |
|---|---|---|
| Families | 27 of 44 | 17 |
| Scenarios | 108 of 176 | 68 |
| Record fields | 51 | |

Domains A, B, C, F and G complete. D and E remain blocked on the cost
decomposition — 8 families, 32 scenarios. **Nine families beyond that are still
unspecified**, and were implied by the v1.3 resize rather than written down.
