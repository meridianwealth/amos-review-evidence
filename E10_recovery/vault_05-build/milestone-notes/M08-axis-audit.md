---
tags: [build, audit, governance, M08, M09]
status: complete
---

# FIX3 §6.2 axis-undercount audit — standalone, M8/M9 boundary

Spec: [[open-items]] #11 · Sequenced per the operator's decision recorded in
[[M08-notes]] · Runs between Milestone 8 (closed) and Milestone 9 (not yet
started).

**Scope discipline, stated up front and held throughout:** this document
produces a **recommendation**, not an implementation. No line of
`governance/authority.py` changed as part of this audit, FIX3's §3 table is
unamended, and no config changed. Where a finding below concludes an axis is
needed, that is a ratification call for the architecture/governance owner —
engineering's job here is the audit input, not the verdict. Landing an axis
as a byproduct of this document would be exactly the "slides in by omission,
not decision" pattern [[open-items]] #11 itself exists to catch.

## What's being audited

FIX3 §6.2: "§12's Authority Envelope also carries further fields — `scope`,
`instruments`, `opportunity classes`, `evidence state`, `Sharia state` —
each of which is a potential constraint dimension with no stated mapping.
I have not audited those." `governance/authority.py`'s `AuthorityRequest`/
`AuthorityModel.resolve()` constrains exactly five things — program_stage,
environment, gates_passed, authority_requested, action_level — and nothing
else. This audit checks, for each of the five named-but-unaudited fields,
whether Apex has a concrete counterpart today, and whether the current
global (undifferentiated) resolution could permit something a
per-dimension model would refuse.

`RuntimePipeline.process_market_event()` resolves governance **once**, from
a single static `self.declared_position` built at construction from
`config/system.yaml`, before `instrument` is used for anything beyond the
symbol/venue already read off the market event for logging (`pipeline.py`
lines 119-172). That single resolution is not instrument-, venue-,
strategy-, or evidence-state-aware in any way — it answers "can Apex act at
all, at this stage/environment/gate-set" and nothing more granular.

---

## 1. `scope`

**(a) Concrete counterpart today?** Yes, but in a different mechanism
entirely. `KillSwitch` (Milestone 7) has a `scope`/`scope_id` parameter —
`GLOBAL` / `INSTRUMENT` / `VENUE` / `STRATEGY` — each resolving to its own
state file, tested for isolation (`test_kill_switch_scopes.py`).
`governance/authority.py`'s `AuthorityRequest` has no scope field at all;
`AuthorityModel.resolve()` cannot be asked "is this permitted for
VENUE:kraken" — only "is this permitted, globally, right now."

**(b) Could the global model permit something a scoped model would
refuse?** Not today — [[open-items]] #13 already establishes the kill
switch's own scope mechanism is inert while Apex trades exactly one
instrument on exactly one venue with no named strategy variants. The same
holds here by the same argument: with nothing to differentiate, a global
resolution and a scoped one give identical answers. It stops being inert
the moment Apex runs more than one instrument, venue, or strategy at once
— at that point a single global `program_stage`/`gates_passed` grant would
authorize every scope uniformly, with no way to express "VENUE:kraken has
an open data-quality incident, its authority should sit lower than the
rest" — exactly the kind of differentiated response the kill switch's own
scope mechanism was built to support for a different (halt) decision, and
authority resolution currently cannot.

**(c) Recommendation: needed, but not specifiable yet — blocked on
[[open-items]] #9.** A scope axis has to be keyed on a stable
instrument/venue/strategy identity. #9 already documents that no code
guarantees `InstrumentSpec.venue` and `market_event["venue"]` agree — each
live adapter hardcodes its own venue literal independently of the
`InstrumentSpec` used to construct the pipeline. Building a scope axis
against that ambiguity would bake an unreliable identity into a safety
mechanism. Recommend: **not-applicable-at-current-scope today** (parallel
to Milestone 8's own posture on universe-breadth scenarios — a correct
decline to build, not a closed question), revisit once #9 resolves and once
Apex actually runs more than one scope simultaneously.

---

## 2. `instruments`

**(a) Concrete counterpart today?** `InstrumentSpec` (`compliance/universe.py`)
carries instrument identity and mechanics. `KillSwitch`'s `scope="INSTRUMENT"`
value is the only place Apex keys any governance-adjacent state per
instrument. `AuthorityRequest` carries no instrument field — the same
resolution applies uniformly regardless of which instrument the market event
concerns.

