# ARCH-06 — Fix 2: Canonical Cost Registry (closes R-002) — v1

**Closes:** R-002 (Cost model contradiction, Critical) and the P0 debt item
"cost-source inconsistency".
**Satisfies:** §29 "One active cost source"; §48 "Replace fragmented cost
configuration with one governed source"; §39 conformance criterion
"cost-source consistency"; §15 critical check "cost-source consistency".
**Unblocks:** Domains D and E of the Stage-1 scenario register (32 scenarios),
which cannot be registered under Fix 1 §3 while expected behaviour under
contradicting cost sources is undefined.

---

## 1. Why this is not housekeeping

Cost error propagates into net edge with amplification factor **cost / net**:

| Case | Gross | Cost | Net | Amplification |
|---|---|---|---|---|
| US large-cap, low turnover | 20bp | 6bp | 14bp | 0.43× |
| Crypto dip-buy, Kraken maker | 100bp | 50bp | 50bp | 1.00× |
| US large-cap, high turnover | 10bp | 8bp | 2bp | 4.00× |
| UK main-market incl. stamp duty | 60bp | 56bp | 4bp | **14.00×** |

A 20% cost underestimate raises the trade count needed for significance in the
high-turnover case from ~400,000 to ~1,000,000, and drives UK main-market net
edge **negative**.

**Consequence for the registry's accuracy requirement:** there is no single
target. Required cost precision is a function of the margin being tested, and
must be stated per hypothesis:

> Required relative cost accuracy ≤ (tolerable relative net-edge error) × (net / cost)

A hypothesis whose amplification exceeds ~5× should be treated as untestable
until either the cost model is validated against realised fills or the
hypothesis is re-specified at lower turnover.

---

## 2. Ownership and placement

**§2.1 — COMP-002 (Canonical Registry) owns the cost registry.** §31 assigns
COMP-002 "definitions, policies and parameters". The cost model is a governed
parameter set and belongs there.

**§2.2 — COMP-006 (Decision Kernel) consumes it and does not own it.** COMP-006
currently owns "costs" per §31. That is the defect: the component whose EMV
output depends on cost also owns the cost definition, so cost cannot be
independently verified against it. §6 requires recommendation, decision and
verification to remain separate; the same separation applies to a parameter and
its consumer.

**§2.3 — Amendment to §31.** Strike "costs" from COMP-006's ownership line. Add
"cost model registry" to COMP-002's. COMP-006 retains cost *consumption* and
EMV computation.

**§2.4 — No component may hold a cost constant.** Every cost figure used
anywhere in the system resolves through the single interface in §4. Literal cost
values in code, configuration, notebooks or fixtures are non-conformant,
including in tests.

---

## 3. Cost object schema

One canonical object, `cost_model`, carrying §15's standard envelope (stable ID,
type, version, event time, available time, recorded time, owner, source,
provenance, confidence, uncertainty, policy version, status, hash) plus:

### 3.1 Identity
| Field | Content |
|---|---|
| `instrument_id` | Canonical instrument identifier |
| `venue_id` | Execution venue |
| `account_class` | Fee tier / account type the schedule applies to |
| `base_currency` | Account currency (GBP) |

### 3.2 Cost components (long-only, spot-only, no leverage, no shorting)
| Component | Notes |
|---|---|
| `commission` | Maker/taker distinguished; tier-dependent |
| `spread_cost` | Half-spread at entry and exit; size-conditional |
| `slippage` | Distribution, not point estimate (§3.4) |
| `market_impact` | Function of order size relative to available liquidity |
| `transaction_tax` | UK stamp duty 0.5% on UK main-market equities; PTM levy; other jurisdictional levies |
| `fx_conversion` | **GBP base trading USD instruments — non-zero and routinely omitted** |
| `custody_platform` | Periodic fees amortised to the position |
| `purification` | See §7 — requires a Sharia ruling before it can be populated |

**§3.3 — Components that do not apply are absent, not zero.** Borrow cost and
financing cost have no field. A zero-valued field invites a later leverage or
shorting path to populate it without passing a gate; an absent field forces a
schema change, which forces a review.

**§3.4 — Cost is a distribution, not a scalar.** `slippage`, `spread_cost` and
`market_impact` return (point estimate, dispersion, distribution family). §21's
EMV subtracts execution cost and §46's precision gate depends on it; a point
estimate systematically understates tail cost and therefore overstates EMV.

---

## 4. The cost function contract

Exactly one interface. Everything calls it.

```
resolve_cost(
    instrument_id,
    venue_id,
    account_class,
    side,                  # long-only: BUY | SELL_TO_CLOSE
    size,
    as_of_timestamp        # MANDATORY — see §5
) -> CostEstimate
```

`CostEstimate` returns the itemised components of §3.2, a total, the dispersion
on the total, the `cost_model` object version used, and the `as_of` resolution
that produced it. Every field is required; a partial result is an error, not a
degraded return.

**§4.1 — Failure mode is explicit, never a default.** If no schedule exists for
the (instrument, venue, timestamp) tuple, `resolve_cost` raises. It does not
fall back to a house default, a nearest-neighbour instrument, or the most recent
schedule. A silent default is precisely the contradiction R-002 describes,
relocated one level down.

