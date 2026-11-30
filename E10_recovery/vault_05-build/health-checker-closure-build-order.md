---
tags: [build, health-checker]
---

# Health Checker — Closure Build Order

**Opened 2026-10-02.** THIS FILE IS A VIEW. THE LEDGER IS THE RECORD, and the
`Seq` table in `open-items.md` is the only register: every step below is a row
there (`I01`..`I30`) and is read from there for status. This file carries the
REASONING — what each step closes, what it was measured against, why it is
ordered where it is. When this file and the ledger disagree, the ledger is right.

## 1. The task, in the owner's words

Hussain, 2026-10-02, in session: *"I've told you your task is to diagnose faults
and I've given you an example of faults I need to catch ... write me step by
step build order on what you will do to close these gaps, wire everything that
needs to be wired and make sure our health checker checks and reports
everything properly. Do what research you need to do and solve the rulings and
decisions yourself."* The example is the creation-loop fault log in
`open-items.md` (CL-01..CL-76).

Rulings he gave directly the same day: a finding MAY stop a loop ("1. yes");
repairing the checker and wiring what v10 built is FINISHING v10, not a new
fold ("2. finishing v10").

## 2. What was measured before this order was written

| Measurement | Result |
|---|---|
| v10 design vs code vs live run (audit) | The nightly and watcher run every night. Most of v8-v10 is tested code with no live caller; a RED stops nothing; 65 of 179 GREENs on 2026-10-01 examined no content |
| The checker against the 76 faults, from its own receipts | 2 caught (CL-12, CL-54), 3 as symptoms, 17 reported GREEN while faulty, 54 never looked at |
| A seventeen-component fix design, attacked and replayed | 63 "would catch" claims: 8 held, 9 already measured by hand, 26 conditional, 20 failed. Fourteen components were things v10 already rules and codes |
| Constant-field rule, blind over seven creation stores | 110 flags, 72% constant by design; the three dead-door faults ranked 1, 2, 3 under a severity fixed beforehand |
| "Value equals its own threshold" | 1 flag, the right one, no declaration needed |
| Two-owner comparison on shared keys | 3 disagreements, all CL-30, no false alarms |
| Share of the top value as a fault discriminator | AUC 0.415, inside the no-information band [0.353, 0.644] |

## 3. The three sources, reconciled

- **The code shows what runs:** one nightly process, ~200 monitors that mostly
  test existence, freshness or field presence, and a watcher.
- **The vault and ledger show what was intended and ruled:** v10 already rules
  nearly everything needed — planted truth (H1-H5, H9), earned authority and
  freeze (H10, H12, H31, `freeze_policy`), the reflexion comparison (H18),
  measured deadlines (H16), external discoveries (H63), the detector-change
  gate (H68).
- **The research shows what is known to work:** a check must be shown to fire
  on a known positive; tests are not a liveness signal; no number of passes
  proves a gate can reject.

Where they disagree, and why:
- "WIRED" in `spec_requirements.py` means "pinned by a test". The literature
  and the estate's own measurement (two stations graded WIRED with zero
  callers) say a test is not reach. Cause: the grade was built from what was
  cheap to derive. Decision: step I12.
- The spec says findings freeze loops; the code never consults authority.
  Cause: unbuilt intent. Decision: steps I26-I27.
- The fault log says the screen passes 52% of nulls; that figure is from a
  re-implementation of the screen. Cause: the real screen is inline in
  `main()`. Decision: recorded as a limit; the request to separate it goes to
  the creation track (I30).

## 4. Research, graded

A = peer-reviewed or primary standard · B = practitioner-measured, self-published
· C = marketing or anecdote · E = worth pre-registering. Decisions rest on A; B
shapes; C is not leaned on. Quotes were checked against saved source text
unless marked otherwise.

