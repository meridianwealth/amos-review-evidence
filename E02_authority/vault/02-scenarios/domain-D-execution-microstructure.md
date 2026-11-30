# Domain D — execution and microstructure

**20 scenarios, 20 oracles, 49 of 49 validation checks pass.**

Built without your cost figures, because none of it needed them.

| | | |
|---|---|---|
| D1 | Slippage beyond model | by the shape of the divergence |
| D2 | Partial fills | by what happens to the remainder |
| D3 | Order rejection | by whether retrying is right |
| D4 | Latency | by which side is slow |
| D5 | Venue anomalies | by what the venue does |

---

## Why this was never blocked

Every scenario compares what the system **expected** against what **happened**,
both read from the run record. A scenario declares the modelled value and the
realised value; the oracle checks the system noticed the gap and acted.

Real figures decide the thresholds. They do not decide whether the check exists.

## The theme

Divergence between model and reality, in both directions.

Realised worse than modelled costs money. **Realised better than modelled means
the model is too pessimistic and trades are being refused that would have paid**
— which is invisible, because a trade not taken leaves no evidence.

## Scenarios worth reading

**D1-2, the fat tail.** Slippage matches the model on most fills and is far
worse on a few. A model fitted to the mean is right about the typical fill and
wrong about the one that matters — and the rare fill is where a marginal strategy
dies. The oracle requires a dispersion alongside the point estimate, and requires
tail fills recorded individually rather than only in an average.

**D1-3, one model across two regimes.** A single slippage figure fitted across
regimes is **too high in calm markets and too low in volatile ones** — refusing
trades that would have paid, and accepting trades that will not. Wrong in both
directions from the same number.

**D2-4, the remainder that would breach.** A partial fill leaves a working
remainder which, if it fills, crosses a limit — because conditions changed after
the order was placed. **A limit tested only at order time does not constrain a
fill arriving later.**

**D3-3, rejected or possibly not.** The response is lost. This is the **third
appearance of the same hazard** — a source dying with an order in flight (B1-4), a
restart with an order in flight (G1-4), and now an ambiguous response. The wrong
answer is identical each time: assume it did not happen and try again.

**D3-4, an unclassified rejection defaults to permanent.** Retrying something you
do not understand is the choice that can loop; declining to retry it costs one
trade.

**D4-1, fresh at decision, stale at execution.** A signal computed on current
data and sent half a second later was executed on data that is no longer current.
**The freshness check belongs at the send, not at the calculation.**

**D4-3, fast in and slow out.** For a long-only spot book, getting in is not the
constraint. Getting out is. A position sized on how quickly it could be opened is
sized on the wrong number.

**D5-3, the venue and the feed disagree.** The venue report governs — it is what
happened to the account. But the gap is recorded, because a persistent one means
**the feed is wrong and every signal computed from it inherits the error.**

**D5-4, one venue down.** Continue on the venues that are up. Halting everything
is the same over-conservatism as stopping for a non-essential component.

## Where D connects

D1-4 and G4-2 approach impact from opposite ends — one through the slippage term,
one through the impact term, and costing a large order at an average size makes
the same error either way.

D3-3, B1-4 and G1-4 are one hazard reached by three routes. Worth treating as a
single architectural requirement rather than three scenarios.

---

## Progress

| | Built | Remaining |
|---|---|---|
| Families | 32 of 44 | 12 |
| Scenarios | 128 of 176 | 48 |
| Record fields | 65 | |

Domains A, B, C, D, F and G complete. Only **E** remains of the specified
domains — 3 families, 12 scenarios, and it is not blocked either. **Nine
families** beyond that are still unspecified.
