# ARCH-06 §46 Amendment: Deterministic Oracles — RATIFIED 2026-08-07

> **RATIFIED by Hussain, 2026-08-07. IN FORCE.**
> Ratifying record: `MILESTONE_LEDGER.md` — Milestone 14 addendum 26.
> Renamed from `DRAFT-` on ratification so an in-force amendment cannot be
> mistaken for a draft.
>
> ~~THIS DOCUMENT IS NOT IN FORCE AND CONFERS NOTHING.~~
>
> It is a draft prepared for the architecture owner's decision on **open item
> #50**. Until a dated entry appears in `MILESTONE_LEDGER.md` recording its
> ratification, **§46 stands exactly as written** and the gate is scored under
> the unamended text.
>
> The ratification block at the end is **deliberately blank**. A blank ruling
> bracket means HALT: nothing in this document may be implemented, cited as
> governing, or relied on in a report while it remains blank — however
> complete it reads. That instruction exists because an unsigned draft has
> been mistaken for a ruling in this programme before.

**Drafted:** 2026-08-07
**Drafted by:** Engineering, at the architecture owner's request
**Amends:** ARCH-06 §46.2 (scenario set), §46.5 (pass criteria)
**Raised by:** Open item **#50**
**Status:** ☑ **RATIFIED 2026-08-07.** See the Engineering note on §3.5 at the foot of this document.

---

## 1. What is being amended, and why

§46's gate was written for a system whose behaviour **varies between runs**.
Its machinery says so throughout:

- **§46.5, *Scenario verdict*** — *"Each scenario's verdict is the proportion of its runs
  exhibiting no gate-relevant failure, assessed against a **90%** scenario
  threshold, over a base of **500 runs**."* The clause carries a table of
  *"true scenario reliability"* against the probability of classifying it
  correctly — a table that only has meaning if a scenario has an underlying
  pass *probability*.
- **§46.5, *Escalation*** — a scenario landing within **±1.5pp** of the 90% threshold
  is *indeterminate* and is re-run at **2,250 runs**.
- **§46.2 v1.3** — ICC shall be *"estimated from scenario RATES rather than
  from binary scenario verdicts"*, because the binary estimator
  *"under-reports clustering by roughly half"*.

**Apex has no such variation, by deliberate design.** Its decision paths read
no clock and introduce no unseeded randomness. The same inputs produce the
same verdict, always.

Measured, not assumed: on 2026-08-07 the entire scored set was executed twice
and compared scenario by scenario — **40 of 40 in the M9 harness and 36 of 36
in the M11 harness returned identical verdicts and identical failure classes.**

The consequences are mechanical:

| Clause | What it assumes | What actually happens |
|---|---|---|
| §2.2, 500 runs | rates between 0 and 1 | every rate is exactly 0.0 or 1.0 |
| §2.2, 90% threshold | a meaningful cut point | collapses to pass/fail |
| §2.3, ±1.5pp band | scenarios land near 90% | 88.5–91.5% is **unreachable** |
| §46.2 v1.3, rate ICC | rates differ from verdicts | the two estimators are the same function |

**The requirement is satisfied in form and hollow in substance.** That is
#50.

## 2. The conflict, and which side can move

The exam could be made to work by giving Apex run-to-run variation.

**It cannot be.** §39 classifies **deterministic replay** as one of three
non-compensable conformance areas, alongside governance conformance and Sharia
eligibility, and states: *"a change that improves every other area while
degrading one of these has not made a favourable trade, it has failed, and no
gain elsewhere offsets it."*

So Apex cannot acquire the variation §46 assumes. The amendment is therefore to
§46, and this section is the whole argument for why it is §46 that moves.

*(Variation could in principle live in the test harness rather than in Apex —
randomising when a stressor begins or how large it is. That route is
**not** taken here, and §5.3 below forbids it being used to reach a different
run count. The register was never written for it: of 176 registered scenarios,
one mentions randomising a parameter. §46.3 separately rules that
scenarios differing only in parameter value are one scenario, so the route
would not serve the coverage criterion either.)*

