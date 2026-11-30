Last substantive edit: 2026-07-30 — first port from the v1.0 `.docx`.

# Approval Pack v1.0 — ported source content (SCREENED evidence)

**Primary source:** `03-decisions/AMOS_Sharia_Advisory_Board_Approval_Pack_v1.0.docx`
**Version:** 1.0
**Ported:** 2026-07-30, per the ratified ARCH-06 amendment (screened/compliant
claim split), work-order task 2.
**Cited by:** `adaptive_apex/compliance/eligibility_registry.py` →
`APPROVAL_PACK_SOURCE_REF`, which is the `source_ref` on the interim
BTC-USD/Kraken record.

> **What this document is, and is not.** It is the stored, versioned
> methodology that makes a registry record `SCREENED` — factual, referenced,
> and requiring no external ruling. It is **not** a certification and does not
> populate `ruling_authority`. Every record sourced from it is `SCREENED` and
> `INCOMPLETE` on certification. See "Why nothing here reaches CERTIFIED"
> below.

The pack's own scope statement agrees: *"Approval is methodology- and
route-specific, not a blanket certification of every named asset."*

---

## Why nothing here reaches CERTIFIED

The pack names its adjudicator as **"Mr. Mufti"** — two honorifics and no
person. No institutional affiliation, no credentials, no verifiable identity.
§15/§16's signature blocks are therefore **deliberately not ported** as
`ruling_authority` input, and `_validate_ruling_authority` in the registry now
refuses that shape of string outright, so the gap cannot be closed by
accident later.

This is not a criticism of the pack's substance, which is detailed and
usable. It is the distinction the whole amendment exists to hold: a document
can carry a complete methodology (which makes records `SCREENED`) without
carrying a ruling from an identifiable authority (which is what `CERTIFIED`
would need).

---

## §4 — Interim equity screening methodology

| Test | Threshold | Treatment |
|---|---|---|
| Prohibited principal activity | any material principal involvement | REJECTED |
| Non-permissible revenue / total revenue | < 5% | pass below threshold |
| Interest-bearing debt / total assets | < 33% | pass below threshold |
| Conventional cash and interest-bearing instruments / total assets | < 33% | pass below threshold |
| Cash plus receivables / total assets | < 50% | pass below threshold |

Operational warning levels (short of failure): non-permissible revenue 4%,
interest-bearing debt 30%, conventional cash 30%, cash plus receivables 47%.

Rules attached to the thresholds:

- External lists establish **source-confirmed candidate status**, not
  permanent live approval.
- Where reliable data exist, the house calculation is performed before live
  admission.
- Unknown or materially conflicting inputs create **REVIEW**.
- **Threshold equality fails** — a ratio must remain strictly below the limit.

*Not currently exercised by Apex: the traded universe is BTC-USD only, and
these are equity ratios. Ported because the registry cites this pack as its
methodology, and a source cited in part is not a source.*

## §5 — Eligibility registry and tradability test

Registry states and their effect on **new** exposure: APPROVED permitted
subject to route and risk checks; CONDITIONAL permitted only if all conditions
pass; REVIEW, BLOCK_NEW, HUMAN_ACTION_REQUIRED, REJECTED and EXPIRED all
blocked; LEGAL_FREEZE restricted according to law.

Five mandatory levels — underlying asset, instrument, contract, venue and
account, possession rule. **Any failed or unknown level blocks new exposure.**

Also: no registry record → raise and block; expired → block new exposure; S5
unresolved evidence → block regardless of stored status; every decision
carries assessment date, expiry, conditions, sources and reason codes.

### Diff against the code — one substantive divergence, and the code is stricter

The work order asked for this to be diffed rather than assumed identical. The
status model, the five levels, the raise-on-absence rule, the expiry rule and
the S5 rule all match `compliance/eligibility_registry.py` exactly. One
clause does not:

> §5: *"APPROVED requires a named recognised ruling authority **or named AMOS
> house determination**."*