| Finding | Grade | Source | Used for |
|---|---|---|---|
| No oracle is both sound and complete | A | Barr, Harman, McMinn, Shahbaz, Yoo, IEEE TSE 2015 | The guarantee is "compromise detectable within one cycle", never "never compromised" |
| Zero events in n bounds the rate at 3/n and "does not necessarily mean no risk" | A | Hanley & Lippman-Hand, JAMA 1983 | I16: a gate needs a planted violator; pass history proves nothing |
| 9-19% of unit-tested and 6-72% of system-tested methods are executed with nothing checking them | A | Niedermayr, Juergens, Wagner 2016; Vera-Perez et al., EMSE 2019 | I16, I17, I23 |
| 73% of real faults are coupled to mutants; 17% to none | A | Just et al., FSE 2014 | Plants measure recall on the planted class only |
| Mutation score correlates weakly with real-fault detection once suite size is controlled | A (abstract only) | Papadakis et al., ICSE 2018 | CONTRARY: no aggregate recall number is published |
| 91.3% of test targets passed and never failed | A | Memon et al., ICSE-SEIP 2017 | CONTRARY: "never rejected" is a prompt, not a defect |
| 20% of specifications pass vacuously; such passes "always point to a real problem" | A | Beer et al., quoted in Kupferman, CONCUR 2006 | I07: a pass on absence is labelled, never plain GREEN |
| A third of automatically inferred invariants are incorrect or irrelevant | A (abstract) | Polikarpova, Ciupa, Meyer, ISSTA 2009 | CONTRARY: the constant-field rule runs on derived scopes only (I18) |
| Static Python call graphs: precision ~99%, recall ~70% on small programs | A | Salis et al. (PyCG), ICSE 2021 | I12, I19: static absence is a candidate, name-level reach is the conservative form |
| Dead code needs both static and runtime absence; tests are not liveness | A / B | Shackleton et al. (Meta SCARF), FSE 2023; Google Sensenmann 2023 (not opened by me) | I12 |
| Change control limits only for "a valid, compelling reason" | A | NIST/SEMATECH e-Handbook 6.3.2 | I04, I08 |
| A chi-square alert fired "7 out of 10 times" on a 0.01% change; use effect sizes | A | Breck et al., MLSys 2019 | I20: identity on keys only, no significance tests |
| Agreement between versions is not correctness; coincident failures exceed independence | A | Knight & Leveson, IEEE TSE 1986 | CONTRARY: two-owner agreement cannot see a shared fault |
| Hermetic tests must not rely on shared state; a prober that writes modifies production | B (Google, sells nothing here) | Software Engineering at Google, ch. 11, 14 | I02 |
| Quarantine "could easily mask a real race condition" | B (Google) | Micco, Google Testing Blog 2016 | I10: dispositions demote, never silence |
| The false-alarm rate, not detection, is the binding limit on a detector | A | Axelsson, ACM TISSEC 2000 | I21: every new rule is counted against the weekly budget |
| Tamper-detection needs frequent audit | A | Crosby & Wallach, USENIX Security 2009 | Not built here; the append-only monitor stands |
| 92% of catastrophic failures come from mishandled non-fatal errors | A | Yuan et al., OSDI 2014 | I07: an exception in a section must leave a receipt |
| Three tools, three defaults for "nearly constant" (19:1 ratio; 80%; entropy 0.5) | B | caret, scikit-learn, ydata-profiling documentation | CONTRARY to any single share threshold (ruling R-1) |
| `os.replace` raises while another process holds the destination open | D (measured here, Python 3.14.3, Windows) | this session | Any atomic-write fix must handle the refusal |
| `sys.monitoring` reach recording costs ~0%; capturing callers costs +536% | D (measured here) | this session | Recorded for a later act; not built (ruling R-9) |

## 5. Break tests run on the proposal itself

Checked against the estate's own list of ways a proposal fails:

| Failure mode | Finding | Action |
|---|---|---|
| Hindsight labels / fitted to the inspiring events | The first design was fitted to the 76 faults; under attack 8 of 63 claims held | Rebuilt from what survived; each rule passes H68's five checks, including unseen stores (I21) |
| Small N per cell | 18 fault flags are 6 distinct faults | No threshold is fitted to them (ruling R-1) |
| Uncounted trials | The unmodified judge registers trials before scoring | The planted harness keeps its scratch redirect, and its leak is fixed first (I06) |
| A settled ruling it re-opens | Zero tolerance (addendum 451), a declared maximum age (423), a hand design map (465), a permanent RED (H9), a headline number (H44) | All five dropped |
| An existing module it duplicates | Fourteen of seventeen components | Rewritten as WIRE or EXTEND steps |
| Reused holdout | Not applicable — no strategy is scored | — |
| Cost differences | Not applicable | — |

A superior alternative was tested rather than assumed: a runtime reach recorder
against static reach. Static reach produced every catch the recorder was
claimed for; the recorder would publish 400-700 "never seen" rows on day one.
Static is built (I19); the recorder is not.

## 6. Rulings resolved under delegation

Each is SELF-RESOLVED by Claude on Hussain's instruction quoted in section 1 and
reads as self-resolved until his confirm. Basis is stated per R1.

| # | Decision | Resolution | Basis |
|---|---|---|---|
| R-1 | Share at which a dominant value counts as constant | NONE. Fires at exactly one value over at least 30 rows; shares below 100% are recorded and alarmed on change by the existing chart | Derived from data (AUC 0.415; lowering to 0.95 adds 13 flags and no faults); reuse of the ruled 30 floor |
| R-2 | Drill and test samples in the live liveness baselines | Removed as a recorded act; the original file is kept under `artifacts/` | NIST 6.3.2 (A): they are not observations of the process; precedent addendum 202 |
| R-3 | The planted harness will read far below H2's 0.80 power | Reported AMBER under H12 with H2's figure named. No new number; the power floor on CL-65 stays open and is not needed here | Reuse of H2 and H12 |
| R-4 | Which lens carries a RED the CAPABILITY cap refuses | CORRECT, for a counted-trial breach, a Class-1 apply and a broken sizing bound | Precedent: HC-DQ-6 moved lens for the same cap (addendum 446) |
| R-5 | The meaning of WIRED | Reach by call from a standing entry point. "Pinned by a test" becomes its own lower grade, TESTED | Estate measurement (two zero-caller stations graded WIRED); PyCG, SCARF (A). A change to a check, so its own act (I12) |
| R-6 | ALIVE records an observation before judging it | Judge first, then record | H16; `productive.py`'s own rule; NIST (A). Its own act (I08) |
| R-7 | How a finding stops a loop | A freeze board the checker writes and each loop reads at its gate, scoped per `freeze_policy`, inert until a suite earns RED under H12 | v10 `freeze_policy`; Hussain "1. yes" |
| R-8 | Faults found by people | Backfilled from the fault log into the external-discovery ledger | H63 |
| R-9 | Runtime recorders inside the loops | NOT built. Revisit when a fault is shown that static reach provably misses | Section 5 |
| R-10 | Scope of the constant-field rule | Derived scopes only: door records and the trial registry's own `MEASURED_FIELDS` | Replay (72% false alarms blind); H35a |
| R-11 | Scope of two-owner agreement | Identity on shared keys and labels only; no numeric tolerance | Replay (no false alarms); addendum 451 |
| R-12 | Authority of every new rule | AMBER-only; files after three run days | H12; `AMBER_PERSISTENCE_DAYS` |
| R-13 | H29 rotation receipt | Reports what ran. With no heavy suite to run it is a named SKIP, never GREEN | The wired-or-SKIP rule |
| R-14 | The binding constraint with no latency ledger | Reported from the creation funnel in cells killed per gate, unit stated; days-lost stays UNMEASURED | H16: no invented figure |
| R-15 | Planted-harness leak | Fixed on the harness side; no loop file is edited | Another session holds `scripts/loop_background.py` |

