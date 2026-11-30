# R02 — Market-information coverage (D01–D20)

Observed 2026-11-30, 16:34–17:08 UTC, on the production machine. All checks were read-only.
- No orders were placed and nothing was written to live stores.
- Live calls made: public Kraken calls, and four read-only EODHD calls (user, earnings calendar, economic events, sentiments).
- Kraken's private read-only `TradeVolume` was called earlier the same day, at 16:04:32Z, for report R01; D06 cites it.
- Stores such as the caches and the refusal log are written continuously, so counts are as read in this window.

**Grades**
- **VERIFIED NOW**: checked live in the window above.
- **RECORDED**: read from the system's own dated record.
- **PARTIAL**: some of the requirement is covered; the item says what is and is not.
- **NOT VERIFIED**: could not be established.
- **GAP**: no mechanism exists. An absence is only claimed after a capability-inventory check plus a code and data search.

**Three levels are kept apart for every item**
1. The code exists.
2. It is running.
3. A decision path consumes it.

**Release note that applies throughout.** The standing loops run release `r20261118-9af1181` (commit 9af1181e, 2026-11-18). Mechanisms built after that commit exist in the repository but are **not running**. This applies to the point-in-time companion, the first-print leg and the PIT breadth feed.

## Summary

| ID | Requirement | Pri | Grade | One-line state |
|---|---|---|---|---|
| D01 | Executable bid/ask | P0 | PARTIAL | Crypto top of book is executable and measured daily for BTC, ETH and SOL only. US and LSE equity quotes are **delayed**. FX was real-time when last sampled (2026-10-20). **No valid sample exists for spot gold or HKEX**: the sampler asked for the wrong contracts. No live consumer is running. |
| D02 | Completed bars | P0 | PARTIAL | 15m, 1h and 1d bars are cached for every class except gold (no 1h). The incomplete newest bar is excluded where the rule applies, but **1,508 of 1,577 resampled 4h/8h cells skip it** (length mismatch). Gold 15m stops in 2023. |
| D03 | Volume and liquidity | P0 | PARTIAL | Daily volume is used for capacity. Intraday caches hold no volume. **Defect:** crypto dollar volume is multiplied by price a second time in two code paths. |
| D04 | History per mechanism | P0 | PARTIAL | A history floor (504 bars), a variant cap, a depth check and per-family field checks refuse cells; about 349k cells are currently parked by the three main checks. There is no per-family lookback check. |
| D05 | Identifiers, contracts, currencies | P0 | PARTIAL / GAP | **No instrument master** (no ISIN, conid or declared currency per instrument). Currency is inferred from the ticker suffix outside a ~40-entry table. Only 3 IBKR conids are declared. |
| D06 | Fee schedules and tiers | P0 | PARTIAL | 61 dated schedule versions. Kraken BTC is measured and matches the venue today. ISUS commission is measured (buy side only). Every other equity, FX and gold schedule is interim/unmeasured, and IBKR measurements are 41+ days old. No maker schedule is registered. |
| D07 | Calendars, sessions, interruptions | P0 | PARTIAL | A hand-built calendar with known holes (Good Friday and Easter; HKEX public holidays). **In the running release, six exchanges have no calendar**, KRX included. **No halt feed.** The crypto maintenance guard exists in code but nothing runs it. |
| D08 | Corporate actions | P0 | PARTIAL | Splits: 826 cached files, last fetched 2026-10-13. **No dividend store**; dividends enter only through the vendor's adjusted close. Delisting handling is not running. Which field a non-US daily file means awaits a ruling (CL-984). |
| D09 | Point-in-time universe | P0 | **GAP (running)** | The equity universe enters from today's certified-index snapshot (survivors only). The PIT companion is built but not in the running release. The departures mechanism has no caller. |
| D10 | Independent verification | P0 | **GAP** (equity/FX) / PARTIAL (crypto) | Only EODHD for equity and FX. Crypto has a daily last-price identity check against Kraken. No bar-by-bar reconciliation. |
| D11 | FX rates and conversion costs | P0 | PARTIAL | Conversion is charged on every cross-currency buy whose listing currency is declared (all registered schedules). The rate source for sizing has no producer. **There is no dated GBP translation for P&L.** |
| D12 | Depth and execution realism | P0* | PARTIAL / **GAP** for paper fills | Kraken depth and walk cost are measured daily for 3 coins. **Paper fills never use depth.** There is no equity or FX depth. |
| D13 | Event / publication / receipt times | P0 | PARTIAL | Event and receipt time are stored. **Publication time is not stored for any value.** Publication lag was measured on 2026-11-11 for two broker sources (IBKR EURUSD 1m: p50 11.0 s; Kraken XBTUSD 1m: p50 1.8 s), plus one EODHD intraday probe. |
| D14 | Macro / economic events | P1 | PARTIAL / GAP | FRED VIX/VXV/term spread are fetched daily (shadow regime). No economic calendar is fetched, although EODHD serves one. |
| D15 | Breadth and cross-asset | P1 | RECORDED (shadow) | Cross-asset and per-asset regimes run daily. NYSE-style breadth over the S&P 500 roster is refreshed every few days. Nothing on the trading path reads them. |
| D16 | Fundamentals and earnings | P1 | PARTIAL / GAP | US fundamentals snapshot from 2026-09-18 for 60 symbols, measure-only. No earnings calendar is fetched, although the endpoint answers. |
| D17 | News and sentiment | P2 | GAP | None. EODHD's sentiment endpoint answers. |
| D18 | On-chain / crypto intelligence | P2 | PARTIAL | BTC hash rate and ETH/SOL TVL are refreshed about every 2 days, for research only. No funding rates, open interest or stablecoin flows. |
| D19 | Asset and venue discovery | P1 | PARTIAL | The Kraken listing feed runs daily. Equity/FX catalogues are re-read daily, but their fetchers are manual and their inputs date from 2026-09-09 to 2026-11-06. |
| D20 | Rights, entitlements, provenance | Mandatory | **GAP** (rights) / VERIFIED (provenance) | No source has a verified terms-of-use or permitted-use record. EODHD's record is a self-declared placeholder. Provenance: 5,310 sidecars, 4,460 with content digests. |

