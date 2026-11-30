# AMOS external connections — status on the production machine

Checked 2026-11-30, 15:54–16:15 UTC, on the machine that runs Apex. All checks were read-only: no orders, no withdrawals, no logins, restarts or writes to live stores. Credentials were read through the repo's own `secret_env` and never printed.

Each item is graded as one of the following:
- **VERIFIED NOW:** checked live during this window.
- **RECORDED:** read from the system's own dated record, not re-checked live.
- **NOT VERIFIED:** not checked in this window.
- **GAP:** no mechanism exists today.

## Summary

| Connection | Priority | State today |
|---|---|---|
| Kraken | P0 | **Working.** Public REST, public WebSocket and private read calls all succeed. The API key is **not read-only** and its withdrawal right is unverified (see K10). |
| IBKR | P0 | **Up and authenticated since 2026-11-30 ~15:17 UTC, after an 11-day outage** (2026-11-19 to 11-30, gateway not running). US equity/ETF quotes are **delayed**: the real-time feed and API acknowledgement are still pending owner account actions. Re-login is manual. |
| EODHD | P0 | **Active**, paid monthly plan, 100,000 calls/day; no entitlement refusals on record. Expiry date not exposed by the API. |
| Independent secondary source | P1 | **GAP** for equities and FX. Crypto has only a daily last-price identity check against Kraken. |
| Infrastructure | P0 | Loops healthy, disk ample, internet reachable. **The Windows time service is stopped (no NTP sync).** |
| LLM / automation | P1 | Claude Code (Anthropic) only; no fallback provider. **Sandbox gap open:** credentials are readable and egress is open. |
| Backup / recovery | P1 | Nightly local copy runs. **The off-site repo push has been refused since 2026-11-21** (the copy is ~11 days stale). Live data stores and secrets have no off-machine copy. |

## 1. Kraken (P0)

| # | Requirement | Grade | Evidence |
|---|---|---|---|
| K1 | Public REST and WebSocket | VERIFIED NOW | REST `Time` and `SystemStatus` → `online` (16:02Z). WebSocket v2 → status online, ticker and book subscriptions acknowledged, 554 book messages in ~6 s (16:03Z). The repo has no WebSocket client; it polls REST. |
| K2 | Bid/ask, trades, depth, completed candles | VERIFIED NOW | XBTUSD ticker, 10-level depth, trades (newest 16:02:15Z), and 60m OHLC with the last closed bar at 15:00. The bar consumer drops the still-open bar (`runtime/broker_bars.py:148`). |
| K3 | Spot instruments and restrictions | VERIFIED NOW | 1,437 pairs: 1,355 online, 66 cancel-only, 16 post-only. AMOS restrictions: the adapter allowlist is BTC-USD and BTC-GBP only, and the max order is 0.001 BTC (`execution/live_kraken_adapter.py:236,373`). Sharia screen spot-route list (`compliance/crypto_screening.py:76`). New listings are queued for categorisation. |
| K4 | Historical coverage | VERIFIED NOW | Kraken OHLC caps at 720 bars per interval. **By design AMOS does not take history from Kraken** (`data_vendors/market_data.py:18,1043`); history comes from EODHD and Binance. |
| K5 | Fee tier and qualifying volume | VERIFIED NOW | Private `TradeVolume`: taker 0.80%, maker 0.40%; next tier at 2,500 USD 30-day volume. Matches the cost registry (BTC-USD/kraken v2, 80 bps/side taker). |
| K6 | Minimum order size and precision | VERIFIED NOW | XBTUSD: ordermin 0.00006, costmin 0.5, lot_decimals 8, tick 0.1. Prices are rounded to pair_decimals. Volume is not rounded to lot_decimals in the adapter (noted, untested). |
| K7 | Read-only balances, history, ledger | VERIFIED NOW | Balance, BalanceEx, Ledgers (33 entries), TradesHistory (14), ClosedOrders (16) and OpenOrders (0) all succeed. |
| K8 | Recovery and missing-data reconciliation | RECORDED / GAP | REST: typed errors, monotonic nonces, rate-limit counter, and a fill-capture coverage watermark (last run 16:01:35Z, OK). No live reconciliation ledger exists yet because no live bot has run. **GAP: no WebSocket reconnect or book-checksum resync** (there is no WebSocket client). |
| K9 | Consumer bindings | RECORDED | Consumers receiving data today: the regime loop (Kraken ticker, 20 rows/day, last 2026-11-30 00:00Z), fill capture (16:01Z), the creation loop's daily reference prices (665 prices, 2026-11-30), the listing feed, and kappa measurement. Strategy backtests use EODHD and Binance, with Kraken only as the cost schedule. The live-bar consumer is idle (0 holders). |
| K10 | Key is read-only for this stage | **NOT VERIFIED — key is NOT read-only** | Read rights work (K7). Order submit and cancel rights were exercised on 2026-11-20 by a post-only probe. **The withdrawal permission is unverified.** The API cannot report it, and calling a withdraw endpoint was out of bounds. **Action:** inspect the key's permission boxes in Kraken's web UI. Then either issue a separate query-only key for paper work, or confirm that withdraw is off. |

