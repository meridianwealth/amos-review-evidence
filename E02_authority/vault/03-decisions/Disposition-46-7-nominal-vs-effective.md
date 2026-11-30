# Disposition — §46.7's 300 floor: NOMINAL or EFFECTIVE

**RULED: EFFECTIVE.** Hussain, 2026-08-09. Ratified in
`MILESTONE_LEDGER.md` addendum 41, which is the record of ratification; this
note carries the reasoning only.

## The question

§46.7 requires precision and value-weighted recall to be demonstrated "over a
minimum of 300 labelled positive predictions". The S023 breadth thrust reads
one market-wide input, so every instrument fires on the same dates. At the
registered §28 operating point there are 12 distinct events. 300 positives
would be those 12 dates replicated across 25 instruments.

Is the floor 300 raw predictions, or 300 independent ones?

## Why EFFECTIVE

1. §46.7 names a 99% Wilson lower bound. Wilson assumes independent Bernoulli
   trials. Under the nominal reading the clause is satisfied by a number its
   own chosen statistic cannot support.
2. §46.9 warns about exactly this case adjacently, and separately requires
   effective instrument count with rho-bar reported.
3. §46.2 already deflates nominal by ICC, ratified in addendum 23 on the same
   reasoning. Nominal would make §46.7 the one place a clustered count is
   taken at face value.

The nominal reading was available on the clause's face — 12 x 25 = 300 is
arithmetic, not a contrivance, and §46.7's closing paragraph argues that
labels rather than sample size are the binding constraint, which reads as a
clause thinking in raw counts. It was considered and not taken.

## What it costs, stated rather than minimised

The registered §28 operating point cannot reach 300 effective positives at any
universe size, at any measured ICC. Of the 45 sized operating points, 4 are
unreachable, 32 are contingent on a labelling rule and horizon that remain
unregistered, and the 9 that are reachable all sit at the 0.50 midline, where
the detector has stopped being a breadth thrust.

§46.7 is therefore not satisfiable by this detector. That is a finding about
the signal, not an obstacle to be engineered around, and it is what the gate
exists to produce.

## What was NOT decided

Universe, operating point, labelling rule and horizon remain blank. They are
left blank deliberately: registering them against a detector that cannot use
them would be registration theatre. §46.7 is not amended and must not be —
changing a threshold after measuring that it cannot be reached is what §46.11
names as rationalisation.