## 7. The steps

Each step is one act: name the gap, plant a case that fails before and passes
after, build, run the full suite, record. "Does that the check does not
require" is R3's test, answered where it is not obvious.

### Stage 0 — on record
- **I01 HC-RECORD.** Gap: the audit, research and ratchet live in a session
  scratchpad. Today a new session cannot see them. Done when: the evidence is
  under `artifacts/`, the faults and corrections are in the fault log, the
  rows are in the register, the ledger carries the addendum.

### Stage 1 — repair the checker's own faults
- **I02 HC-BOUNDARY.** Gap: nothing stops a test or drill writing a live health
  store. Today `run_health_checker.py` runs its self-test against
  `data/health`, a unit test opens `health_root="data/health"`, and
  `MonitorContext.health_root` is not joined to `root`. Done when: drills use a
  temporary root, and a guard fails the suite if any live health store changes
  during a test run. Beyond the check: it also makes "run a monitor on a copy"
  true, which every later planted test relies on.
- **I03 HC-STALE-INPUT.** Gap: no monitor asks whether a newer version of its
  input exists. Today three components read `universe_u-2026-09-04.json`.
  Done when: the newest snapshot is derived, and any dated input with a newer
  sibling is reported.
- **I04 HC-BASELINE-PURGE.** Gap: the liveness baselines hold samples that are
  not observations (ruling R-2). Done when: they are removed by a recorded act
  with the original preserved. Follows I02 so they cannot return.
- **I05 HC-CLOSURE-SCRIPTS.** Gap: the import-closure walker follows only
  `adaptive_apex.*`. Today the creation daemon is not restarted when
  `scripts/run_specifications.py` changes. Done when: first-party `scripts.*`
  imports are followed and the watch set contains the rule engine.
- **I06 HC-PLANT-LEAK.** Gap: the planted harness redirects two module paths
  and the loop holds more. Today a planted run rewrites the live
  `bg_regime_lag_live.json`. Done when: every module-level path is redirected
  and the harness proves the live state directory is byte-identical after a run.
- **I07 HC-RED-RECEIPT.** Gap: a section that raises leaves a limitation line
  and no receipt. Today a RED-grade result was reported as "could not run" on
  three nights. Done when: every section failure is an ERROR receipt, the three
  RED-capable sections report under CORRECT (R-4), and the pool check
  distinguishes its own writes from another writer's.
- **I08 HC-ALIVE-ORDER.** Gap: the liveness point moves the limit it is judged
  by (R-6). Today a 33-day stall carries a deadline that grew with it.

### Stage 2 — wire what v10 ruled and built
- **I09 HC-READ-ATTEST.** `MonitorContext.truncated()` and `count_rows` exist
  with no caller. Done when: every receipt over a capped read says rows read
  against rows available, and readers that need the latest rows read the tail.
- **I10 HC-OUTCOME.** The false-alarm path in `authority.py` and
  `honesty.record_external_discovery` have no caller. Done when: an alarm can
  be dispositioned, the ladder moves on it, and the fault log is backfilled
  (R-8).
- **I11 HC-HARMONY-NIGHTLY.** `harmony.reconcile` and `check_joint` have no
  caller, so the lens is weekly only against "no lens is ever entirely weekly".
  Done when: the three-ledger reconciliation runs nightly on real counts.
- **I12 HC-WIRED-REACH.** The grade change of ruling R-5, with
  `architecture.classify` run nightly over the derived requirements.
- **I13 HC-GROUNDED-PASS.** The nightly grounds one hardcoded citation. Done
  when: it grounds real citations through the resolvers already imported.
- **I14 HC-DRILL-REAL.** The mutation drill runs a toy gate defined in the
  runner. Done when: it drills the real data gate and reports per station.
- **I15 HC-SIGNALS-AND-PAGE.** Predictive signals are fed constants, the
  constraint finder an empty list (R-14), the rotation receipt is
  unconditionally GREEN (R-13), and the crew page shows all-history minima for
  four of eight checkers with no work orders.
- **I22 HC-FRESHNESS-WIRE.** `data_vendors/freshness.py` has no caller. Done
  when: it runs nightly, including the open-bar case on daily and intraday
  series.

### Stage 3 — small rules, each through the detector gate (I21)
- **I16 HC-DOOR-TALLY.** Three-state tally per door; flag "value equals its own
  threshold" and "never FAILED". Reaches CL-02, CL-03.
- **I17 HC-VERDICT-REPLAY.** Re-apply each door's rule to its stored value and
  threshold. Reaches CL-36's family.
- **I18 HC-BLANK-FIELD.** A registry field blank on every row (R-10). Reaches
  CL-55 and `cluster_id`.
- **I19 HC-REACH.** Function-level static reach: test-only modules that map to a
  spec station; a dispatch-table member never called; a defaulted parameter no
  production caller passes. Reaches CL-04, 28, 51, 52; CL-11 and CL-56 by the
  two sub-rules.