\* P0 for execution-sensitive strategies.

---

## D01 Current executable bid and ask (P0)

| Class | Grade | Evidence | Consumer |
|---|---|---|---|
| Crypto (Kraken) | VERIFIED NOW at the venue; RECORDED in the estate | **At the venue:** public Ticker XBTUSD at 16:55:46Z returned ask 58857.7 and bid 58857.6. The adapter reads them at `execution/live_kraken_adapter.py:642-655`. Ticker carries no timestamp, so its age is inferred (`:669-676`).<br>**In the estate:** `data/health/per_instrument_cost.jsonl` measures the touch spread daily for **BTC, ETH and SOL only**, with a gap from 2026-10-30 to 2026-11-10. The other 106 Kraken pairs were last measured 2026-10-01 (63) or 2026-11-20 (43). | The spread monitor (`runtime/pipeline.py:1963`) is fed by `live_bot` / `paper_live_runner`. **Neither is running.** The creation loop's Kraken price is last-trade close, used only as an identity check (`data_vendors/kraken_reference.py:55`). |
| US equities/ETFs (IBKR) | RECORDED: **delayed, not executable** | `data/health/ibkr_quote_spreads.jsonl` (last 2026-10-20): SPY 30 samples, 0 real-time. AMD, CHRW and ISUS also 0 real-time. Only samples the venue grades real-time (field 6509 = R) are counted. Not sampled for 41 days. | No running consumer. Research cost (`research/cell_cost.py:726-728`) reads the grades. |
| Non-US equities | RECORDED: delayed (LSE); **no valid HKEX sample** | SGLN.LSE: 0 real-time (2026-10-20). The "0700.HK" sample used contract 823072172 from a Frankfurt (FWB) search, so it measured the Frankfurt listing, not HKEX (`conid_source` in `data/health/ibkr_quote_spreads.jsonl`). | none running |
| FX (IBKR) | RECORDED: real-time, stale | EURUSD 2026-10-20: 29 of 30 samples real-time, median spread 0.089 bps. Nothing since. | research cost blocks only |
| Gold | **NOT VERIFIED**: no valid sample | The "XAUUSD.FOREX" sample of 2026-10-20 used contract 58430358 from an OTC stock search, not spot gold. Its empty quote says nothing about gold. Kraken gold tokens (PAXG, XAUT): book rows last 2026-11-20. | none |

## D02 Completed bars across timeframes (P0)

