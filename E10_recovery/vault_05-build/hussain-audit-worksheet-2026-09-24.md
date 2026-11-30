---
tags: [build, governance, audit-worksheet]
---

# Hussain's audit worksheet — 2026-09-24

**Built from `open-items.md`'s own `Owner` column, not from judgement.**
23 open item rows are owned by Decision / Architecture / Operator / External,
plus 5 unratified governance calls. **They collapse to 7 questions + 5 calls.**

**Read this first:** row-level open/closed state is **NOT VERIFIED here.** A
phrase-grep of the ledger cannot settle it — the phrases are mine, not the
ledger's, and that exact over-literal matching produced five near-false claims
on 2026-09-24. **Before ruling any row, grep the ledger for its SUBJECT.**
Corrected count: I first told Hussain ~19; it is 23 + 5. The first count
missed mixed-owner rows such as *"Engineering / Decision"*.

---

## ⚡ RULE THESE TWO FIRST — they gate work that is otherwise READY NOW

**G-1. Does cost sizing get a real notional, or stay a config placeholder?**
*Row: governance table, raised M4, default "Config value, flagged in report",
**unratified.*** Its own text: *"sizing happens after cost estimate today."*
**But the whole fabric-to-creation design is cost per instrument AND SIZE** —
cost now depends on size, so the order is reversed from what this row assumes.
**Blocks: items 1–10.** *One line for a decision: do we price a strategy at a
declared notional (and which), or keep a placeholder and flag it in the report?*

**G-2. Is `account_class` still a single value?**
*Row: governance table, raised M4, default "One tier exists today",
**unratified.*** **R3's closure may have invalidated the default** — parking
USD 20,000 on Kraken to buy Tier 3 IS a second tier, and `account_class` is a
resolution key in `cost_registry`. **Blocks: item 26, and the registry's key
shape.** *One line: does Tier 3 become a second `account_class`, or a dated
version of the existing one?*

---

## THE SEVEN QUESTIONS THE 23 ROWS COLLAPSE TO

**Q1. Is §46.2's effective-N floor reachable at all, or does the architecture
need amending?** — rows **#28, #50, #55, #58** (4 rows, one question). #58
measured that effective N *"swings 3.3x at constant coverage and moves in the
wrong direction"*; #55 that the floor of 80 is *"arithmetically unreachable at
FULL coverage unless ICC <= 0.40"*; #50 that a rate-based ICC *"cannot be
satisfied by a suite of deterministic single-run oracles."* **#55's owner cell
is struck "Withdrawn" — verify before ruling.** Owner: architecture. *This is
§51's amendment route, not a build.*

**Q2. Four scenarios cannot score because Apex places no orders — what
happens to them?** — rows **#54, #56, #57**. #56 needs *"a real fill whose
effective spread genuinely diverges from the quoted spread"*, which needs live
trading. **#57 carries a struck clause already corrected 2026-08-07 — verify.**
Owner: architecture / operations.

**Q3. What do we do about instruments with no measured cost schedule until the
login lands?** — rows **#8, #20, #36**. #36: *"blocks feasibility item 7 for
all 18 non-crypto wave-1 candidates."* #8: nothing dated before 2026-05-31 can
be priced. **Partly answered already** by the band disposition and R1's
interim closure — **check the ledger first.**

**Q4. Do we buy IBKR's market-data subscription, and where does its config
live?** — rows **#38, #41**. Pure operator: a purchase and a config home.
Sits with the deferred gateway login.

**Q5. Which authority model governs, and which architecture rows get
ratified?** — rows **#11, #15, #16, #35, #42**. #16: *"Two different authority
models are in play, and it is undecided which governs."* #15 exists only to
record that a number was never ratified. Owner: architecture.

**Q6. ETH — screening and data.** — row **#21**, owner **External**: the same
Sharia authority. **Not yours or mine to decide**; yours only to commission.

**Q7. Four singletons.** **#6** scenario code collision (D/E/G family codes
clash with design codes) · **#7** the registry's 80bps is a measured FLOOR,
not the figure · **#13** the kill-switch scope mechanism is built but unwired ·
**#19** scenario coverage is 7 of 136 against what the plan promises M14 ·
**#24** three of five signatures outstanding on §18's freeze block.

---

## THE REMAINING THREE GOVERNANCE CALLS (not in today's path)

**G-3.** A4 conferred by G6 alone, no earlier gate (FIX3 D1) — now implemented,
unratified.
**G-4.** RECOVERY modelled as an *environment* triggering an A0/Observe
override.
**G-5.** Which universe scenarios are not-applicable at single-instrument
scope.

*Also on the table and NOT yet in open-items — which is itself the argument for
one register:* **the cost-and-paper workstream's milestone home** (item 37b),
and **whether the three 05-build files become renders of one generated
register** (item 37).

---

*Generated 2026-09-24 from `open-items.md`. This worksheet is a VIEW; the
ledger is the record. Nothing here is a ruling and nothing here was decided.*
