Last substantive edit: 2026-07-30

Last substantive edit: 2026-07-30

# ARCH-06 Amendment Draft — Sharia-Screened / Sharia-Compliant Claim Split

**Date drafted:** 2026-07-30
**Status:** RATIFIED — 2026-07-30. See Ratification block at end of document.
**Prepared by:** Claude, verification counterpart — per §14, this drafts the
*mechanism*; it does not make the Sharia-interpretive calls embedded in it.
Those are marked explicitly below and remain open.

---

## 0. What this changes, in one sentence

AMOS stops asserting **"Sharia-compliant"** as its default operating claim and
instead asserts **"Sharia-screened"** — a factual, referenced, non-religious
claim that requires no external ruling — reserving **"Sharia-compliant"** for
the specific point (if any) where the claim is relied on by anyone outside
the engineering team, independent of trading stage or authority tier.

## 1. Why this is decoupled from stage, not tied to Stage 4

Stage 4 / A5 is recorded in the Milestone 6 ledger entry as **deferred, no
path built** — encoding it as the certification trigger would place the
requirement past the edge of anything currently built or scheduled, which is
functionally equivalent to removing it. It also runs backward: the
authority/stage model escalates review as risk escalates; gating
certification on the top of that ladder would mean the highest-authority tier
gets the *least* Sharia scrutiny, not the most.

Certification should therefore be triggered by **what claim is being made and
who relies on it**, not by which technical stage or authority tier Apex has
reached. Confirmed: Stage 3/A4 micro-live trading involves the architect's own
capital only, at every stage currently planned. On that basis, "screened"
remains the honest and sufficient claim through Stage 3/A4 without requiring
an amendment specific to that stage — no external party is exposed to the
claim, so no external ruling is owed to anyone at that point.

## 2. The two claims, defined

| | Sharia-Screened | Sharia-Compliant |
|---|---|---|
| **Asserts** | Instruments were evaluated against a named, versioned, publicly available standard (e.g. AAOIFI Standard 21), applied consistently and documented with references. | A qualified Sharia authority (scholar or board) has reviewed these specific instruments and ruled them compliant. |
| **Who can make this true** | Engineering, applying a published methodology mechanically. | Only a named, appointed Sharia authority. §14 bars AI from this; §12 reserves it to human governance — specifically religious/regulatory authority, not engineering sign-off. |
| **Requires `ruling_authority` populated** | No. | Yes — this is the only thing that populates it. |
| **Where it may appear** | Internally, and in any external material, as long as it is not misrepresented as certification. | Only once the registry, DR02, and every external-facing document agree it is true. |

## 3. ARCH-06 / FIX3 amendment — §43, G1 redefined

**Current (as verified against the codebase and M5 ledger entry):**
> G1 approves Sharia methodology and instrument scope.