## 2. IBKR (P0)

AMOS uses the **Client Portal Gateway** (REST, `https://127.0.0.1:5000`), not TWS/IB Gateway.

| # | Requirement | Grade | Evidence |
|---|---|---|---|
| I1 | Gateway running | VERIFIED NOW | The gateway Java process was started 2026-11-30 15:20:32Z and listens on :5000. |
| I2 | Authentication and 2FA | VERIFIED NOW | `auth/status` returns authenticated:true and connected:true (15:58:55Z). 2FA is implied by the completed browser SSO login; the API has no separate 2FA field. |
| I3 | No conflicting session | VERIFIED NOW | competing:false. |
| I4 | Market-data permissions and API acknowledgement | RECORDED — **not active for US** | Last sampled 2026-10-20: SPY, AMD, SGLN.LSE and 0700.HK delayed (0 of 30 real-time); EURUSD real-time 29 of 30. Enabling the US real-time feed (Cboe One / IEX) and signing the API market-data acknowledgement are **pending owner account actions** (ruled, not yet done). |
| I5 | Real-time vs delayed distinguished | VERIFIED (code) | Field 6509 is read, and an absent value is never treated as real-time (`scripts/ibkr_quote_spread.py:83`). Delayed bars are refused by the bar consumer (`runtime/broker_bars.py:220`). |
| I6 | Historical and intraday | RECORDED | 829 successful history requests (8 × 503) on 2026-11-06 and 2026-11-11, including 1m EURUSD bars. Not re-read since the outage. Equity daily history comes from EODHD. |
| I7 | Instrument discovery | RECORDED | Contract search worked on 2026-11-06 and 11-11; equities, ETF, LSE, HKEX and FX contracts were resolved on 2026-10-20. |
| I8 | Balances, positions, commissions, statements | Partly VERIFIED NOW | Accounts and trades endpoints return 200 today, and fill capture read OK at 16:01:35Z. Positions and balances were not read in this window. Commission previews were last taken 2026-10-20. **GAP: no Flex statements are being ingested** (the parser exists, no data). |
| I9 | Reconnection and recovery | **GAP** for re-login | There is a 60 s keepalive, outage detection and an alert rule. **Re-authentication is manual** (browser SSO). **Defect found:** the gateway-down alert paged on 11-19 and 11-20, then sent nothing more for 10 days while the gateway stayed down. |
| I10 | Downstream consumers | VERIFIED NOW (records) | Fill capture recovered (OK at 16:01:35Z, previously UNREACHABLE). No IBKR bar consumer is live (0 holders). Fee measurements are stale (last 2026-10-20) and can be re-run now that the gateway is logged in. |

**Outage record:** 269 consecutive GATEWAY_DOWN observations, 2026-11-19 09:59Z → 2026-11-30 14:23Z. Gateway logs show no gateway ran between 11-18 and 11-30, and the 11-18 log is all 401s.

## 3. EODHD (P0)

| # | Requirement | Grade | Evidence |
|---|---|---|---|
| E1 | Subscription active | VERIFIED NOW | The `/api/user` call (15:55:50Z) shows a paid monthly plan, 100,000 calls/day, and 31,677 used today. The **expiry date is not exposed** by the API. The plan is recorded as All-In-One, bought 2026-09-17. One in-code comment still names the older All World tier (to be corrected). |
| E2 | Entitlements sufficient | VERIFIED NOW (eod, intraday) / RECORDED (rest) | Endpoints used: eod, intraday, splits, dividends, exchange-symbol-list (including delisted), fundamentals and search. **No 402/403 on record**; "served no" refusals are empty answers, not entitlement errors. One old 403 on `/calendar/earnings` predates the plan upgrade, and no code path uses that endpoint. |
| E3 | Correctly consumed | RECORDED | A cache-through layer is used by 25 modules and the standing loops; newest write 2026-11-30 16:11Z. Every cached series carries a content fingerprint and a vintage ledger (7,352 files) that classifies vendor revisions. The fingerprint **records but does not refuse** changed data. No value-correctness check was run. |

## 4. Independent secondary market-data source (P1)

