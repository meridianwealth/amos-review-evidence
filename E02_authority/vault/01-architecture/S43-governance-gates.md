---
section: 43
title: "Governance Gates"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

Last substantive edit: 2026-07-30 — G1 redefined and G1-CERT added
(screened/compliant claim split, ratified 2026-07-30).

# §43 — Governance Gates

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

> **Divergence closed, 2026-07-30, same day it was raised.**
> `EligibilityRegistry.g1_ready()` briefly implemented the *pre-amendment* G1
> — requiring `ruling_authority`, which the redefinition above moves to
> G1-CERT. It was rewired at the architecture owner's direction and now tests
> for the screening record at evidence tier S1–S4, with M5's two
> Definition-of-Done tests rewritten in the same commit. **Code and this
> section agree.**
>
> **Consequence worth reading before relying on it.** G1's registry evidence
> is now *complete* against the shipped register, where before the amendment
> it was unsatisfiable by construction. That is not the same as G1 having been
> passed: gates are conferred by a governance authority and recorded in
> `config/system.yaml`'s `gates_passed`, which ships empty. It does mean the
> first gate conferral is no longer blocked behind the Sharia authority
> appointment (open item #1), which is a change to open item #10's dormancy
> rationale — corrected in place there. See the `MILESTONE_LEDGER.md` addendum
> dated 2026-07-30.

```
43. GOVERNANCE GATES
Gate | Approval
G0 | Mission, architecture baseline and authority model.
G1 | Sharia methodology and instrument scope. [AMENDED 2026-07-30 — redefined below]
[AMENDED 2026-07-30] G1 redefined, and G1-CERT added. Ratified 2026-07-30 (Hussain, CTO, named governance authority). Source: ARCH-06 Amendment — Sharia-Screened / Sharia-Compliant Claim Split, §3.
G1 (redefined) | Approves that each instrument in the traded universe carries a Sharia SCREENING record - a named, versioned, sourced methodology consistently applied - recorded in the eligibility registry with evidence tier S1-S4. G1 does NOT require ruling_authority to be populated, and does not by itself authorize the claim "Sharia-compliant."
G1-CERT | New, claim-triggered, not stage-triggered. Required before the term "Sharia-compliant" (or equivalent) is asserted to any party outside the engineering team - investor materials, counterparty disclosures, marketing, regulatory filings, or any other external-facing surface. Fires independent of trading stage or authority tier. Requires ruling_authority populated by a named, appointed Sharia authority on the specific instrument in question. Until G1-CERT is required (i.e., while AMOS trades only the architect's own capital and makes no external compliance claim), it remains dormant without blocking anything.
Open under G1, and Sharia-interpretive rather than engineering (section 14): which specific AAOIFI ratios/thresholds apply, how they extend to crypto, and what evidence tier a given screening method qualifies for. These remain for the appointed authority; the amendment defines where the claim boundary sits and does not resolve them.
G2 | Security, data, evidence and clean-release baseline.
G3 | Stage-1 experiment and reporting.
G4 | Micro-live or controlled operational mode. Authorises operating mode only and confers no capital authority. [AMENDED v1.1]
G5 | Capital or external-user exposure. Authorises non-zero capital. Micro-live requires G4 and G5, G4 preceding G5; this is the separate gate referenced in section 21. [AMENDED v1.1]
G6 | Scale increase. Confers A4. No prior gate confers A4. [AMENDED v1.1]
[AMENDED v1.4] G6 evidence bar. Four requirements, all necessary, none sufficient alone.
G6-1 CAPITAL RETENTION. Capital preserved over the Stage-2 operating window, with maximum drawdown inside a pre-registered bound. This is a NECESSARY FLOOR AND NOT EVIDENCE OF EDGE. A system with no edge whatever retains capital 50% of the time at every horizon, and a system losing money at an annualised Sharpe of -0.5 still retains capital 36% of the time over six months. For retention alone to constitute 95% evidence at a true Sharpe of 0.5 requires 10.8 years of operation. It is recorded as a hard constraint - what has lost capital cannot be scaled - and shall never be cited as demonstrating an edge.
G6-2 REALISED EDGE. The lower 95% bound on realised NET Sharpe, computed after registry-resolved costs, shall exceed zero over a pre-registered window. This is the discriminating criterion: a system with no edge passes it at exactly the alpha level, 5%, at every horizon. The window shall be pre-registered under the section 18 discipline together with its detection power.
[AMENDED v1.5] G6-2 window shortening. Three levers exist and only one is legitimate.
CAPITAL SCALE DOES NOT SHORTEN THE WINDOW. The Sharpe ratio is a ratio of return to volatility and is invariant to exposure: doubling capital doubles both return and volatility and leaves the t-statistic unchanged. Ten thousand and one million produce identical evidence after identical time. Under market impact scaling is worse than neutral, since impact reduces realised net Sharpe as size rises: on a modelled impact schedule the window lengthens from 4.2 years at low exposure to 30.1 years at high. Scaling to gather evidence faster degrades the quantity being measured. No scale increase shall be justified on evidence-acceleration grounds, and any proposal that so argues shall be refused at G6 on this clause.
FREQUENCY IS FORECLOSED BY COST. Additional round trips shorten the window only where net edge per trip survives the registry-resolved cost; at the current cost level this lever is unavailable and shall not be assumed.
BREADTH IS THE LEGITIMATE LEVER, AND IT IS CAPPED. Additional effective-independent return streams accumulate evidence in parallel; portfolio Sharpe scales as the square root of EFFECTIVE streams, which converges to 1/rho-bar however many nominal streams are added. At a mean pairwise correlation of 0.2, twelve streams reduce a thirty-year window to eight; at 0.8, twenty-five streams reduce it only to twenty-four. Breadth is a material model and policy change and is therefore governed by G7, NOT by G6. G6 does not gate the evidence G6 requires, and the apparent circularity does not arise.
Where breadth is exhausted - rho-bar too high for additional streams to help - and the required window exceeds what the programme can run, that result is itself the finding: the edge is not strong enough to scale on evidence. G6 shall not be passed on a shorter window instead, and the window shall not be re-registered after results are observed.
G6a EVIDENCE SCALE. A narrow provision for the single case where minimum position sizing means additional streams cannot be funded within existing exposure. G6a authorises a bounded capital increment for the sole purpose of funding breadth, subject to all of: the increment sized by TOLERABLE LOSS - the 95th-percentile loss over the pre-registered window computed on the assumption that the true edge is ZERO - and never as a multiple of current exposure; a stated expiry after which the increment automatically reverts unless G6 proper has been passed; no increase in per-stream exposure, the increment funding new streams only; and the incremental streams pre-registered with their expected contribution to effective N, so that the claim that breadth is being bought is checkable rather than asserted. G6a confers no A4 and is not a scale increase within the meaning of G6; a programme that has passed G6a has not passed G6.
G6-3 LIVE READINESS. All Stage-2 exit evidence of section 41 demonstrated under live conditions: repeatable controlled operation, independent reconciliation, security and recovery tested, material failure modes contained, approved operator and runbook. Conformance tests T1 to T10 of section 39 passing. Kill-switch exercised live, including fail-to-fire, fire-late, false-fire and partial-fire cases.
G6-4 ADAPTATION CALIBRATION. A scored adaptation-proposal record under D7 demonstrating calibration over a pre-registered minimum count, for every adaptation class testable before Stage 3. Capacity and market-impact adaptation is exempt under D7 and is recorded as accepted residual exposure.
The G6-2 window and the G6-4 minimum count are pre-registered before the evidence period begins and are not adjusted after results are observed.
G7 | Material architecture, model-authority or policy change.
G8 | Stage-4 adaptive autonomy or domain expansion.
```