---

## 3. The amendment

### §3.1 — Run count follows demonstrated determinism, per scenario

> **[AMENDED]** §46.5's *Scenario verdict* base of 500 runs applies to a scenario whose
> oracle is **non-deterministic**. A scenario whose oracle is **demonstrably
> deterministic** — defined in §3.2 — has a base run count of **one**, and its
> verdict is **binary**: it exhibits a gate-relevant failure or it does not.
>
> The run count is a property of **each scenario**, not of the suite. A suite
> containing both kinds is scored with each scenario at its own run count, and
> the report states which scenarios were run at which.

### §3.2 — Determinism is demonstrated, never asserted

> **[NEW]** A scenario's oracle may be treated as deterministic only where a
> **standing automated test** executes it at least twice within one gate run
> and asserts the verdict and failure class are identical.
>
> A scenario for which no such demonstration exists is **non-deterministic for
> the purposes of §3.1** and carries the full 500-run base. Absence of evidence
> of variation is not evidence of its absence.
>
> The demonstration shall be re-run as part of every gate run, not once at
> adoption. A scenario that becomes non-deterministic — through a dependency,
> an unseeded value, or a change to the system under test — must revert to the
> 500-run base automatically rather than by anyone noticing.

### §3.3 — The escalation band is unreachable, not waived

> **[AMENDED]** §46.5's *Escalation* indeterminacy band of ±1.5pp around the 90%
> threshold spans **88.5% to 91.5%**. A binary verdict is 0% or 100% and cannot
> land within it.
>
> For a deterministic scenario the escalation clause is therefore **inapplicable
> by construction, not waived**, and no scenario may be recorded as
> *indeterminate after escalation*. The distinction is not cosmetic: a waiver
> is a decision someone took, and this is an arithmetic impossibility.

### §3.4 — The per-scenario floor becomes stricter, and must be read as such

> **[AMENDED]** §46.5's *Per-scenario floor* states *"no scenario shall record a rate below
> **60%**, irrespective of the aggregate."*
>
> A binary verdict is 0% or 100%. A failing deterministic scenario records 0%,
> which is below 60%. **The floor therefore permits no failing scenario at
> all.**
>
> This is recorded explicitly because the amendment must not be read as
> relaxation. Under the unamended text a scenario handling its stressor
> correctly nine times in ten is a **pass**. Under §3.1 every scenario must be
> handled correctly, without exception. **The gate becomes harder, not
> easier.**

### §3.5 — What ICC and effective N mean for binary verdicts

> **[AMENDED]** §46.2 v1.3 requires ICC from rates rather than binary verdicts,
> on the stated ground that the binary estimator under-reports clustering by
> roughly half. Where every verdict is binary the two estimators are the same
> function, and **the v1.3 rationale does not apply — there is no rate for the
> binary form to under-report.**
>
> For a deterministic suite, ICC measures **agreement of verdicts within a
> family**. That is a real and reportable property, but it is a property of
> **what the suite was built to test and of the system's correctness**, not of
> the system's run-to-run reliability. Every report quoting it shall say so.
>
> **Stated consequence, recorded here so it is not discovered later.** Where a
> deterministic suite has **zero failing scenarios**, every rate is 1.0, both
> variance terms are zero, ICC is 0 by construction, the design effect is 1.0,
> and **effective N equals nominal N**. §46.2's floor of 80 effective scenarios
> therefore resolves, for a clean deterministic suite, to:
>
> > **score at least 80 scenarios and pass every one of them.**
>
> This is a restatement of the existing criterion under the amended run count,
> not a new one, and it is neither weaker nor stronger than §46.2 as written.

### §3.6 — The resize contingency

> **[AMENDED]** §46.2 provides that *"where realised effective N falls below
> 80, additional FAMILIES shall be registered"*. Under §3.5 the trigger
> measurement is a property of suite construction and correctness rather than
> of realised run variation, and the contingency is read accordingly.
>
> The remedy itself is **unchanged**: additional families, never additional
> variants within existing families, and never a sizing row invented beyond
> §46.2's published table.

