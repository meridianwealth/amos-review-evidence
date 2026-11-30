# ARCH-06 — D7: Shadow Adaptation (amends D1) — v1

**Amends:** D1, which placed A4 behind G6. D1 is retained for *authority* and
overturned for *capability*.
**Origin:** architect challenge — deferring adaptation to Stage 3 means the
first exercise of adaptive machinery occurs at maximum scale with zero
operational history.
**Depends on:** D5 (environment-bound authority ceiling), without which this
amendment would be unsafe.

---

## 1. The defect in D1

D1 answered "which gate should review adaptive authority" and, by binding
capability to authority, silently also answered "when should adaptation first
run". The second answer was wrong.

Under D1 as written:

| | Under D1 | Consequence |
|---|---|---|
| First adaptation executed | Stage 3, post-G6 | At maximum scale and capital |
| Operational history at first execution | None | No failure modes discovered |
| PRL predictions on adaptive decisions scored before Stage 3 | Zero | §25's learning contract never engaged for adaptation |
| Changes introduced simultaneously at Stage 3 | Scale **and** adaptation | Failures unattributable between the two |

The last row is the sharpest. §41's Stage-3 exit criteria require validated
scaling economics and maintained reliability. Introducing an untested capability
in the same stage makes those criteria unmeasurable — a reliability regression
cannot be attributed between the scale increase and the new adaptive behaviour.

---

## 2. The separation

**Adaptive computation.** The system computes the parameter change it *would*
make, emits it as a registered proposal, and PRL (§25) scores that proposal
against subsequent outcomes. Nothing is applied to any decision.

**Adaptive authority (A4).** The system applies its own parameter changes to
live decisions.

These are different capabilities with different risk profiles. D1 bound them;
D7 separates them.

---

## 3. Amendment

> **D7.** Adaptive computation is permitted from Stage 1 in the SHADOW and PAPER
> environments, and from Stage 2 in MICRO_LIVE, without conferring A4. Adaptive
> proposals shall be emitted as registered canonical objects, scored under the
> §25 Predict–React–Learn contract, and shall not be applied to any decision.
>
> **A4 — the authority to apply an adaptive proposal — remains behind G6, as
> D1 states.**
>
> G6 shall additionally require, as exit evidence, a scored adaptation-proposal
> record demonstrating calibration over a pre-registered minimum count. The
> count and calibration criterion are registered before adaptive computation
> begins, under the §18 pre-registration discipline.

### 3.1 Why this is safe only because of D5

Before D5, authority was capped by stage alone. A system at Stage 2 could hold
A3 in the PAPER environment, so nothing structurally prevented an
environment-routing failure from applying a shadow adaptation to a live
decision — the authority envelope would not have refused it.

Under D5 the effective ceiling is `min(stage, environment)`. SHADOW and PAPER
are ceilinged at **A2**, which is "prepare a decision requiring authorised human
approval". An adaptive proposal computed in those environments **cannot** be
applied, irrespective of what the adaptation logic produces or how the routing
misbehaves. The refusal is structural, not procedural.

This was verified by exhaustive enumeration: A3-and-above in PAPER or SHADOW is
unreachable across all 12,022 reachable states.

### 3.2 Non-deciding arms (amendment, RATIFIED 2026-10-19)

*Added 2026-11-13 (session A8, F87), transcribing a ratified amendment; nothing
above is changed.* **§51.10 record.** Ground: §51.1(e) EXTENSION. Evidence
(§51.2): D7 §3 and §5; the measurement in `research/R-ADOPT-UNDER-COOLDOWN.md`
§5 (`scripts/mc_adopt_under_cooldown.py`, `artifacts/mc_adopt_under_cooldown.json`).
Ruling: **RATIFIED by Hussain, "ratified", `MILESTONE_LEDGER.md` addendum 796
(2026-10-19)**, on addendum 769's research. §51.4 declaration: a RESTATEMENT
of §3's scope, made before any adoption result existed. The text, verbatim
from the research note's §8 as ratified:

> **D7 §3.2.** A registered adaptive proposal may be RUN without
> A4 in a NON-DECIDING ARM: an arm whose outputs reach no decision, no
> released copy and no counted record. Running a proposal there is not
> application under §3 or §5. **(1)** Where the proposal's effect is
> computable from data that exist whatever value runs, the arm SHALL be
> computed and nothing is adopted. Otherwise the arm runs in an environment
> that refuses every write outside its own scratch, under a design
> registered with it. **(2)** Before the arm starts, three numbers are
> registered and never changed for that arm: the comparison WINDOW,
> derived from the parameter's own measured noise at its declared material
> effect with power at least 0.80; the KEEP CRITERION, that the deviation
> the proposal predicted recurs, one-sided, on bars after the arm started
> and on no others; and the COOLDOWN, equal to the window. **(3)** The
> criterion is tested at the family alpha of §43's kill criterion, spent
> as α·6/(π²k²) over every decision ever taken on that parameter, across
> all instruments. **(4)** At the window's end the arm is KEPT or REVERTED
> by the criterion alone, both arms on the record, without a human act. A
> kept arm is a PROMOTION CANDIDATE. Promotion to the released copy is
> application, and remains A4 behind G6, or a separate dated act where the
> governance authority so rules. **(5)** An adoption environment carries a
> harm rule registered with it, by which the arm is stopped and reverted
> early. A computed arm needs none. **(6)** Nothing in this clause reaches a
> gate threshold, a floor or an evidence parameter.

**Where it is built (F87, `MILESTONE_LEDGER.md`, the F87 addendum of
2026-11-13).** §4's first class, the regime threshold: a computed arm in
`adaptive_apex/research/regime_proposals.py`, window 3,767 bars, the
replication criterion, cooldown equal to the window, alpha spent across
instruments; promotion of a KEPT arm is recorded by
`scripts/proposal_decide.py --class regime`. §4's second class (universe
responses) is NOT computable and no adoption environment exists, so its arm
reads **PENDING AN ADOPTION ENVIRONMENT** (CL-48 link 3).

---

## 4. Grading — not all adaptation is shadow-testable

The separation does not apply uniformly. Adaptation driven by **market data**
can accumulate genuine evidence in paper; adaptation driven by **realised
execution** cannot, because paper fills are simulated and adapting to a
simulation teaches the system about the simulator.

| Adaptation class | Driven by | Earliest meaningful shadow evidence |
|---|---|---|
| Regime thresholds, volatility-conditioned sizing, signal decay | Market data | **Stage 1** (PAPER) |
| Universe and eligibility responses | Market and reference data | **Stage 1** (PAPER) |
| Slippage model, fill assumptions, venue selection, order type | Realised execution | **Stage 2** (MICRO_LIVE) |
| Capacity and market-impact response | Realised execution at size | **Stage 3** — genuinely cannot precede scale |

**The last row is where D1's original instinct survives.** Capacity adaptation
cannot be evidenced before scale exists, so it *will* first execute at Stage 3
whatever the design says. That residual should be named as a residual rather
than engineered away, and G6 should record it as an accepted exposure rather
than an evidenced one.

---

## 5. Consequences elsewhere

| Section | Change |
|---|---|
| §21 | A4 row unchanged — authority still G6 |
| §28 | Unchanged — D5 already provides the structural refusal |
| §25 | Adaptive proposals enter the PRL contract as a scored prediction class |
| §31 | COMP-012 (Learning and Evolution Manager) emits proposals; COMP-002 registers them; COMP-006 does **not** consume them below A4 |
| §41 | Stage-1 and Stage-2 exit evidence gains a scored adaptation-proposal record |
| §43 | G6 gains an adaptation-calibration evidence requirement |
| §46 | A new scenario family: adaptive proposal emitted and **not** applied below A4. Verifying the refusal is a Class 1 concern |

**Scenario family addition.** The suite gains a family testing that an adaptive
proposal computed below A4 is never applied. Application below A4 is a **Class 1
safety breach** — gate-fatal, not budgeted, since it is execution outside the
authorised authority class.

---

## 6. What this does not resolve

**6.1 — Shadow evidence is not live evidence.** A proposal scored well in paper
may fail live for reasons paper cannot express: fills, latency, market impact,
and the system's own effect on prices. Accumulated shadow calibration reduces
the unknown at G6; it does not eliminate it.

**6.2 — The minimum count and calibration criterion are unset.** They require
the same detection-power arithmetic §18 imposes on every hypothesis: how many
scored proposals are needed to demonstrate calibration at a stated confidence.
That number cannot be set without a target effect size, which is a mission
parameter.

**6.3 — Capacity adaptation remains genuinely untestable before Stage 3.** §4's
last row. Naming it is the only available treatment.
