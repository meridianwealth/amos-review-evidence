---
tags: [build, sharia, governance]
status: complete
---

Last substantive edit: 2026-07-30


# Sharia governance work, 2026-07-30 — working notes

Not a milestone. A ratified ARCH-06 amendment plus the four changes that
followed from building it.

Architecture: [[S43-G1-redefinition-and-G1-CERT]] · Framework: [[DR02-interim-sharia-screening-framework|Interim Sharia Screening Framework]]
Blockers: [[open-items]] · Evidence: [[AMOS-approval-pack-v1.0-ported]]

> **Status lives in `MILESTONE_LEDGER.md`, not here** — governance addenda 1–5,
> all dated 2026-07-30. These are working notes: why things were done the way
> they were. If this note and the ledger disagree, the ledger is right.

## What was built

Suite 594 → 672 across six commits, no regressions at any point.

1. **The claim split** — `CertificationLevel`, the "Mr. Mufti" guard, the
   Approval Pack ported as `SCREENED` evidence, `compliance/g1_cert.py`,
   41 tests. README and STRATEGY_HISTORY swept.
2. **G1 rewired** to the redefined §43 — screening record, not ruling. M5's
   two DoD tests rewritten in the same commit.
3. **DR02's G5 condition wired** — it had existed only as a sentence.
4. **The interim override** — G5 unblocked through Stage 3 on a recorded
   governance acceptance, expiring 2026-11-30.
5. **`as_of` threaded** through the pipeline so Stage 2 resolves live.

## Decisions taken during the build

- **`g1_ready()` reads `certification_level` rather than re-deriving "is this
  screened" from `evidence` + `source_ref`.** `register()` already enforces
  what SCREENED requires; a second definition living in the gate could drift
  from the first. That is R-002's shape, and this programme is named after
  fixing it.
- **The S5 check on G1 closes a real hole rather than restating one.**
  `SCREENED` excludes S5 at registration but `CERTIFIED` carries no tier
  guard, so without it a record could be ruled on while its evidence was still
  recorded as unresolved.
- **"S2 or above" read numerically, not by strength.** The two readings
  conflict — S1 is the *strongest* tier, so a strength reading would mean
  {S1, S2} and exclude S4. It cannot: the amendment's own worked example is
  the S4 BTC-USD record. Consequence stated rather than buried: an S1 record
  cannot be `SCREENED`. None exists.
- **The output scan matches assertion forms, not the bare word.** First
  implementation was a substring search for "compliant" and it immediately
  flagged the amendment's *own corrective prose* — "*Screened*, not
  *compliant*". A scan whose first act is to condemn its own remedy gets
  switched off, and then catches nothing. Its limits are recorded as a test:
  "approved by our scholars" passes it, and §6's human sweep stays in the
  process.
- **The interim hold period is sourced, not invented.** 30 days is Approval
  Pack §6's escalation threshold. A field DR02 reserves for a ruling must not
  hold a number engineering picked, even provisionally.
- **The override expires on the same date as the eligibility record it rides
  on** (2026-11-30), pinned by a test. DR02's own argument for wiring the
  condition in is that a deferral must not outlive its basis; an override
  without a live expiry recreates that one level up.
- **Gate preconditions are composed at the production builder, not baked into
  `AuthorityModel`.** The bare model stays a pure statement of FIX3's table,
  so a precondition can never arrive by accident in a context that only meant
  to ask what the mapping says.

## Two things caught in review of my own work

- **The exclusion string went stale.** After the G1 rewire, every eligibility
  answer still read *"cannot support G1"* while `g1_ready()` returned True.
  Corrected to name G1-CERT, with `test_e10b` pinning it. Found by checking the
  Sharia layer end-to-end rather than trusting the change.
- **The override's expiry was frozen at model construction.** Addendum 4
  computed it in `canonical_gate_preconditions(as_of)`, so a process launched
  in October and still running in December would have honoured a lapsed
  override — the deferral outliving its basis, reintroduced by the mechanism
  built to respect it. Moved onto the decision: the model holds the *basis*,
  `resolve()` applies the expiry against `request.as_of`.

## Tests changed rather than added, and why

Three existing tests were repointed or rewritten. Each states its own
supersession in its docstring, so the record shows a decision rather than a
test quietly relaxing.

- M5's `test_e9` and `test_production_registry_g1_is_unpassable` — superseded
  by the ratified redefinition. `test_e9`'s DoD shape survives: G1 still
  returns False however many records exist and still names what is missing;
  what changed is *what* is missing.
- M6's `test_f2_3_…recovery_restoration…` and
  `test_f3_2_correct_g4_then_g5_order_is_accepted` — both used a fully-gated
  Stage 2 request as *scaffolding* for unrelated subjects (D3's recovery pin,
  D2's ordering rule) and began refusing for a reason unrelated to what they
  assert. Repointed at a mapping-only model. **The production-model liveness
  they gave up was paid back, not absorbed** — a Stage 2 request is proven
  permitted once the blocker is resolved.

## Consequence nobody should rediscover the hard way

**Open item #10's dormancy rationale is obsolete.** Its 2026-07-28 note argued
the first gate conferral could not fire on the critical path because *"G1
cannot be conferred without a named `ruling_authority` … that's item 1,
external, no target milestone."* G1's evidence is now complete, so conferral is
gated only on somebody choosing to confer G0/G1/G2. Still unexploitable
(`gates_passed` is `[]`, conferral is a human act) — but no longer waiting on
an external appointment with no timeline. Corrected in place in [[open-items]].

## Not done, deliberately

- **DR02 is unedited.** The override is recorded against its clause, not an
  amendment to it.
- **Nobody was recorded as the ruling authority.** The CTO is the named
  governance authority, not a Sharia adjudicator, and §14 places
  interpretation outside engineering.
- **Purification stays a stub**, with the open question answered provisionally
  in the docstring — the obligation stands under screening, per Approval Pack
  §7 and DR02 carried item 4, which is the conservative reading of two.