| Class | Grade | Evidence |
|---|---|---|
| Crypto | RECORDED | 269 × 15m and 269 × 1h series from Binance public klines; 407 × 1d from EODHD; newest fetched 2026-11-30. 4h and 8h are resampled from 1h. **Intraday caches hold close only** (`date,value`). |
| US equities | RECORDED | 1,066 daily files from EODHD: 732 close series and 334 OHLCV. 723 of the 732 use session-calendar completeness; 9 have no basis. Also 431 × 15m and 431 × 1h EODHD intraday. |
| Non-US equities | PARTIAL | Daily completeness basis is UNDETERMINED for KO, SW, AS, CO, XETRA and PA, so the final bar is never trusted. SGLN.LSE 1h/daily caches end 2026-09-18. |
| FX | RECORDED | 161 × 1d, 153 × 15m, 152 × 1h. |
| Gold | PARTIAL | Daily is current. **15m last bar is 2023-02-03.** No 1h file. |
| Incomplete-bar exclusion | PARTIAL | Live broker bars drop the still-open bar (`runtime/broker_bars.py:148`). In the creation loop (`data/loop_state/bg_trusted_prefix.json`, 2026-11-30), 1,510 of 4,030 cells read LENGTH_DISAGREES and the newest-bar rule is **not applied** to them: **1,508 of the 1,577 resampled 4h/8h cells** (4h 725 of 755; 8h 783 of 822), plus 2 base-interval cells (VWDRY.US 15m and 1h). |
| Kraken OHLC fallback | NOT WIRED | `data_vendors/kraken_ohlc_fallback.py` has no non-test caller. Routing nonetheless declares Kraken as the crypto fallback (`data_vendors/routing.py:86-88`). |

## D03 Volume and liquidity (P0)

| Class | Grade | Evidence | Consumer |
|---|---|---|---|
| Equities | RECORDED, consumed | Daily volume is in 384 equity `_ohlcv` caches (334 US, 50 non-US; 441 across all classes). Intraday caches have no volume. Capacity = 1% of median dollar volume. | `testing/budget_estimator.py:244-245`; `prospecting/sentinel.py` (dollar volume, Amihud) |
| Crypto | PARTIAL, **defect** | Cached crypto volume is already in quote currency (`execution/impact_estimate.py:116` treats it so). But `scripts/t2_live_run.py:1112` and `prospecting/emission.py:357` multiply close × volume for crypto too, so dollar volume is overstated by roughly the price. The effect on rankings is unmeasured. | same |
| FX / gold | NOT VERIFIED | What the volume field means for FX and spot gold was not established. | — |

## D04 Historical data sufficient for each strategy mechanism (P0)

| Item | Grade | Evidence |
|---|---|---|
| History floor | VERIFIED NOW | `research/data_gate.py:73` `MIN_HISTORY_BARS = 504` ("one trading year plus the estate's standard warm-up"). It is scaled by interval, not by strategy family. `data/loop_state/bg_parked.jsonl` also holds UNPARKED and VOID rows, so the counts below are currently PARKED cells: `history_floor` 33,391 (76 today). |
| Depth / variant cap | VERIFIED NOW | `research/required_depth.py`: `variant_cap` 201,170 parked (4,821 since unparked); `depth_park` 114,689 parked (439 unparked). |
| Fields a family needs | RECORDED | `data_gate.fields_for(family)`: 166 parked (166 unparked). |
| Per-mechanism lookback | PARTIAL | No per-family lookback or warm-up requirement is checked against history. The library backtest path's history gate was not confirmed. |
| Coverage | VERIFIED NOW | Daily close series: US 732, crypto 354, FX/gold 157. The first-bar figures below are read from the OHLCV files, which are a subset:<br>• **US:** 334 OHLCV files. Earliest first bar 1990-01-02, median 1995-11-21, last bar 2026-11-27. 125 of the 334 start exactly 1990-01-02, which looks like a vendor or fetch floor, not the listing date.<br>• **Crypto:** 53 OHLCV files; BTC from 2010-07-13. Binance 15m/1h from 2017-08-17.<br>• **Non-US:** from 1990 (TO, SW, LSE) to 1994 (HK daily from 1994-06-27).<br>• **FX/gold:** 4 OHLCV files (XAUUSD from 1990). EURUSD 15m from 2020-10-11. |

## D05 Identifiers, contract definitions, currencies (P0)

