---
tags: [architecture, data, availability]
---

# Data availability matrix — PROPOSED architecture addition

**Measured 2026-09-25, not asserted.** Every figure below was produced by
reading `data/cache/`, the provenance sidecars, and the vendor routing in
`adaptive_apex/data_vendors/market_data.py`. **This is a PROPOSAL: amending
ARCH-06 is §51's route and Hussain's, so nothing here is in force.**

**Why it exists.** Data availability was discoverable only by running the
creation loop and reading 138,161 progress rows. **A gap was invisible until it
cost a sweep.** This makes the gap visible before the sweep, and states it in
the shape a vendor evaluation needs: *which cell is empty, and what would fill
it.*

---

## AXIS 1 — BARS, by class x interval (what we HOLD)

      class        5m     15m      1h      4h      8h   daily
      crypto        0     269     269       0*      0*    353
      equity        0     510     513       0*      0*    531
      fx            0     153     152       0*      0*    157

  `*` **4h and 8h are DERIVED from 1h at read time and never cached** — by
  design, not a gap. `5m` is **fetched and discarded**: eodhd's 15m is
  resampled from native 5m without storing it.

  **THE GAP, measured:** crypto holds **353 daily against 269 intraday**. 287
  crypto symbols return HTTP 400 from Binance klines (unlisted), of which
  **116 work fine on daily** and **270 are listed on KRAKEN** — the venue we
  execute on. *(addendum 403)*

## AXIS 2 — DATA TYPE (the axis nobody had listed, and where the real gaps are)

      type                 held                          gap
      -----------------    ---------------------------   --------------------
      bars (OHLC)          3,083 series                  crypto intraday, 270
      quotes / spread      1 file, source_venue=         NOTHING at the
                           **coinbase** (de-registered)  EXECUTION venue
      order-book depth     `kraken_depth_adapter`        not collected into a
                                                         series
      fundamentals         61 files (eodhd)              coverage unmeasured
      reference / listings kraken AssetPairs (667 USD
                           bases) + eodhd symbol lists   —
      fee tiers            kraken TradeVolume, IBKR
                           what-if preview               IBKR is login-gated
      corporate actions    **`adjusted_close` only**     no explicit CA table
      tick                 **NONE anywhere**             any microstructure
                                                         question

  **The sharpest gap on this axis: we hold intraday spread from ONE venue and
  it is not the venue we trade on.** `intraday_spread_profile.py` refuses to
  let it speak for Kraken — correctly — so E2-3 cannot score. **A vendor that
  sells Kraken (or matched-venue) intraday quotes fills a cell that currently
  blocks a gate scenario.**

## AXIS 3 — PER-INSTRUMENT ADJUSTMENT, and a LATENT defect

`market_data.get_daily` computes
`field = spec.get("field") or ("adjusted_close" if symbol.endswith(".US") else "close")`.

  **So the default differs by SUFFIX.** Measured: ABBN.SW, DPLM.LSE and
  009150.KO all carry `field: adjusted_close` — their specs override the
  default. **ISUS carries `field: close`**, having fallen through.

  **BREAK-TESTED, and the defect is LATENT rather than active.** ISUS's 11
  drops beyond -4 sigma are all market-stress dates (2008-03-10, 2011-08-01,
  2015-08-24, 2020-03-06), **not ex-distribution gaps**, and DPLM (adjusted)
  shows a comparable rate — 21 over 9,413 bars. ISUS is very likely an
  ACCUMULATING share class, so `close` equals `adjusted_close` and nothing is
  wrong today. **The defect would bite a DISTRIBUTING non-US instrument
  reaching the cache without an explicit `field`.**

  **And ISUS is in NO universe YAML as a tradeable entry** — it appears only in
  comments — yet it is cached and carries a live paper strategy with a real
  fill. **How it entered is unexplained.**

## WHAT A NEXT VENDOR WOULD HAVE TO FILL, in priority order

      1  MATCHED-VENUE INTRADAY QUOTES for the execution venue. Blocks E2-3
         and every cost-by-time-of-day question. Today: one de-registered
         venue's file.
      2  CRYPTO INTRADAY BARS for the 270 Kraken-listed symbols Binance will
         not serve. **Kraken itself may already fill this** at 720 candles =
         240 days at 8h — a ruling, not a purchase (CP-VENDOR-2).
      3  TICK / trade prints. Absent entirely; the only route to true
         effective-spread measurement rather than a bar-based estimate.
      4  An explicit CORPORATE ACTIONS table, so adjustment is a recorded
         fact per instrument rather than a vendor field choice.

  **Note 2 before buying anything:** the largest bar gap may be closable with
  a vendor we already pay for and already trade on.

---

*PROPOSED. Not in force. Amending ARCH-06 is §51's route. Every figure is
measured and re-runnable; the ledger addendum of 2026-09-25 carries the
commands.*