| # | Requirement | Grade | Evidence |
|---|---|---|---|
| S1 | Second source wired | **GAP** (equity, FX) / partial (crypto) | The vendor registry holds EODHD only (`data_vendors/default_registry.py:37-63`). Witness counts: equity 1, FX 1, crypto 2 (EODHD + Kraken public); the target is 3. The cross-check engine is "not yet wired" (`data_vendors/witnesses.py:64-66`). |
| S2 | Cross-check running | RECORDED (crypto only) | A daily Kraken last-price identity check catches ticker collisions (e.g. 2026-11-30 11:55Z: "23.74x apart … probable ticker collision"). **No bar-by-bar price or timestamp reconciliation** exists for any class. |

## 5. Internet, hosting and infrastructure (P0)

| # | Requirement | Grade | Evidence |
|---|---|---|---|
| H1 | Internet access | VERIFIED NOW / GAP | Kraken and GitHub are reachable on :443. There is no host-level uptime history, only per-vendor daily fault counts. |
| H2 | System clock | **VERIFIED NOW — unsynced** | The Windows Time service is **stopped** (startup Manual); there is no NTP sync. A rough HTTP-date comparison puts the local clock ~3–4 s ahead. |
| H3 | Process health | VERIFIED NOW | The scheduled loop manager ran 15:55Z on the current release. **All 15 standing loops are alive.** The health watcher heartbeat (16:01Z) shows 0 alarms, and last night's health checker exited OK. |
| H4 | Storage | VERIFIED NOW | C: 1,735 GB free of 3,725 GB; D: 7,437 GB free of 7,452 GB. The disk watcher samples every 15 min. |
| H5 | Recovery | VERIFIED (mechanism) | Every 5 minutes the loop manager restarts any loop that is not running and restarts loops whose code changed. A dead-process restart was not observed today. |

## 6. LLM and automation providers (P1)

| # | Requirement | Grade | Evidence |
|---|---|---|---|
| L1 | Providers, models, permissions, limits, fallbacks | RECORDED | **Claude Code (Anthropic) only**, with **no fallback provider**. The role registry accepts exact model ids only, and no model is yet qualified for the coordinator or builder roles. Tool permissions are allow-lists of repo tools, with no deny rules and no sandbox configured. No resource limits are configured. |
| L2 | Sandbox isolation | **GAP (open finding)** | Agent sessions can read `.env` and the stored credentials, and network egress is open. Recorded 2026-11-12 and still current (ledger addendum 1449, 2026-11-30); it awaits an owner OS-level action. |

## 7. Backup and recovery storage (P1)

| # | Requirement | Grade | Evidence |
|---|---|---|---|
| B1 | Nightly backup | VERIFIED NOW (records) — **degraded** | It runs nightly at 05:30; today it made 2,386 files (2.37 GB) to `D:\AMOS-backup\2026-11-30`. The **repo push to the off-site remote has been refused every night since 2026-11-21** by the backup's own secret-pattern guard, a probable false match on one test file. The vault push succeeds. |
| B2 | Independently recoverable copy | **GAP** | The off-site repo copy is at a commit from 2026-11-19 (~11 days stale), and the remote restore drill last passed 2026-11-18. The D: copy is on the same machine. **Live data stores, `.env` and secrets have no off-machine copy, by design** (`governance/backup.py:61-68`). The local restore drill passed 2026-11-27. |

## Owner actions that would close the P0 items

1. **Kraken:** check the API key's permissions in the web UI, and use a query-only key for paper work, or confirm that withdraw is off.
2. **IBKR:** enable the US real-time market-data feed and sign the API market-data acknowledgement. Note that each gateway session expiry needs a manual re-login.
3. **Clock:** start the Windows Time service, set it to Automatic and sync to NTP.
4. **Backup:** clear the secret-guard false match so the off-site push resumes, and decide on an off-machine copy for the live stores.
5. **Sandbox:** carry out the pending OS-level isolation action.

Engineering items that need no ruling to start: the IBKR down-alert going silent after two pages; the stale vendor-plan comment; a WebSocket client with reconnect (only if live strategies need it); re-running the IBKR quote, commission and fee measurements now that the gateway is up.

---

## Dated correction, 2026-11-30 (found by R02's independent verification pass)

- **I4 and I7: the "0700.HK" sample was not HKEX.** The IBKR quote sample of 2026-10-20 used contract 823072172, taken from a Frankfurt (FWB) search. It measured the Frankfurt listing of the share, not the HKEX line. I4's "0700.HK delayed" and I7's "HKEX contracts were resolved" therefore do not describe HKEX. **No valid HKEX sample exists.**
- **The same sampler's "XAUUSD.FOREX" row used contract 58430358, an OTC stock, not spot gold.** No valid IBKR gold quote has been sampled.
- The source is the `conid_source` field of the 2026-10-20 rows in `data/health/ibkr_quote_spreads.jsonl`.
- SPY, AMD, SGLN.LSE and EURUSD are unaffected.
