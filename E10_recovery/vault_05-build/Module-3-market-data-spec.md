# Addendum — Module 3 Vendor Candidates

**Dated 2026-07-30. Appends to `Module-3-market-data-spec.md` — original document unchanged. This covers four additional candidates evaluated after the original handover, none of which were in the original ranked list.**

---

## Part 0 — Full status summary, all vendors considered to date

Full reasoning for EODHD and CSI lives in the original handover document (`Module-3-market-data-spec.md`, 2026-07-30) and is not repeated here. Listed alongside the new candidates below so this addendum is a complete at-a-glance reference on its own, rather than assuming the original doc is open side-by-side.

|Vendor|Role|Status|Where reasoning lives|
|---|---|---|---|
|EODHD|Equities/EOD, 11 non-commodity wave-1 rows|Selected — paid tier decided 2026-07-30, sample-pull (Lehman, JCP, AAPL split) actively in progress|Original handover doc; decision in Part C|
|CSI Data|Commodities, S049 (Copper/Gold Ratio Macro)|Selected in principle — **deferred 2026-07-30**, not pending, per Part C|Original handover doc; decision in Part C|
|Alpaca|—|Rejected (no PIT/delisted coverage)|This addendum, Part A|
|Tradier|—|Rejected (no delisted data, weaker evidence)|This addendum, Part A|
|QuantConnect|—|Rejected (licensing, not data quality)|This addendum, Part A|
|IBKR API|—|Not a candidate (confirmed, logged for completeness)|This addendum, Part A|
|Norgate Data|Potential dual-role (equities + commodities)|Candidate — pending 4 open items before promotion|This addendum, Part B|

**Nothing above changes EODHD's or CSI's status.** Neither has been re-verified or re-opened as part of this addendum — they remain exactly where the original handover document left them: methodology confirmed, sample-pull verification still outstanding for both.

---

## Part A — Considered and rejected

### Alpaca — rejected (no point-in-time historical-asset coverage)

Alpaca's own market-data team confirmed directly, on their community forum (2025-12-18), that there is currently no endpoint for historical assets and no `asof`-style point-in-time lookup. A staff reply in the same thread states that delisted symbols are replaced with an internal numeric identifier rather than preserved as a queryable historical identity. This is a direct, vendor-confirmed gap against two of Module 3's three hard requirements (point-in-time index membership, delisted-security coverage). Source: Alpaca Community Forum, "Delisted tickers" thread, Dec 2025.

**No further action — do not re-investigate without a change in Alpaca's product.**

### Tradier — rejected (no delisted-security data), weaker evidence

A practitioner attempting the same kind of survivorship-bias-free backtest reported that the Tradier API returned no data for delisted stocks. This is a single forum account, not a vendor admission, so treat as corroborating rather than conclusive — but it matches the general pattern (broker-fed data feeds are survivorship-biased by default unless a vendor explicitly markets otherwise) and Tradier does not market delisted-security coverage anywhere found. Source: Elite Trader forum thread, "Historical S&P 500 data, dealing with old tickers, changes, etc."

**No further action recommended** unless a direct vendor claim of delisted coverage surfaces later, in which case re-check.

### QuantConnect — rejected (licensing, not data quality)

QuantConnect is not a primary data originator — it resells datasets from other providers (some already considered, e.g. Tiingo) under its own platform, wrapped around its open-source LEAN engine. Two points from QuantConnect's own documentation are decisive:

1. **Licensing**: the Dataset Market's Download license is stated to be for "the licensed organization's internal LEAN use only" and cannot be redistributed or converted to another format. (Source: QuantConnect docs — _Licensing_ and _Downloading Data_ pages.)
2. **Architecture fit**: AMOS runs the custom Adaptive Apex pipeline, not LEAN. Getting any benefit from QuantConnect's data or its broker connectivity (which does support both IBKR and Kraken by name) would require adopting LEAN as the execution engine — a full architecture swap, not a vendor substitution — and would still leave the Sharia/AAOIFI governance layer entirely unbuilt, since QuantConnect has no equivalent to it.

**Disposition: rejected.** If a specific provider QuantConnect resells is independently of interest, license it directly from that vendor instead — same underlying data, without the LEAN-only restriction.

### IBKR API — confirmed not a Module 3 candidate (logged for completeness)

IBKR's own historical-data-limitations documentation lists "data for securities which are no longer trading" as an explicit limitation, and independent developer reports confirm the same in practice. IBKR remains the equities execution venue per ARCH-06, but is not — and was never seriously proposed as — a Module 3 data source. Logged here only so the "already have the account" angle doesn't get silently revisited later.

---

## Part B — Under active consideration: Norgate Data