| Item | Grade | Evidence |
|---|---|---|
| Research identifier | VERIFIED NOW | Vendor symbol with exchange suffix (AAPL.US, BTC-USD.CC, EURUSD.FOREX). Today's universe snapshot has 1,187 instruments and **no currency, ISIN or conid field**. |
| Instrument master | **GAP** | The inventory has no match for "instrument master". `compliance/universe.py` `InstrumentSpec` carries no currency, ISIN or conid. |
| IBKR contract ids | RECORDED | Only 3 are declared (SGLN, ISUS, CHFZAR) in `config/system.yaml`. Any other IBKR instrument is refused until its conid is read from the gateway and declared. |
| Kraken pairs | RECORDED | Live trading is restricted to BTC-USD and BTC-GBP (`execution/live_kraken_adapter.py:236`). |
| Currency | PARTIAL; **two policies** | `execution/cost_registry.py` `LISTING_CURRENCY` declares about 40 instruments and says currency is "never parsed off the ticker". `research/cell_cost.py` infers currency from the suffix for everything else. |
| Ticker-collision guard | VERIFIED NOW | The creation loop parks a cell whose price is more than 3× from the venue reference (`prospecting/sentinel.py:113-122`; the constant is owned by `research/data_defects.py`). 635 cells are currently parked (672 rows including 37 unparked); 8 were parked today. A daily-vs-1h sibling identity check also exists. |

## D06 Venue fee schedules and account tiers (P0)

The source is `execution/cost_registry.py` `build_default_registry()`, read from the code: **61 schedule versions and 9 corrections**. All are retail spot, taker. Every lookup must carry a date (bitemporal).

| Class | Grade | Evidence |
|---|---|---|
| Kraken BTC-USD | VERIFIED NOW | v1 40 bps (2026-05-31 → 07-31). v2 **80 bps/side** taker from 2026-07-31. This matches the private read-only `TradeVolume` call made for R01 at 16:04:32Z today (taker 0.80%) and the venue-fee loop's own record (2026-11-30 04:30). **Maker 0.40% is measured but not registered**: no maker schedule exists. |
| Kraken XRP-USD | RECORDED, stale | 80 bps, interim/unmeasured; 65 days since measured. |
| US equities/ETFs (IBKR) | RECORDED, interim | Per-share 0.0035 with a 0.35 minimum on 29 names. **All interim/unmeasured.** Most spreads are a one-sided 99% upper bound, "NOT A MEASUREMENT". AMD and CHRW v2 instead use a p90 of delayed quotes from 2026-09-30 (n = 17 for AMD). No IBKR measurement is newer than 2026-10-20. |
| ISUS (LSE ETF) | RECORDED, partly measured | v3 from 2026-10-05: commission 5.285 bps plus a 1.0 minimum, measured buy side only; spread 20 bps. The schedule lists six stated gaps, among them: sell-side commission unmeasured; nothing above GBP 4,486 measured; "spread_bps 20 remains the UNVERIFIED placeholder". |
| Non-US equities | RECORDED, interim | 13 names (KO ×2, HK, SW, PA, AS, AU ×2, TO ×4, LSE), all interim with a Roll upper-bound spread. **None measured.** |
| FX crosses / EURUSD | RECORDED | CHFSGD, CHFZAR and MXNZAR: three versions each plus corrections, with a USD 2.00 (CHFSGD 4.00) floor since 2026-10-19. EURUSD: one version from 2026-10-16, with a USD 2.00 minimum. |
| Gold XAUUSD | RECORDED, interim, **unmeasured** | Commission 1.5 bps, minimum 2.0, spread 6.48. Fee read 2026-10-16. The spread is a Roll bound on 2023-01-29..02-03 closes. No valid gold quote or fill exists (see D01). |
| Config scalar | **Contradiction** | `config/system.yaml:151` `round_trip_cost_bps: 160.0` (undated). For BTC on 2026-11-30 the registry resolves 100 (buy, including 20 bps conversion) + 80 (sell) = **180**. The check that would flag the difference is registered inactive. |

## D07 Exchange calendars, sessions and interruptions (P0)

No calendar library is installed (`pandas_market_calendars`, `exchange_calendars` and `holidays` are all absent). The calendar is hand-built in `runtime/session_calendar.py`. The repo's capability inventory flags that module as a placeholder; the module does not say so itself. The running release (2026-11-18) predates the KRX calendar (added 2026-11-19).