---

## 5. Point-in-time correctness (bitemporal)

**Fee schedules change. Resolving a 2015 backtest decision against a 2026 fee
tier is a look-ahead error**, and §18 already requires point-in-time correctness
of every input.

**§5.1** Every `cost_model` version carries `effective_from` / `effective_to`
(when the schedule applied in the world) and `recorded_at` (when Meridian
learned of it).

**§5.2** `resolve_cost` resolves against the version whose effective window
contains `as_of_timestamp` **and** whose `recorded_at` precedes the decision
timestamp. A schedule learned after the decision was made is not available to
that decision even if its effective window covers it.

**§5.3** Absence of a schedule covering a historical window is a **stated gap**,
recorded and reported with the backtest. It is not filled by interpolation.

**§5.4** Backtests spanning a schedule change use each schedule over its own
window. A single blended figure across the span is non-conformant.

---

## 6. Replacing the fixed cost gate

The contradiction your schema teardown identified — a fixed cost gate against
instrument-specific cost modelling — resolves in one direction only.

**§6.1** The fixed cost gate is **removed**. It is a scalar approximation of a
function and cannot be made consistent with per-instrument modelling.

**§6.2** It is replaced by a net-of-cost criterion:

> A hypothesis passes the economics gate when its expected gross edge, less the
> registry-resolved cost distribution at the intended size and venue, retains a
> net edge exceeding the pre-registered threshold at the pre-registered
> confidence level.

**§6.3** The gate additionally records the amplification factor (§1). Where it
exceeds 5×, the hypothesis is flagged **cost-dominated** and its net-edge claim
carries that flag through to every downstream report.

---

## 7. Open question for the Sharia authority — not resolvable here

Under AAOIFI screening, a permissible equity may carry incidental impermissible
income requiring **purification** — a proportion of returns donated rather than
retained. If purification applies, it is a **cost** that reduces net edge, and
omitting it overstates every net-edge figure the system produces.

§3.2 reserves a `purification` field. It cannot be populated without a ruling.

§14 places final Sharia interpretation outside AI authority, so this is
escalated, not answered:

> **Question for the Sharia Authority:** does the approved methodology require
> purification of incidental impermissible income on screened long-only spot
> equity positions, and if so, on what basis is the purification rate computed
> and at what frequency?

Until answered, every net-edge figure carries a stated exclusion: *purification
cost not modelled*. This is a gap disclosure, not a zero.

---

## 8. Conformance tests (§39 "cost-source consistency")

The registry closes the contradiction by construction. These tests prove no
second source survived.

| # | Test | Passes when |
|---|---|---|
| T1 | Static scan for cost literals across source, config, fixtures, notebooks | No numeric cost constant exists outside the registry |
| T2 | Single-resolver test — instrument the codebase and assert every cost value originates from `resolve_cost` | Zero cost values with any other provenance |
| T3 | Determinism — identical arguments return identical results | Byte-identical across repeated calls and across processes |
| T4 | Bitemporal correctness — resolve a historical decision, assert the schedule used has `recorded_at` before the decision timestamp | No future-recorded schedule is ever selected |
| T5 | Missing-schedule behaviour — request a tuple with no covering version | Raises; no default returned |
| T6 | Schedule-change spanning — backtest across a known fee change | Each window uses its own schedule; no blend |
| T7 | Absent-component integrity | No borrow or financing field exists in any returned object |
| T8 | Amplification reporting | Every economics-gate result carries its cost/net amplification factor |

T1 and T2 are the tests that actually close R-002. The rest prevent it
reappearing in a different form.

---

## 9. Mapping to the existing six-table schema

| Existing table | Disposition |
|---|---|
| `cost_model` | **Becomes the canonical registry.** Requires: bitemporal columns (§5.1), distribution fields replacing scalars (§3.4), venue and account-class keys (§3.1), removal of any fixed-gate column (§6.1) |
| `strategy` | Loses any embedded cost assumption; references `cost_model` version instead |
| `test_run` | Records the `cost_model` version resolved, not the cost values, so a run is reproducible when schedules change |
| `live_metric` | Carries realised cost alongside modelled cost — the input to §10 |
| `forensic_event` | Records every `resolve_cost` failure under §4.1 |
| `llm_score` | Unaffected |

---

## 10. What closing R-002 does not achieve

**The registry makes cost *consistent*. It does not make cost *correct*.** One
source returning a wrong number everywhere is a cleaner failure than two sources
disagreeing, and a more dangerous one, because the disagreement was itself a
signal that something was wrong.

Correctness requires realised fills to compare against — which arrive at paper
and micro-live, i.e. Stage 1 and Stage 2. Until then every cost figure is a
model, and §46's evidence-mode qualification applies to it.

**Therefore:** Stage 1 shall report modelled-versus-realised cost divergence per
instrument as soon as paper fills exist, and the registry version shall be
revised on evidence rather than on schedule. A registry that is never revised
after paper trading has not been validated — it has only been left alone.
