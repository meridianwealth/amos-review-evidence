# ⚠ UNSIGNED DRAFT — §46.7 ground-truth construction method

> **THIS DOCUMENT IS NOT IN FORCE AND CONFERS NOTHING.**
>
> The ratification block at the end is **deliberately blank**. A blank ruling
> bracket means HALT. The ratifying record is a dated entry in
> `MILESTONE_LEDGER.md`, not this document and not any vault note.

**Drafted:** 2026-08-07 · **SIZED 2026-08-07 — see §7. Option B is eliminated.**
**Drafted by:** Engineering, at the architecture owner's request
**Concerns:** ARCH-06 §46.7 (precision and recall), Milestone 14 build step 2
**Related:** DR03 value function (ratified 2026-07-29) — **already satisfied**

---

## 1. What §46.7 requires, and what is already done

> *"Precision demonstrated as a 99% Wilson lower bound of at least 92%, and
> value-weighted recall as a 99% lower bound of at least 58% ... both over a
> minimum of **300 labelled positive predictions** against a ground-truth set
> **whose construction method is registered before any run is executed**. ...
> The operating point ... shall be registered before testing and shall not be
> selected after results are observed."*

**Done:** the value function. DR03 ratified 2026-07-29 —
`value(opportunity) = log(1 + magnitude) × capacity`, mandate-gated to
long-only, spot-only, no leverage, no shorting. §46.7 required it ratified
*before* the set was constructed, and the set was never constructed, so that
condition is satisfied in the strong direction.

**Outstanding:** the construction method itself, and the operating point.

## 2. Why this became urgent on 2026-08-07

§46.7 argued the sample was never the problem:

> *"Sample size is not the binding constraint: at 158.4 million evaluations even
> a 1e-5 flag rate yields approximately 1,584 positive predictions. The binding
> constraint is labels."*

That 158.4M is 88,000 runs × 1,800 evaluations, and **88,000 = 500 runs × 176
scenarios**. The §46 deterministic-oracles amendment ratified 2026-08-07 gives a
demonstrably deterministic scenario a base of **one** run: 176 × 1,800 =
**316,800 evaluations**, and the same 1e-5 rate yields **≈ 3 positive
predictions** against a floor of 300.

**Repeating runs does not help.** Under the same amendment the oracles are
deterministic — 500 runs return the identical 1,800 evaluations 500 times. More
*distinct* decision points would help, and that is the coverage programme of
open item #19, not a ground-truth method.

**§46.7's own reasoning is therefore void, while every threshold in it stands.**

## 3. What data exists

| Instrument | Source | Notes |
|---|---|---|
| ISUS | `data/backtests/s023/isus_daily.csv` | the validator; 2,859 bars, 2015–2026 |
| BTC-USD | `data/markets/real/`, `data/BTCUSDT_1d_full.csv` | ~3,180 daily bars |
| ETH-USD | `data/markets/regime/ETH_USD_BINANCE_1d.jsonl` | 1d |

**Three instrument histories, and only ISUS carries S023's signal** — the Zweig
Breadth Thrust is computed from S&P 500 advance/decline data and cannot be
computed on a coin.

S023 produced **16 trades in 2,859 bars**. At that rate, 300 positives needs
roughly **nineteen** instrument-histories of similar length. Apex has one that
the signal applies to.

## 4. The options

### Option A — Multi-asset historical labelling  **← RECOMMENDED after sizing; §7 corrects the cost stated below**

Define an equity universe, run the detector across it over history, label each
flagged opportunity against its realised forward outcome, weight by DR03.

**This is what §46.7 envisages** and it does double duty: *"the labelled set is
the same asset R-001 edge validation requires."*

**It is not a ruling away.** It needs a **data acquisition programme** — Apex
holds one applicable instrument and needs on the order of twenty. That is
procurement, licensing and validation before any labelling starts.

### ~~Option B — Register a lower operating point on existing data~~  **FALSIFIED BY SIZING, §7**

§46.7 leaves the operating point free and requires only that it be **registered
before testing**. A detector threshold below the executed-trade level yields
more positives from the same history: S023 trades 16 times, but the underlying
signal condition occurs more often, and the economics gate refuses most
candidates against a 160 bps round trip.

**The distinction that makes this legitimate**, and it must be held to:
computing *how many positives a threshold yields* is **sizing**, which §46.7
does itself ("a 1e-5 flag rate yields approximately 1,584"). Choosing a
threshold *after observing precision and recall at it* is **selection**, which
§46.7 forbids. Sizing first, then registering, then testing — in that order and
recorded — is the permitted sequence.

**Unmeasured as yet.** Engineering has not computed the signal-firing rate at
any candidate operating point, deliberately: doing so before the method is
ruled would invite reading the numbers and picking to suit.

### Option C — Record the clauses as NOT SATISFIED and close M14 on the gate verdict

§46.7 is explicit that *"below 300 labelled positives the clauses are not
satisfied, and no point estimate may be cited as partial evidence toward them."*
That is the **current state**, honestly reported. M14's verification report
already says build step 2 is not done.

**This is not a workaround; it is the status quo written down.** It costs
nothing and concedes that M14 cannot claim precision or recall at all.

## 5. What the ruling must fix, whichever option is taken

§46.7 requires these registered **before any run**:

  1. **The source** — which of A, B or C.
  2. **The universe** — which instruments, over which window.
  3. **The operating point** — the threshold at which precision and recall are
     jointly measured.
  4. **The labelling rule** — what makes a flagged opportunity a true positive:
     the forward horizon, the outcome threshold, and how ties are handled.
  5. **The horizon** — over what period an opportunity is judged to have paid.