| Class | Grade | Evidence |
|---|---|---|
| Crypto | PARTIAL | Always open. Venue modes (maintenance, cancel-only, post-only, limit-only) are classified in `runtime/venue_guard.py`, called from `live_bot.py:1475-1483`. **Not running:** no live journal exists, and no VENUE_GUARD record is found. |
| US equities | PARTIAL | Regular hours, 13:00 early closes, holidays by rule, DST. **Good Friday is not implemented** (the calendar reports OPEN). **Halts: GAP.** The halt register has no producer outside test scenarios, and there is no LULD or regulatory-halt feed. |
| Non-US equities | PARTIAL | LSE and ASX are missing Good Friday and Easter Monday; TSX is missing Good Friday. HKEX public holidays are not implemented. **In the running release, KRX, SW, AS, PA, CO and XETRA have no calendar.** At HEAD a KRX calendar exists, without public holidays. |
| FX | PARTIAL | NY 17:00 roll, weekends closed. Holidays are not modelled. |
| Gold | NOT VERIFIED | Which calendar XAUUSD resolves to was not confirmed. |

## D08 Corporate actions, splits, dividends, delistings (P0)

| Item | Grade | Evidence |
|---|---|---|
| Splits | RECORDED, stale | `data/cache/splits/`: 826 files, 578 with records (1,935 rows), **last fetched 2026-10-13**. Fetching is manual. Splits are applied on read where the data confirm them, because EODHD intraday bars are unadjusted. |
| Dividends | **GAP** | No dividend store. Dividends enter only through the vendor's adjusted close on daily series, including most non-US daily files. Intraday series are split-adjusted only. The `/div` fetcher's only caller is a one-off verification script. |
| Adjusted vs raw | PARTIAL | The creation path names `adjusted_close` for every symbol (`market_data.py:1012`). Only the default reader uses `close` outside the US (`market_data.py:964`). Current non-US daily files are mostly adjusted close: TO 24/24, HK 20/21, SW 11/12, AU 8/10, KO 9/11, LSE 3/9. Non-US daily files were found alternating between the two fields (up to 96% one-day gaps); the ruling (CL-984) is pending. The vendor back-adjusted 22 of 74 US pairs between fetches (ratio test; a second locator counts 32). |
| PIT adjusted reconstruction | GAP in decision path | `data_vendors/pit_reconstructor.py` is used only by a break-test script. |
| Delistings | NOT RUNNING | `data_vendors/delisted_join.py` is present in the release, but its only importer is the PIT companion, which is not in the running release. |

## D09 Historical point-in-time instrument universe (P0)

| Item | Grade | Evidence |
|---|---|---|
| Survivorship | **GAP (running)** | Equities enter from today's certified-index snapshot. Recorded effect: "NOW − PIT is +0.13 to +0.15 Sharpe on the four trend families". |
| Universe history | VERIFIED NOW, mechanism unwired | 91 daily universe snapshots (2026-09-01 → 11-30), every node `status: listed`. The departures module (`prospecting/departures.py`) has no caller; the cluster record says "a replay trades survivors only" (`tools/fold_clusters.py:2168`). |
| PIT roster (S&P 500 proxy) | RECORDED, stale | 806 series files including departed names (e.g. SIVB to 2023-03-09); 4 hold no dated rows. Frozen at 2026-08-21. The live producer targets a folder that does not exist, and is not in the release. |
| PIT companion and first-print leg | Built, **not running** | Both are wired at HEAD (commits 27151a7e and b04827d8) and absent from release 9af1181e. 0 of 203 live replay rows carry either block. |

## D10 Independent price and data verification (P0)

| Class | Grade | Evidence |
|---|---|---|
| Equities, FX | **GAP** | The vendor registry holds EODHD only (`data_vendors/default_registry.py:37-63`). Witness count is 1 of the 3 required (`data_vendors/witnesses.py`), and the cross-check engine is "not yet wired". |
| Crypto | PARTIAL | EODHD plus Kraken public. A daily last-price identity check against Kraken's reference catches ticker collisions (e.g. 2026-11-30: "23.74x apart … probable ticker collision"). There is no bar-by-bar price or timestamp reconciliation. |
| Daily vs intraday | RECORDED | The sibling-identity check compares a vendor's daily file to its own 1h file. It is not independent. |

## D11 Currency conversion rates and costs (P0)