**Proposed:**
> **G1 (redefined):** Approves that each instrument in the traded universe
> carries a Sharia **screening** record — a named, versioned, sourced
> methodology consistently applied — recorded in the eligibility registry with
> evidence tier S1–S4. G1 does **not** require `ruling_authority` to be
> populated, and does not by itself authorize the claim "Sharia-compliant."
>
> **G1-CERT (new, claim-triggered, not stage-triggered):** Required before
> the term "Sharia-compliant" (or equivalent) is asserted to any party outside
> the engineering team — investor materials, counterparty disclosures,
> marketing, regulatory filings, or any other external-facing surface. Fires
> independent of trading stage or authority tier. Requires `ruling_authority`
> populated by a named, appointed Sharia authority on the specific instrument
> in question. Until G1-CERT is required (i.e., while AMOS trades only the
> architect's own capital and makes no external compliance claim), it remains
> dormant without blocking anything.

**Open (Sharia-interpretive, not engineering, per §14):** which specific
AAOIFI ratios/thresholds apply, how they extend to crypto (the open
question already on record), and what evidence tier a given screening method
qualifies for. These remain for the appointed authority or an AAOIFI-aligned
advisory review — this amendment does not resolve them, only defines where
the claim boundary sits.

## 4. Registry schema addition

`adaptive_apex/compliance/eligibility_registry.py` — additive field on
`EligibilityRecord` and `EligibilityAnswer`:

```python
class CertificationLevel(str, Enum):
    INCOMPLETE = "INCOMPLETE"  # no ruling_authority yet — the honest default
    SCREENED = "SCREENED"      # methodology-based, no ruling required
    CERTIFIED = "CERTIFIED"    # ruling_authority populated, real review occurred
```

- `INCOMPLETE` is the field's real default state whenever `ruling_authority`
  is unset. It is not a transient value cleared by reaching a stage — it is
  the accurate description of "no scholar has reviewed this yet," and it
  stays displayed for as long as that remains true, including all the way
  through and past Stage 3. Nothing in this amendment causes it to expire,
  suppress, or stop being surfaced at any particular stage.
- `SCREENED` requires a stored `source_ref` (standard name + version) at
  evidence tier S2 or above. The uploaded `AMOS_Sharia_Advisory_Board_Approval_
  Pack_v1_0.docx` is the source document for this — its equity-screening
  thresholds (§4), eligibility/tradability model (§5), DR02 rulings (§6),
  purification hierarchy (§7) and crypto pathway (§8) are usable `SCREENED`-
  tier evidence, sourced and versioned, once ported into the registry.
- `CERTIFIED` requires `ruling_authority` non-null **and** a note confirming
  the named authority reviewed this specific instrument (not inherited from
  an engineering placeholder — this closes the exact gap flagged earlier:
  a name being added to an existing engineering-judgment record without a
  real review would not qualify as `CERTIFIED`). **The Approval Pack's own
  Section 15/16 signature blocks do not currently qualify a record for
  `CERTIFIED`** — the named adjudicator is recorded only as "Mr. Mufti," a
  title rather than a verifiable individual identity, with no institutional
  affiliation or credentials stated. Every record sourced from this pack is
  `SCREENED`, `INCOMPLETE` on certification, until a real identity is
  substituted and a genuine review is confirmed.
- No downstream code, report, or external document may render `SCREENED` or
  `INCOMPLETE` as "compliant" — this should be enforced structurally (e.g., a
  lint/test asserting the string "compliant" never appears adjacent to a
  non-`CERTIFIED` record in generated output), not left to convention.

## 5. DR02 — retitle and rescope

**Current title:** "Interim Sharia eligibility ruling"
**Proposed title:** "Interim Sharia screening framework"

DR02's content already describes an interim, self-assessed, non-ruling
framework — the retitle makes the document's own name match what it has
always actually been, closing the mismatch between its title and its
contents. Hussain's signature ratifies acceptance of the **screening**
framework as AMOS's operating basis pending real certification; it does not
and cannot populate `ruling_authority`.

## 6. Sweep — every place "compliant" language needs to change to "screened"

- ARCH-06 / FIX3 §12, §14, §41, §43, §46 — compliance-framing references
- DR02 — title and body framing (§5 above)
- `PurificationPolicy` docstring — purification is a compliance-derived
  concept; decide whether "screened" still carries a purification
  obligation or whether that's deferred to G1-CERT alongside the ruling
- Any investor-facing or external documentation, README, STRATEGY_HISTORY
  references
- Claude's own working memory of AMOS's stated purpose (update once this
  amendment is ratified, not before)

## 7. G1-CERT does not block through Stage 3 — proven, not assumed

Confirmed: Stage 3/A4 micro-live trading involves the architect's own capital
only, and no external party is told anything is "compliant." Under G1-CERT's
definition (§3 above), its trigger condition — external reliance on a
compliance claim — therefore does not arise in that window, the same way the
M6 addendum found the authority-preflight reorder to be "a verifiable no-op
today" against the shipped config. This should be a proven property of the
build, not an assumed one, per the standing rule that a scenario passing and
a scenario that was never actually exercised must not look identical (the
lesson the M9 addendum's false-PASS sweep exists for).

Two tests, mirroring the pattern of M5's `test_e9`/`test_production_registry_
g1_is_unpassable` and M6's `test_the_shipped_position_does_not_short_circuit`:

- **`test_g1_cert_does_not_fire_at_the_current_declared_position`** — with
  Apex's actual configuration (Stage 0–3, own-capital-only, no externally
  asserted "compliant" claim anywhere in generated output), `G1-CERT` never
  blocks a decision.
- **`test_g1_cert_fires_the_moment_external_reliance_is_declared`** —
  negative control. Feeds the gate a constructed state in which "compliant"
  is asserted externally and confirms it blocks. Without this, the first
  test alone would only show the gate wasn't tripped, not that it can trip —
  the same distinction the M9 sweep's Layer 2 drew between a phantom pass and
  a genuinely live oracle.

The `INCOMPLETE`/certification flag (§4) remains visible throughout both
tests. Its presence is not what G1-CERT checks for — only external reliance
is — so the flag being up does not, and should not, cause either test's
result to change.

**Boundary condition, stated explicitly so it is not assumed to be a stage
property:** this guarantee holds because the *current conditions* hold — own
capital, no external claim — not because Stage 3 is a safe number. If either
condition changes before Stage 3 — outside capital enters, or "compliant" is
asserted to anyone outside engineering — G1-CERT correctly begins blocking
at that moment, not at Stage 3. That is the gate functioning as designed, not
a gap to route around later.

## 8. Vault / repository / workflow integration — keeping Obsidian and Claude consistent

This amendment touches governance documents that live in two places with
different durability guarantees, and the M13 addendum's stale-file incident
(a worktree reading a 193-line committed copy of `STRATEGY_HISTORY.md` while
the real file was 486 lines, uncommitted, in the main checkout) is the
concrete precedent for why that split needs to be handled explicitly rather
than assumed away.

**Where each piece of this amendment should live:**

| Artifact                                                           | Location                                                                                                                                                                                                                                                                        | Tracked how                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| This amendment's ratified text (once signed)                       | vault `01-architecture/` — new note, e.g. `S43-G1-redefinition-and-G1-CERT.md`                                                                                                                                                                                                  | Obsidian, **not git-tracked**      |
| DR02 retitle (§5)                                                  | vault `03-decisions/DR02-interim-sharia-eligibility.md`, edited in place per the retitle, or superseded by a new decision record if your append-only convention for decisions prefers that over an edit                                                                         | Obsidian, **not git-tracked**      |
| `AMOS_Sharia_Advisory_Board_Approval_Pack_v1_0.docx`               | should be copied into the vault (e.g. `03-decisions/` or a new `07-sharia-governance/` folder) as the stored, versioned `source_ref` for the `SCREENED` evidence tier — a source cited by the registry needs a stable location, not just the chat upload it currently exists as | Obsidian, **not git-tracked**      |
| `CertificationLevel` enum, registry changes, the two G1-CERT tests | `adaptive_apex/compliance/eligibility_registry.py`, `tests/`                                                                                                                                                                                                                    | **git-tracked**, repo              |
| The fact that this governance decision was made, and when          | `MILESTONE_LEDGER.md` — a new dated addendum entry, following the same pattern as the M6 and M7 addenda (a governance/architecture decision recorded even where no milestone code work is attached)                                                                             | **git-tracked**, repo, append-only |
| Open-items register update                                         | ratification table, not the numbered table — this is a governance decision awaiting Hussain's sign-off, the same taxonomy distinction already flagged for item #15's prior mis-filing                                                                                           | Obsidian                           |

**The generalised lesson from the M13 stale-file incident, applied here
specifically:** Sharia governance documents are exactly the kind of file that
gets substantively edited in a working copy before being committed or
finalised in the vault — this amendment draft itself is a live example. Any
future session (chat or Claude Code, in a fresh worktree or otherwise)
that reads DR02, this amendment note, or the Approval Pack as "current" should
first confirm it is reading the latest version, the same discipline the M13
addendum states for git-tracked files — except the vault has no `git status`
equivalent to check against, which makes this *harder* to catch there, not
easier. Two concrete mitigations, proposed as part of this amendment rather
than left implicit:

1. **A one-line dated "last substantive edit" header at the top of every
   vault governance note** (DR02, this amendment, the Approval Pack's vault
   copy) — cheap, and gives a future reader something to compare against the
   ledger's own dated entries, which *are* git-tracked and can't silently go
   stale the same way.
2. **`MILESTONE_LEDGER.md` remains the single source of truth for "is this
   governance decision actually in force,"** the same role it already plays
   for build status. A vault note describing a decision is not itself
   confirmation the decision took effect — the dated, git-tracked ledger
   entry is. This matches the existing convention (`CLAUDE.md`'s "a new
   session reads it from the bottom up before touching any code") and simply
   extends it explicitly to governance/architecture amendments, not only
   milestone completions.

**CLAUDE.md routing addition, proposed:** a line instructing any session
consulting Sharia eligibility status to (a) read the `MILESTONE_LEDGER.md`
addendum for this amendment first, (b) treat the vault notes as narrative and
sourcing detail, not as the record of whether the decision is ratified, and
(c) never treat an unsigned draft — in the vault or in chat — as governing,
regardless of how complete it reads.

## 9. What this amendment does *not* do

- It does not remove the Sharia authority appointment as a goal — it remains
  open item #1, now understood as the trigger for G1-CERT rather than for
  G1 itself.
- It does not resolve the crypto-screening methodology question — still
  open, still §14-reserved.
- It does not retroactively certify anything. The BTC-USD/Kraken interim
  record remains `SCREENED`, not `CERTIFIED`, until a real review occurs.

---

## Ratification

| Field                  | Entry                                                         |
| ---------------------- | ------------------------------------------------------------- |
| Name                   | Hussain                                                       |
| Role                   | Chief Technology Officer, named governance authority for AMOS |
| Decision               | APPROVED                                                      |
| Conditions or comments | None stated                                                   |
| Date                   | 2026-07-30                                                    |

**This amendment is now in force.** G1's redefinition, the `CertificationLevel`
schema (§4), the DR02 retitle (§5), and the G1-CERT no-blocker guarantee (§7)
are ratified. §5 and §6's canonical-text edits (ARCH-06 §43, DR02's title)
are cleared to proceed — they were the two items held pending exactly this
signature. Log this ratification in `MILESTONE_LEDGER.md` as a dated
addendum per §8's filing instructions, and move this item from the
open-items ratification table to closed.


