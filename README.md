# AMOS: forensic evidence snapshot, E01–E12

This is a dated, read-only evidence snapshot, built in answer to the Independent Forensic Evidence Request.

| | |
|---|---|
| **Known-at time** | `snapshot_known_at` in `EVIDENCE_INDEX.json` |
| **Adopted release** | `r20261118-9af1181` (commit `9af1181e`) |
| **Code head at snapshot** | `E01_runtime_identity/code_head_at_snapshot.txt` |

It confers **no** trading, deployment, amendment or capital authority.

## How it was built

**Whole stores, not a selection.**
- Every live store under `data/` is shipped whole, except where an index row excludes it and gives the reason.
- A coverage check compared every file under `data/` with the index. It found no file that is neither shipped nor excluded with a reason.

**Outdated and legend material is excluded, never shipped.** Each exclusion has an index row with status `EXCLUDED_AVAILABLE_ON_REQUEST`, the reason `OUTDATED: …`, the file's last-written date and its sha256.
- **Legend:** the retired 244-strategy library. Its specification file, its sample, and its backtests (`data/backtests`, last run 2026-08-27) were retired as legend by addendum 1089 (R-CL575-1). Its record of earlier looks still counts toward the multiple-testing bar. **Current backtesting is the creation loop's judged rows** (E05).
- **Superseded:**
  - the August creation-loop batches and pilot records;
  - the retired paper engine's output (`artifacts/paper`, to 2026-08-05);
  - the March 2026 P&L and positions reports;
  - the April test inputs and the two `legend_CRYPTO` series;
  - the May 2026 live bot decisions and live state;
  - three September debug logs.
- **Size only:** the price bars (`data/cache/*.csv` and the Binance OHLCV bars, about 10 GB together), the 4.4 GB harness decisions file, older dated universe files, and register snapshots. Each series is pinned by its shipped provenance sidecar and vintage digest.

## How to read it

`EVIDENCE_INDEX.json` (or `.tsv`) has one row per item, including a row for every piece of evidence that does **not** exist. Each row carries:

| Field | Meaning |
|---|---|
| `source` | Original path, or the command that produced a tool output |
| `observation_time` | The file's mtime, plus the newest record's own timestamp where the record has one |
| `known_at` | The snapshot time |
| `release_at_snapshot` | The adopted release when the snapshot was taken |
| `release_in_records` | The release ids found in the record rows themselves, where the rows carry them |
| `schema_version` | Read from the record's own version field. `UNKNOWN (no schema field)` where it has none |
| `source_sha256` / `shipped_sha256` | Fingerprints of the original bytes and of the bytes shipped here. They differ only where a redaction or gzip applied |
| `records` | The line count of a `.jsonl` file |
| `exclusions` | Redaction counts, or why an item was left out |
| `verification` | One of the statuses below |

**Verification statuses:**

| Status | Meaning |
|---|---|
| `VERBATIM_COPY` | The bytes are the original's |
| `REDACTED_COPY` | The original, with only the redactions listed in `exclusions` |
| `DERIVED_TOOL_OUTPUT` | The estate's own tool, run at snapshot time. Context, not original evidence |
| `DERIVED_FROM_RELEASE_CODE` | One file: the effective cost schedules, serialised by the release's own code |
| `UNKNOWN` | The evidence is not held in the estate |
| `UNMEASURED` | The store or measurement exists in design, but nothing has been recorded in it |
| `ACCESS_BLOCKED` | The source exists but could not be reached |
| `NOT_APPLICABLE` | Absence is the normal state (a lock file present only while something runs) |
| `EXCLUDED_AVAILABLE_ON_REQUEST` | See "How it was built" above |

**File forms:**
- `.gz` files are lossless gzip of the (scrubbed) original.
- `.tar.gz` files hold many small original files, each scrubbed as text.

## Where each store went