| Item | Grade | Evidence |
|---|---|---|
| Conversion cost, IBKR | VERIFIED NOW | Non-GBP buys add 3.0 bps (AutoFX, IBKR's typical markup, **unmeasured**). Proceeds are held in the foreign currency. **Contradiction:** the route is ruled AutoFX, but the account's autoFx field reads false; the code states this itself. |
| Conversion cost, Kraken | VERIFIED NOW | BTC-USD buy adds 20 bps (GBP→USD at Kraken's FX taker fee, charged as a floor; the book spread is unmeasured). Sell 80. |
| Rate for sizing | PARTIAL | `runtime/sizing.py:301` reads `fx_rate` from the market event, but **nothing outside test scenarios produces it**. |
| Rates for fee minimums | RECORDED | The estate's own cached daily USD crosses, dated. KRW 1,300 is chosen a priori. **Contradiction:** HKD 7.75 is given a primary-source basis (the HKMA convertibility band) in `research/cell_cost.py:914-920`, but is labelled "chosen a priori" in `execution/cost_registry.py:3109`. |
| Multi-currency P&L | **GAP** | The P&L reader needs a GBP rate map and refuses to mix currencies without one. **No caller supplies it.** |

## D12 Order-book depth and realistic execution (P0 for execution-sensitive strategies)

| Item | Grade | Evidence |
|---|---|---|
| Crypto depth and spread | VERIFIED NOW / RECORDED | 10-level depth read live. The daily major-cost loop measured 3 instruments on 2026-11-30: quoted spread BTC 0.017, ETH 0.060, SOL 1.39 bps. Its own caveat: "NO DISPERSION WAS OBSERVED. That is an ABSENCE, not a measurement of zero". |
| Crypto walk cost (kappa) | RECORDED | 53 summaries over 46 run days since 2026-10-15. The charge used is declared (2026-10-29), not live. Today's single-run figure and the declared figure are not directly comparable: today's runs are heavily limit-censored (BTC 87.5%, ETH 98.8%, SOL 96.2%). |
| Equities | PARTIAL | There is no depth subscription. IBKR equity quote samples were all graded delayed and are excluded from the statistics, so no measured equity spread exists; the registry charges a Roll / 99% upper bound. |
| FX | PARTIAL | There is no depth subscription. Spreads come from IBKR quotes graded real-time (EURUSD 2026-10-20: 29 of 30; CHFZAR 2026-09-29 to 10-01). Nothing since 2026-10-20. |
| Paper fills | **GAP** | `testing/t1_paper.py:381` fills at price × (1 + cost). Telemetry says "no impact simulated" and "no depth book on this class yet". The module declares this a seam ("not fitted, not calibrated, this is where the depth wiring goes"). Its docstring nonetheless says partial fills "activate where a book exists (the Kraken depth adapter)", and no depth import exists. |
| Book monitor | NOT WIRED | `runtime/book_monitor.py` is used only by a test harness. |

## D13 Data publication, observation and receipt timestamps (P0)

| Item | Grade | Evidence |
|---|---|---|
| Live venue ticks | PARTIAL | `contracts/origin_time.py` stores event time (`ts`) and receipt time (`observed_at`). Kraken supplies no time, so its event time is inferred. **No publication time.** |
| Vendor bars | PARTIAL | Event time per bar. Receipt time is per file (sidecar `observed_at`) plus a per-publish vintage ledger (3,868 ledger files: 3,675 in `data/cache/vintages`, 193 in `binance_ohlcv/vintages`). **No publication time per value.** Sidecars keep one vintage; older bytes are overwritten. |
| Publication lag | RECORDED, two broker sources | Measured 2026-11-11, both wired into the bar loop (`scripts/loop_bars.py:77-80`):<br>• IBKR history EURUSD 1m: n = 45, p50 11.0 s, p90 upper bound 14.8 s.<br>• Kraken OHLC XBTUSD 1m: n = 35, p50 1.8 s, p90 upper bound 3.6 s.<br>EODHD intraday was probed: "published once a day, hours after the bar" (`scripts/measure_publication_lag.py`). No per-instrument lag exists beyond these. |
| Aux feeds | PARTIAL | Event date per row; feed-level receipt time. On-chain series are revised by the vendor with no vintages. |
| Cost schedules | VERIFIED NOW | Bitemporal: valid time and known time. Every lookup requires a date. |

## D14 Macro and economic event data (P1)

| Item | Grade | Evidence |
|---|---|---|
| US volatility / curve (FRED VIX, VXV, T10Y2Y) | RECORDED, daily | `data/loop_state/cross_asset_panel.json` was fetched 2026-11-30, built through 2026-11-27. It is consumed by the shadow cross-asset regime and a research family. |
| Credit, breakevens, policy rate, CPI | PARTIAL | Fetched by one-off scripts only. |
| Economic calendar | **GAP** | No fetcher in code. EODHD `economic-events` answered HTTP 200 at 16:58:41Z. |
| Non-US / crypto / FX macro | GAP | None. |

## D15 Market breadth and cross-asset relationships (P1)

| Item | Grade | Evidence |
|---|---|---|
| Cross-asset regime | RECORDED, running, **shadow** | Last call 2026-11-30 15:12Z (RISK_OFF_TREND). Its readers are the loop itself, `runtime/regime_exit.py`, the regime-sizing shadow ("Nothing reads this store to decide", `testing/regime_sizing_shadow.py:23`) and test scripts. No order or sizing path reads a regime. |
| Per-asset regime | RECORDED, running, shadow | Last call 2026-11-30 00:00Z. |
| Breadth (TRIN, A/D) | RECORDED, refreshed every few days | NYSE-style breadth computed over the S&P 500 point-in-time roster, not the NYSE ("roughly 500 large caps", `scripts/build_breadth_series.py`). Refreshed 2026-11-22, 11-25 and 11-29; newest row 2026-11-27. Research only. |
| Collinearity | RECORDED | Used in the creation-loop research gates. Not on the trading path. |

## D16 Fundamental and earnings information (P1 where applicable)

| Item | Grade | Evidence |
|---|---|---|
| US fundamentals | RECORDED, stale | 60 symbols, all fetched 2026-09-18 by a manual script. The ratio screen "gates NOTHING". **Contradiction:** the live screening basis still states fundamentals return 403 (2026-08-30); the plan was upgraded on 2026-09-17. |
| Earnings calendar | **GAP** | No fetcher. EODHD `calendar/earnings` answered HTTP 200 at 16:58:41Z. An old note in code says 403. |
| Other classes | GAP | — |

## D17 News and sentiment (P2)

**GAP.** No module, no store. EODHD `sentiments` answered HTTP 200 at 16:58:41Z. An earlier note records it as reachable, with 2,181 daily rows per symbol (`scripts/library_feasibility_pass.py:81`).

## D18 On-chain and crypto-specific intelligence (P2)

| Item | Grade | Evidence |
|---|---|---|
| BTC hash rate; ETH/SOL TVL | RECORDED, running | blockchain.info and DefiLlama, refreshed about every 2 days (last 2026-11-29: 6,540 rows, no failures). Research only. The vendors publish no vintages. The estate logs a per-refresh digest (`data/aux/vintages.jsonl`) but does not keep earlier values. |
| Funding rates, open interest, stablecoin flows | **GAP** | None. |

## D19 Alternative asset and venue discovery (P1)

| Item | Grade | Evidence |
|---|---|---|
| Kraken listing feed | RECORDED, running | Daily. Newest listing XTEN first seen 2026-11-30, awaiting Sharia categorisation. |
| Equities / FX / commodities | PARTIAL | Discovery runs daily, but on catalogue snapshots from 2026-09-09 (FX), 2026-09-09 and 2026-09-18 (certified-index catalogues) and 2026-11-06 (US listings). The fetchers are run by hand. Commodities come from a curated watchlist. |
| Non-price families | RECORDED | Run in the creation loop. None is in forward paper. |

## D20 Data rights, entitlements, provenance and permitted use (mandatory)

**No vendor's actual terms were checked against the vendor.** "GAP" means the repository holds no record of them. It is not a statement about what the terms say.

| Item | Grade | Evidence |
|---|---|---|
| EODHD licence record | PARTIAL | `data_vendors/default_registry.py` holds a record that declares itself "NOT YET independently verified/cited". Its flags (redistribution not allowed, internal use only) are a "conservative default … not a finding". No production code reads them. It still names the "All World" plan, but the All-In-One plan was bought 2026-09-17 (ledger addendum 292). |
| All other sources | **GAP** | Kraken, IBKR, Binance, FRED, blockchain.info, DefiLlama, Wikipedia, ETF issuer pages: no terms or permitted-use record. |
| Entitlements | RECORDED / VERIFIED | EODHD: paid monthly plan, 100,000 calls/day (verified via the API, R01). IBKR: no US real-time quote reaches the API (every US sample was graded delayed). Enabling the free Cboe One / IEX feed in the account settings is ruled (ledger addendum 1045) and is an owner act, still pending; it is not a purchase. Kraken API key permission scope: not recorded. |
| Provenance | VERIFIED NOW | 5,310 provenance sidecars under `data/`, 0 unparseable, 4,460 with content digests. 3,868 vintage ledger files. Aux feeds keep a feed-level vintage log. |
| Export check | **GAP** | No tool checks redistribution rights before data are exported. |

---

## Defects and contradictions found during this review

1. **Crypto dollar volume double-counted** in two capacity paths (D03).
2. **1,508 of 1,577 resampled 4h/8h cells skip the incomplete-bar exclusion** (D02).
3. **Config round trip 160 bps vs registry 180 bps** for BTC, with the conflict check inactive (D06).
4. **Maker fee measured, never registered** (D06).
5. **IBKR AutoFX ruled, but the account's autoFx field reads false** (D11).
6. **Two currency policies** (declared vs parsed from the ticker) (D05).
7. **Built mechanisms not in the running release**: PIT companion, first-print leg, PIT breadth feed (D09).
8. **Stale entitlement statements in code**: fundamentals "403" (2026-08-30) vs 200 recorded 2026-09-17 (ledger addendum 292); earnings calendar "403" vs 200 today (D16); and the EODHD plan name (D20).
11. **HKD 7.75 basis contradiction**: primary source in one module, "chosen a priori" in another (D11).
9. **A missing IBKR spread can become 0.0** in the live adapter (`execution/live_ibkr_adapter.py:370`). No live IBKR pipeline is running (D01).
10. **The paper-fill docstring says partial fills activate on Kraken's book; no depth import exists.** The module does declare depth a seam (D12).
12. **The IBKR quote sampler asked for the wrong contracts for spot gold (an OTC stock) and 0700.HK (the Frankfurt listing)** (D01).
13. **The running release has no KRX calendar**; it was added after the release was cut (D07).

---

## Verification

This report replaces the draft of the same date (commit 341ad7d).

**How it was checked.**
- Two independent fact-checkers re-derived every claim in the draft: one took D01–D10, the other D11–D20.
- They worked from the code, the data stores and git. The D11–D20 checker also made one read-only EODHD call.
- Each was told to treat any wrong number, mislabelled grade, or "running" where only code exists as an error.

**What changed.** 40 statements were corrected; about 115 were confirmed unchanged. The main corrections:
- **D01 and D06 (and R01):** the IBKR quote samples labelled spot gold and 0700.HK were of the wrong contracts: an OTC stock, and the Frankfurt listing. Both are now graded as having no valid sample.
- **D02:** the incomplete-bar exclusion is skipped on 1,508 of 1,577 resampled 4h/8h cells, not on all of them. Gold has no 1h file. The US daily file count is 1,066, not 1,057.
- **D04:** refusal counts are now currently-PARKED cells. The store also holds unparked and void rows, so the raw row counts overstated them. Coverage counts now say which file set they come from.
- **D06:**
  - 29 US names, not 27;
  - 13 non-US names, not 14;
  - EURUSD has one version, not three;
  - ISUS commission is measured on the buy side;
  - gold has no measurement at all.
- **D07:** the running release has no KRX calendar. ASX is also missing Easter Monday.
- **D08:** most non-US daily files are adjusted close, so dividends reach them through the vendor adjustment.
- **D12:** FX spreads come from real-time quotes. Equities have no measured spread. Per-coin spreads and censoring shares are now stated.
- **D13:** publication lag was measured for two broker sources: IBKR, n = 45 samples, p50 11.0 s; and Kraken, p50 1.8 s. The draft's "45 min" was wrong. There are 3,868 vintage ledger files, not 7,352.
- **D15 and D18:** breadth is NYSE-style breadth over the S&P 500 roster, refreshed every few days, not daily. On-chain is refreshed about every 2 days.
- **D20:** the IBKR US real-time route is a free feed that the owner must enable, not a purchase.

**What could not be verified.**
- Past live values: the 16:55Z Kraken ticker, and the 16:58Z EODHD endpoint statuses. They are reported as observed by the original checks.
- Process-level proof that no live bot runs. Neither pid nor journal exists, but some process command lines were unreadable.