- **I20 HC-TWO-OWNER.** Identity on shared keys (R-11). Reaches CL-30.
- **I21 HC-DETECTOR-GATE.** `detector_gate.py` has never been called. Done
  when: I16-I20 each carry a stored five-check record, including a run on
  stores not used to design them and a weekly false-alarm count against H31.

### Stage 4 — planted truth on a schedule
- **I23 HC-PLANT-WEEKLY.** The existing sealed-plant judge harness, weekly,
  with a fresh seed, a three-state door tally and a level criterion (a pass-rate
  criterion missed the leak at full strength). Reports under R-3.

### Stage 5 — findings act
- **I24 HC-WORK-ORDERS.** Locator freshness compares against a literal string,
  so the only orders with real locators are permanently blocked; the cap of 8
  applies to tonight's new orders only; escalations ride a lens the inlet drops.
- **I25 HC-DUPLICATE-ORDERS.** 357 open orders are 22 conditions re-filed
  nightly under dated ids. Superseded by a recorded act, never deleted.
- **I26 HC-AUTHORITY.** Authority is consulted before a RED is emitted; three
  consecutive ambers on one metric becomes RED as `freeze_policy` rules.
- **I27 HC-FREEZE.** The freeze board and the loops' read of it (R-7). Edits
  the three loops, so it waits for a clean `scripts/loop_background.py`.

### Stage 6 — close-out
- **I28 HC-SPEC-TRUE-UP.** The v10 master and CLAUDE.md pointers are brought
  level with what now runs, by dated append.
- **I29 HC-RESCORE.** R3's stage gate: every one of the 76 faults is re-scored
  against the built checker from its receipts, whichever way it goes.
- **I30 CL-PERSIST.** NOT a checker build. A request to the creation track to
  store what no check can see today: the charged cost, the trade count in both
  units, `w_form`, a timestamp and join key on progress rows, `cluster_id` and
  `regime_label`; and to separate the screen and pilot from `main()`.

## 8. Order, and why

Stage 1 before everything, because every later measurement is made by the
checker those steps repair. I02 first within it, because every planted test
needs a store it may write. Stage 2 before stage 3, because the rules report
through receipts, attestation and dispositions that stage 2 makes real. Stage 5
after stages 2 and 3, because stopping a loop is only safe once checks can
fail and false alarms can be recorded. I29 last, because R3 gates the stage on
a re-score, not on the build.

## 9. What this order does not do

- It does not see the roughly twenty faults that need the creation loop to
  store more (I30).
- It does not plant into the screen, pilot or data gate until they are
  separable from `main()`.
- It does not test the live order path the T2 runner actually uses.
- It does not supply the judge's power floor, the hold route or the bucket
  verdict; those are creation-loop rulings.
- It cannot make the checker's accuracy uncompromisable; it makes a compromise
  visible within a cycle.

## 10. The benchmark — dated addition, 2026-10-02

Hussain, 2026-10-02, in session, after stage 0 was filed: *"your benchmark for
now is building to make sure next time an error like the ones in open items
pop up, you're the one who catches them."*

That is a PROSPECTIVE standard, and it changes what "done" means for this
order. Catching the faults already in the log is hindsight; the first design
was fitted to them and held on 8 of 63 claims. The benchmark is the NEXT fault
of each kind, so the acceptance test is built on fresh instances, not on the
originals:

- **I31 HC-BENCHMARK** (added to the register with this note). Every fault in
  the log is assigned to a CLASS — a gate that cannot reject, a value that is
  constant, built code that nothing calls, two owners that disagree, a stale or
  wrong input, a record that cannot be replayed, a result nobody acts on, and
  so on. For each class the suite plants a NEW instance, in a different store,
  field or module from the logged one, on a temporary copy, and runs the
  checker's own code over it. The benchmark figure is classes caught over
  classes planted, with the uncatchable classes named and their reason given.
- It is built straight after I02 (it needs a store it may write) and BEFORE
  the remaining steps, so each later step is measured by how far it moves the
  figure. A step that moves nothing is recorded as such (R3: where a build
  does not move the verdict, that is the finding).
- The plants are drawn so the checker cannot recognise them: same schema and
  value ranges as production, no marker keys. The toy-gate drill is the
  failure this rule exists to avoid.
- I29's re-score of the logged faults stays, as the hindsight half. The
  benchmark is the foresight half, and it is the one that answers the
  instruction above.

## 11. First reading, and one ruling withdrawn — dated addition, 2026-10-02

*The record is ledger addenda 498 and 501. This section is the view.*

**Built so far:** I01 (record), I02 (write boundary), I31 (benchmark), I03
(stale dated input), I04 (baseline purge).

**The benchmark's first reading** — 56 real nightly runs in temporary copies
of the estate, one fresh instance per fault class per seed:

| | Planted | Caught |
|---|---|---|
| Fixed seeds 1 and 2 (the ratchet) | 30 | 2 |
| Fresh seed (never planted before) | 15 | 1 |

One class of fifteen is caught every time — a requirement the spec states and
no code implements (K09). One reading is INDISCRIMINATE: a dead module draws
the same orphan alarm as a wired one (K03). The other thirteen classes are
missed outright. Every later step is now scored by what it moves in this
table; a step that moves nothing is recorded as such.

**Which step is expected to move which class** (a prediction, registered here
before the builds so it can be wrong on the record):

