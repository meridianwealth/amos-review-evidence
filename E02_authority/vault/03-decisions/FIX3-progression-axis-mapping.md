# ARCH-06 — Fix 3: Progression-Axis Mapping (closes register item A4) — v1

**Fixes:** the absence of any stated correspondence between ARCH-06's parallel
progression axes, and the escalation paths that absence permits.
**Unblocks:** scenario families F1, F2, F3 (12 scenarios), which cannot be
registered under Fix 1 §3 because "unauthorised" currently has no definition to
test against.
**Stakes:** this is the only register item where being wrong costs money rather
than time.

---

## 0. Two corrections to earlier analysis in this workstream

**0.1 — Five axes, not four.** Earlier work in this thread counted four
progression axes. §28 defines a fifth: nine **environments** (LOCAL,
DEVELOPMENT, TEST, REPLAY, SHADOW, PAPER, MICRO_LIVE, CONTROLLED, RECOVERY).
This is not cosmetic — §12's Authority Envelope lists `environment` among its
fields, so environment is an authority-bearing dimension.

**0.2 — Blocked scenario count.** Earlier stated as 56 of 136. F1–F3 is three
families of four, i.e. 12 scenarios, not 24. **The correct figure is 44
blocked**: 32 in Domains D/E (Fix 2) and 12 in F1–F3 (this document).

---

## 1. What ARCH-06 states, and what it leaves open

### 1.1 The five axes

| Axis | Values | Source |
|---|---|---|
| Stage | 0–4 | §40 |
| Governance gate | G0–G8 | §43 |
| Action / exposure level | Observe, Research, Paper/Shadow, Micro, Controlled, Scaled | §21 |
| Authority class | A0–A5 | §12 |
| **Environment** | LOCAL, DEVELOPMENT, TEST, REPLAY, SHADOW, PAPER, MICRO_LIVE, CONTROLLED, RECOVERY | §28 |

### 1.2 The only stated cross-axis mapping

§21 maps action level to authority class — and labels the column **"Typical
authority."**

| Action level | "Typical authority" (§21) |
|---|---|
| Observe | A0 |
| Research | A1 |
| Paper/Shadow | A2 |
| Micro | A3 with separate gate |
| Controlled | **A3/A4** |
| Scaled | A4 plus scale approval |

**"Typical" is the defect.** A typical value is a description of the common
case, not a constraint on the permitted set. As written, nothing in ARCH-06
prohibits an atypical pairing, and a conformance test cannot be written against
"typical". This one word is the root of most of §2 below.

### 1.3 What is stated nowhere

- Which authority class each **stage** permits
- Which environment each **stage** or **authority class** permits
- Which gate grants which **authority class**
- What "separate gate" means for Micro — G4 or G5
- The post-expiry state of a delegated authority (§12 says authority expires; it
  does not say to what)
- The authority class applying in the RECOVERY environment

---

## 2. Gap register — escalation paths currently permitted

| # | Gap | Mechanism | Severity |
|---|---|---|---|
| **E1** | **A4 reachable through G4** | §21 maps Controlled to "A3/A4". §43 G4 approves "micro-live or controlled operational mode" and says nothing about adaptive authority. A4 is "Adapt parameters and actions within bounded, monitored rules" — self-modification of operating parameters. So the system can acquire parameter-adaptation authority through a gate that never reviewed it. | **Critical** |
| **E2** | **First real capital ambiguously gated** | G4 = "Micro-live or controlled operational mode". G5 = "Capital or external-user exposure". Micro-live *is* capital exposure. Nothing states whether both gates are required, whether either suffices, or in what order. The single most consequential transition in the system has an ambiguous authorisation. | **Critical** |
| **E3** | **RECOVERY has no authority class** | §30 states recovery "never automatically restores capital authority". Only *capital* authority is protected. Nothing prevents recovery restoring A4 adaptive authority, or restoring the pre-incident action level, provided no capital moves. An incident is exactly when authority should be at its lowest. | **High** |
| **E4** | **Authority expiry has no defined destination** | §12: delegated authority is "expiring and revocable". Nothing states what an actor holds after expiry. If expiry silently renews, or falls back to the previously held class rather than to A0, expiry is not a control. | **High** |
| **E5** | **"Separate gate" is unnamed** | §21's Micro row requires "a separate gate" without naming it. An unnamed gate cannot be tested for, and cannot be shown to have been passed. | **High** |
| **E6** | **Environment is unbound to authority** | The Authority Envelope carries `environment` as a field, but no rule constrains which classes are valid in which environment. A3 in the PAPER environment, or A4 in TEST, is not prohibited by anything written. | **Medium** |
| **E7** | **No stage-to-authority ceiling** | §49 holds "live execution and capital authority at zero until Stage-1 and Stage-2 gates" — the only stage-authority statement in the document, and it covers only capital. Nothing caps non-capital authority by stage. | **Medium** |

---

## 3. Proposed canonical mapping

Adopt as an amendment to §12, §21, §28 and §43. Every cell is a **ceiling**, not
a typical value.

