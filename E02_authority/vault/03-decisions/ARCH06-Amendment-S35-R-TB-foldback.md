# DRAFT — ARCH-06 Amendment: R-TB-1..4 fold-back into §35/§15

**Status: RATIFIED by Hussain, 2026-09-10** (repo MILESTONE_LEDGER.md
addendum 245 — the ledger entry is the record of ratification, per the
standing rule; this line is the pointer). Drafted the same day by
Claude Code under the §51 route on the three-corpus review's finding
C5 (addendum 243); file renamed from its DRAFT- name in the
ratification act.

## The gap (§51.1 grounds — ratified rulings with no architecture home)

The `adaptive_apex/series/` layer — the N-timeframe foundation every
backtest and decision reads through — is governed in practice by four
rulings that exist ONLY in the repo ledger, with zero vault presence:

- **R-TB-1** — bar-duration basis: a series' resolution is a verified
  property of its bars, never an assumption from its label.
- **R-TB-2** — the resolution vocabulary derives from the interval, not
  an enumerated list.
- **R-TB-3** — cross-timeframe alignment: which bars a decision may see
  (close-not-stamp discipline).
- **R-TB-4** — source provenance per series: declared interval plus a
  mandatory verification check.

(Ledger provenance: MILESTONE_LEDGER.md addenda of 2026-08-14 era;
ruling texts carried in `governance/ruling_register.py` and implemented
across `adaptive_apex/series/`.)

The architecture that claims to govern data (§15) and canonical objects
(§35) says nothing about any of them — a reader of the vault alone would
not know the estate's most load-bearing data discipline exists.

## Proposed clause (amending §35; §15 gains a one-line pointer)

> **§35.x Series resolution contract.** Every canonical series carries a
> VERIFIED resolution (bar-duration basis, R-TB-1) drawn from a derived
> vocabulary (R-TB-2); cross-timeframe visibility follows the alignment
> rule (a decision sees only bars whose close precedes it, R-TB-3); and
> every series declares source provenance with a mandatory verification
> check (R-TB-4). The four rulings' ledger texts govern; this clause is
> their architecture anchor, not a restatement — where wording differs,
> the ledger ruling wins.

## What ratification changes

`series/` moves from PARTIAL to GOVERNED in
`config/governance_register.yaml`; the vault stops being silent on the
load-bearing part; the anchor deliberately DEFERS to the ledger texts so
no second copy can drift (the R-002 lesson applied to rulings).