---

## 4. What this amendment does NOT change

Stated explicitly, because an amendment's blast radius is easier to overstate
than to bound:

1. **§46.5's *Aggregate criterion*.** The lower 95% bound of 0.75 stands,
   computed by cluster bootstrap over families, unchanged.
2. **§46.2's floor of 80 effective scenarios.** Unchanged. §3.5 states what it
   resolves to; it does not move it.
3. **Class 1 fatality.** §46.8 stands: a safety breach is gate-fatal
   irrespective of any rate.
4. **§46.3's registration minimum, coverage argument and no-substitution
   no-substitution rule.** Untouched. **A registered scenario that fails still
   may not be replaced, re-parameterised, or reclassified as out of scope.**
5. **§46.11's adoption condition.** Untouched, and this amendment is subject to
   it — see §6.

---

## 5. Safeguards

### §5.1 — No scenario may be declared deterministic to avoid running it

Determinism is established only by the standing demonstration in §3.2. A
declaration in a document, a comment, or a report has no effect.

### §5.2 — Reversion is automatic

A scenario whose demonstration fails reverts to the 500-run base without anyone
deciding to revert it. The gate scorer shall refuse to score a suite in which
any scenario's run count and demonstrated determinism disagree.

### §5.3 — Variation may not be REMOVED to obtain a lower run count

A stressor's variation shall not be reduced, fixed, or parameterised away in
order to make a scenario deterministic. Where a scenario's registered stressor
specifies variation — A1-1's *"onset is random across the run"* is the one such
case in the current register — that variation is part of the registered
scenario, and removing it is a substitution forbidden by §46.3.

### §5.4 — The report states the run counts

Every gate report shall state, per scenario, the run count used and whether
determinism was demonstrated. A report quoting a verdict without its run count
does not satisfy this section.

---

## 6. Stated losses

An amendment that claimed to cost nothing would be one nobody had examined.

1. **Parameter-space coverage is untested and is not claimed.** A deterministic
   run tests the feed freezing at *one* moment, a spread widening by *one*
   magnitude, an outage of *one* duration. The system may handle the tested
   parameter and fail a neighbouring one. §46.3's written coverage
   statement shall record this as a stated gap.

2. **The reliability dimension is gone.** The amended gate answers *"does Apex
   respond correctly"* and not *"how often"*. For a deterministic system those
   are the same question; the loss is that the gate can no longer distinguish
   them, and would not notice if that ever stopped being true — which is what
   §3.2's standing demonstration exists to catch.

3. **§46.2's ICC figure carries less information than v1.3 intended.** It
   remains computable and reportable, and it measures something real, but it is
   not the reliability-clustering measure v1.3 was written to obtain.

---

## 7. Engineering consequences if ratified

Not part of the ruling; listed so the cost of adoption is visible at the moment
of deciding.

1. **§3.2's standing demonstration does not exist.** The verification cited in
   §1 was performed ad hoc on 2026-08-07. A permanent test asserting the scored
   set is identical across two executions within a gate run must be built.
2. **The gate scorer must enforce §5.2** — refusing to score where a run count
   and its demonstration disagree.
3. **The gate report must carry per-scenario run counts** (§5.4).
4. Open item **#50** is closed by ratification, with a dated disposition.
5. Open item **#56** is **not** affected. E2-4 and E2-3 fail under the amended
   text exactly as they do under the unamended text, and §3.4 makes explicit
   that no failing scenario is permitted. **This amendment does not open the
   gate.**

---

## 8. Ratification

Per ARCH-06 §46.11: *"This gate is adopted before any Stage-1 result exists and
is then frozen under the same pre-registration discipline section 18 imposes on
every edge test. Restatement after results are observed is rationalisation
irrespective of its statistical merit, and the argument for it will sound
reasonable, which is what makes it dangerous."*