The code permits no such second route. `register()` refuses APPROVED unless
`ruling_authority` is populated, full stop. **DR02's safeguard S1 is why** —
*"the interim list cannot become the compliance basis"* — and a named house
determination reaching APPROVED is precisely the door S1 closes. DR02 is the
ratified interim framework, the code implements it, and the divergence is in
the conservative direction. **Left as-is; flagged for the appointed authority
to reconcile.**

## §6 — DR02 interim operating rulings

| Ruling | Approved operating treatment |
|---|---|
| R1 — status lapse | Flag and block new exposure; **never auto-sell**; report and recommend human action |
| R2 — re-screening | Re-screen at expiry and material change. Edge expiry may cause research demotion but does not itself change Sharia status |
| R3 — paper/shadow hold | No financial holding-period limit because no asset is owned; evidence must identify unverified positions |
| Live unresolved verification | Target resolution within 10 business days; mandatory escalation at 30 calendar days |
| Confirmed breach | Apply approved reclassification/disposal guidance; **no automatic sale** |

R1, R2 and R3 match DR02 and the code (`no_auto_exit`, the expiry rule, the
tri-state answer). The two live-verification deadlines — 10 business days,
30 calendar days — are **new relative to DR02**, which left the
unverified-hold period unset and made G5 unpassable until it is set. They are
not wired anywhere: DR02's G5 condition still stands, and whether these
figures satisfy it is the appointed authority's call, not engineering's.

## §7 — Interim purification methodology

1. Use a current company-specific purification factor from an approved source
   where available.
2. Otherwise calculate verified impermissible income ÷ total revenue and apply
   it to cash distributions received.
3. Temporary fallback where reliable company-specific data are unavailable:
   **5% of cash distributions**.
4. Unwanted broker interest: **quarantine 100%**.
5. **Unknown purification is not assumed to be zero.**
6. Capital gains are not automatically purified unless a specific
   status-change rule or ruling requires it.

Requested as the interim proof-of-concept methodology up to £10,000, subject
to review at the first four-month review or earlier on a material case.

This is what settles the amendment's §6 open question on
`PurificationPolicy` — the obligation stands under *screening*, and is not
deferred to G1-CERT. See the docstring on `compliance/purification.py`.

## §8 — Crypto methodology and initial pathway

Method: assess recognised asset, utility or network right; assess dominant
purpose and actual use; exclude embedded guaranteed interest claims and
dominant interest-lending or gambling models; exclude leveraged, inverse and
synthetic token structures; **separate spot ownership from staking,
delegation, lending, Earn, wrapping and derivatives**; approve exact custody,
venue and possession route; re-screen following material protocol or
governance change.

| Asset group                                         | Interim treatment                                                                                                                 |
| --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| BTC, ETH, XRP, SOL, ADA, LINK, AVAX, DOT, ATOM, XLM | Eligible for **S3 CONDITIONAL** spot-route registration **where the recognised national ruling and exact venue route are stored** |
| ICP, SUI, RENDER, DOGE                              | Research and SHADOW_ELIGIBLE only, pending asset-specific determination                                                           |
| Staking, delegation, lending, Earn                  | Not covered by spot approval; disabled pending separate ruling                                                                    |
| perpetuals, leveraged or synthetic tokens           | Outside the initial ring fence                                                                                                    |

**Why the BTC-USD record stays S4 and not §8's S3.** The S3 tier is
conditional on the recognised national ruling *and* the exact venue route
being stored. Neither is. S4 — a recorded house determination, time-limited
and reviewable — remains the honest tier, and claiming S3 on the strength of
BTC appearing in a list would be the same error in miniature that the whole
screened/compliant split exists to correct.

---

## Not ported

- **§15/§16 signature blocks** — see "Why nothing here reaches CERTIFIED".
- **§9–§14, §11's ring fence, §12's licensing controls** — operational and
  governance material, not registry evidence. Read the `.docx` for these.
- The pack's **§1 D-01…D-10 decision list**, which records what was *asked*
  of the adjudicator rather than what was ruled.

## Related

[[DR02-interim-sharia-screening-framework|Interim Sharia Screening Framework]] · [[ARCH06-Amendment-Sharia-Screened-Compliant-Split]]