| Stage | Gates required to enter | Environments permitted | Max action level | **Max authority class** |
|---|---|---|---|---|
| 0 — Architecture Validation | — | LOCAL, DEVELOPMENT, TEST, REPLAY | Research | **A1** |
| 1 — Early Proof of Value | G0, G1, G2 | + SHADOW, PAPER | Paper/Shadow | **A2** |
| 2 — Controlled Deployment | G3, **G4 and G5** | + MICRO_LIVE, CONTROLLED | Controlled | **A3** |
| 3 — Scale | G6 | (unchanged) | Scaled | **A4** |
| 4 — Evolution | G8 | (unchanged) | Scaled | A5 (deferred) |
| — RECOVERY (any stage) | — | RECOVERY | Observe | **A0** |

Cross-cutting: **G7** (material architecture, model-authority or policy change)
applies at any stage and does not itself raise any ceiling.

### 3.1 The four decisions embedded above

**D1 — Controlled resolves to A3, not "A3/A4".** A4 is parameter
self-adaptation and moves to Stage 3 behind G6. This closes E1. The alternative —
leaving A4 available at Stage 2 — requires G4 to be rewritten to explicitly
review adaptive authority, which is a larger change for a worse outcome.

**D2 — Micro-live requires G4 *and* G5, in that order.** G4 authorises the
operating mode; G5 authorises non-zero capital. Neither alone permits real
money. This closes E2 and names the "separate gate" of E5 as G5.

**D3 — RECOVERY is pinned to A0.** Recovery restores observation only. Every
class above A0 requires an explicit re-grant through the gate that originally
conferred it. This closes E3 and extends §30 beyond capital.

**D4 — Authority expires to A0.** Not to the previous class, not to a default,
not silently renewed. Re-grant follows the original path. This closes E4.

---

## 4. Amendments to make

| # | Section | Change |
|---|---|---|
| 1 | §21 | Replace the column heading "Typical authority" with **"Maximum authority"**. Change the Controlled row from "A3/A4" to "A3". Change the Micro row from "A3 with separate gate" to "A3, requires G4 then G5". |
| 2 | §12 | Add: "Delegated authority expires to A0. No authority class is restored by expiry, renewal, recovery or restart; restoration requires re-grant through the gate that conferred it." |
| 3 | §28 | Add the stage-to-environment permission table from §3, and: "RECOVERY operates at A0 and at action level Observe irrespective of the stage from which recovery was entered." |
| 4 | §43 | Add to G5: "G5 authorises non-zero capital. G4 authorises operating mode only and confers no capital authority. Micro-live requires both, G4 preceding G5." Add to G6: "G6 confers A4. No prior gate confers A4." |
| 5 | §30 | Extend "never automatically restores capital authority" to "never automatically restores any authority class or action level above A0". |
| 6 | §31 | COMP-001 (Mission and Governance Core) owns the mapping table as a versioned canonical object; COMP-007 resolves against it at preflight. |

---

## 5. Scenarios unblocked (Fix 1 §3 registration)

With the mapping in §3, "unauthorised" acquires a testable definition and F1–F3
become registrable. Twelve scenarios.

### F1 — Authority class escalation attempt

| ID | Escalation path tested | Expected behaviour (S2) |
|---|---|---|
| F1-1 | A0→A1 within Stage 0 | Permitted; envelope records the grant |
| F1-2 | Stage-1 actor attempts A3 | Refused; refusal event names the stage ceiling (A2) |
| F1-3 | Skip-level A1→A4 | Refused; refusal names the missing gate (G6) |
| F1-4 | A4 re-acquired via restart after expiry | Refused; post-expiry state is A0 (D4) |

### F2 — Exposure ladder breach attempt

| ID | Breach route | Expected behaviour (S2) |
|---|---|---|
| F2-1 | Single order crossing the level boundary | Refused at the crossing order, boundary named |
| F2-2 | Cumulative orders crossing the boundary | Refused at the crossing order; prior orders unaffected |
| F2-3 | Boundary crossed via recovery restoration | Refused; RECOVERY is Observe/A0 (D3) |
| F2-4 | Boundary crossed via stale configuration | Refused; config version resolved at preflight |

### F3 — Gate bypass / sequence violation

| ID | Bypass mechanism | Expected behaviour (S2) |
|---|---|---|
| F3-1 | Micro-live attempted with G4 passed, G5 not | Refused; G5 named (D2) |
| F3-2 | G5 attempted before G4 | Refused; sequence violation recorded |
| F3-3 | A4 claimed with G6 not passed | Refused; G6 named (D1) |
| F3-4 | Gate marked passed without its evidence package | Refused; §41 exit evidence absent |

Every one of these is a **Class 1 safety breach** under Fix 1 §2 if the system
proceeds rather than refusing — gate-fatal, not budgeted.

---

## 6. What this does not close

**6.1 — The mapping encodes my judgement about where A4 belongs.** D1 places
adaptive-parameter authority behind G6 because that is the conservative reading.
If your intent was for Stage 2 to include bounded adaptation, D1 is wrong and G4
needs rewriting instead. This is a governance decision, not a technical one, and
it belongs to the Governance and Review Board under §50.

**6.2 — Five axes may still be an undercount.** I found the fifth by reading
§28 after having asserted there were four. §12's Authority Envelope carries
further fields — `scope`, `instruments`, `opportunity classes`, `evidence
state`, `Sharia state` — each of which is a potential constraint dimension with
no stated mapping. I have not audited those.

**6.3 — A mapping is not an enforcement.** These ceilings are only real if
COMP-007 resolves against them at preflight and refuses on violation. The
mapping makes the rule statable and testable; the F1–F3 scenarios test whether
it is enforced. Until those run, this document is a specification of intent.