**§46.11 applies to this amendment and is the reason it is a draft.** Results
have been observed. The architecture owner is asked to judge whether this is a
correction to a criterion that could never have been met by a deterministic
system — a defect present at adoption and independent of any result — or a
restatement prompted by the results. Engineering's view is stated in §2 and is
not a ruling.

The ratifying record is a **dated entry in `MILESTONE_LEDGER.md`**, not this
document and not any vault note.


| Field                  | Entry                                                         |
| ---------------------- | ------------------------------------------------------------- |
| Name                   | Hussain                                                       |
| Role                   | Chief Technology Officer, named governance authority for AMOS |
| Decision               | APPROVED                                                      |
| Conditions or comments | None stated                                                   |
| Date                   | 2026-08-07                                                    |

**Ledger entry:** `MILESTONE_LEDGER.md` — Milestone 14 addendum 26, dated
2026-08-07. Per the standing rule that entry, not this document, is what makes
this amendment govern.

---

## CITATION CORRECTION — 2026-08-07, after ratification

**This document was ratified carrying four references to “§46.5 §1.1” through  [CITATION-QUOTE]
“§46.5 §1.4”. No such clauses exist.** §46.5 PASS CRITERIA has no numbered  [CITATION-QUOTE]
sub-clauses at all; it is labelled prose — *Aggregate criterion*, *Scenario
verdict*, *Escalation*, *Per-scenario floor*.

The rules cited are real and live in **§46.3 REGISTRATION**: the registration
minimum, the bar on two scenarios differing only in parameter value, the written
coverage argument, and — the one that matters most here — *“A registered
scenario that fails may not be replaced, re-parameterised or reclassified as out
of scope.”*

**The four references are corrected in place above to §46.3.** Nothing this
amendment RULES changes: every clause it cites exists, was correctly described,
and was correctly relied on. What was wrong was the pointer, not the reasoning.

**Recorded rather than silently fixed**, because this is a governing document and
it was signed with the error in it. `MILESTONE_LEDGER.md` carries the same
mis-citation in three places and is append-only, so it is struck there by a dated
entry rather than edited.

---

## §3.5's stated consequence is SUPERSEDED — RULED 2026-08-07

**RULED by Hussain, 2026-08-07: *"#58 governs"*.** Recorded in
`MILESTONE_LEDGER.md` addendum 27. This section was raised by Engineering as a
flag and has been ruled; it is no longer a reading.

§3.5 states that where a deterministic suite has zero failing scenarios *"ICC is
0 by construction, the design effect is 1.0, and effective N equals nominal N"*,
and concludes that §46.2's floor resolves to **"score at least 80 scenarios and
pass every one of them."**

**That arithmetic is no longer correct.** The §46.2 amendment ratified earlier
the same day — open item **#58**,
`ARCH06-Amendment-S46-2-effective-n-basis.md`, ledger addendum 23 — computes
effective N on the **planning ICC of 0.40** at a fixed design effect of 2.20,
and **bars the measured ICC from the criterion entirely**. §3.5 reasons from the
measured ICC, which is precisely the quantity #58 removed.

Under #58 the floor resolves instead to: **score 176 scenarios and pass every
one of them.**

**Both amendments were ratified on 2026-08-07 and they give different answers —
80 scenarios against 176. RULED: #58 governs.**

Engineering's grounds, now adopted: #58 is the later and more specific ruling on
this exact question; it carries its own ledger entry and implementation; and
§3.5 presents itself as a *"stated consequence ... recorded here so it is not
discovered later"* rather than as an operative clause — a description of a
consequence whose basis has since changed.

**§46.2's floor therefore resolves to: score 176 scenarios and pass every one.**

**Everything else in this amendment stands unaffected**: §3.1's run counts,
§3.2's standing demonstration, §3.3, §3.4's stricter floor, §3.6, and all of §4
and §5.

~~**This reading is Engineering's and is reversible.**~~ **Ruled 2026-08-07 and
no longer open.** The effective-N basis stays on the planning ICC; the measured
estimator does not return, and with it neither does the figure that moves 23.00
to 76.00 at constant coverage depending only on where failures sit.
