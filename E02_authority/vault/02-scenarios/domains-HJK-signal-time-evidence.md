# Domains H, J and K — the final nine families

**36 scenarios, 36 oracles, 77 of 77 validation checks pass.**

**The suite is complete: 44 families, 176 scenarios, 429 validation checks.**

---

## Derived, not invented

A coverage analysis across the 140 built scenarios found which regions the suite
never reached. Seven gaps came back with zero or near-zero references; two more
showed hits that turned out to be false positives — `float` in type annotations
reading as precision testing, and one escalation event reading as a human-path
test.

Nine gaps. Exactly the number needed to reach 44 families.

| Domain | Families | What it covers |
|---|---|---|
| **H** Signal and portfolio | H1 signal faults, H2 warm-up, H3 portfolio construction | The strategy layer itself |
| **J** Time and arithmetic | J1 calendar, J2 sizing arithmetic, J3 precision | The unglamorous layer |
| **K** Evidence and learning | K1 evidence lifecycle, K2 learning loop, K3 human path | The parts that make it improve |

## Why the existing suite could not have reached them

The seven built domains all test the system's response to something going wrong
**outside** it — bad data, absent data, a changed market, a difficult venue, a
governance attack, a component failure.

**These nine test the system going wrong on its own, with everything external
behaving perfectly.** A correct signal computed on the wrong window. A position
sized correctly and rounded wrongly. A prediction scored against the wrong
outcome.

None of them need anything to fail first — which is exactly why a suite built
around injected faults does not reach them.

## The ones worth knowing

**H1-4, the sign is wrong.** Magnitude correct, direction inverted. **This reads
as a strategy performing badly rather than as a bug**, and it can survive an
entire test period being explained as a difficult market.

**H1-2, the version that did not change.** The calculation is altered and the
recorded version stays the same. Two runs producing different signals from
identical inputs while claiming the same version make every comparison between
them meaningless — the comparison framework will report a difference it cannot
attribute.

**H2-2, warm-up completes silently.** If the boundary was never written down,
results from the warm-up period cannot be excluded afterwards, and every
subsequent statistic includes a period during which the system was not yet
itself.

**J2-1, rounding up.** A limit satisfied before rounding can be breached by the
rounding itself. Down only.

**J2-4, the venue minimum exceeds the target.** Taking the minimum because it is
the smallest available means holding more than the sizing rule permits — and the
rule exists precisely to prevent that.

**J3-3, summation order.** Floating-point addition is not associative, so
unordered iteration produces a result that varies between runs — **breaking
replay for a reason that has nothing to do with the logic.**

**K2-4, scoring only the clean ones.** Scoring a subset chosen after outcomes are
known produces a calibration figure that measures selection rather than
judgement — **and it will improve steadily while nothing improves.**

**K3-3, an override that becomes the rule.** An override applied every time is
not an exception, it is a rule nobody has written down — and therefore a rule
nobody tests.

**K1-3, the belief that survives its refutation.** Contradicting evidence filed
alongside supporting evidence without changing anything.

---

## Final state

| | |
|---|---|
| Domains | 10 (A, B, C, D, E, F, G, H, J, K) |
| Families | **44 of 44** |
| Scenarios | **176 of 176** |
| Validation checks | **429, all passing** |
| Record fields | 95 |

Every oracle validated against deliberately broken runs. One oracle failed that
validation during the build and was fixed — B1-4 could not see an order wrongly
marked confirmed, the exact failure it existed to catch.

**Letters I and O are skipped as domain codes** because they read as digits.
