# DRAFT — ARCH-06 Amendment: the derived-computation layer (§15 / §31)

**Status: RATIFIED by Hussain, 2026-09-10** (repo MILESTONE_LEDGER.md
addendum 245 — the ledger entry is the record of ratification, per the
standing rule; this line is the pointer). Drafted the same day by
Claude Code under the §51 route on the three-corpus review's finding
C5 (addendum 243); file renamed from its DRAFT- name in the
ratification act.

## The gap (§51.1 grounds — the architecture is silent)

Two repo packages compute every derived quantity the decision path
consumes, and no section governs them:

- `adaptive_apex/features/` — feature engineering over canonical series.
  §15 requires "derived objects are versioned" and §31 COMP-004 owns
  "transformation", but no section names a feature layer, its
  correctness obligations, or its resolution discipline. **Open finding
  #5 (findings register Part 3: R-BV-1 — replay paths fabricated a
  second resolution from one series, invalidating two strategies' runs)
  happened exactly here, in the ungoverned seam.**
- `adaptive_apex/indicators/` — stateful rolling indicator computation.
  Zero governance anywhere: the only literal "indicator" in the 53
  architecture files is §21's `CONFLICTING_INDICATORS` reason code.

## Proposed clause (one paragraph, amending §15; cross-referenced from §31 COMP-004)

> **§15.x Derived computation.** Every derived series or feature —
> indicator, transform, aggregate — is a versioned derived object
> (existing §15 rule) computed by a named engine whose inputs, resolution
> basis and warm-up are declared per computation. A derived quantity
> carries the resolution of the series it was computed from and may
> never fabricate a resolution its inputs do not have (this codifies
> ledger ruling R-BV-1, ratified 2026-08-13, addendum 44). Derived
> computation is governed by COMP-004's ownership and §37's test
> obligations; a derived engine without declared inputs and warm-up is
> nonconforming.

## What ratification changes

`features/` and `indicators/` move from PARTIAL/UNGOVERNED to GOVERNED
(§15.x + §31 COMP-004) in `config/governance_register.yaml`; the H35a
scanner's findings for them clear with the section basis; R-BV-1 gains
its architecture home.

*Evidence for §51: the review record (addendum 243), finding #5's
history, and the register's C5 table. Nothing in this draft changes any
check, threshold or criterion — it names an owner for an ownerless
layer.*