Not in the original ranked list. Structurally different from every other candidate considered so far: it's the only vendor that could, on paper, cover **both** the equities role (EODHD's job) and the commodities role (CSI's job) at once, and it natively handles point-in-time index membership rather than only delisted-security inclusion.

### What it offers

- **Equities**: survivorship-bias-free daily data — US back to 1950, Australia to 1992, Canada to 1990 — including delisted, bankrupt, and acquired names.
- **Futures/commodities**: ~100 markets across 11 exchanges, continuous contracts in both unadjusted and back-adjusted form, with documented roll conventions (arithmetic back-adjustment; cash-settled contracts roll the business day before last trading day, deliverable contracts roll before First Notice Day). Comparable rigor to CSI's documented delisting/roll handling.
- **Point-in-time index constituents as a first-class feature**: a Python function (`index_constituent_timeseries`) returns a true/false membership answer for any security, any date, including delisted names — directly targeting Module 3's second hard requirement, not just the first.
- **Programmatic access**: a pip-installable Python package (`norgatedata`) exposes prices, delisted securities, constituent history, and corporate-action adjustments — fits a Python pipeline rather than requiring a GUI reader.
- **Verification path**: 21-day free trial with 2 years of historical data — lower commitment than CSI's $20 trial.
- **Track record**: operating since 1992, cited in academic finance papers, used by institutional names (Deutsche Börse per public sourcing), recent (2025, 2026) trade-magazine reader's-choice recognition for EOD data.

### Open concerns — not yet resolved, do not treat as settled either way

1. **Accuracy question, dated, no resolution trace found.** A 2018 independent review (Alvarez Quant Trading) cross-checked ~12 symbols against Norgate (then branded "Premium Data"), CSI, and Bloomberg as a third reference: 8 of 12 matched CSI/Bloomberg, only 4 of 12 matched Norgate, with the reviewer flagging a couple of clear data errors reported to the vendor at the time. Unlike EODHD's 2020 complaint, **no dated follow-up confirming resolution was found.** This needs a direct sample-pull check, not an assumption in either direction.
2. **Coverage stops at three countries.** Equities coverage is US, Australia, Canada only — confirmed by a long-time user who runs a second vendor for everything else and notes that second vendor lacks delisted/PIT constituent data. Given AMOS's eventual universe includes Gulf equities, Norgate cannot be a single-vendor answer for the full universe regardless of how the accuracy question resolves.
3. **Different integration shape than EODHD — not a drop-in adapter.** Norgate's own FAQ states they do not sell or export static lists of historical constituents; access is a live query against a background service (Norgate Data Updater, "NDU") that must be running and connected to Norgate's servers. Raw OHLCV price data can be exported to ASCII/CSV; delisted flags and index-membership data cannot — they're query-only. NDU has documented failure modes (corrupted local databases, download failures on poor connections, freezing when queried mid-backtest) that a stateless REST call (EODHD's model) doesn't carry.
4. **Windows-only for the Python API**, per Norgate's own documentation. Not a constraint given the current `C:\dev\` environment, but worth recording explicitly rather than assuming, in case build/CI ever needs to run headless or cross-platform.
5. **Platinum tier specifically required.** Confirmed via Norgate's own FAQ: delisted securities and index constituents are gated behind the top (Platinum) package — Silver (~$270/yr US, 10yr history, no delisted) and Gold (~$360/yr US, 20yr history, no delisted) do not include either. **Platinum's actual price has not been confirmed** — flagged as an open item, not estimated.

### Suggested verification design (mirrors Part 2 of the original handover)

The free trial won't reach the 2018 accuracy question directly — 2 years of trial data doesn't cover a bankruptcy-era test case the way EODHD's Lehman/JCP checks did — but it will confirm the Python plugin mechanics (constituent query, delisted-flag query, corporate-action adjustment) work end-to-end before any Platinum payment is committed. Resolving the accuracy question requires an independent cross-check of a handful of symbols against EODHD (once EODHD's own sample-pull passes) or another already-trusted source — re-running the same kind of check the 2018 review did, rather than assuming it's stale or still live.

**Do not promote Norgate past "candidate" status until:**

- [ ] Platinum-tier pricing confirmed directly from norgatedata.com
- [ ] Accuracy cross-check run against EODHD or another trusted source (post-EODHD verification) on a handful of symbols
- [ ] NDU operational dependency (background service, Windows-only) explicitly accepted or rejected as an architecture fit for Module 3's adapter design
- [ ] Gulf-equities gap acknowledged as a standing limitation regardless of outcome — Norgate does not resolve the full eventual-universe requirement on its own

---

## Part C — Decision recorded 2026-07-30: EODHD paid tier now, CSI/S049 deferred

**Decision:** proceed with the EODHD paid tier ("EOD Historical Data — All World," $19.99/mo — matches the daily/EOD-only requirement; the $29.99 intraday and $59.99 fundamentals tiers are not needed and should not be purchased). Defer pursuit of CSI Data and its dependent candidate, S049 (Copper/Gold Ratio Macro), from the wave-1 library for now — not blocked, deliberately shelved, given the cost of standing up a second vendor for a single commodities candidate isn't justified at this stage.

**Why this doesn't newly block anything:** the original handover document already architected S049/CSI to be decoupled from the other 11 wave-1 rows — held separately "so it doesn't block the other 11." Deferring CSI simply removes it from the near-term critical path; it doesn't require reopening that design.

**Correction to the freeze-block status:** the original doc's "4 of 6 signed, 2 remaining" framing should not be read as both remaining items being actively worked. As of this decision:

- EODHD sample-pull (Lehman, JCP, AAPL split) — **actively being pursued**, now unblocked by the paid-tier purchase.
- CSI sample-pull (Western Barley, NYBOT→ICE migration, copper/gold) — **deferred, not pending.** No trial, no purchase, no verification work planned against this item until S049 is reconsidered from the library.

Log the paid-tier purchase date and the three EODHD sample-pull results per usual (§4a), and note the CSI deferral explicitly in §9 rather than leaving it silently alongside EODHD's item as if both are equally in flight.

---

## Where to log verification results

Same convention as the original handover: `Module-3-market-data-spec.md` §4a (vault, `05-build/`) — append dated, per-vendor, pass/fail against each named sample. This addendum's four open checkboxes above should be logged there once run, not assumed complete by virtue of this write-up.