**(b) Could the global model permit something a per-instrument model would
refuse?** Structurally yes, though inert at n=1 for the same reason as
`scope` above. If a second instrument were added with a different
qualification status — say, one instrument cost-registered and eligible for
Stage 1 shadow trading, another still lacking a measured cost schedule and
honestly Stage-0-only — the current model cannot express "Stage 1 for
instrument A, Stage 0 for instrument B." One `program_stage`/`gates_passed`
triple governs every instrument identically. The instrument-specific
*compliance* question (is this instrument Sharia-eligible, does it meet
contract mechanics) is already correctly gated separately — see the
Sharia-state finding below — but the instrument-specific *authority ceiling*
question (should this instrument even be considered at this program stage)
has no mechanism at all.

**(c) Recommendation: needed, but not specifiable yet — blocked on
[[open-items]] #9,** for the identical reason as `scope`. This is arguably
the same underlying axis as `scope` (kill switch's own scope enum already
treats `INSTRUMENT` as one of four scope *values*, not a separate
dimension) — worth the architecture owner considering whether `scope` and
`instruments` should be ratified as one combined axis rather than two, using
`KillSwitch`'s scope model as the existing design precedent to extend rather
than something to build from nothing.

---

## 3. `opportunity classes`

**(a) Concrete counterpart today?** None. A repo-wide search (`adaptive_apex/`
and the Meridian reference pack) for "opportunity class" or any equivalent
typed concept returns nothing. Apex runs exactly one strategy
(`SimpleV0Strategy`) producing one kind of forecast on one instrument; there
is no notion anywhere in `alpha/` or `strategy/` of a strategy *type*,
*class*, or *category* that a governance axis could differentiate between.

**(b) Could the global model permit something a per-class model would
refuse?** Cannot be constructed even hypothetically — there is no code
representation of "opportunity class" to reason about a gap in. The axis is
undefined at the conceptual level in Apex today, not merely unconstrained.

**(c) Recommendation: not-applicable-at-current-scope.** Nothing exists for
this axis to differentiate. Per CLAUDE.md's own standing rule, strategy work
beyond the single active path stays closed until Milestone 13 — that is
precisely when "opportunity class" would first become a real, specifiable
dimension rather than a name with no referent. Revisit then, not before.

---

## 4. `evidence state`

**(a) Concrete counterpart today?** Two distinct things already carry the
name "evidence" in this programme, and FIX3 §12's "evidence state" as an
*Authority Envelope* field maps to the second, not the first:

  - `EligibilityRegistry`'s `Evidence` enum (S1-S5, AMOS §4) — the tier of
    Sharia evidence backing one instrument's eligibility record. This is a
    **compliance** concept, per-instrument, already built (Milestone 5).
  - **[[open-items]] #10 — F3-4's gate-evidence half.** `governance/authority.py`
    trusts `gates_passed` as given input; nothing validates that a gate
    marked passed actually carries its §41 exit evidence package. This is a
    **governance-gate-conferral** concept — evidence that a *stage/gate
    claim itself* is backed, not evidence about a specific instrument.

**(b) Could the global model permit something a per-evidence-state model
would refuse?** Yes — and this is already answered, in full, by [[open-items]]
#10: "a gate marked passed without its §41 exit evidence package would be
accepted." `AuthorityModel.resolve()` has no evidence-package check of any
kind. Today this is unexploitable only because `gates_passed` is empty in
`config/system.yaml` (reverified at the M7-addendum staleness pass,
2026-07-28) — it becomes live "at the first gate conferral," per #10's own
existing text.

**(c) Recommendation: this audit adds no new gap — it confirms item #10 IS
FIX3 §12's "evidence state" axis.** The gap analysis had these as two
separate references (`06-reference/`'s undercount note, and #10's own
framing as "F3-4's gate-evidence half") without stating they are the same
axis under two different names. No new build item, no new deadline — folds
under #10's existing owner (Engineering) and existing trigger (M14, or
earlier at the first gate conferral, whichever comes first).

---

## 5. `Sharia state`

**(a) Concrete counterpart today?** Yes, directly and fully — the clearest
of the five. `ComplianceDecision.eligible: bool | None` (Milestone 5),
backed by `EligibilityRegistry`'s tri-state `Status` model, wired into
`RuntimePipeline.process_market_event()` and tested
(`tests/test_livebot_sync_lifecycle.py` and the compliance test suite).