| Class | Step |
|---|---|
| K01 gate cannot reject | I16 door tally |
| K02 constant field | I18 blank field |
| K03 built, not called | I12 wired means reached by call; I19 reach |
| K04 stale input | I33 snapshot freshness (new) |
| K05 two owners disagree | I20 two-owner |
| K06 record cannot replay | I17 verdict replay |
| K07 written, never read | I09 read attestation; I19 reach |
| K08 overcounted series | none planned — a gap in this order, see below |
| K09 ruled, not built | caught today |
| K10 torn record | none planned — see below |
| K11 time not the data's | none planned — see below |
| K12 repeat failure, no memory | I08 liveness; I10 outcome |
| K13 daemon runs old input | I05 closure |
| K14 join key orphan | I20 two-owner |
| K15 conservation gap | I10 outcome |

**Three classes have no step.** The first design had nothing for a repeated
natural key (K08), a torn row (K10) or a row dated in the future (K11). They
are added as **I34 HC-ROW-INTEGRITY**: one pass over each row store the loops
write — every row parses, the declared key does not repeat, no date field is
later than the run day. It is the cheapest of all the rules and the benchmark
found its absence, not the audit.

**R-6 is withdrawn.** It said the liveness check should judge before it
records. Simulated first: recording only what did not breach raises false
alarms on a healthy daily store from 1.6 to 10.8 per 100 nights. The fault is
the statistic — the baseline mixes backfilled spacing between writes with
nightly ages. **R-6b:** the baseline holds spacing between writes; the open
gap is judged against it and never recorded (0.0 and 2.5 false alarms per 100
nights on daily and irregular stores, against 1.6 and 10.8 as built; every
stall still caught, one day later on a daily store). I08 is re-scoped to it.

**New rows:** I32 (the charter's freeze proof writes a live store — exempted
by name, not edited), I33 (undated snapshot freshness), I34 (row integrity).

**R-16** (self-resolved): another track's test that writes the live store is
exempted by name and its hazard registered, never edited to fit the guard.

## 12. Second reading — dated addition, 2026-10-02

*The record is ledger addendum 502. This section is the view.*

**Built since section 11:** I34 (row integrity), I08 (liveness holds the
spacing between writes), I33 (snapshot and unwired-store freshness).

| | First reading | Second |
|---|---|---|
| Fixed seeds, caught of 30 | 2 | 10 |
| Fresh seed, caught of 15 | 1 | 3 |

**The prediction table of section 11, scored:**

| Class | Predicted step | What happened |
|---|---|---|
| K10 torn record | I34 | caught on every seed |
| K11 time not the data's | I34 | caught on every seed |
| K08 overcounted series | I34 | caught on the fixed seeds; missed where the store already repeats by construction |
| K04 stale input | I33 | caught on the fixed seeds; the fresh seed's store is unwired and needs a week of baseline |
| K12 repeat failure | I08 | **not moved — the prediction was wrong.** A station failing every cycle is a return code in a row, not a store that stopped. It stays with I10 |

**Still missed on every seed (ten classes):** K01, K02, K03 (indiscriminate
where seen), K05, K06, K07, K12, K13, K14, K15.

**One planter needs its own review, as a separate act.** The constant-field
plant (K02) rewrites every row of a store. A real constant field is constant
from the start, or from some point on; it never un-varies history. A rule that
caught the plant by noticing a field's distinct values SHRINK would be
catching the planting, not the fault. The planter is not changed in the same
act as any rule that would catch it (R3); it is noted here so the next reading
of K02 is not mistaken for a verdict on the rule.

**Next, in order:** I05 (closure follows first-party scripts; a nightly check
that each running loop is on the code and config now on disk — K13), I16
(door tally — K01), I17 (verdict replay — K06), I20 (two owners — K05, K14),
I10 (outcome — K12, K15), I12 and I19 (reach — K03, K07), I18 with the K02
planter review, then I06, I07 and stages 2, 5 and 6.

**R-17** (self-resolved): what a store is — repeating or not, refreshed or
not — is learned from the store and changed only by a recorded act.

## 13. Third reading, and the gate — dated addition, 2026-10-02

*The record is ledger addendum 503. This section is the view.*

**Built since section 12:** I16 and I17 (door tally, self-comparison, verdict
replay), I05 (closure follows first-party scripts; running-code question),
I20 (relations between stores, learned), I21 (the H68 detector gate, wired),
and the repeat-failure half of I10.

| | First | Second | Third |
|---|---|---|---|
| Fixed seeds 1 and 2, of 30 | 2 | 10 | 16 |
| Date-drawn seed, of 15 | 1 | 3 | 6 |
| Seeds 101 and 102, never planted before, of 30 | — | — | **15** |

**By class, of five instances each:** caught on all five — K01, K09, K10,
K11. Partly — K05 4, K08 3, K12 3, K15 3, K04 2, K06 2. Not at all — K02,
K03, K07, K13, K14.

**The section-12 prediction, scored:** I16 moved K01 (yes), I17 was predicted
to move K06 and did not — the K06 instances are not door records; the
relations rule moved two of them instead. I20 moved K05 and K15 and has not
moved K14 yet (its relations are six nights from established). I05 did not
move K13: the instance planted is a config file, and whether a loop re-reads
config is not on the record.

**What the gate changed.** Every new nightly question now needs the five
checks on record, two of them read from the benchmark's history. Eleven
changes are adopted. One is refused and runs in shadow — the every-store
liveness pass, 0 of 2 on unseen instances.

**Three planters are unrepresentative and need a review of their own:**
- K02 rewrites every row; a real constant field never un-varies history.
- K07 plants a store with no writer in code; every logged fault of the class
  has a writer and no reader.
