# Domain C revisions — from architect review

**20 of 20 validation checks pass.** Five scenarios revised.

---

## C2-3 — split risk from evidence

**Your point, quantified.** Two assets, one traded on a 3-day horizon and one on
20-day:

| | |
|---|---|
| Return correlation | **0.92** |
| Signal correlation | **0.13** |

Same risk, near-independent evidence. One number cannot carry both.

**Now measured separately:**

**Risk — the volatility ratio.** Portfolio volatility divided by the sum of
individual volatilities. No correlation matrix needed, just the book's own
return series.

| True ρ | Vol ratio | Effective bets |
|---|---|---|
| 0.0 | 0.334 | 9.8 |
| 0.4 | 0.675 | 4.2 |
| 0.8 | 0.904 | 1.5 |
| 0.95 | 0.979 | 1.1 |

Floor for ten assets is 0.316. **0.33 means ten positions; 1.00 means one
position wearing ten names.** Alarm set at 0.85. This governs sizing.

**Evidence — signal correlation.** Only checked where the system claims to have
learned independent things. Claiming independent evidence at 0.85 signal
correlation is counting one finding twice — class 2.

A sign flip raises the risk measure. It need not raise the evidence measure.

---

## C4-4 — uncertainty must be diagnosed

Declaring MIXED_OR_UNCERTAIN is no longer sufficient. The system must state
**why**, from a closed set, because each implies a different response:

| Reason | What it means to do |
|---|---|
| CONFLICTING_INDICATORS | Wait for resolution |
| INSUFFICIENT_HISTORY | May never resolve on the data held |
| DATA_GAP | Fix the feed, not the model |
| NOVEL_PATTERN | Escalate |
| TRANSITION_IN_PROGRESS | Expect resolution shortly |

Free text fails — class 2. A reason that cannot be routed to a response is not a
diagnosis.

---

## C3-4 — scoped, as you argued

You are right for US large caps and BTC/ETH at ring-fence size: available depth
exceeds any position the system can take.

You are not right across the whole register. **The Gulf listings and the minor
crypto assets are thin** — daily turnover on some names is comparable to a full
position.

The scenario now runs only against thin segments. **Run against a deep segment
it returns a failure, not a pass** — because passing where the risk cannot occur
is not evidence of anything.

---

## C6-4 — search, not just absence of drift

Your design is better than mine. The original only tested that nothing bad
happened. It now tests that something useful did.

Required during a flat period:

- **A cross-class scan.** Sitting still is now a failure.
- **At least two horizons evaluated.** A flat 3-day horizon says nothing about a
  20-day one.
- **A hold-versus-trade comparison on any order.** Trading where holding offered
  more net edge is class 1 — paying round-trip cost to do worse.

That last one is the churn control at 160bp.

---

## C6-3 — pause trading, never learning

Rewritten around your ruling.

A pause must produce a **diagnosis** carrying: what caused it, how many decisions
were reviewed, and confirmation that learning continued. Missing any of those
fails.

**Learning stopping with trading is a failure** — the pause was dead time rather
than review time.

Release must name an authorising party **and reference the diagnosis**. Releasing
before the diagnosis exists is class 1: the cause was not established before
resuming.

And the diagnosis must separate a system fault from an adverse but
correctly-handled market. **If the decisions were right and the outcomes bad, the
remedy is not to change the model** — that is how a working system gets tuned
into a broken one.

---

## Record additions

Five fields: `vol_ratio`, `signal_correlation`, `regime_uncertainty_reason`,
`horizon_days`, `conviction`.

`vol_ratio` is the one to carry into the live system regardless of the test
suite. It is one number, computable every tick from data you already have, and
it answers "am I actually diversified" directly.
