---
section: 1
title: "Document Control"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §1 — Document Control

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

> Section 51 governs whether an amendment is permitted, on what grounds, with
> what evidence, and who rules. This section records what was changed. A change
> recorded here without a ruling under §51 is a description of an edit, not an
> amendment in force.

```
1. DOCUMENT CONTROL
ARCH-06 v1.6 is the final target architecture baseline produced from the five source architectures and the subsequent comparative, stress-test and learning-loop refinements. It supersedes ARCH-06 v0.1, v0.2, v0.3, v1.0, v1.1, v1.2, v1.3, v1.4 and v1.5 as the controlling design document.
v1.1 amendments (sections 12, 18, 21, 28, 29, 30, 31, 39, 43, 46) arise from the Stage-1 gate-achievability analysis. Each is marked [AMENDED v1.1].
v1.2 amends section 46.5 only, and is marked [AMENDED v1.2]. The v1.1 aggregate criterion required both a central pass rate of at least 80% and a lower 95% bound above 60%. Executable validation of the gate scorer against a synthetic system of known reliability established that the lower-bound clause never binds (it reads 1.00 at every true suite rate from 78% upward), so all gating fell to the central clause - a bare point estimate compared against a threshold, carrying no interval, in a gate that requires intervals everywhere else. The v1.1 claim of 97.8% power at true reliability 80% described the slack clause; the binding clause returned 0.57 at that reliability. Section 46.5 now states a single clause carrying a confidence treatment. This amendment was made before any Stage-1 result existed, as section 46.11 requires.
v1.3 amends sections 28, 41, 46.2 and 46.4, marked [AMENDED v1.3], and arises from executable stress testing of the v1.2 design. Exhaustive enumeration of the governance state machine (14,814 reachable states) confirmed that decisions D1 to D4 close their gaps transitively - no composed path reaches A4 without G6, capital without G5, capital at stage 1, or any authority above A0 surviving RECOVERY - but found two defects: authority was not bound to environment, permitting A3 in the PAPER environment by a wholly legal transition sequence; and the section 28 table, read literally, permitted no stage to enter RECOVERY. A taxonomy probe found a third: a correct cost-registry refusal under section 29 was indistinguishable from a system hang and scored as a zero-tolerance liveness breach, penalising the conservative behaviour that closing R-002 requires. A fourth was found by inspection: section 41 requires value-weighted recall while section 46 specified plain recall.
v1.4 amends sections 21, 25, 31, 41, 43 and 46, marked [AMENDED v1.4]. It introduces D7, separating adaptive COMPUTATION from adaptive AUTHORITY. D1 placed A4 behind G6 and, by binding capability to authority, deferred the first execution of adaptive machinery to Stage 3 - at maximum scale, with no operational history, and simultaneously with a scale increase, making any reliability regression unattributable between the two changes. D7 permits adaptive computation from Stage 1 in shadow and paper while retaining A4 behind G6, so that the authority is granted to machinery with an evidence record rather than to a specification. This is safe only because D5 caps authority by environment: shadow and paper are ceilinged at A2, so an adaptive proposal computed there cannot be applied irrespective of routing behaviour. v1.4 also specifies the G6 evidence bar, which v1.3 left unset.
v1.5 amends section 43 G6-2 only, marked [AMENDED v1.5]. It resolves an apparent circularity: G6-2 requires a realised-edge window that a programme might shorten by scaling, while G6 is the gate governing scale. Analysis shows the circularity does not exist in the capital dimension, because the Sharpe ratio is invariant to capital - identical exposure-independent t-statistics at every capital level - so scaling buys no evidence whatever. Under market impact it is worse than neutral: modelled impact reduces realised net Sharpe as capital rises, lengthening the evidence window from 4.2 years at low exposure to 30.1 years at high. The window is shortened only by BREADTH, meaning additional effective-independent return streams, which section 43 places under G7 as a material model and policy change rather than under G6. G6 therefore does not gate its own evidence. A narrow provision, G6a, is added for the case where minimum position sizing means breadth genuinely requires additional capital.
v1.6 folds back findings produced by BUILDING the Stage-1 stress suite rather than by reading the architecture. 108 of 176 scenarios across domains A, B, C, F and G were specified and their detection oracles validated against deliberately injected faults; the exercise surfaced fifteen architecture-level requirements that no amount of design review had produced, because each became visible only when something had to be checked from a run record. They are marked [AMENDED v1.6] and touch sections 15, 21, 22, 24, 25, 26, 28, 29, 30, 31, 35, 39 and 46. The most consequential is the run record contract now specified in section 35: oracles read it and nothing else, so any requirement absent from it is untestable and therefore unenforceable.
Amendments to sections 21, 43 and the A4 authority placement remain subject to Governance and Review Board ratification; the AAOIFI purification question in section 29 remains subject to Sharia Authority ruling; the value function in section 46.7 requires a mission ruling. All other sections are unchanged from v1.0.
Baseline status: final architecture design; implementation evidence pending.
Authority status: no live trading, capital release, constitutional amendment or Sharia ruling is created by this document.
Change rule: breaking changes require an Architecture Decision Record, source impact analysis, migration plan, rollback plan, conformance tests and approval.
Traceability: each active responsibility maps to one of 13 components and one or more source architectures or an explicit new hybrid gap.
Review rule: every stage gate creates a new evidence package and may constrain, amend or retire implementation details without changing the approved mission and invariants.
```