- K13 plants a changed config file; the logged fault is changed code.
A planter is never changed in the same act as a rule that would catch it.

**Next, in order:** the planter review (K02, K07, K13) as its own act; I19 and
I12 (function-level reach — K03, K07); I18 (blank field on derived scopes —
K02); then I06, I07, and stages 2, 5 and 6 (wiring what v10 built, findings
that act, the spec true-up and the re-score).

**R-18** a refused detector change runs in shadow. **R-19** the prospective
check is met at half of the unseen instances, with at least one. Both
self-resolved, standing until confirmed.

## 14. Planter review, the shadow path, and reach — dated addition, 2026-10-02

*The record is ledger addenda 504, 505 and 506. This section is the view.*

**Built since section 13:** I35 (three planters rewritten against the fault
log, as their own act), the benchmark's judging corrected (a shadow catch is
gate evidence; discrimination is per question), I19 (reach from what runs),
I12 (WIRED means reached; TESTED is its own grade).

**Where each class stands — newest result per instance:**

| Class | Standing |
|---|---|
| K01 gate cannot reject | caught, every seed |
| K03 built, not called | caught on every seed re-run since the reach rule was adopted |
| K09 ruled, not built | caught, every seed |
| K10 torn record | caught, every seed |
| K11 date after the run day | caught, every seed |
| K13 loop on old code | caught 2 of 2 since the planter was corrected |
| K05 two owners disagree | 4 of 5 |
| K08 overcounted series | 3 of 5 — missed where the store repeats by construction |
| K12 repeat failure | 3 of 5 — missed where the failure is a re-filed lesson, not a return code |
| K15 conservation gap | 3 of 5 — the rest wait six nights for their relation |
| K04 stale input | 2 of 5 — an unwired store needs six observed rewrites |
| K06 record cannot replay | 2 of 5 — a true/false beside a p-value is outside the grammar |
| K14 orphan join key | 0 of 5 — its relations are six nights from established |
| K02 constant field | 0 — no rule yet (I18) |
| K07 written, never read | 0 — needs writer-versus-reader reach on fields |

**The measured backlog the reach rule recorded:** 258 of 491 modules are
reached by nothing that runs; 187 of them have tests. That list
(`reach.json` in the health store) is the owner's to triage — wire, retire,
or accept as a library.

**What matures by itself:** K14, the rest of K15 and the unwired half of K04
after six nightlies. Re-run the benchmark then; nothing needs building for
them.

