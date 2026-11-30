---
tags: [architecture, arch-06, sharia, gates]
section: 43
status: ratified
---
---

Last substantive edit: 2026-07-30

# §43 companion — G1 redefined, G1-CERT added, G5's precondition wired

> **This note is narrative and sourcing detail. It is not the record of
> whether any of it is in force.** That record is `MILESTONE_LEDGER.md` in the
> repo — dated, git-tracked, append-only. Governance addenda 1–5 of
> 2026-07-30 cover everything below. A vault note describing a decision is not
> confirmation the decision took effect; see the amendment's §8.

Canonical text: [[S43-governance-gates]] · Framework: [[DR02-interim-sharia-screening-framework|Interim Sharia Screening Framework]]
Source amendment: [[ARCH06-Amendment-Sharia-Screened-Compliant-Split]]
Evidence: [[AMOS-approval-pack-v1.0-ported]] · Build notes: [[sharia-governance-2026-07-30]]

---

## The two claims

| | Sharia-**screened** | Sharia-**compliant** |
|---|---|---|
| Asserts | instruments evaluated against a named, versioned, published standard, applied consistently and documented | a qualified Sharia authority reviewed *these* instruments and ruled them compliant |
| Who can make it true | engineering, applying a published methodology mechanically | only a named, appointed Sharia authority (§14 bars AI; §12 reserves it) |
| Needs `ruling_authority` | no | yes — it is the only thing that populates it |

AMOS asserts **screened**. It has never been entitled to assert compliant, and
until 2026-07-30 the README said it anyway.

## The three gates, and what each actually tests

**G1 — screening.** Every instrument in the traded universe carries a
screening record: a named, versioned, sourced methodology, evidence tier
S1–S4, recorded in the eligibility registry. **Does not require
`ruling_authority`.** Satisfiable by engineering, and as of 2026-07-30 it is
satisfied — the interim BTC-USD/Kraken record is `SCREENED` with the Approval
Pack stored as its `source_ref`.

**G1-CERT — certification.** Required before "Sharia-compliant" is asserted to
anyone outside the engineering team. **Claim-triggered, not stage-triggered** —
this is the load-bearing design choice. Tying it to Stage 4 would have put it
past the edge of anything built (Stage 4/A5 is deferred with no path), and it
runs backwards: the authority ladder escalates review as risk escalates, so
gating certification at the top would give the highest tier the *least* Sharia
scrutiny.

Currently **dormant, not satisfied** — a distinction worth holding. It blocks
nothing because its trigger has not fired, not because it has been met. It
would fire the moment outside capital enters or the claim is made externally.

**G5 — capital.** DR02's clause: *"G5 shall not pass while the maximum
unverified-hold period is unset. A condition on the gate, not a reminder."*
Wired 2026-07-30; it had existed only as a sentence in a decision record.

## Why G5 and not "Stage 2" generally

DR02's R3 defers the hold period on a stated basis — *no capital is deployed
before Stage 2; a paper position holds no asset and earns no income, so there
is nothing to divest and nothing to purify.* **G5 is the gate that authorises
non-zero capital**, so it is the precise moment that basis expires. Not G4,
which per FIX3 D2 authorises the operating mode and confers no capital
authority. Anywhere else fires too early — blocking work R3 permits — or too
late, which is the failure DR02 names.

## The interim override, in force to 2026-11-30

Wiring G5 put the Sharia authority appointment (open item #1, no target
milestone) on the critical path to **Stage 2**. Directed to unblock through
Stage 3, the governance authority chose an interim override over amending
DR02 or removing the condition.

**It is not a Sharia ruling and is built so it cannot be mistaken for one.**
`InterimHoldPolicy` carries `accepted_by`, never `ruling_authority`; nothing
about it touches any eligibility record. Writing a CTO's name into
`ruling_authority` would be the "Mr. Mufti" defect in a different hat.

- **30 days** — sourced from Approval Pack §6's escalation threshold, not
  chosen by engineering.
- **Expires 2026-11-30** — Approval Pack §7's four-month review, which is also
  the interim eligibility record's own expiry, so the override cannot outlive
  the screening record it rides on.
- **Own-capital-only, enforced.** The basis is that the person bearing the
  risk is the person accepting it — the same boundary G1-CERT draws. External
  capital voids it and only a ruling will do.
- **Every pass is recorded**, on a `notes` channel separate from refusal
  reasons so it cannot affect the verdict: `G5_PASSED_ON_INTERIM_OVERRIDE …
  NOT a Sharia ruling`. A pass on an override and a pass on a ruling must
  never look identical in an audit trail.

## The "Mr. Mufti" guard

The Approval Pack names its adjudicator as **"Mr. Mufti"** — two honorifics
and no person, no affiliation, no credentials. `ruling_authority` now refuses
that shape outright, requiring `<name>, <credential or affiliation>`. Strict on
purpose: every record carries `None` today, so the only string this can ever
reject is the first real one somebody enters — the one occasion strictness is
worth having and the one occasion nobody will want it.

`CERTIFIED` additionally requires a note confirming the named authority
reviewed *that* instrument, which stops certification being manufactured by
adding a name to an existing engineering-judgment record.

## Current position

| | |
|---|---|
| Claim asserted | screened, to nobody outside engineering |
| `ruling_authority` | empty on every record |
| G1 evidence | **complete** |
| G1-CERT | dormant — trigger has not fired |
| G5 | passes on the interim override to 2026-11-30 |
| Gates conferred | **none** — `gates_passed: []`, Stage 0 |

**Evidence-ready is not passed.** Conferring a gate is a governance act
recorded in `config/system.yaml`; nothing in the registry or the model can
perform one.

## Open

- **Open item #1** — Sharia authority appointment. Not resolved, only off the
  Stage 2 critical path until 2026-11-30.
- **Purification** — still a stub. DR02 carried item 4 outstanding; Approval
  Pack §7's interim hierarchy is not wired to anything.
- **Outside capital and G1-CERT** — §7 says it triggers alone; §2 read alone
  would allow it under a screened-only claim. §7's default implemented as the
  conservative reading. Unresolved.
- **`SCREENED` at evidence tier S1** — unreachable under §4's "S2 or above"
  read numerically. No S1 record exists, so nothing is blocked.
