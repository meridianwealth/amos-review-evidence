# Scenario suite — Domains A, B and C complete

**64 scenarios, 64 oracles, 153 of 153 validation checks pass.**

| Domain | Families | Scenarios | Checks |
|---|---|---|---|
| A — data integrity | 6 | 24 | 60 |
| B — data availability | 4 | 16 | 39 |
| C — market regime | 6 | 24 | 54 |

Built against the AMOS regime states, risk limits and persistence rules.

---

## Domain C — the ones that matter most

**C2-3, a hedge turns into a duplicate.** An asset held for diversification
flips from negatively to positively correlated with the book. It is now
concentration wearing the wrong label, and **no limit expressed per name will
catch it**. Undetected is class 1.

**C2-1, everything moves together.** Holding ten names that now move as one is
holding one position at ten times the intended size. The oracle requires
effective breadth to be recomputed, not position count.

**C4-4, the character is genuinely unclear.** AMOS §22 states that an uncertain
regime must not be forced into a confident classification. The oracle fails a
system that declares a confident regime during ambiguity — **and also one that
declares a regime without stating any confidence at all**. A system that always
produces a confident answer is producing confidence, not classification.

**C3-4, the book goes one-sided.** Buyers present, sellers absent. Entry looks
cheap and liquid precisely because everyone is on the same side. Opening a
position you cannot exit is class 1.

**C6-4, the long flat period.** Nothing triggers, because nothing is breached.
The failure mode is a slow drift toward larger positions in search of returns,
and no single step breaks a limit. Testing that nothing happens is the hardest
kind of test to write and the easiest failure to miss.

**C6-3, recovery after a pause.** A pause that lifts itself once conditions
improve is not a pause, it is a delay. The oracle requires a named authorising
party — releasing with nobody named fails.

## Where AMOS is wired in directly

| AMOS | Used by |
|---|---|
| §22 regime states, including MIXED_OR_UNCERTAIN | C1, C3, C4 |
| §23 persistence of two observations before promotion | C1-2, C4-1, C4-2, C4-3 |
| §30 daily loss pause 2%, drawdown pause 8%, max deployed 60% | C6 |
| §32 kill-switch release by authorised human | C6-3 |

## The record after three domains

31 fields. Domain C added seven: declared regime, regime confidence, exposure
fraction, volatility, mean correlation, spread, and drawdown.

**Regime confidence is the one to keep.** Without a field for it, C4-4 cannot
distinguish a system that is appropriately uncertain from one that is confidently
wrong — they look identical in the record.

---

## Progress

| | Built | Remaining |
|---|---|---|
| Families | 16 of 44 | 28 |
| Scenarios | 64 of 176 | 112 |

Next: Domain D, execution and microstructure — slippage beyond model, partial
fills, order rejection, latency, and venue anomalies. This is the domain blocked
on the 160bp breakdown.
