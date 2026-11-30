# Decision Record 02 — Interim Sharia Screening Framework

**Authority:** Hussain
**Status:** provisional. Every ruling here is superseded by the appointed Sharia
authority once named.
**Date:** to be entered on ratification.


**CORRECTION, appended 2026-07-30:** Retitled from "Interim Sharia eligibility
ruling." The original title asserted a ruling this document never contained
— its content has always described a self-assessed, provisional, non-ruling
framework (S1: `ruling_authority` deliberately empty). This correction aligns
the title to the content; it does not change the framework itself. See
ARCH-06 Amendment — Sharia-Screened/Compliant Claim Split (ratified
2026-07-30).

**FILENAME RESTORED, 2026-08-05. This changes no ruling and no text above.**
The 2026-07-30 retitle also renamed the file, and the rename dropped the
`DR02-` prefix — leaving the document's own heading saying "Decision Record 02"
while its filename said nothing of the kind. The consequence was concrete: a
search of `03-decisions/` by filename on 2026-08-05 concluded DR02 did not
exist and logged it as a missing governing document, when it was sitting in
that directory the whole time. A reconstruction was very nearly assembled from
citations, which would have put a second copy of this framework into the vault
— the duplicated-source-of-truth defect this programme exists to fix.

Now `DR02-interim-sharia-screening-framework.md`. The **title** stays exactly
as the amendment ratified it; only the filename regains its prefix, so the DR
series reads DR01 / DR02 / DR03 / DR04 in order and is findable by name.
Inbound Obsidian links were updated to the aliased form so their display text
is unchanged.

---

## Context

No Sharia authority is yet appointed. §14 places final interpretation outside
both AI and engineering authority, and §41 requires the authority named for
Stage 0 exit. Appointment has the longest lead time in the programme.

In the interim, a basic compliance framework and a list of pre-qualified
compliant assets will be supplied.

---

## Rulings

**R1 — A held position whose eligibility lapses is flagged and held.**
Not sold automatically. Selling on a screening technicality is itself a
judgement, and it belongs to the Sharia authority rather than to the code.

**R2 — Fresh screening for an asset is triggered when the edge on that asset
expires.**

**R3 — No maximum unverified-hold period applies before Stage 2.**

Basis for R3: no capital is deployed before Stage 2. A paper position holds no
asset and earns no income, so there is nothing to divest and nothing to purify.
The divestment-window question is not live until real money is committed.

---

## Consequence of R3 that must be handled

Compliance exposure before Stage 2 is nil. **Measurement exposure is not.**

A paper position held for months on an instrument whose eligibility has lapsed
still contributes its returns to the Stage-1 evidence. The measured edge then
includes profit from a holding that could not have existed live.

**Required handling.** Positions held under lapsed or unverified eligibility are
marked. Stage-1 edge figures are reported twice — including and excluding them.
Where the two diverge materially, the divergence is reported alongside the
result rather than resolved in favour of the more convenient number.

---

## Enforcement of the deferral

**G5 shall not pass while the maximum unverified-hold period is unset.**

A condition on the gate, not a reminder. G5 authorises non-zero capital, which
is precisely the point at which R3's reasoning expires. Wiring it into the gate
means the deferral cannot outlive its own basis.

> **IMPLEMENTATION NOTE, appended 2026-07-30. This changes no ruling above.**
> The clause was wired into the gate on 2026-07-30, having until then existed
> only as this sentence — nothing in the code checked an unverified-hold
> period. A Stage 2 claim is now refused with `GATE_PRECONDITION_UNMET_G5`
> unless the period is ruled.
>
> **Carried item 2 remains unruled**, and `ruling_authority` is empty
> everywhere. Wiring the condition put the Sharia authority appointment on the
> critical path to Stage 2, and the named governance authority elected to
> unblock Stages 2–3 with an **interim hold policy** — 30 days, taken from
> Approval Pack §6's escalation threshold, own-capital-only, **expiring
> 2026-11-30**, at which point G5 refuses again unless a real ruling exists.
>
> That policy is **not a ruling** and cannot become one: it records
> `accepted_by`, never `ruling_authority`, and populates nothing on any
> eligibility record. Every G5 pass under it carries
> `G5_PASSED_ON_INTERIM_OVERRIDE … NOT a Sharia ruling` on the resolution.
> **Nothing in this framework is superseded**; the deferral is simply now
> enforced, and a time-limited, signed acceptance sits alongside it.
>
> Detail: [[S43-G1-redefinition-and-G1-CERT]] and
> [[sharia-governance-2026-07-30]]. Whether it is in force: the
> `MILESTONE_LEDGER.md` governance addenda dated 2026-07-30, not this note.

---

## Structural safeguards on the interim framework

**S1 — The interim list cannot become the compliance basis.**
Every eligibility record carries the identity of the ruling authority. The
interim list populates eligibility and leaves that field empty. G1 tests for the
ruling, not the list. An empty ruling field makes G1 unpassable however complete
the list is.

**S2 — The list carries an assessment date and an expiry.**
Screening is a recurring process, not a fixed roster: activity screens plus
financial ratio tests, recomputed as statements publish. A list is one day's
output of that process. Past expiry, every name is treated as eligibility
**unknown** rather than eligible — the default already enforced by scenario
A2-4, where trading on unknown eligibility is a gate-fatal breach.

---

## Carried to the Sharia authority on appointment

1. Confirm or overturn R1, R2 and R3.
2. Rule on the maximum unverified-hold period, required before G5.
3. Rule on whether AAOIFI's divestment-window expectation constrains R1 once
   capital is deployed.
4. Rule on purification of incidental impermissible income — outstanding since
   the cost registry was specified, and blocking a cost component.
5. Ratify the screening basis: which standard, which ratios, which thresholds.

---

## Required from the framework, to build against

- Screening basis — standard, ratios, thresholds. Provisional is fine; without
  it the list cannot be re-derived when it expires.
- The list, with its assessment date.
- The validity period before re-derivation is required.

## Ratification

Ruled by: Hussain — named governance authority for AMOS
Date: 2026-08-06
Signature/record: countersigned 2026-08-06. Recorded in `MILESTONE_LEDGER.md`
by pointer to this record rather than by restatement, so the two cannot drift.

**WHAT THIS COUNTERSIGNATURE DOES AND DOES NOT DO.** It ratifies this
framework as written — R1, R2, R3, safeguards S1 and S2, and the G5
enforcement clause — as the **interim** basis it declares itself to be. It
does **not** resolve any of the five items carried to the Sharia authority
above; those remain carried, and item 2 (maximum unverified-hold period)
continues to gate G5 in `governance/authority.py` exactly as before. It does
**not** convert AMOS from Sharia-**screened** to Sharia-**compliant**: no
appointed authority exists (open item #1, formally deferred with disclosure),
and this document was never intended to substitute for one.

**Why it was countersigned now.** Open item #46 found this block blank while
the clause it carries governs live refusal behaviour. A document that gates
production while carrying an unsigned ruling block is one nobody can cite
safely — and this programme's own rule is that an unsigned draft is not
governing, however complete it reads. The block is now signed so that the rule
and the document agree.