**(b) Could the global model permit something a Sharia-state-aware model
would refuse? Concrete finding, not hypothetical.** `process_market_event()`
resolves governance (`self.authority_model.resolve(self.declared_position)`)
**before** consulting compliance (`self.compliance_gate.evaluate(instrument,
as_of=as_of)`) — `pipeline.py` lines 144-172. This ordering is a deliberate,
documented architectural stance (FIX3 §31: "asked whether an instrument is
eligible presupposes standing to be trading it"), not an oversight — and the
pipeline's own short-circuit comment states it plainly: "the eligibility
gate was never consulted, because there was no authority to consult it
under." So the Authority Envelope, as actually implemented, is **two
sequential, independently-defined gates that compose correctly only because
this one call site always calls both, in this order** — not one unified
resolution that has Sharia state as a field.

Checked whether that composition is guaranteed anywhere else it could be
bypassed: `Kernel.decide()` is independently callable (the pipeline's own
comment: "a caller bypassing the pipeline must still meet the ceiling") and
does re-check `compliance.allowed` on every call (`kernel.py`, gate 1) — so
authority and compliance are *both* re-verified by the kernel regardless of
caller, genuine defence in depth. **But `KernelInput.compliance` is typed as
a bare `object` with no default and no runtime validation of its shape or
provenance** — nothing prevents a caller from constructing
`KernelInput(compliance=SimpleNamespace(allowed=True, reason="OK"), ...)`
without ever having consulted `EligibilityRegistry`/`ShariaComplianceGate`
at all. This is the same trust-boundary shape as item #10's `gates_passed`
gap — a downstream mechanism trusts an upstream claim as given, with nothing
binding the claim to having actually been produced by the registry it
purports to summarise — but distinct from #10 (that item is about gate
*conferral* evidence; this is about compliance *decision* provenance).
Currently low-risk because `RuntimePipeline` is the only production call
site and it always constructs a genuine `ComplianceDecision` from the real
registry.

**(c) Recommendation: axis-as-envelope-field not needed — the enforcement
point already exists and works, twice over, at the one call site that
matters today.** But this audit surfaces one adjacent, genuinely new
finding: **`KernelInput.compliance`'s lack of provenance validation is a
candidate for its own open item**, structurally parallel to #10 but about
`Kernel.decide()`'s trust in a caller-supplied compliance object rather than
`AuthorityModel.resolve()`'s trust in a caller-supplied `gates_passed`
tuple. Per this audit's own no-code-changes scope, **no new item number is
assigned here** — flagged for the architecture owner to decide whether it
warrants its own tracked item (candidate trigger, by analogy with #10:
"whenever `Kernel.decide()` gains a production caller other than
`RuntimePipeline`" — currently inert for the same reason #10 is).

---

## Summary table

| Axis | Concrete counterpart? | Global model could over-permit? | Recommendation |
|---|---|---|---|
| scope | Yes — `KillSwitch` scope (different mechanism) | Not yet (n=1); yes once >1 instrument/venue/strategy | Needed, blocked on #9 |
| instruments | Yes — `InstrumentSpec` (different mechanism) | Same as scope | Needed, blocked on #9 — consider merging with `scope` |
| opportunity classes | None | Cannot construct — no referent | Not-applicable-at-current-scope; revisit at M13 |
| evidence state | Yes — but it's #10, not a new finding | Yes — exactly #10's own documented gap | No new item; confirms #10 = this axis |
| Sharia state | Yes — M5's tri-state, fully wired | No, at the one production call site; a related but distinct provenance gap exists in `Kernel.decide()` | Axis not needed; candidate new item flagged, not created here |

**Net effect on Milestone 9's Domain F scoring:** F1-F3 (authority/gate
model) are scored against a model that is honestly missing two axes
(`scope`/`instruments`) it cannot yet build (blocked on #9) and is
unaffected on the other three (`opportunity classes` has no referent,
`evidence state` is `already-tracked item #10`, `Sharia state` is already
enforced by a separate, working gate). **M9 should state this plainly when
it scores Domain F** — the same honest-incompleteness posture #10 and F3-4
already carry — rather than implying `governance/authority.py`'s five-axis
model is the complete Authority Envelope.

## Ownership after this audit

Per [[open-items]] #11's own ownership split, the verdict on whether/when to
build the `scope`/`instruments` axis (once #9 unblocks it) sits with the
Decision (architecture) owner, not engineering. The candidate
`Kernel.decide()` compliance-provenance item is architecture's call to
ratify as a tracked item. See the updated #11 row in [[open-items]] for the
recorded outcome.
