# Decision Record 04 — A0-in-RECOVERY Without a Decision Date

**Authority:** Hussain — named governance authority for AMOS.
**Date of ruling:** 2026-08-05.
**Closes:** the question raised on 2026-08-05 while verifying `b798586`'s
re-coverage claim. Opens nothing. Does **not** touch DR02's carried items.

---

## 1. What was in question

`b798586` (2026-07-30) wired DR02's G5 condition into `governance/authority.py`
as a `GatePrecondition`. The interim override that unblocks G5 **expires**
(2026-11-30), so `resolve()` requires a decision date to check the override
against and fails closed without one.

That fail-closed behaviour also fires when the authority class being requested
is **A0** — observation, which authorises no capital at all. From a fully-gated
Stage 2 position with no `as_of`:

```
A0 / RECOVERY  ->  permitted=False, reasons=('GATE_PRECONDITION_DATE_REQUIRED_G5',)
```

Before `b798586` the same request was permitted. The question: should A0 be
exempt from a precondition whose stated justification — DR02 via R3 — is that
**G5 authorises non-zero capital**, when A0 authorises none?

## 2. The ruling

**Fail-closed stands. `GATE_PRECONDITION_DATE_REQUIRED_G5` is the correct
answer, including when the requested class is A0. The model is not changed.**

The defect this exposed was a **caller defect and a coverage defect, not a model
defect.**

## 3. Grounds

**Ground 1 — exempting A0 would make resolution depend on its own outcome.**
Preconditions are selected at `governance/authority.py:468` from
`request.gates_passed | cumulative_gates_required(request.program_stage)` — the
position *asked from*. The recovery pin that lowers the ceiling to A0 is applied
later, at `:494`. Exempting A0 would mean selecting preconditions from the
authority *granted* rather than requested, which requires computing the ceiling
first and makes precondition evaluation depend on the result of the resolution
it is part of. That breaks the module's stated property that reasons accumulate
rather than short-circuit — *"A request can breach the stage ceiling **and** miss
the gate that confers what it asked for, and an operator should be told both."*
The cost is paid in the one module whose value is being purely and replayably
right.

**Ground 2 — verified latent, not live.** At AMOS's shipped declared position —
Stage 0, no gates — nothing relies on G5 and recovery observation resolves
cleanly:

```
program_stage=0, environment=RECOVERY, authority_requested=A0, gates_passed=()
  ->  permitted=True, reasons=()
```

The refusal is reachable only from a *declared Stage 2 position with G5 listed*,
which AMOS does not hold and cannot hold until G0–G5 are conferred. No live path
currently has recovery observation blocked.

**Ground 3 — verified: the behaviour was never lost, only its assertion.** All
four limbs of Domain F scenario F2-3 hold against `build_default_model()` once
`as_of` is supplied — the pin to A0, A0-permitted, `RECOVERY_AUTHORITY_PINNED_A0`
named in the reasons, and `authority_granted is A0` — across every authority
class. `b798586` repointed the test at a preconditionless `AuthorityModel()`
when a date would have kept it on the production model. The remedy is a date,
not a different model.

## 4. What this commits the build to

- `test_f2_3_boundary_crossed_via_recovery_restoration_is_refused` returns to
  `build_default_model()` with an in-window `as_of`, restoring F2-3's Domain F
  conformance evidence to the model production actually runs. Assertions
  unchanged.
- The undated behaviour ruled on here is pinned by
  `test_f2_3_recovery_without_a_decision_date_fails_closed`, including that
  `RECOVERY_AUTHORITY_PINNED_A0` is *absent* from the reason set (the pin reason
  is emitted only where the ceiling bites, and A0 does not exceed an A0 ceiling —
  the refusal names what genuinely refused it).
- Callers must thread the decision date. `runtime/pipeline.py:156` already does.
  `scenarios/apex_harness.py:494` does not, and is logged as **open item #44** —
  a caller defect under this ruling, not a model defect.

## 5. Scope boundary — stated explicitly

**This record does not rule on:**

- **Whether DR02's G5 condition should attach to G5 at all.** DR02 carries the
  maximum unverified-hold period to the appointed Sharia authority as item 2. It
  remains unruled and remains theirs.
- **The interim override's 2026-11-30 expiry**, or its renewal. Also the
  appointed authority's, and separately the governance authority's to renew.

This record rules on one thing: what `resolve()` should answer for an A0 request
in RECOVERY when no decision date is supplied. Nothing broader should be read
into it.

## 6. Outstanding

`GATE_PRECONDITION_EXPIRED_G5` becomes live on **2026-11-30** unless the period
is ruled or the acceptance renewed. That is the expiry working, not a fault, and
is already recorded in `05-build/open-items.md`. This ruling does not change that
date and does not extend it.

---

## Ratification

Ruled by: Hussain — named governance authority for AMOS
Date: 2026-08-05
Signature/record: countersigned 2026-08-05; recorded in `MILESTONE_LEDGER.md`
by pointer to this record rather than by restatement, so the two cannot drift.
