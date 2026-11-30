---
tags: [map, index]
---

# AMOS — vault map

Reference and thinking for the AMOS Stage-1 build. Code and evidence live in
the repo, not here — see [[CLAUDE]] for the split and why it matters.

## Start here

- **Building today?** → [[milestone-plan]]
- **What's blocking?** → [[open-items]]
- **Need the governing rule?** → [[00-ARCH-06-index]]
- **What's a term mean?** → [[glossary]]
- **Which regime component does what?** → [[regime-components]] (a pointer note; every figure lives in the repo)
- **Sharia status?** → [[S43-G1-redefinition-and-G1-CERT]], then
  [[sharia-governance-2026-07-30]]. **Read the `MILESTONE_LEDGER.md`
  governance addenda first for whether any of it is in force** — these notes
  are narrative and sourcing, never the record of ratification. AMOS is
  **Sharia-screened, not Sharia-compliant**: no authority has ruled on any
  instrument and `ruling_authority` is empty on every record.

## The programme in one paragraph

A Shariah-screened crypto trading system (BTC-USD on Kraken, **672 passing
tests** as of 2026-07-30, three strategies tested and all killed, validated
edges: zero) is being
brought up to the ARCH-06 v1.6 architecture, which is almost entirely
governance and evidence discipline. Stage 1 is a conformance gate, not a
profitability gate — a run that correctly refuses to trade is a pass, and a run
that earns money while breaching its exposure ladder is a fail. **No capital at
any point in Stage 1.**

## Structure

| Folder | What's in it |
|---|---|
| `01-architecture/` | ARCH-06 v1.6 — 50 sections, one note each |
| `02-scenarios/` | 176 scenarios, 44 families, domains A–K |
| `03-decisions/` | DR01, DR02, FIX1–FIX4, D7 |
| `04-findings/` | Findings register, stress findings |
| `05-build/` | Milestone plan, open items, per-milestone notes |
| `06-reference/` | Glossary, gap analysis, Stage-0 tool docs, **testing arsenal**, **run order**, **regime components** |
| `07-journal/` | Dated working notes |

## Reference notes worth knowing exist

Added to the map 2026-08-26 — all three existed and none was reachable by
browsing, which is the same failure as a capability nobody can find.

| Note | Answers |
|---|---|
| [[strategy-testing-arsenal]] | Which of §18's validation requirements the estate can currently meet, and which it cannot |
| [[strategy-run-order]] | What must be true before backtest, paper or live |
| [[regime-components]] | What the regime estate is, what each piece answers, what is unscored |

**None of them lists file paths.** Code lives in the repo and changes with it;
copying paths here creates a second source of truth that drifts, which is
R-002. To find the code, run `capability_inventory.py --check <term>` from the
repo — it is generated on every invocation and cannot go stale.

## The three things that gate everything

1. **R-002 — the live cost contradiction.** Two disconnected cost sources exist
   in the code right now. Milestone 1 closes it tactically, Milestone 4
   permanently. Until then, every decision the system produces is plumbing
   proof, not edge evidence.
2. **The Sharia authority is unnamed.** Longest lead time in the programme,
   cannot be self-appointed, and the eligibility registry structurally cannot
   reach APPROVED without it. Start this in parallel from day one.
3. **v4 is not frozen.** Mechanism, counterparty and kill thresholds are
   unratified in `STRATEGY_HISTORY.md`. No strategy testing until all three
   freeze-block boxes are signed and dated.