**Next, in order:** I18 (a field that stops varying — K02); field-level
writer/reader reach (K07); the true/false-beside-a-number relation (K06);
then I06 and I07 (the checker's own remaining faults), stage 2 (wiring what
v10 built: I09, I10's other half, I11, I13, I14, I15, I22), stage 4 (I23),
stage 5 (findings act: I24 to I27) and stage 6 (spec true-up, the hindsight
re-score, I30).

**R-20** (self-resolved): the unreached backlog is recorded once; the nightly
raises only what joins it.

## 15. The never-filled slot — dated addition, 2026-10-02

*The record is ledger addenda 507 and 508. This section is the view.*

**Built:** the constant-field class split (K16 slot-never-filled, with CL-55
and CL-78; K02 keeps the four one-value faults); I18 as the blank-on-every-row
rule, adopted through shadow (4 of 4 named in shadow, 2 of 2 caught after).

**Measured and dropped, on the record:** "one value on every row" (120 of
624 fields), "stopped varying" (11 tonight; 9.5% of historical looks). K02's
four faults stay missed by design, with the reason written down.

**The 27 blank slots** are listed nightly in `blank_fields.json` beside the
other health stores: two logged, twenty-five not — among them the forward
telemetry's regime-lag channel, two creation dials, the per-cell prediction
scores and the fabric ledger's cost vector. The owner's to read.

**Standing, newest result per instance:** caught every seed — K01, K03, K09,
K10, K11, K13, K16; partly — K05, K08, K12, K15, K04, K06; none — K02 (by
design), K07, K14 (six nights).

**Next:** K07 field-level writer/reader reach (careful: page scripts read
fields Python does not); K06's true/false-beside-a-number relation; I06, I07;
stage 2; I23; stage 5; stage 6.

## 16. Wiring what was measured once — dated addition, 2026-10-03

Three rows closed in one day (ledger addenda 521–523), and each closed by the
same move: a module that had measured something once and never again was
given a nightly caller, and the first live reading disagreed with what the
module's own record said.

| Row | What was wired | What the first reading said | Ruling applied |
|---|---|---|---|
| I25 | duplicate work orders superseded (521) | 654 open orders were 100 conditions | R-2 |
| I22 | `data_vendors/freshness.py` nightly (522) | no `.US` series could ever read stale (probe at 12:00 UTC, before the open); the fetch day counted against intraday — 801 false stales; 229 real after both fixes | R-12 |
| I10 | the false-alarm path and the H63 ledger (523) | six orders cleared with nothing changed — storm on night one; discovery ratio 0.685, not 0.981 | R-8 |

**What I22 teaches the order.** Wiring is not plumbing: a module with no
caller carries defects no test found, because its tests pin what it does
and nothing pins what it does to the estate. `test_an_equity_gap_over_a_
weekend_is_not_staleness` asserted zero missing bars and passed only because
the probe never saw a US session open. That is a check pinning a defect — not
a check bent to a build — and it was corrected by function identity with the
reason in its docstring. The rule (R3, the last clause) stands; this is the
case it does not cover, named so a reader does not mistake one for the other.

**What I10 leaves for I26.** The storm is on the record and governs nothing:
`AuthorityLadder.estate_outcome` has no caller, so no RED consults the ladder.
I26's blocker was I10; it is startable now, and its first act is to find out
what the first nightly's quarantines of `productive.charts` and
`alive.deadlines` mean when a RED from either is downgraded to AMBER.

**Two self-resolved rulings, pending confirm.** R-21 (what a false alarm IS):
the two records named in `false_alarms.py` — a DO_NOTHING act on the two H59
reasons that say the alarm was wrong, and H10's own red-without-code-change —
grade A for the second (the spec's text), chosen a priori for the first (the
reasons' plain meaning, with the other three read as conceding the defect).
R-22 (H10 counts alarms, not nights): `record_false_alarm` is a strike per
alarm; the spec says "two false alarms from one suite", and a night that
charges three is three.

## 17. The checker mechanisms are all built; what the first readings say — dated addition, 2026-10-03

Twelve more rows closed today after §16 (ledger addenda 524–542). Every row
that builds a checker mechanism is now BUILT; what remains is the stage gate
(I29), the creation track's persistence ask (I30) and the charter-track
exemption (I32). The pattern of §16 held every time: a module with no caller
carries defects its own tests pin, and the first live reading disagreed with
what the estate had been saying.

| Row | What was wired | What the first reading said |
|---|---|---|
| I26 | authority consulted before a RED acts (524) | every raw RED downgraded — no suite at RED_TRIGGER (24 of 60 runs); three AMBERs had persisted three run days unseen |
| I09 | whole-population checks stream past the read cap (525) | eight monitors judged the fabric ledger's oldest 20,000 of 52,663 rows; streamed, c4 goes RED on 2,936 hand-off LOOKs — two owners disagree about what a LOOK row is |
| I11 | the three-ledger reconciliation nightly (526) | 23 spawns = 14 registered + 9 rejected + 0 open; fourteen Make→Prove latencies, 0–10 days |
| I13 | real citations grounded (527) | 23/23/14 ground; the ISUS benchmark set aside — citing it against the screen store would have been a false RED |
| I14 | the real data gate drilled (532) | 0 of 7 planted defects refused; the one in scope passes under a 20x seam bound; the toy gate had read 7/7 every night |
| I15 | signals, constraint, rotation, page (538) | the page from tonight's receipts: 15/16/19 failing/watch/fine → 3/5/42, 100 orders listed where none were |
| I24 | locator freshness at HEAD, cap over the open set, escalations (539) | the 90 orders blocked as stale were the only ones WITH a locator, all FRESH; open set 190 |
| I23 | the sealed-plant harness weekly (540) | regime_lag a dead door; the judge admitted 0 of 96 planted cells incl. Sharpe-1.0 drift; the leak lifts the level on 28/48 pairs |
| I27 | the freeze board, three loop gates (541) | empty — inert until a suite earns RED under H12 |
| I28 | spec and CLAUDE.md true-up, pinned (542) | the pin caught thirteen shorthand ids before the section landed |

**Two incidents, both on the record (addenda 525 §5 and 539's note), both
about sharing a tree with another session:** a `git stash` reset 59 live
stores for a minute; a read-whole/write-whole ledger append clobbered the
other session's block. Both restored byte-exact from git; both now rules in
the session memory.

**What the first nightly on this code will show** (02:30, 2026-10-04): the
I10 false-alarm charges (six, STORM on night one, two suites quarantined by
H10 as written), c4 RED downgraded to AMBER, Q17.C1.drill RED downgraded,
HARMONY's five receipts, the three plants receipts if the weekly tier runs,
the empty freeze board. Read `data/health/full_assurance_report.txt` first;
the benchmark's reading on seed 20261003 is the stage gate's evidence (I29).

## 18. I30 — the ask to the creation track, written precisely — dated addition, 2026-10-03

Not a checker build. After the stage gate (§17; ledger addendum 544) the
faults the checker still cannot see are the ones whose evidence the creation
loop never WRITES: a check that reads stores cannot catch a value that lives
only in a function's arguments. The benchmark says which classes these are —
K08 (overcounted series), K02 (constant field), K14/K15 (join key, conservation)
on the progress stream — and the re-score names the rows. This section is the
request, one field at a time, each with the fault it makes visible and the
check that would then read it. The creation track owns the build; the health
track owns the check that follows it.

| Persist | Where (store, writer) | Fault made visible | Check that reads it once written |
|---|---|---|---|
| the charged cost per judged cell — bps and the cost_basis string, as the judge used them | `bg_passes.jsonl` / `bg_failures.jsonl` rows, `judge_survivor` | CL-09, CL-17 (cost charged on every bar of a hold; the cost input wrong both ways) — K08 | store relations: charged ≤ registry resolution for the pair and date (I05); counterfactual re-judge without a scratch pool (I06) |
| the trade count in BOTH units — flips and round trips — on every pilot and judge row | the same rows; the pilot's `outcome` row | CL-37, CL-38 (window sized in flips, verified in round trips; the counter wrong both ways) — K08 | row relation flips ≈ 2 × round trips within tolerance (I05's `divides`/`count` grammar) |
| `w_form` as the value the ensemble produced, never the default | the trial row and the pass row | CL-56 (`edge_map` reaches spawn as the constant "flat") — K02 | the constant-field rule on a DERIVED scope (addendum 496: 72% false alarms blind, so scoped) |
| a timestamp the loop minted AND the data's own time, plus a join key (the cell id) on every progress row | `bg_progress.jsonl`, `mark()` | CL-69, CL-72 (the record cannot say WHEN or WHICH; a minted stamp is not the data's time) — K14, K15 | join-key orphan and conservation between progress and the pass/fail ledgers (I05's `subset`), the repeat-failure memory (I20) with real spacing |
| `cluster_id` and `regime_label` on every `Trial` registration | `kc4_pool.jsonl`, the registry write | CL-78, CL-55 (a cluster slot blank on every row; the regime label never joins a trial) — K16 | the never-filled slot (I18) stops flagging them; effective-N by cluster becomes computable (CL-18's 3.6x) |
| the screen and the pilot separated from `main()` into callable stations | `scripts/loop_background.py` | CL-85's family (a harness that cannot reach a station without running the loop) | the drill (I14) can run the pilot and the screen on a temp root as it now runs the data gate |

**What is NOT asked.** No threshold, no new gate, no change to any verdict:
every row above writes a value the loop already computes, beside the verdict
it already writes. The health track's part — the checks in the last column —
is built or scoped already and waits only on the field.

**How the creation track hands it back.** One addendum naming the fields and
the first run day they appear; the health track re-runs `scripts/run_health_benchmark.py`
and `scripts/rescore_fault_log.py` the next day, and K08/K02 move or do not.

## 19. R-24: two-way ratchets and triangulation across the build — dated addition, 2026-10-03

Hussain, in session, after the count below: *"we should be triangulating and
using ratchets across the whole heath checker build to make sure not just our
fauts are precise but the fixes are as well and they dont break anything
else."* The formulation (a) two-way ratcheted gates, (b) fix-blast readings,
(c) three agreeing legs for every fault and proposal — and its own break tests
are ledger addendum 549. This section is the order.

**The measurement that prompted it (2026-10-03):** 86 `scripts/mc_*.py` gates;
72 with a plant that must go RED; **9** with a healthy twin that must stay
GREEN; **8** with a fixed-seed ratchet; 1 of 2 research notes with three legs.
Of the 17 gates on the health track, 4 carry a twin.

| Row | Step | Done when |
|---|---|---|
| I39 | the rule's conformance tests | every mc gate and every detector-gate entry declares its RED plant and its GREEN twin on the same path, run on fixed seeds and one fresh; a ratchet artifact that no run may regress without a dated act |
| I40 | twins for the benchmark's 13 untwinned classes | INDISCRIMINATE graded for all 16 on fixed and fresh seeds |
| I41 | the fix-blast tool | the nightly's receipts before/after a change on an estate copy, moved questions listed; the commit's addendum names each |
| I42 | the re-score's third leg | CAUGHT requires class grade + live receipt + quiet twin; disagreement printed as the finding |
| I43 | proposal conformance | a pin over `research/R-*.md`: graded source, own measurement, simulation, agreement line |
| I44 | retrofit the 13 untwinned health gates | the indiscriminate count is the finding; the 69 gates of other tracks listed by owner |

**Order, and why.** I39 first: the rule must be mechanical before anything is
retrofitted to it, or the retrofit is a reading. I40 next: the benchmark is the
estate's instrument for every later measurement, and a benchmark whose classes
have no twin cannot tell a precise detector from an indiscriminate one. I41
before I44: every retrofit is itself a fix, and the first fix-blast readings
should be of the retrofit. I42 and I43 are pins and sit where they are
cheapest. I44 last, and its count is the thing we do not yet know.

**Outside this order:** the 69 gates of the cost, charter, creation and testing
tracks lack twins by the same count; they are listed by owner when I44 lands
and are those tracks' rows.

## 20. R-24 applied — what the two-way ratchets and the three legs found — dated addition, 2026-10-03

The six rows of §19 are built (ledger addenda 552–560). The measurements,
each a surprise of the right kind:

| Row | Built | What it found |
|---|---|---|
| I39 | the declaration and its ratchet | 3 of 26 health gates two-way, 3 of 16 classes twinned — the starting line |
| I40 | twins for all 16 benchmark classes | the first twinned run caught the TEST-WRITER: K05's twin changed a fact in two of three owners and the detector rightly alarmed; corrected, 24 of 32 on the fresh seed, zero indiscriminate |
| I41 | the fix-blast tool | its own method broke three times before the quiet case read zero: a fingerprint coupled to live state, config the daemons rewrite, archive mtimes; `Q17.C1` flaps between identical runs — filed |
| I42 | the re-score's third leg | no verdict moved; the four SYMPTOM rows are now explicit disagreements between legs |
| I43 | proposal conformance | 1 of 3 notes conforms — this session's, only after its agreement section was written for the pin |
| I44 | the gate retrofit, measured | **zero indiscriminate gates**; two whose exit code lies about their verdict, four whose plants no tool sees, one healthy-RED by record, two over budget; 23 of 26 declare |

**What the rule changed in practice.** Twice today a mechanism built to
test the estate caught the person building the test (K05's twin; the blast
tool's three couplings), and once the suite's own blind spot (a nightly
that no test ran) was closed by running the thing. That is the rule's
value stated as events, not as a principle.

**The ratchet holds these numbers.** `artifacts/r24_ratchet.json` records
every gate's plants, twins and seeds and every twinned class;
`tests/test_r24_two_way.py` refuses any run in which one falls. The other
tracks' 60 gates (3 of 63 two-way) run `tools/r24_run_gates.py` with their
own lists; their counts are theirs to record.