**Items 3, 4 and 5 are the ones most easily set after seeing results**, which is
why §46.7 names the operating point specifically. All five should be dated
together.

## 6. What Engineering recommends

**B for the method, sized before it is registered — with C as the honest
interim.**

B is the only option that reaches 300 from data Apex holds. A is right in
principle and is a procurement programme, not a decision. C should be recorded
regardless, because until B is ruled, sized and run, the clauses **are** unmet
and the M14 report should keep saying so.

**Engineering has deliberately not measured the firing rate.** If B is ruled,
the sizing measurement comes first, is recorded, and only then is the operating
point registered — so that the number is a study design and not a result.

---

## Ratification

    Ruled by:            Hussain
    Date:                2026-08-07
    Method:              ☑ A — multi-asset historical labelling
                         ☐ B — lower operating point on existing data
                         ☐ C — record clauses NOT SATISFIED
                         ☐ B with C as interim
                         ☐ Other: ______________________________
    Universe:            [ NOT YET REGISTERED — see §8 ]
    Operating point:     [ NOT YET REGISTERED — must follow sizing on the
                           real universe, §8 ]
    Labelling rule:      [ NOT YET REGISTERED ]
    Horizon:             [ NOT YET REGISTERED ]
    Ledger entry:        MILESTONE_LEDGER.md — Milestone 14 addendum 38

~~**☐ AWAITING RULING — nothing in this document is in force.**~~
**☑ METHOD RULED 2026-08-07 — Option A. FOUR OF THE FIVE PARAMETERS REMAIN
UNREGISTERED, so no run may be executed.** §46.7 requires all five registered
before any run; ruling the source satisfies one of them.

---

## 8. What ruling A settles, and what it does not

**SETTLED — the source.** Ground truth is built by multi-asset historical
labelling: run the detector across an equity universe over history, label each
flagged opportunity against its realised forward outcome, weight by DR03.

**NOT SETTLED — the universe, the operating point, the labelling rule and the
horizon.** All four remain blank and **no run may be executed until they are
registered.** The operating point in particular must follow a sizing pass on the
real universe, in that order, for the reason §7 has already demonstrated once:
sizing on one instrument eliminated Option B, and sizing on 503 will fix what
threshold is even reachable.

**BLOCKED — the first step needs a credential Engineering does not have.**

`EODHD_API_KEY` is **not set** in this environment. *(Checked for existence
only; no value read or printed.)* The adapter exists
(`adaptive_apex/data_vendors/eodhd_adapter.py`), the pull has succeeded before
at 503/503, and nothing about the method is in doubt — but the re-pull cannot
run without the key. This is the same class of blocker as #56's Kraken and IBKR
credentials: an operator act, not an engineering one.

**Order of work once the key is available:**

  1. Re-pull the 503 constituent histories through the existing adapter.
  2. **Size** the detector across the real universe — recorded, before any
     threshold is chosen.
  3. **Register** all four remaining parameters, dated, together.
  4. Only then build and label the set.

**Disclosed limitation, carried into whatever is built:** the constituent list
is the current (2026) membership applied retroactively, not point-in-time. A
survivorship-bias-style approximation; `point_in_time_constituents` is confirmed
unavailable from both EODHD and IBKR.

**Option C remains in force meanwhile.** Until the set exists, §46.7's clauses
are NOT SATISFIED and no point estimate may be cited as partial evidence.

---

## 7. SIZING RESULT, 2026-08-07 — Option B is eliminated

Ruled: **B, sized before registering.** The sizing was run and **B fails its own
precondition.**

Detector: S023's Zweig Breadth Thrust over 2,911 bars, 2015-01-05 to 2026-08-03.
Non-overlapping firings, so one move is one prediction.

| lower | upper | window | positives |
|---|---|---|---|
| **0.40** | **0.615** | **10** | **12** — the registered point (§28) |
| 0.45 | 0.500 | 10 | 134 |
| 0.50 | 0.520 | 10 | 219 |
| **0.50** | **0.500** | **10** | **276 — grid maximum** |

**276 against §46.7's floor of 300**, and that maximum is `lower = upper = 0.50`
— a plain midline crossing, no longer a breadth thrust. **No honest operating
point on one instrument reaches 300.**

No precision or recall was computed and none may be until a point is registered.

**The precondition did its job.** Registering first would have fixed an
operating point that could not deliver 300, and the shortfall would have
appeared only after the labelling work.

### Engineering's cost estimate for Option A was wrong

§4 above says A *"needs a data acquisition programme ... procurement, licensing
and validation."* `data/backtests/s023/README.md` contradicts it: the breadth
series was *"computed from all **503 tickers** ... **each pulled live from
EODHD**"*, with `breadth_build_summary.json` recording **503/503 succeeded**.

**The licence exists and the fetch has already run across 503 instruments.** The
per-ticker series were aggregated and not retained; re-pulling them re-runs a
job that worked. Against the ~19 instrument-histories needed to reach 300
positives at S023's observed rate, **503 clears the floor with wide margin.**

**One limitation carries over and must be disclosed in any set built this way:**
the constituent list is the current (2026) one applied retroactively, not
point-in-time membership — a survivorship-bias-style approximation.
`point_in_time_constituents` is confirmed unavailable from both EODHD and IBKR.

### Where this leaves the five parameters

Still blank, all of them. **B is eliminated on evidence**, C stands as the
honest interim, and A is now recommended on a corrected assessment. The sizing
above is the only new input.