| Area | Contents |
|---|---|
| **E01 Runtime identity** | `RELEASE.json`; `release status` and `verify` (VERIFIED, 6,343 hashed files); every standing loop's process record (`data/daemon`); executor runs; the release's config and lock files; the release-acts chain; **`harness_runs.jsonl`**, which records which code (commit or release, loaded blobs, writer, python, distributions) wrote each health receipt, with its sources file; the release inventory |
| **E02 Authority** | ARCH-06 v1.7 (vault `01`), scenarios (`02`), decision records (`03`), `MILESTONE_LEDGER.md`, the goal contract v1–v5, the authority ladder, the question register with the Stage-1 criteria, the two control standards, the Sharia screening records (screened, not compliant), and the open rulings and provisionals listing |
| **E03 Market observation** | Market series; provenance sidecars for every cached series; the vintage ledgers (each publish's digest, bars and kept blocks); **corporate actions (`cache_splits`)**; fundamentals; built FX candles; minute bars; presample series; aux feeds; vintage residue; series records; the instrument catalogues and Kraken asset pairs; the universe, fabric ledger and prospecting stores; vendor validation |
| **E04 Economic truth** | The receipts chain of Kraken fills, captured fills, capture runs and voids, IBKR session observations, broker what-if commission previews, spread, book-walk and kappa measurements, **live probe order results**, the post-only probe, execution delay, the kill switch's effective state, and the cost registry and schedules as released |
| **E05 Creation** | The whole creation-loop store (`loop_state`: passes, failures, parked or excluded cells, events, progress, hunt allocation, data gate, the regime and bar loops' state), trials (kc4 pool, registration record, holdout reservations, PIT replays), gate verdicts, `STRATEGY_HISTORY.md`, break-tests |
| **E06 H45** | Sealed plant manifests, truth files, verdicts and run logs; the harness ledger (nightly receipts including H45); stage plants; judge calibration; the CL-748 measurement; the CL-880 forward-label artifacts; known failures |
| **E07 Paper execution** | The tester (frozen specs with spec hash, registry, T1 state, telemetry, T2 status and envelope, stage events, holder restatements), the forward stage stores, M14 gate runs, the conviction register |
| **E08 Learning** | Lessons and their resolutions, G3 resolutions, **adaptation proposals (`bg_proposals`, `bg_regime_proposals`)**, creation predictions, learner measurements, milestone scores, predictive signals, loop stages, funnel history, effective outcomes, opportunity traces |
| **E09 Assurance** | Test durations, the promotion chain and every nightly promotion log, every other health store (full assurance, freeze board, findings, false alarms, watchers, component checks), two internal audits, the M11 harness's paper-test output, and the external-audit *protocol* |
| **E10 Recovery** | The fault register and the whole vault `05-build`, `04-findings`, the whole governance store (close queue and runs, assignments, claims, dispatch, notices, session states, figure checks, backup runs), alerts (what was sent), the orphan check, the stall reader |
| **E11 Parameters** | The parameter list (207). The release's config is in E01 |
| **E12 Milestone and survival** | **Authorised capital:** GBP 10,000 per venue, loss limit L = 30% (`capital_framework.yaml`, in Hussain's words). **Operating expenditure:** GBP 100 a month for EODHD, hourly rate 0, from 2026-11-16 (`s42_running_cost.yaml`, ledger note 513b23c6). The commercial outcome model (ARCH-06 §5). Milestone scores |

## What does not exist (each is an index row)

- **E04**
  - Broker statements and confirmations, and cash movements: **UNKNOWN**, not stored. Kraken trade history is captured into the fill records; IBKR needs the gateway.
  - Current live positions: **UNMEASURED**. No live runner has run since May 2026. Paper positions are in E07.
  - IBKR fills and account state: **ACCESS_BLOCKED**.
  - The live order journal, broker reconciliation, the effective-versus-quoted record, and reconciled P&L: **UNMEASURED**, never written.
- **E05:** the population of eligible cells never examined is **UNKNOWN**.
- **E06**
  - **No sealed plant run after 2026-11-08** (the 11-22 and 11-29 logs are 0 bytes).
  - Forward-follow records: **UNMEASURED**.
  - Judge version per judged row: **UNMEASURED**. Code identity per health receipt is in E01.
- **E07:** a store of paper orders and abstentions is **UNMEASURED**.
- **E08:** independent improvement evidence is **UNMEASURED**.
- **E09**
  - Mutation testing: **UNMEASURED**.
  - A third-party audit: **UNKNOWN**.
  - A fresh full-suite collection: not run for this snapshot.
- **E10:** separate restoration receipts are **UNMEASURED**. Only 2 backup runs show a passing restore drill, and the newest shows none.
- **E11:** a complete registry with units, ranges, authority, expiry and consumers is **UNKNOWN**. Per-parameter sensitivity is **UNMEASURED**.
- **E12**
  - Runway: **UNMEASURED**. Criterion S1-6, "continuation economics", awaits its window, with 12 of 63 book dates recorded.
  - A dated milestone forecast: **UNMEASURED**. The current state is 1 of 7 Stage-1 criteria met.
  - Investor acceptance criteria as such, and alternative economic routes: **UNKNOWN**.

## Facts a reviewer should hold in view

- **The adopted release's promotion gate read FAIL.** It was adopted on ADD-1325, with Hussain's words "okay lets adopt" (`E01/release_acts.jsonl`). The 2026-11-28 promotion row lists its new failures.
- **The latest full assurance run** reads failing for CORRECT, GROUNDED and PRODUCTIVE.
- **The latest Stage-1 score (2026-11-29, contract v5)** reads 1 of 7 met:
  - **Not met (1):** the precision and recall gates, which failed on 2026-11-24.
  - **Awaiting the 63-book-date window (3).**
  - **Below floor (2).**
- **The creation loop's last pass was recorded on 2026-10-29.**
- **Live fills are small-notional Kraken fills, held unattributed by design.** IBKR has been unreachable.
- **Work committed on 2026-11-29** (CL-992's live execution record, CL-981, CL-961 and others) is on the working line but **not in the adopted release**.

## Sanitisation

**Redacted:**
- Venue trade, order and account id fields become `h:<12 hex>`, a salted sha256. The salt was discarded. The hash is stable within this snapshot, so files still join on it, but a hash chain over those rows will not re-verify.
- IBKR account numbers become `<ACCOUNT>`.
- Email addresses become `<EMAIL>`. These are commit-author addresses, mostly in the repo watch.
- Secret-shaped tokens become `<REDACTED…>`.
- The operator's home directory becomes `<HOME>`.

**Kept:** authority ids, commit hashes, file paths, IBKR contract ids (instrument identifiers), model version strings, and the names of environment variables (never their values).

**Not copied:** `.env` and any credentials store.

**Checked:**
- **Exact-value credential scan.** Every file, including those inside `.gz` and `.tar.gz`, was searched for the exact values of the estate's credentials: the Kraken API key and secret, the EODHD key, the Telegram bot token and the chat id. **None was found.** The only match was the IBKR gateway URL, a loopback address that the config itself notes is not a secret.
- **Pattern scan.** A scan for API-key and private-key patterns found only false positives, such as "ri*sk-*".

## Not substituted

- Nothing here is a generated summary standing in for an original.
- The tool outputs are marked `DERIVED_TOOL_OUTPUT`.
- The one serialised registry is marked `DERIVED_FROM_RELEASE_CODE`.
- This README and the index describe the files. They are not evidence.

## Reports

Dated reports written in answer to the review team's questions. Each one states its own observation window and grades every item.

| Report | Question | Observed |
|---|---|---|
| [`reports/R01_external_connections_2026-11-30.md`](reports/R01_external_connections_2026-11-30.md) | External connections requiring confirmation: Kraken, IBKR, EODHD, secondary source, infrastructure, LLM providers, backup | 2026-11-30 15:54-16:15 UTC, read-only, on the production machine |
| [`reports/R02_market_information_coverage_2026-11-30_DRAFT.md`](reports/R02_market_information_coverage_2026-11-30_DRAFT.md) | Missing or insufficiently verified market information, D01-D20 (DRAFT, verification in progress) | 2026-11-30 16:34-17:08 UTC, read-only, on the production machine |
