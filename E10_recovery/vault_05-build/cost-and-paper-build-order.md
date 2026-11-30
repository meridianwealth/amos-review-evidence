# Cost and Paper-Engine Build Order

**Opened 2026-09-23.** The consolidated, readable form of a build order that
had scattered across ledger addenda 288, 333, 356, 363, 366, 369, 371 and
376. **The ledger remains the record**; this file is a VIEW of it, kept in
the vault because CLAUDE.md's own map puts "what to build, in what order,
to what Definition of Done" here. Every claim below traces to a dated
addendum named beside it. Nothing here is evidence; the evidence is in the
ledger.

Grouped by READINESS, not by number, because the numbers are historical
and the readiness is what decides what to do next.

## 🏷 THE IDS IN THIS FILE ARE `CPB-`, AND THE LOCAL PART IS UNCHANGED

*Added 2026-09-26 (addendum 429's recipe, carried out in one pass after that
addendum recorded the reverted half-attempt).* Every build id here is written
`CPB-<n>` — `CPB-33` is the same item it has always been. **A prefix
QUALIFIES an id; it never reassigns one** (RFC 8141 §5), so every historical
citation of "item 33" still resolves, and now resolves to only one thing.

**WHY IT WAS NEEDED, MEASURED.** `1`, `2`, `3`, `10`, `14`, `16`, `28`, `31`,
`33`, `34`, `36`, `37`, `39` all collide with rows in `open-items.md` or
`retired-items.md`. Before this pass, `tools/id_namespace.py --check 10`
returned **only** `RET-10`, `--check 16` only `LEG-16` and `--check 28` only
`LEG-28` — a reader resolving "item 28" got a confident answer from a
different register. That is the defect that made `REG-35c` read as having no
blocker at all (ledger addendum 412 §2(iii)).

**TWO TABLES BELOW HOLD LOCAL ORDINALS AND ARE DELIBERATELY NOT PREFIXED**,
because their numbers are not build ids: the item `CPB-31` pin table
(`# | Pin | Why`, ordinals 1-8) and the dispositions table
(`# | Defect | Disposition | From`, ordinals 1-14). Defect 1 in the second of
those cites *"build item 10"*, so this file carries two live numbering spaces
at once. That is why the annotation is not optional.

**THE `R1`–`R7` TOKENS IN THIS FILE ARE LOCAL TO IT AND ARE NOT ESTATE RULING
IDS.** The estate's rulings are `R-XX-N` in
`adaptive_apex/governance/ruling_register.py` — 101 of them, and measured
2026-09-26 **not one is in a `CP` space**, so `by_id("R2")` and `by_id("R7")`
both return `None`. They are deliberately NOT registered there by this pass:
five are closed and need no handle, and **`R7` is OPEN, so registering it
would be inventing a ruling that was never made.** `R7` instead becomes a
Hussain-owned row in the one register, which is where an open question
belongs. Nothing in the register cites a bare `R<n>`.

**AND THE SPACE HOLDS TWO HISTORICAL MINTINGS, RECORDED RATHER THAN SPLIT.**
Addendum 363 heads its own 1–9 *"BUILD STEPS, in order"*, while `CPB-10` and
`CPB-16`–`CPB-30` are the original queue's items; the STRUCK list also carries
*"Items 1, 2, 3 of the original queue"*, superseded by the cost surface that
re-uses 1–3 as step numbers. **This file already conflates them** —
disposition 3 reads *"Closed by items 8–10"*, a range spanning both. Deciding
which addendum owns each token would be re-adjudication, not parsing, so they
are qualified under the one prefix this file has and the conflation is written
down here.

---

## 🧷 IF YOU HAVE NO CONTEXT, START HERE

*Added 2026-09-24 on Hussain's question — **"is the build order cleanly put
and accessible by new sessions in case I need to clear the context and we do
the build order in batches?"*** Checked, three gaps found and closed; this
section is the answer.

**FOUR STEPS, IN THIS ORDER.**

  1. `python -m pytest tests/ -q` — **report COLLECTED and PASSED**, both.
     A pass count alone cannot detect a deleted test (CLAUDE.md standing
     rule).
  2. `MILESTONE_LEDGER.md`, **read bottom-up** to the last
     `READY FOR NEXT MILESTONE`. If the last entry is `BLOCKED`, resolve it
     with Hussain before writing code.
  3. **This file, top-down.** It is grouped by READINESS; the first section
     below is what to do first and why.

*Dated addition, 2026-09-25 (append, not an edit to the four steps — this is
a FIFTH step, and it exists because the answer to "would a successor have
clear direction?" was NO until it was written down):*

  5. **THE TIER-1 SEQUENCE IS IN `MILESTONE_LEDGER.md` ADDENDUM 409.** The
     register (`05-build/open-items.md`) holds WHAT is open and its declared
     blockers; **it does not hold the ORDER.** Addendum 409 carries all 31
     tier-1 rows in four waves, the argument for each position, the
     break-test of adjacent swaps, and — the part the register cannot give
     you — **TWO DEPENDENCIES NO ROW DECLARED**, both found by reading code:

       * `CP-VENDOR-4` PRECEDES `CP-VENDOR-2`. The refusal key at
         `scripts/loop_background.py:964` is `sym@interval` with **no
         vendor in it**, and a Binance -> Kraken fallback cannot be built on
         a vendorless key.
       * `REG-35c` FOLLOWS the registry's frequency correction. Addendum 405
         measured the estimator grades as frequency-conditional; built
         against the current note the check would **false-flag
         Abdi-Ranaldo at 15-minute frequency**, which is sound there.

     **The shape of the order, in one line each:** wave 0 is the process
     rows (routing, guardrails, git-derived DONE list, schema) because
     `REG-36a` can only verify rows built AFTER it and `REG-35e` cannot hook
     a rule that does not exist yet; wave 1 is the two keystones `HC-39a`
     (unblocks six rows) and `HC-DQ-0` (opens the DQ chain and gates
     `CP-VENDOR-2`), plus `CP-SESSION` placed by SEVERITY not by dependency;
     wave 2 is the two chains those open; wave 3 is vendor routing as
     **declare -> extend -> enforce**, with `CP-VENDOR-1`'s chokepoint LAST;
     wave 4 is measurement.

     **ONE WALL-CLOCK DEPENDENCY, which cannot be compressed:** `HC-DQ-5b`
     needs a FORTNIGHT of counted buckets after `HC-DQ-5` is running, so
     `HC-DQ-5` should not be left late.

     **AND THE CRITERION IS STATED, because a different one gives a
     different order legitimately:** this sequence optimises for
     COMPOUNDING, which is what Hussain asked for. If the goal becomes
     "ship one visible improvement fastest", `CP-SESSION` and
     `CP-QUOTE-COV` are the answer and this order is wrong for it.

  6. **ALL THREE TIERS AND THE HEALTH SET: `MILESTONE_LEDGER.md` ADDENDUM
     410.** Supersedes step 5's tier-1-only scope. It carries the global
     sequence as **eight engineering phases plus a parallel Hussain track**,
     three cross-tier dependencies no row declares, and one finding that
     changes what "order the health checker's items" even means:

       * **THE HEALTH LEDGER IS NOT ORDERABLE TODAY.** 730 findings collapse
         to **41** distinct defects on one defensible key and **50** on
         another — `finding_id` carries the RUN DATE
         (`F-2026-09-10-CAP-...`), so there is no canonical identity and the
         count moves with the observer. Ordering it before `HC-39a` is
         ordering duplicates.
       * **96% OF IT IS ONE THING.** 700 of 730 are the CAPABILITY lens on
         component 50 filing "vindication unmeasured — new lens" once per
         gap class per night for twenty-one nights. **One measurement
         removes it.** Entered as `HC-CAP` — the highest-leverage row in the
         register and it was not in the register until today. **ZERO
         distinct defects touch the money path.**
       * **EXTERNAL LEAD TIME OVERRIDES PRIORITY:** `GOV-Q6` (ETH screening,
         owner External) is tier 3 and goes **FIRST** on Hussain's track,
         because commissioning an outside body has the longest lead time of
         anything here.
       * **`CP-LOGIN` is worth four rows, not one** — `CP-INSTALL`,
         `CP-ORDSTATUS`, part of `GOV-Q2`, plus the login-deferred items.
       * **The eighteen legacy rows are deliberately NOT ordered** —
         `GOV-AUDIT` records that compressing an 8KB governance row is
         re-adjudicating it, so ordering them would be that act.
       * **A WARNING FOR ANY SESSION EXTRACTING THE GRAPH MECHANICALLY:**
         `CP-VENDOR-4` and `HC-DQ-5` name their SUCCESSORS in their
         blocked-on text, so a naive regex inverts both edges.
  4. `tools/capability_inventory.py --check <term>` before building
     anything, every time.

**WHERE TO START: item 35, the section immediately below.** Its buildable
parts are **35c** and **35e-1** — no ruling, no login, nothing upstream.

**WHAT IS ALREADY BUILT: one thing.** The AMD fixture repair (see ✅ DONE at
the foot of this file). **Assume items 1-34 are UNBUILT unless the ledger
says otherwise** — and the ledger, not this file, is the authority on that.

**HOW A BATCH ENDS — the boundary, so two sessions never collide.** One item
at a time. Full suite after **each file changed**, not batched. Write the
tests named in that item's pins. Append a dated addendum to
`MILESTONE_LEDGER.md`. Commit **by explicit path list**. **Then stop and
report.** Do not start the next item without Hussain's confirmation.

### IF THE VAULT IS NOT MOUNTED — this file is unreachable, and that is survivable

CLAUDE.md line 56: *"The vault is granted to the session via `--add-dir` at
`~/Documents/AMOS-vault/`"*. **A session started without that flag cannot
read this file at all.**

  **Verified 2026-09-24: item 35 is fully recoverable from the repo ledger
  alone.** Every sub-part (35a-35e) is named there, and the seven routing
  steps are carried in prose in addendum 390 (`MILESTONE_LEDGER.md` around
  line 44155, *"Seven steps, each catching a specific alarm from today"*).
  **So the correct fallback is: read addenda 390 and 391 and their dated
  notes, bottom-up. Do not reconstruct item 35 from memory, and do not
  rebuild it.**

  *(This check nearly produced a false absence claim of its own: a grep for
  the vault file's uppercase step headings returned 0 and I was one step from
  reporting "the seven steps live only in the vault." They are there in
  prose. Recorded because it is the same over-literal reading item 35
  exists to stop, caught by looking at the passage instead of the count.)*

**THIS FILE IS A VIEW. THE LEDGER IS THE RECORD.** Where they disagree, the
ledger is right and this file is stale.

---


## 🥇 THE ORDERING RULE — RULED BY HUSSAIN 2026-09-24, THREE TIERS

*I proposed demoting the process items below milestone work. Hussain
corrected it:* **"no this is where youre wrong. so if there is something that
can materially improve how we build on things should be done first so the
build is more stronger and robust"** — and earlier, **"milestone related
unsolved detection gets higher priority than anything else."**

**Both hold. They are different tiers, and I collapsed them into one.**

      TIER 1  MULTIPLIERS — change HOW we build
              Everything below inherits the improvement, so a multiplier
              paid once is paid for every item after it.
              TEST: does it change the reliability of ALL future work,
              rather than the outcome of one milestone?

      TIER 2  MILESTONE-AFFECTING — on the current milestone's path
              Boils on the NEXT check (39e), regardless of severity.
              Outranks everything that is not a multiplier.

      TIER 3  EVERYTHING ELSE — climbs on persistence (39b)

### WHY TIER 1 IS NOT A DETOUR — THIS SESSION IS THE EVIDENCE

**2026-09-24 cost a full day to the absence of tier 1**, measured on its own
record: six false alarms, five of which the routing would have caught; four
stale registers read as fact (the build order's four rulings, open-items'
header, #20/#22/#41); a ruling worked as open that had been closed hours
earlier; and a build marked done in the wrong section so it read as unbuilt.
**Every one of those costs recurs on every item below it until tier 1 lands.**

  **So a multiplier is not competing with the milestone — it is the interest
  rate on all remaining work.** A day spent making the build robust is repaid
  by items 1–34; a day spent on one milestone item is repaid once.

### TIER 1 TODAY — the multipliers, in dependency order

      35    the routing: what to read before claiming anything is broken.
            Addresses 5 of 6 measured false alarms. Zero per-session cost.
      36a   the generated DONE index, verified against git. Stops work
            being rebuilt (32a was built and read as unbuilt the same day).
      39a   the finding id drops the run date. PREREQUISITE — without it
            nothing persists, nothing ages, and 39b/39e cannot function
            at all.
      37c   the eleven-field register schema, so findings and build items
            land in ONE place with an owner column.

### TIER 2 TODAY — milestone-affecting, current milestone M14 / Stage-1 exit

      the 22 opportunity findings   candidate generation IS the plan's
                                    stated bottleneck (line 1018). 15
                                    nights open. Boil at next check.
      32b, 32c, 32d                 intraday cells into the paper book —
                                    this file's own words: "the
                                    highest-value unblocked work... needs
                                    no ruling and no login"
      1–10                          the cost surface: edge is NET Sharpe
                                    after registry costs (§43 G6-2), so
                                    it is upstream of candidate
                                    generation (addendum 397)
      38                            gates Stage-1 EXIT itself, though it
                                    does not block progress toward it

### TIER 3 — the remainder, on persistence

Items 16, 25–31, 33, 34, and the legacy open-items rows awaiting the
governance audit.

  **AND THE RULE APPLIES TO ITSELF:** this ordering section is tier 1, which
  is why it is written before any of the work below it is started.

---


## 🥇 FIRST — items CPB-35 AND CPB-36 go above everything, and here is the argument

*Moved to the head of the order 2026-09-24 on Hussain's instruction:*
**"can we do it so the session routing goes to the top of the list so the
build items which will follow will get done most optimally?"**

**Consistent with this file's own opening rule** — *"Grouped by READINESS,
not by number, because the numbers are historical and the readiness is what
decides what to do next."* Item 35 is not the oldest item; it is the one
that changes the cost of every item below it.

**THE ARGUMENT, MEASURED.** Five of today's six false alarms would have died
at 35's entry gate rather than after the work. **Items 1-34 worked without
35 is the same failure available 34 more times.** That is the whole case for
sequencing it first, and it is an argument about WASTED WORK, not about
correctness.

**ITEM 36 IS THE OTHER HALF, AND FOR A BATCHED WORKFLOW IT FIRES EARLIER.**
*Added 2026-09-24 on Hussain's question — "should that be on top of the list
as well".* **35 stops a false alarm becoming work; 36 stops finished work
being done twice.** In a fresh session the DONE list is read BEFORE any
claim is made, so 36 is upstream in time. **And it had already failed:** 32a
was built 2026-09-24 and marked only inside the intraday section, while the
`✅ DONE` list carried one row. **Corrected by hand the same day and the row
now names its commit** — but by hand is exactly what 36a removes.

**WHAT CAN START NOW, WITH NO RULING:**

      35c    the provenance back-propagation check - a figure whose
             provenance names a since-refuted estimator is FLAGGED.
             Ordinary build work. Scope measured: 3 of 7.
      35e-1  the suite check, QUOTE-VERIFIED (never keyword-based - the
             keyword design was break-tested to 0 of 6 and discarded).

**WHAT WAITS ON HUSSAIN, AND DOES NOT BLOCK THE ABOVE:**

      35a + 35b + 35d   the routing and its enforcement form, appended to
                        CLAUDE.md's Standing rules. **A governance act.**

  Per the standing ruling of 2026-09-19 — build, wire, prove with a planted
  sample pass; **only a ruling blocks** — 35c and 35e-1 proceed while the
  CLAUDE.md append waits. **I apply 35d-1's inline form to items 1-34 from
  now regardless of whether it is ratified**, because nothing stops me
  citing my own sources, and 35e-4 is discipline-only until a test reads
  this file (break-tested: none does).

---

## 🧭 ROUTING — item CPB-35, so a session stops "fixing" what was never broken

Hussain, 2026-09-24: *"add item 35 which is proper routing for
documentations and references so the session doesn't make these mistakes
again. half the time you kept trying to fix things which werent broken in
the first place."*

**The explanations were never missing.** Measured in this estate today:

      test docstrings (a test explaining itself):      339
      of those, saying STRUCK or SUPERSEDED:            26
      registry provenance lines:                        68
      stated_gaps / exclusions declarations:            16
      modules with a SELF-DECLARED PLACEHOLDER/SEAM:    10
      ledger addenda (dispositions on record):         326

So item 35 is not "write more documentation". **It is routing: for each
kind of "this looks broken", where the answer already lives, and in what
order.**

### THE GAP IN THE STANDING RULES, PRECISELY

CLAUDE.md carries four before-you-act rules. Each covers a different
claim, and **none covers the claim I made six times today:**

      "CHECK WHAT EXISTS BEFORE YOU BUILD"        -> a BUILD claim
      "Before claiming anything is MISSING"       -> an ABSENCE claim
      "Before treating a document claim as fact"  -> a DOCUMENT claim
      R2 "check the record for an existing
          disposition before raising a ruling"    -> a RULING claim

  **There is no rule for a DEFECT claim — "this is wrong".** Four of
  today's six false alarms were defect claims, and the rules were silent
  on all four.

### CPB-35a. THE ROUTING, IN ORDER — VALIDATED ON TODAY'S SIX FALSE ALARMS

Each step is the one that would have caught the alarm beside it. **Six of
six, no step redundant:**

      0  OUR OWN DATA / INVENTORY. Do we already hold a series or a
         measurement that answers this?
         CAUGHT: "the cross-vs-legs direction is contested in the
         literature" — 140,000 rows of all three crosses AND all four legs
         sat in the cache. I went to external research FIRST and burned
         agents on a question one command answered.

      1  THE FAILING THING'S OWN DOCSTRING, at its definition site.
         CAUGHT: "E1-2 tripped a SAFETY GUARD" — the same test's docstring,
         30 lines above the assertion I read, is headed "vacuity caveat"
         and asks for exactly what happened.

      2  THE PROVENANCE ATTACHED TO THE FIGURE — AND ITS SCOPE, not just
         its conclusion.
         CAUGHT: "AMD's band is unstable" — the registry states the point
         IS the one-tick spread and Roll-15m IS the band.
         CAUGHT: "Corwin-Schultz is 46x refuted, discard its fx figures" —
         the refutation states its own conditions, DAILY frequency and 3%
         daily vol on equities. I read the conclusion without the scope.

      3  WHO CONSUMES IT. A broken output nobody reads is not the defect
         the symptom suggests.
         CAUGHT: "five strategies unscoreable forever" — the score IS in
         631 telemetry rows and the scorecard column has no readers.

      4  THE STORE THAT RECORDS WHAT HAPPENED.
         CAUGHT: "intraday has not reached the paper book" — the creation
         progress ledger records 23,058 intraday cells, 17.4% of output. I
         reasoned instead of reading.

      5  THE LEDGER, grepped for the identifier. The backstop.

      6  ONLY THEN external research.

### CPB-35b. THE THREE FALSE-NEGATIVE CLAUSES — found by break-testing 35a

A routing rule that always finds an explanation becomes a rule that
explains away real bugs. **35a was run against today's REAL defects. It
would have kept two and lost one, so these three clauses are load-bearing:**

  **CLAUSE 1 — A DECLARED GAP EXPLAINS THE ABSENCE OF A MEASUREMENT,
  NEVER THE VALUE OF ONE.** The fx spreads are declared *"interim,
  UNMEASURED"*. Step 2 returns that, and it reads as "known, not broken".
  **The figures were 5x too wide.** "Interim" says no measurement exists;
  it places no bound on the error. *This is the clause that would have
  failed, and it is the one that matters most.*

  **CLAUSE 2 — TWO OWNERS THAT CONTRADICT IS ITSELF THE FINDING.** The
  registry assigns the FULL spread per side; the runtime spread monitor
  states that the same field is what crossing costs ONE side, which is
  half that width. Step 2 returns two authorities that cannot both be
  right. **The routing would have found defect 12 FASTER than I did**, not
  hidden it.

  **CLAUSE 3 — SILENCE IS NOT AN EXPLANATION.** The T1 paper engine
  hardcodes a unit quantity at both fill sites with no comment at either.
  Steps 1 and 2 return nothing. **An unexplained literal in a decision
  path is a defect claim that stands.**

### CPB-35c. THE BUILDABLE PART — PROVENANCE DOES NOT BACK-PROPAGATE

**One file holds both the refuted method and a live figure derived by it,
ninety lines apart, and nothing connects them:**

      line 743   DERIVED FROM DATA: Corwin-Schultz (2012) high-low
                 estimator over each cross's own daily OHLC
                 ... CHFSGD 11.51, CHFZAR 20.37, MXNZAR 29.25
      line 833   at DAILY frequency Corwin-Schultz read a planted 2-bps
                 spread as 93 bps at 3% daily vol ... both refuted

  **Both blocks are fully R1-compliant and every word of each is true.**
  R1 requires the basis in the same breath as the figure. **It does not
  require the basis to still be VALID.** The refutation was written into
  the NEW provenance block on 2026-09-22 and never travelled back to the
  figures the same file derived by that method on 2026-09-11 — eleven days
  and ninety lines.

  **This is why step 2 read as compliant and I had to measure my way out
  of it.** Cost: three live schedules 5x wrong, carrying four paper
  strategies.

  **THE CHECK:** every registered figure whose provenance names an
  estimator, cross-referenced against that estimator's own recorded grade.
  A figure derived by a method the estate has since refuted is FLAGGED,
  never silently kept. Scope measured: seven figures name an estimator
  (3 fx, 4 US equity); **three of the seven were derived by the refuted
  one.** Pinned by: a planted figure citing a refuted estimator goes RED;
  a figure citing the validated one does not.

### CPB-35d. ENFORCEMENT — because an unobservable rule is not governance

Hussain, 2026-09-24: *"but what if you forget and you dont read the estate?
bec mid sessions, i wont know if you are reading and ill assume while you
dont read the estate... we definitely have to make sure we make sure you
read the estate."*

**He is right, and 35a does not survive without this.** 35a as written is a
rule I am trusted to follow, and its compliance is invisible to him
mid-session. **That is R1's own argument**: a basis that arrives later is a
basis nobody can check at the moment it is used to decide something. A
routing rule nobody can audit is the same defect one level up.

  **THE MECHANISM IS NOT HIM VERIFYING I READ. IT IS THE CLAIM BEING
  MALFORMED WHEN I DID NOT.**

**35d-1. A DEFECT CLAIM CARRIES ITS BASIS INLINE, IN THE SAME BREATH — R1
EXTENDED FROM FIGURES TO DEFECT CLAIMS.** Today's six false alarms were all
of the form *"X is broken"* with nothing attached. The required form names
the owner and quotes it:

      REFUSED:  "the AMD spread band is unstable"
      REQUIRED: "the AMD band moves 1.26x across windows; cost_registry.py
                 line 833 says the POINT is the one-tick spread and Roll-15m
                 IS the band -- so the movement is the declared design, not
                 a defect"

  **Why this is the primary mechanism and not a nicety:** it costs Hussain
  nothing and needs no tooling. **He does not audit my reading — he reads
  the shape of the sentence.** A defect claim with no cited owner and no
  quote is visibly incomplete on its face, mid-session, to a reader who has
  not opened a single file. **It converts a silent assumption into a loud
  gap**, and every failure today was silent.

**35d-2. THE MECHANICAL BACKSTOP, OVER THE LEDGER.** A test asserting that
every defect claim in an addendum carries a cited source. Statically
checkable on the text, no transcript needed, and the estate already has this
exact shape working in `tests/test_claude_md_makes_no_stale_claims.py`,
which reads backticked spans as paths and refuses ones that do not exist.
Pinned by: a planted addendum asserting a defect with no cited owner fails;
one carrying file, line and quote passes.

**35d-3. WHAT WAS CONSIDERED AND REJECTED, MEASURED.** A check proving from
the session transcript that I opened the file before claiming about it. **It
does not work here:** this session recorded **1 structured `Read` call
against 640 `Bash` calls**, because reads go through `cat` / `sed` / `grep`
whose targets sit inside command strings behind shell variables (`"$F"`,
`"$SP/..."`). A checker would see the variable, not the path. **Fragile and
trivially gameable — proposing it would have been the stronger-sounding and
weaker mechanism.** Recorded so nobody rebuilds it.

  **THE HONEST LIMIT, STATED BECAUSE IT IS THE PART THAT STILL DEPENDS ON
  HIM.** 35d-2 covers claims that reach an addendum. **A claim made only in
  chat is covered by 35d-1 alone, and 35d-1 works only if he notices a
  missing quote.** That is a real residual gap and it is not closable by a
  test. What reduces it is that the required form is short and its absence
  is conspicuous — not that the gap is closed.


### CPB-35e. GUARDRAILS THAT FIRE WITH HUSSAIN ABSENT — four, in order of independence

Hussain, 2026-09-24: *"any other guardrails that helps us walk an extra
mile to make sure you read the estate even if i miss anything?"*

**35d-1 depends on him noticing. These do not.** Ordered by how little they
need him:

  **35e-1. THE SUITE.** The addendum-citation check lives in `tests/`, so it
  runs under the standing rule *"run the full suite after each file
  changed"*. An uncited defect claim turns the suite RED at the next run,
  with nobody present.

  **35e-2. A PRE-COMMIT HOOK.** Measured: `.git/hooks/` is empty of
  non-sample hooks and there is no `.pre-commit-config.yaml` — **so this is
  a new mechanism, not a second one.** It refuses a commit touching
  `MILESTONE_LEDGER.md` whose new addendum text carries a defect claim with
  no named owner and no quote. **This is the only guardrail that fires
  BEFORE the claim enters the record**, which matters because the ledger is
  append-only: a bad claim committed is a bad claim forever, correctable but
  never removable.

  **35e-3. THE NIGHTLY BACKSTOP, ON AN EXISTING SEAM.** `adaptive_apex/
  health/spec_scope.py` line 121 already opens `MILESTONE_LEDGER.md`, so the
  nightly assurance run already reads the file this check needs — the
  work-order route via `adaptive_apex/health/receipt_findings.py` is
  established (RED files at once, AMBER on persistence). **Nothing new is
  built; one more question is asked of a file already being read.**
  *(Correction on record: a `grep -l` first pointed at
  `adaptive_apex/health/ledger.py`, which only MENTIONS the ledger in a
  docstring comparison and does not read it. Reading the owner's own words
  found that. The rule catching its own author is the point.)*

  **35e-4. THE ENTRY GATE ON THIS BUILD ORDER.** No item enters carrying a
  defect claim without its cited owner. **This is the cheapest of the four
  by a wide margin**: it catches a false alarm before it becomes a build
  item, which is where the time actually goes. Five of today's six false
  alarms would have been stopped here rather than after the work.

**WHY THIS IS NOT A NEW PRINCIPLE — THE ESTATE ALREADY RULED IT.**
`adaptive_apex/health/ledger.py`'s own docstring states the gap it closed:
*"before this, a health claim ("checked", "green", "alive") had no receipt...
A check that leaves no receipt is an assertion; this ledger is where checks
become evidence."* **Item 35 is that same ruling applied to MY claims
instead of the checkers'.** A defect claim with no cited owner is an
assertion; the quote is where it becomes evidence.

  **THE LIMIT, RESTATED HONESTLY.** All four cover claims that reach a file.
  **None covers a claim made only in chat** — that remains 35d-1 and his
  attention, and no test closes it. What these four do is guarantee that a
  false alarm cannot become a COMMIT, a BUILD ITEM, or a silent overnight
  pass.


#### DATED CORRECTION, 2026-09-24, same day — 35e WAS NOT BREAK-TESTED AND IS DEFEATED AS WRITTEN

Hussain: *"did you break test these guard rails before putting into the
build order?"* **No. I verified existence facts and never tried to defeat
them** — the exact lapse this item exists to prevent, committed on the item
itself. Break-tested on being asked. Four attacks, three landed.

  **ATTACK 1 LANDED, AND IT IS FATAL TO THE DESIGN. A keyword gate catches
  0 of 6 of today's actual false alarms.** Tested against
  broken/defect/bug/wrong/fails/missing/absent/regression/incorrect/error:

        SILENT  "E1-2 tripped a safety guard"
        SILENT  "AMD's registered band is unstable"
        SILENT  "five strategies are unscoreable forever"
        SILENT  "Corwin-Schultz is 46x refuted"
        SILENT  "intraday has not reached the paper book"
        SILENT  "the cross-vs-legs direction is contested"

  **Not one contains a trigger word.** Real false alarms are phrased as
  findings — *unstable, unscoreable, refuted, has not reached, contested.*
  **The guardrail would have been 100% blind to the population it was built
  for.** Same error named three times in addendum 383 and again in 389:
  **the MECHANISM specified, the TRIGGER not.**

  **ATTACK 2 LANDED.** `.git/hooks/` has **0 tracked files** — a hook is not
  version-controlled, so it does not exist on another clone or machine, and
  it is bypassable with `--no-verify` by the entity it constrains. **35e-2 is
  downgraded from a guarantee to a convenience.**

  **ATTACK 3 LANDED.** **No test reads `cost-and-paper-build-order.md`.**
  Three tests touch `~/Documents/AMOS-vault` but only as a directory path
  (`test_capability_inventory.py:57`, `test_claude_md_makes_no_stale_claims
  .py:83`, `test_register_row_reconciliation.py:57`). **So 35e-4 — the one I
  called "cheapest by a wide margin" — has no enforcement whatsoever.** I
  conflated cheap with effective.

  **ATTACK 4 did not land, and the estate had already warned me.**
  `tests/test_claude_md_makes_no_stale_claims.py`'s own docstring: *"This
  test is the mechanical half of the fix. It cannot be the whole fix."* It
  also records that CLAUDE.md produced **a fifth wrong claim during the work
  to fix the first four** — which is precisely what I just did.

**THE CORRECTED DESIGN: DO NOT DETECT THE CLAIM. VERIFY THE CITATION.**

The lesson of attack 1 is that a defect claim cannot be recognised by its
words. **So the check never tries.** It asks a question with no language
judgement in it:

      does every citation in this addendum resolve to a real file and
      line, and does every quoted span actually APPEAR there?

  **Feasibility proven, self-demonstrating:** the citation made above
  (`spec_scope.py` line 121) verifies True by quote match; a planted quote
  against the same line verifies False. **This survives attack 1** (no
  keyword detection), **and it defeats the fake-citation attack** a keyword
  gate could not — a plausible-looking reference fails because the quote must
  literally match the file. **It would also have caught the research
  report's wrong paper title** (addendum 391, 2 of 5 citations defective).

  **And it locks to 35d-1:** the required inline form (owner + quote) is what
  gives this check something to verify. Neither half works alone.

  **THE GATE, RESTATED:** an addendum asserting anything about the code
  carries **at least one quote-verified citation**, and zero is a fail —
  checkable without reading the claim's language at all.

**35e, CORRECTED ORDER OF STRENGTH:**

      35e-1  THE SUITE, with quote-verification    the real gate: tracked,
                                                   run under a standing rule
      35e-2  pre-commit hook                       convenience only; not
                                                   tracked, bypassable
      35e-3  nightly backstop                      detector, fires AFTER the
                                                   append-only commit
      35e-4  build-order entry gate                DISCIPLINE ONLY - no test
                                                   reads that file today

  ~~35e-4 ... cheapest by a wide margin~~ is struck: cheap, and currently
  unenforced.


### DEFINITION OF DONE, and 35a's HOME

  **35a + 35b are a STANDING RULE, and a standing rule in the vault is a
  rule nobody routes to at the moment of diagnosis.** Their home is
  CLAUDE.md's Standing rules, appended per that file's append-only
  discipline. **That is a governance act and it is NOT mine** — it is
  proposed here and needs Hussain's ratification before it is written.

  **35c is ordinary build work**, no ruling, and it is small: it reads
  provenance text already in the file against grades already recorded.

  **The honest limit on all of it:** 35a is validated against six alarms I
  already know the answers to. **A routing rule cannot be proven on the
  cases that produced it.** Its real test is the next false alarm, and the
  measure is whether the addendum for it can name which step was skipped.

---


## 🏁 DONE-STATE — item CPB-36, because the section titled DONE is not the list of what is done

Hussain, 2026-09-24: *"do we have proper mechanisms in place to make sure
when a task is done its cleanly stated so we dont repeat the same job again
in a fresh session?"* **Partly. Code is well covered; done-state is not.
Measured below.**

### WHAT ALREADY WORKS — do not rebuild these

  **`tools/capability_inventory.py` is GENERATED and honest by design.** Asked
  for something absent it answers *"That is NOT proof it does not exist — try
  a synonym, and read `adaptive_apex/` before concluding."* CLAUDE.md states
  the reason it is generated: *"unlike a written list it cannot go stale and
  tell you the opposite."* Plus the suite, and git. **For CODE, the question
  "does this exist?" is answered.**

### THE GAP, WITH TODAY'S OWN EVIDENCE

  **1. DONE-STATE IS SCATTERED, SO THE "DONE" LIST IS NOT AUTHORITATIVE.**
  Measured 2026-09-24: item 32a was built today (commit `9b0f0a2`, the code is
  present), and it is marked **`✅ BUILT 2026-09-24` at line 609 inside the
  INTRADAY section** — **not** in this file's `## ✅ DONE` section, which
  carries one row. **A fresh session reading the section titled DONE would
  conclude 32a is unbuilt and rebuild it.** That is the 2026-08-25 failure
  shape — four things rebuilt because nobody knew they were there — with the
  marking present but in the wrong place.

  **2. A HAND-MAINTAINED DONE LIST IS THE THING THAT DRIFTS**, which is
  exactly why the inventory is generated. This file's DONE section is
  hand-maintained. It drifted within one day of the build it omits.

  **3. NON-CODE WORK IS INVISIBLE TO EVERY MECHANISM WE HAVE.** Today produced
  six defect dispositions, a research verdict and item 35 — **none of it is
  code, so `capability_inventory.py` cannot see any of it.** R2 is the rule
  that covers this (*"Check the record for an existing disposition before
  raising a ruling; if one exists, do not re-ask"*) **and it FAILED today**:
  E1-2's disposition sat 30 lines above the assertion I read. **The rule
  exists; the index behind it does not.**

### CPB-36a. A GENERATED DONE INDEX, AND IT MUST VERIFY THE CLAIM

**Same principle as item 35, pointed at done-claims instead of defect
claims:** 35 verifies a defect claim against the code; **36 verifies a done
claim against git.**

      for each item id in the build order:
        does an addendum claim it BUILT?           (the claim)
        does a commit touch the file it names?     (the verification)
        -> BUILT-AND-VERIFIED / CLAIMED-NOT-VERIFIED / NOT CLAIMED

  **A BUILT claim with no commit touching the named file is a FALSE DONE**,
  and it is the one state that causes the damage in both directions: rebuilt
  work, or work believed done that never happened. Pinned by: a planted
  addendum claiming a build with no matching commit reads
  CLAIMED-NOT-VERIFIED; the 32a row reads BUILT-AND-VERIFIED against
  `9b0f0a2`.

  **GENERATED, NEVER HAND-MAINTAINED** — on CLAUDE.md's own stated reason for
  the inventory. The `## ✅ DONE` section is then **emitted, not written**, and
  this file stops being able to drift about what is done.

### CPB-36b. THE HONEST FLOOR — IT WORKS FORWARD, NOT BACKWARD

**Measured: of 328 addenda, only 84 (25%) carry a `RULINGS` line and 59 (17%)
carry a `FILES` line.** Those are the structured seams a generated index would
read, and **three quarters of the record does not carry them** — the
convention is recent, not retrofitted.

  **So 36 covers work from here on, and the historical record stays
  grep-only.** No mechanism is proposed to retrofit 244 addenda; claiming one
  would be the bigger error. **What the item does say about the historical
  half:** grep the ledger for the SUBJECT, never for your own phrasing —
  twice today an over-literal grep nearly produced a false absence (the
  routing steps, which were in prose; `health/ledger.py`, which only mentions
  the ledger it does not read).

  **AND THE CHEAP HALF THAT NEEDS NO BUILD: make the two lines mandatory.**
  Every addendum carries `RULINGS:` and `FILES:` from here. It is already the
  habit in today's addenda; making it a rule is what gives 36a something to
  read.

---


## 🧱 THE THREE 05-build FILES — item CPB-37: ~~keep them separate~~ **ONE REGISTER, GENERATED (reversed same day — see the reversal below)**

Hussain, 2026-09-24: *"can you read the vault's governance and the routing
for claude code and see if its best we dont use build order and open items
separately?"*

**MEASURED ANSWER: keep them separate. They are not duplicates.** But the
ROUTING that points at them has a real collision, and one GOVERNANCE question
falls out that is not mine.

### WHAT EACH FILE ACTUALLY IS — CLAUDE.md names THREE, not two

      CLAUDE.md:32   milestone-plan.md      "What to build, in what order,
                                             to what Definition of Done"
      CLAUDE.md:33   open-items.md          "What is blocking, and what is
                                             NOT MINE TO DECIDE"
      CLAUDE.md:606  cost-and-paper-        "What is READY to build right
                     build-order.md          now, what is blocked, and on
                                             WHAT?"

### WHY NOT TO MERGE — THE OVERLAP IS NEAR-ZERO, MEASURED

Term counts across the two files Hussain named:

      term              open-items   build-order
      Sharia                    50             0
      Kraken                    57             4
      ISUS                      22             2
      CostScheduleAbsent         5             0
      ETH-USD                    3             0
      R6 / R7                    0             9
      CLASS_COST                 0             2
      SIDE_COST                  0             2

  **They share almost no content and they answer different questions.**
  open-items is programme-level governance, eligibility and data integrity —
  much of it explicitly not the developer's to resolve. The build order is
  engineering readiness for one workstream. **Merging would put 50 Sharia
  rows beside `CLASS_COST` wiring and make both harder to use.**

  **AND MILESTONE-PLAN IS NOT STALE — IT IS A SPEC.** Its `Milestone 14` is
  *"Full Stage-1 gate run and ground-truth pack"*: the §46 gate verdict, 176
  scenarios, 88,000 base runs, the ground-truth set, the gate scorer. **Last
  committed 2026-08-05 because a spec does not change**, not because it
  drifted. *(Correction on record: I first reported it had no M14 section at
  all. It does, at line 951, spelled "Milestone 14" — my grep was for "M14".
  Fourth over-literal grep of the day, and the claim would have been false.)*

### CPB-37a. THE ROUTING COLLISION — REAL, AND IT COST TIME TODAY

**Two pointers claim "what is blocking": CLAUDE.md:33 and CLAUDE.md:606.**
That is duplication of a source of truth, which CLAUDE.md's own standing rule
calls *"the exact defect (R-002) this programme exists to fix."*

  **Make the two questions DISJOINT:**

      open-items.md   blocked on a GOVERNANCE DECISION THAT IS NOT MINE
                      — and nothing else
      build order     blocked on WORK, or on a named ruling INSIDE this
                      workstream

  **PROPOSED, NOT WRITTEN** — the CLAUDE.md edit is a governance act.

### CPB-37b. THE QUESTION THAT IS NOT MINE — THE WORKSTREAM HAS NO MILESTONE HOME

**Measured: `milestone-plan.md` contains ZERO mentions of** cost surface,
`venue_fee`, `CLASS_COST`, `cost_schedules.yaml`, NOT SURE, relook, or
intraday. **So items 1–36 are being built entirely outside the milestone
programme**, while CLAUDE.md:32 routes *"what to build, in what order, to
what Definition of Done"* to the file that does not contain them.

  **THE RULING: is the cost-and-paper workstream part of M14's Definition of
  Done, a NEW milestone, or a parallel track with its own DoD?** Each answer
  changes what "done" means and what gates Stage-1 exit. **Governance
  decisions are not mine** — the stated default, per the build order's own
  header, is that it carries its own DoD, marked provisional until ruled.

### WHAT MERGING WOULD NOT FIX, AND THIS IS THE MAIN POINT

  **Today's drift was VIEW-versus-LEDGER, never view-versus-view.** R6 was
  closed in the ledger; the build order disagreed with the LEDGER, not with
  open-items. **Merging two views yields one view that still drifts.** File
  consolidation is cosmetic here; **item 36 — generate the view from the
  ledger — is the actual fix**, and it is already entered above.

---


#### DATED REVERSAL, 2026-09-24, same day — item 37's RECOMMENDATION IS WRONG AND IS STRUCK

Hussain: *"the point is not what questions they are answering now but what
the job of the register is."*

  **He is right and item 37 above answers the wrong question.** I measured
  whether the two files DUPLICATE — a question about their contents. **The
  question is what a register is FOR.**

  ~~**MEASURED ANSWER: keep them separate. They are not duplicates.**~~
  **STRUCK.** The term-count table stands as a fact and is irrelevant as an
  argument.

**A REGISTER'S JOB IS TO BE THE SINGLE PLACE THAT ANSWERS "WHAT IS
OUTSTANDING, AND WHO OWNS IT."** That is its only job, and it has one
property: singularity.

  **A SECOND REGISTER DESTROYS THAT PROPERTY WHATEVER IS IN IT.** Two
  registers with ZERO content overlap are still two registers — *"what is
  outstanding?"* then requires reading both and reconciling them. **A register
  that must be reconciled against another register has already failed at the
  only thing it is for.** Content overlap is not the test; **cardinality is.**

  **SO WE DO NOT HAVE TWO REGISTERS. WE HAVE THREE VIEWS AND ZERO
  REGISTERS**, because `MILESTONE_LEDGER.md` overrides all three — which it
  did today, on four rulings at once, while every view disagreed with it.

  **AND THE CONTENT DIFFERENCE I CITED IS A PARTITION, NOT A
  JUSTIFICATION.** Sharia rows and `CLASS_COST` rows are different ROWS WITH
  DIFFERENT OWNERS. **`open-items.md` says so in its own header:** *"Every
  item carries an owner and a target milestone."* **Owner is a COLUMN, and I
  used it as a reason for a FILE.** That is R-002's shape once more — the same
  structure instantiated twice — committed in the act of analysing R-002.

### 37 RESTATED — ONE REGISTER, GENERATED, WITH COLUMNS

      what is outstanding?            the register
      what is not mine to decide?     filter OWNER
      what can I start right now?     filter READINESS
      what belongs to this track?     filter WORKSTREAM
      to what Definition of Done?     filter MILESTONE

  **This is item 36 doing the real work**: generated from the ledger, which
  is the only thing that was right today. **The three files become RENDERS of
  one register, or they stop existing** — that is Hussain's call, not mine,
  because CLAUDE.md's routing rows change with it.

  **AND IT ABSORBS 37a.** The collision between CLAUDE.md:33 and :606 both
  claiming *"what is blocking"* is not a routing bug to be split into two
  disjoint questions — **it is the symptom of there being two registers at
  all.** One register, one pointer, and the collision cannot recur.

  **37b STANDS UNCHANGED** — the cost-and-paper workstream still has no
  milestone home, and that is still a ruling for Hussain. Under one register
  it becomes a required COLUMN VALUE rather than a missing document, which
  makes the gap impossible to leave blank.

  *Recorded in full rather than quietly rewritten: the reversal is the
  evidence that measuring the wrong property produces a confident wrong
  answer, and the term-count table is what a wrong frame looks like when it
  is well-measured.*


### CPB-37c. IF open-items IS THE REGISTER — THE INSTRUMENTS IT IS MISSING

Hussain, 2026-09-24: *"can we make sure if we are using open items it has all
the instruments in place to capture information about our build order items
properly"*

**It can be the register. It cannot be, as it stands.** Two problems, both
measured.

### PROBLEM 1 — ITS SCHEMA IS MISSING FIVE FIELDS

Today's schema (line 64): **`# | Item | Owner | Blocks / target | Status`.**
Counted in the file: **Workstream 0, "Definition of Done" 0, "READY NOW" 0**;
*"Pinned by"* appears 4 times **in prose, never as a column.**

  **A build-order item cannot be expressed in those five columns.** It carries
  what proves it done, what it is blocked ON (not what it blocks), which track
  it belongs to, and which commit verified it — none of which has a home.

### PROBLEM 2 — AND THIS IS THE ONE THAT MADE IT GO STALE

      item rows                       58
      median row length            8,391 chars
      longest row                 10,255 chars
      rows over 500 chars          58 of 58
      longest single Item cell     4,787 chars

  **Every row is roughly 8KB of narrative inside a markdown table cell.**
  That is an essay collection with pipes in it, not a register. **Nobody can
  hand-maintain 58 x 8KB rows, which is exactly why its header says 29 items
  and 1 closed against a body of 58 rows and 16 closed.**

  **AND IT IS R-002 AGAIN:** the narrative already lives in the ledger
  addendum that raised the item; the row RESTATES it. CLAUDE.md's own rule for
  itself is the fix — *"pointers naming the question, not the answer"* — and it
  applies here verbatim.

### THE PROPOSED SCHEMA — ELEVEN FIELDS, EVERY ROW ONE LINE

      field          holds                                    comes from
      ------------   --------------------------------------   ------------
      id             identity, never reused                   assigned
      Item           ONE LINE, <=120 chars. No narrative.     —
      Owner          Hussain / engineering / governance       the ONLY thing
                                                              that made these
                                                              separate files
      Status         OPEN | BLOCKED | BUILT-AND-VERIFIED |
                     CLAIMED-NOT-VERIFIED | CLOSED            item 36a
      Blocked on     the NAMED ruling, login or item — or
                     blank. **Blocked ON, not what it
                     blocks: today's column is the wrong
                     direction for a build item**             build order
      Readiness      READY NOW | BLOCKED | DONE               build order
      Workstream     cost-and-paper | gate-run | health | …   NEW
      Milestone      M14 | — . **Required, so item 37b's
                     gap cannot sit blank silently**          37b
      Pinned by      the test or artefact that proves it
                     done — the Definition of Done            build order
      Verified by    the COMMIT. Empty + Status BUILT
                     = CLAIMED-NOT-VERIFIED                   item 36a
      Source         the addendum id(s). **The narrative
                     lives THERE and is not copied here**     item 35d

  **Every filter Hussain needs falls out of it:** outstanding = the register;
  not-mine = filter Owner; startable = filter Readiness; this track = filter
  Workstream; what does done mean = Pinned by + Milestone.

### WHAT IS MINE TO DO AND WHAT IS NOT

  **MINE:** the schema above, and the generated rows for build-order items —
  Status, Verified by and Source are all derivable from the ledger and git,
  which is item 36a. **That part needs no ruling.**

  **NOT MINE:** migrating the 58 legacy rows. Each one must be re-read to
  extract a one-line Item and an owner, **and several are explicitly "not the
  developer's to resolve"** by that file's own header. **Compressing a
  governance row is re-adjudicating it.** That is the governance-owned audit
  already recommended — standalone, vault-only, no code.

  **THE HONEST SEQUENCING:** the register can start carrying build-order items
  under the new schema IMMEDIATELY, with the 58 legacy rows left untouched
  below a divider until the audit. **A half-migrated register still answers
  "what is outstanding" for everything added after the line**, which is more
  than three drifting views manage today.


## 🚧 ~~ENVIRONMENT AUTHORITY CEILING — item CPB-38~~ **MOVED OUT 2026-09-24 — WRONG REGISTER**

*Entered here 2026-09-24 and moved out the same day on Hussain's check:*
**"earlier you said milestone 14 and the cost modelling are not related."**
**He is right and this was misfiled.** Item 38 (the environment authority
ceiling) activates at **Stage 1**, and M14 is *"Full Stage-1 gate run and
ground-truth pack"* — so it belongs to the **M14 / Stage-1 track**, not to
cost-and-paper. **It does NOT block any cost modelling item and must not sit
in this file implying that it does.**

  **I filed it here because this is the file I had open** — which is exactly
  the failure mode a single register with a WORKSTREAM column prevents
  (item 37's reversal). **Second demonstration in one day that the register
  needs a workstream field rather than a filename.**

  **Full text moved to `05-build/m14-stage1-items.md`.** The ruling it
  carries is still open and still Hussain's: adopt the suite's
  nine-environment table (build route), or rule FIX3 correct and amend the
  suite (§51 route). **Recommended: adopt the table.**

---

## 🔔 ONE REGISTER, ESCALATING — item CPB-39, and 39a is a PREREQUISITE not a step

Hussain, 2026-09-24: *"can we also streamline the procedure of reporting so
everything gets appended into open items and if the health checker checks
something we pick up on it immediately to solve it and if we dont... the alert
level of the finding goes high till it reaches a boiling point where it forces
us to fix it unless i say explicitly not to do it or rule it as deferred"*

**Yes. And it is impossible until 39a, which is the defect found the same
hour.**

### CPB-39a. THE FINDING ID MUST STOP CARRYING THE DATE — PREREQUISITE

      today:  F-2026-09-10-CAP-adaptive_apex_health_diagnostics.py
                ^^^^^^^^^^ the RUN DATE is inside the identity

  **Measured: 679 finding rows produced 679 distinct finding_ids for 76
  distinct symptoms**, and 323 opportunity rows are **22 opportunities x 15
  nights**. CLAUDE.md states the intended design as *"ids keyed on the
  defect"* — **a date in the key keys it on the defect AND THE DAY**, so:

  * nothing persists as one item, so **nothing can age**
  * every night the same finding is reborn at **age zero**, so **escalation
    can never trigger** — this is why 39a is a prerequisite and not a step
  * one closure cannot shut a recurring finding, which is why **1 of 635 has
    ever been CLOSED**
  * and it reads as 612 open problems where there are 76

  **Pinned by:** the same defect on two different run days resolves to ONE id
  and ONE work order whose persistence count is 2; and a genuinely new defect
  still gets a new id.

### CPB-39b. ESCALATION — EXTENDS A COUNT THAT ALREADY EXISTS

**`receipt_findings.py` already computes persistence** — *"AMBER persisted N
run day(s)"* — but uses it ONCE, to decide whether to file, and never again.
**Severity is static in practice: 672 of 683 rows sit at 2.0.** So there is
no ladder to extend; there IS a count to read.

  **The ladder rises on the count, not on a clock** (determinism: no wall
  clock in a decision path). Each rung is a rung of VISIBILITY, never of
  authority — the checker stays orchestrate-only per H38a/H38b.

      persisted 1 run        filed, listed
      persisted N runs       named in the nightly report's own headline
      persisted many runs    BOILING: the report cannot read healthy while
                             it is open, and it is named in `tasks`
      -> the exact thresholds are a RULING, not an engineering choice

### CPB-39c. THE DEFERRAL RECORD — THE ONLY THING THAT STOPS THE CLIMB

**Nothing records "Hussain deferred this" today.** `quarantine_note` is for
checker suites and `deferred_to_weekly` is a search scope; neither is a
finding deferral.

  **A deferral is a dated row carrying his words VERBATIM**, per the standing
  rule that ratification requires the verbatim formulation — never a flag, and
  never inferred from silence. **Silence must escalate; that is the whole
  point of what he asked for.** A deferral may carry an expiry, and on expiry
  the climb resumes from where it paused rather than from zero.

  **Pinned by:** an undeferred finding's rung rises with persistence; a
  deferred one holds; a deferral with no verbatim text is REFUSED.

### CPB-39d. APPENDED INTO THE ONE REGISTER, NOT A PARALLEL STORE

Findings land as rows in `open-items.md`'s new-schema register (item 37c),
generated not typed: **Owner** from fix class (C/G -> engineering, D/R ->
operator, I -> Hussain), **Status** and **Verified by** from item 36a,
**Source** the finding id, **Workstream** from the lens. **This is what makes
"multiple roles" unnecessary** — one row, one owner column.

### CPB-39e. THE BOILING POINT IS TIERED TO THE MILESTONE — RULED BY HUSSAIN

Hussain, 2026-09-24: *"we need to pass milestones aggressively at this stage
so the boiling point has to be tiered to the milestone if something is
directly affecting it goes to the boiling point on the next check as it
shouldve been settled."*

  **THE RULING, VERBATIM IN EFFECT:** *"A finding that directly affects the
  CURRENT milestone reaches the boiling point on the NEXT check — no grace
  period, no persistence threshold — because it should already have been
  settled. Findings that do not affect the current milestone climb on
  persistence as in 39b."*

  **Two tiers, and the tier is the milestone's, not the defect's severity.**
  This inverts the usual instinct: a low-severity finding on the milestone's
  path outranks a high-severity finding off it.

### THE IMMEDIATE CONSEQUENCE, MEASURED — 22 FINDINGS BOIL AT ONCE

The largest finding class in the estate qualifies **today**:

      323 rows = 22 distinct opportunities x 15 nights
      symptom: "OPP-... first lost at detection (NOT in the current
                targeting table)"

  **The chain to the milestone, each link already on record:** the targeting
  table feeds prospecting, prospecting feeds creation, creation generates
  candidates — and `milestone-plan.md` line 1018 names the bottleneck as
  *"how quickly Milestone 13's strategy generates candidate positives"*
  (addendum 397). **A ruled opportunity the pipeline never saw is a candidate
  not generated.** So these are on the milestone's path by the plan's own
  definition of its bottleneck, and under 39e they boil at the next check.

  **They have persisted FIFTEEN NIGHTS.** Under the old scheme they were 323
  rows of noise at severity 2.0. Under 39e they are one boiling item on the
  critical path. **That is the rule earning its place on the first case it
  meets.**

### THE INTEGRITY REQUIREMENT — RELEVANCE MUST BE DERIVED, NEVER DECLARED

  **If the session tags which findings affect the milestone, the session can
  dodge the rule by under-tagging.** That is not a hypothetical: this session
  spent a day on cost modelling while its own build order said intraday cells
  were the highest-value work, and did not notice.

  **So the milestone declares its BOTTLENECK, and findings are matched to it
  by the STORE they touch** — derived from the finding's own lens and
  component, never from a judgement call at filing time. **The tagging is
  mechanical or the rule is decorative.**

  **Pinned by:** a finding whose store lies on the declared bottleneck chain
  boils on its second appearance regardless of severity; one off the chain
  climbs on persistence; and **no code path lets a caller set
  milestone-relevance directly.**

### WHAT THIS LEAVES OPEN — ONE INPUT, AND IT IS NOT A THRESHOLD

Hussain has now ruled the thresholds. **What the mechanism still needs is the
CURRENT MILESTONE'S BOTTLENECK, declared** — today it is candidate generation
(M14 / Stage-1 exit, §41). **That is one line of configuration, dated, and it
changes when the milestone changes.** It is the single input the whole tier
depends on, so it is stated as a declaration rather than inferred.

---

### CPB-39f. THE STRUCK LIST IS A TWO-WAY RATCHET WITH A TIEBREAKER — Hussain, 2026-09-24

*Asked:* **"does the health order check it before it would add things to the
open items"** -> **no, and it cannot**: nothing in `adaptive_apex/health/`
reads the struck list, and there is no machine-readable struck list to read —
the *"do not re-propose"* table is vault prose. **So today the checker would
re-file a finding for something deliberately killed, and under 39e escalate it
to boiling.**

*Then:* **"whats the better way because it could be so we were wrongy refuting
as well."** -> **correct, and it kills the obvious design.** A struck list used
as a suppression FILTER is a one-way ratchet: a wrong refutation becomes
permanent AND invisible. *(The same hazard already caught twice: the relook's
one-way look, addendum 380 arm 2; and the intraday probe's permanent verdict,
addendum 383.)*

*Then:* **"it becomes a two way ratchet and we triangulate, yes?"** -> **yes,
and triangulation needs a THIRD bearing or it is two claims arguing.**

### THE DESIGN

  **1. NOTHING IS SUPPRESSED.** A finding matching a struck entry still FILES,
  annotated with the entry that struck it and the addendum. **Silence is what
  made the one-way ratchet dangerous; annotation costs nothing and hides
  nothing.**

  **2. IT DOES NOT ESCALATE AS A FINDING.** We do not re-litigate a killed
  item at boiling point. Its rung is held.

  **3. ITS RECURRENCES ACCRUE AGAINST THE REFUTATION.** Past a threshold the
  **REFUTATION** escalates for re-examination, not the finding. **This is the
  reverse direction of the ratchet, and it is what makes a wrong refutation
  self-correcting — caught by the very thing it was suppressing.**

  **4. THE THIRD BEARING BREAKS THE TIE: RE-RUN THE REFUTATION'S OWN TEST ON
  TODAY'S DATA.** Recurrence versus refutation is a standoff; a
  re-measurement is a verdict.

      refutation's ORIGINAL measurement   bearing 1
      the finding's RECURRENCE            bearing 2
      a RE-MEASUREMENT now                bearing 3  <- the tiebreaker

  **Why bearing 3 is not optional: A REFUTATION CAN EXPIRE WITHOUT EVER
  HAVING BEEN WRONG.** Demonstrated the same day —
  `config/system.yaml`'s `placeholder_notional_usd` was correct when written
  and its own comment named the condition under which it would stop being
  (*"the moment a schedule with a flat fee or an impact term is
  registered"*), which then happened (addendum 393). **Without bearing 3 an
  expired refutation is indistinguishable from a wrong one, and they need
  opposite responses.**

  **5. THE BAR SCALES WITH HOW THE ENTRY WAS STRUCK**, because the six
  existing entries are not equally strong:

      MEASURED    depth estimator     median error 4.56x, 23.78x at the
                                      tail, across 469 live books
      MEASURED    broker-paper twin   1,114x fewer observations; ten years
                                      per instrument
      MEASURED    square-root law     wrong SHAPE — Y varies 12.3x; the
                                      piecewise rule measured 0.000 bps
      MEASURED    crypto at MAKER     61.5% of rescued cells are TREND
      SUPERSEDED  items 1, 2, 3       "three views of one build"
      REASONED    Y from crypto       **"refuted before it was attempted"**

  **A REASONED-ONLY refutation reopens on light recurrence** — the Y entry
  says in its own text it was never attempted, which is precisely the class
  Hussain's objection targets. **A MEASURED one needs recurrence that
  contradicts its own measurement**, tested by bearing 3.

  **And SUPERSEDED is not refutation at all.** If findings keep hitting items
  1–3, the cost surface did not cover the case they were about — **a
  different and more useful finding than either "re-propose" or "suppress".**

  **PINNED BY:** a struck-matching finding is filed and annotated, never
  withheld; its recurrence raises the REFUTATION's rung and not its own; a
  reasoned-only entry reopens at a lower count than a measured one; and a
  re-measurement that still refutes HARDENS the entry rather than leaving it
  neutral.

---

### WHAT THIS DOES NOT DO, STATED

**It does not let the checker fix anything.** v8's H38a/H38b are
orchestrate-only, C and I diagnostic-only in perpetuity. **Escalation raises
VISIBILITY until a human acts; it never acts.** A design that forced a machine
fix would breach the ruling that governs the checker's authority.

**And it does not manufacture urgency.** Of 679 findings only **5 are fix
class C** (a break to investigate); 332 are R and 326 are G. **If everything
escalates, nothing does** — so the ladder must be driven by the defect's own
class as well as its persistence, or the boiling point becomes noise.

---


## ▶ READY NOW — no ruling, no login, nothing upstream

These can start immediately. Each names what pins it.

| # | Build | Pinned by | From |
|---|---|---|---|
| **CPB-16** | `scripts/venue_fee_measure.py` loads `.env` before reading the process environment | the daily fee arm produces a FEE row, not just a public-quote row, and the nightly `COST DRIFT` line stops reading SKIPPED | 360 |
| **CPB-30** | `scripts/break_impact_answer.py` imports `piecewise_impact_bps` instead of re-deriving it inline | the script's figures are unchanged (measured: they already agree, 83.7521 and 1.0000) and the rule has exactly one implementation | 371 |
| **CPB-28** | `CostSchedule` declares its own asset class | both `BTC-USD` and `ISUS` resolve without `asset_class_of`; `t1_paper.SIDE_COST` and the two-way ternary in `scripts/t1_paper_run.py` are DELETED, not shadowed, and their absence asserted; `asset_class_of` still classifies an unregistered instrument | 371 |
| **CPB-29** | A pending paper decision expires after ONE BAR OF ITS OWN INTERVAL | the three observed one-day gaps still execute; a planted two-bar gap does not; the count is in BARS not days, asserted by an intraday case a day-based rule would wrongly admit | 371 |
| **CPB-8–9** | Fabric publishes the cost block; **creation reads it in place of `CLASS_COST`** — the fabric-to-creation path itself | **R6 CLOSED (addendum 379): a strategy inside its own cost error band returns NOT SURE, a third verdict, and the cell is PARKED and re-judged when costs are measured.** Depends on 1–7 landing first. Item **10** (the paper engine's `step_paper` signature) stays back on R7 — paper, not creation | 362, 372, 379 |
| **CPB-1–7** | The cost surface's plumbing: `venue_fee_adapter_base`, `venue_fee_kraken`, `venue_fee_ibkr`, `venue_fee_factory`, `config/cost_schedules.yaml` wiring the unused `load_schedules`, `account_fee_state`, `cost_surface` | step 3 is pinned to produce output IDENTICAL to today's registry, so the lift provably changes no number; step 5 is pinned by adding an instrument in the test and resolving it with NO code change | 363 |

**Two seams already exist and are unused**, which is why 1–7 is smaller
than it looks: `cost_registry.load_schedules(config)` has zero callers and
already builds a registry from config rows; `execution/live_factory.
build_live_adapter` beside `LiveAdapterBase` is the venue-adapter pattern
the estate already uses for orders.

---

## ⛔ BLOCKED ON A RULING — the ruling is named, the build is not the problem

| # | Build | Waiting on | From |
|---|---|---|---|
| ~~**CPB-8–10**~~ | ~~Fabric publishes the cost block; creation reads it in place of `CLASS_COST`~~ | ~~**R6**~~ **STRUCK 2026-09-24 — R6 WAS CLOSED BY HUSSAIN THE SAME DAY (addendum 379). This row was stale when written. Moved to READY NOW.** | 362, 372, **379** |
| **CPB-10** | Specifically: `step_paper` takes a required `notional_usd` and a required `fee_model`, replacing `cost_side`; the model's signature takes the bar DATE as a REQUIRED parameter or determinism breaks; it resolves THROUGH the registry or it is a second cost source; the real quantity and the cost basis go onto every fill | **R7** — recommended AFTER starvation, because the book produces **14.3** trades a strategy a year against a 30-observation floor (~~16.6~~ corrected 2026-09-23, addendum 378: computed over strategy-DAYS, not calendar days) | 365, 372 |
| **CPB-26** | The Kraken AoP-conditional tier schedule | **R3** (park USD 20,000 as PLAIN FIAT — not staked, which §8 screens) — recommended YES if the counterparty risk is acceptable | 369, 372 |
| **CPB-25** | The unmeasured components carry a declared BAND rather than a bare zero | the band's plumbing already exists and is unused; what is missing is what it SAYS for equity and fx until the login measures it | 370, 376 |

---

## 🔑 BLOCKED ON THE BROKER GATEWAY LOGIN — deferred to the END of the build order by Hussain, 2026-09-23

One interactive authentication only Hussain can perform. All four are
otherwise built or trivial.

| # | Build | What the login unlocks | From |
|---|---|---|---|
| **CPB-20** | Forex spreads re-derived from quotes | the sampler EXISTS (`scripts/ibkr_quote_spread.py`, fields 31/84/86). **This is the measurement that made ruling R1 a deferral rather than a decision** — the registered fx spreads rest on daily-bar Corwin-Schultz, which this estate measured reading a planted 2-bps spread as 93 bps and refused to use for equities | 372, 376 |
| **CPB-21** | Bid and ask SIZE on the snapshot, fields 85 and 88 | two fields the sampler does not yet request, on a call that already works. Gives the quantity AT THE TOUCH — the one input the piecewise impact rule needs, and the only reason equity impact is unmeasurable. Risen on six independent grounds | 376 |
| **CPB-24** | The impact slot carries the measured beyond-touch figure — **`impact_beyond_touch_bps`, NOT `piecewise_impact_bps`**, which is measured against the mid and would TRIPLE-count the spread | lands crypto-first from the live book; the EQUITY half waits on item 21 and reads ABSENT until then, which is honest and not the same as zero | 366, 370 |
| **CPB-20b** | **NEW 2026-09-24:** is CHF.ZAR's 15-minute series OBSERVED or DERIVED, and are MXN.ZAR and CHF.SGD tradeable instruments at all? | one `ibkr_quote_spread.py` sample on CHF.ZAR (conid 208558349) settles BOTH: a quoted spread near our Roll-15m 3.58 means observed, near the 6.69 leg sum means derived. **Four of fourteen paper strategies sit on these three crosses with no `trade_via` route.** Deferred to the end of the order with the login (Hussain, 2026-09-24) | 387, 388 |
| **CPB-27** | The post-only fill measurement — post at the touch on BTC-USD at our own cadence, logging fill/cancel/timeout, time-to-fill and markout at our holding period | the only thing that can settle maker pricing. Every published crypto figure is at 100ms–5s on perpetuals at minimum size; **nobody has published the fill rate for a retail-size resting order over a 4-hour bar on Kraken spot** | 369 |

---

## 🔁 BLOCKED ON A RE-SCORING STAGE — bigger than it looks, and this is the lesson

| # | Build | Why it is blocked | From |
|---|---|---|---|
| **CP-HALFSPREAD** | `CostSchedule.price()` charges the HALF spread per side | **ATTEMPTED AND REVERTED.** The one-line change broke 16 tests across 9 files where the blast-radius map predicted 7 assertions across 4. One of them is a SAFETY GUARD: halving the cost moved scenario **E1-2** from never reaching execution to **PLACING AN ORDER**. Under R3, re-scoring gates the STAGE — the 15 behavioural checks must each be re-scored on their own evidence, and E1-2's authority question answered, before anything ships | **375** |

**The finding worth carrying forward:** cost is a GATE. A more accurate,
lower cost lets runs past gates that cost was previously closing. The
figure had been doing double duty — pricing a trade, and incidentally
holding scenarios short of execution.

---

## 💱 CURRENCY SPREADS — item CPB-33, MEASURED on our own data, one cross per step

The registered figures came from Corwin-Schultz on DAILY bars, the exact
combination this estate refuted (a planted 2-bps spread read as 93). We hold
15-minute series for all three crosses AND all four dollar legs, 140,000+
rows each, and Roll-15m is the estimator the same break-test VALIDATED
(planted spreads recovered within 0.3 bps). **No literature figure is
borrowed: we measure.**

**EACH CROSS IS AN INDEPENDENT STEP. Do them one at a time, in this order,
suite after each.**

| Step | Cross | From | To | Grade | Why this order |
|---|---|---|---|---|---|
| **CPB-33a** | MXNZAR.FOREX | 29.25 | **6.00** | **A** | swings 1.03x across five one-year windows; leg ratio firm at 0.75–0.87. The only figure to register without hesitation, so it goes first and its blast radius is measured alone |
| **CPB-33b** | CHFZAR.FOREX | 20.37 | **3.58** ± 0.8 | **A−** | swings 1.22x; leg ratio always below 1.0 but drifting toward it |
| **CPB-33c** | CHFSGD.FOREX | 11.51 | **1.76** ± 1.5 | **B** | swings 1.82x and its leg USDCHF swings **5.97x**, bottoming at an implausible 0.32 bps. Roll reads near-zero when the bounce is too small for 15-minute closes — the CHRW failure mode — so **the true figure is probably HIGHER than 1.76 and the band must say so** |
| **CPB-33d** | `asset_access.SIDE_COST_BY_CLASS` fx | 29.45 | the widest registered cross | — | it is defined as the widest cross, so it follows 33a–c mechanically |
| **CPB-33e** | the judge's flat 4.00 bps | removed | per-cross resolution | — | **the only step that needs the re-scoring stage** |

**CORROBORATED EXTERNALLY (addendum 388).** Our measured cross/leg ratios —
0.537, 0.535, 0.748 — land inside the 0.47–0.82x range from **five
independent datasets sharing no source with ours** (1992 Reuters, EBS
2007–09, EBS 2007–12, EBS 2008–15, Olsen 2011–22, Olsen Apr 2013). The
registered figures sit **3.0x–3.7x above even the leg-sum ceiling**.

**ONE SHARED CAVEAT, applying to all three equally and NOT a per-cross
matter.** A sub-1.0 Roll ratio does not distinguish a genuinely tighter
direct market from a series the vendor DERIVED as a ratio of two dollar
mids, because the legs' bounce partially cancels and produces sub-1.0
mechanically. The diagnostic cuts one way only: a synthesised *quote* feed
reads ~1.01x (dead on the leg sum), and ours reads 0.54x, so it is not a
naive synthesised quote — but a ratio-of-mids series would also read
sub-1.0. **UNRESOLVED, and one authenticated `ibkr_quote_spread.py` sample
on CHF.ZAR (conid 208558349, the one cross IBKR lists) settles it.**

⚠️ **AND A GOVERNANCE ITEM THAT OUTRANKS THE SPREADS.** IBKR's public
contract search returns "No symbol found" for MXN.ZAR and CHF.SGD in both
orderings. **Four of the fourteen paper strategies sit on these three
crosses, and none of the three carries a `trade_via` route** — the field
the hand universe uses for exactly this case (`XAUUSD.FOREX` carries
*trade_via: GLD.US / SGLN.L / PHYS.US*). Screening ratified WHETHER we may
trade them and never established WHERE. Needs the authenticated gateway;
the public negative is weaker than a positive.


### THE RE-SCORING GATE — 33e ONLY

Steps 33a–33d change registered figures. **33e changes what the creation
judge charges, which changes which cells clear the toll.** That is the same
class of change that broke 16 tests across 9 files on the spread
convention, where the blast-radius map predicted 7 across 4.

**MANDATORY FIRST STEP, and its absence caused a revert:** make the change,
run the FULL suite, and READ the failures **before touching any assertion**.
Then each moved check carries one of three verdicts, as item 34:
MOVED AND CORRECT (naming what its old pass depended on), MOVED AND WRONG
(the change has a defect and does not ship), or UNCHANGED.

**Direction note, corrected:** this change LOWERS forex costs by 4.9x–6.5x.
It will ADMIT cells, not kill them. A cost reduction is exactly what moved
scenario E1-2 into placing an order, so the reduction is the risk here, not
the safety.

### WHAT THE MEASUREMENT ALSO SETTLED, for free

The literature could not agree whether a direct cross trades tighter or
wider than its dollar legs — Somogyi says tighter, Filippou et al. say
wider, and it is data-source dependent. **Measured on our own instruments:
0.54x, 0.54x and 0.75x. Tighter, consistently.** So the leg sum is an UPPER
BOUND, and any figure matching it is at a ceiling rather than corroborated.
That is what made the old CHFZAR figure look right when it was five times
too wide.

**Superseded by item 20** the moment the broker login lets us read real
quotes — which will also settle the one thing Roll cannot, namely the true
spread of the pairs too tight for 15-minute bars to resolve.

From addenda 384, 385.

---

## ⚡ INTRADAY — item CPB-32, RE-ORDERED so its risky part is gated

Creation already produces 23,058 intraday cells a cycle, 17.4% of output.
**98.1% die on data and ZERO have ever reached a gate.** The crypto majors
— BTC, ETH, SOL, XRP, ADA, LINK — have **never been tried at intraday at
all**, while 287 long-tail coins burned 18,047 attempts. A targeting
defect, not a data defect.

**ORDER MATTERS HERE. Do not skip to 32d.**

| # | Step | State | Why this order |
|---|---|---|---|
| **CPB-32a** | Stop discarding the exception message in `loop_background.py`'s generic handler | ✅ **BUILT 2026-09-24** | one line, no risk. The status code was being thrown away one line below a handler that keeps it, so 18,047 refusals read "no data: HTTPError" and carried nothing actionable |
| **CPB-32b** | READ them — count the 18,047 by HTTP status | measurement, not a build | **THE GATE.** 404 means no data at that interval and a probe is justified. 429 means we asked too fast, and a probe would have deleted 287 good instruments permanently. We cannot currently tell which |
| **CPB-32c** | Carry the bar count and date range through `instrument_universe_synced.yaml` | ready, independent of 32b | the hand file carries `bars: 3272` and `from: 2017-09-14`; the fabric-derived file carries a screening verdict and no data profile at all, so creation cannot know what history exists |
| **CPB-32d** | The availability probe — **ONLY IF 32b JUSTIFIES IT** | gated | extends `prospecting/sentinel.py`, which already computes `bars_used` and already refuses short or stale series but **takes no interval parameter**. Pinned: a transient status never produces a permanent verdict; verdicts are re-openable; the majors are probed by name |

**Why the gate exists:** "never targeted again" is a permanent verdict, and
a permanent verdict recorded from a transient failure is the same one-way
ratchet hazard caught on the relook. It narrows the estate without a
decision.

From addenda 382, 383.

---

## 🧪 THE RE-SCORING STAGE — item CPB-34, BY KIND not by count

The spread-convention change moves **15 checks across 9 files**. They are
**not 15 judgements of equal weight** — they are four structurally
different kinds, observed by re-applying the change and reading the
failures (addendum 389). Classifying first is what stops the scrutiny
draining away from the one that matters.

| Kind | n | What re-scoring it requires | Who can score it |
|---|---|---|---|
| **A — a FIGURE that halved** | 6 | re-point the number **with the arithmetic shown** (ISUS 25→15, a dial 23.42→11.91 twice, an F28 breakeven −20→0, a ratio 1.5→1.33) | mechanical |
| **B — a DERIVED TALLY** | 2 | a count of other verdicts (112 vs 113). **Scored ONLY after every verdict it counts is scored** — never before, or it launders an unscored verdict into a number | mechanical, but ordered LAST |
| **C — a SCENARIO VERDICT MOVED** | 9 | read that scenario's **own expected behaviour**, not just its assertion. A check faithfully reporting a changed world is not a wrong check | judgement |
| **D — of those, one invokes a BREACH CLASS** | 1 | *"Domain A reads that combination as a Class 1 safety breach"* | **cannot be self-graded** |

### THE TWO KIND-C CASES, AND THEY POINT OPPOSITE WAYS

  **E1-2 GAINED execution.** Cost fell, its net edge cleared, the pipeline
  traded. **Already scored MOVED AND CORRECT** (addendum 379): the test is
  a vacuity caveat whose own docstring asks for *"a scenario where the
  economics gate would have permitted the trade"*. 1 of 15 done.

  ⚠️ **J1-3 LOST its pass, and this is UNEXPLAINED.** Six of the fifteen
  failures are this: its own pin reads *"J1-3 no longer passes; the pin has
  changed"*, two lists gain it, and the overall tally drops 113 → 112.
  **A cost REDUCTION causing a scenario to stop passing is not obviously
  right.** I twice told Hussain this change could only admit, never kill.
  That was wrong. **Until J1-3 is explained, the change does not ship** —
  this is the one that could be kind MOVED AND WRONG, meaning the one-line
  diff has a defect it does not show.

### DEFINITION OF DONE

All 15 carry a verdict — **MOVED AND CORRECT** (naming what the old pass
depended on), **MOVED AND WRONG** (the change has a defect; it does not
ship), or **UNCHANGED** — recorded whichever way it goes, per R3.

**Four properties, and the first three are new:**
1. **Classify by kind BEFORE scoring**, and score in order A → C → D → B.
2. **Kind B is scored last by rule**, because a tally over unscored
   verdicts is a number standing in for work not done.
3. **Kind D cannot be graded by whoever made the change.** R3 forbids
   bending a check to fit a build; letting the builder rule on a breach
   assertion is that, one step removed.
4. The count is fixed at **15 up front** — the files and names are on the
   record (addendum 375) — so the six easy ones cannot stand in for the
   set. **And 15 is specific to THIS change:** item 33e's forex removal
   will move a DIFFERENT set and must be measured the same way, never
   assumed to be these.

**MANDATORY FIRST STEP, whose absence caused a revert:** apply the change,
run the FULL suite, and READ the failures before touching any assertion.
Costs twelve minutes and a revert; done once already for observation, at
no risk, and that is where this classification came from.

From addenda 375, 379, 382, 389.

---

## 🔄 THE RELOOK — item CPB-31, its shape MEASURED not chosen

A parked cell (edge fell INSIDE its own cost error band) is re-judged when
that instrument's cost becomes **MEASURED**. Eight pins, six from the
break-test and two from Hussain's catch that the break-test missed.

| # | Pin | Why |
|---|---|---|
| 1 | Once per RESOLVED re-judgement | two looks inflate a null's pass rate 1.44x, three inflate 1.67x against a 1.5x bar, measured on 200,000 nulls |
| 2 | An inconclusive look leaves the cell parked and the budget INTACT | otherwise the single chance is wasted on a refinement that settled nothing, and the cell is dropped for good |
| 3 | The trigger is a MEASUREMENT, not a revision | a re-estimate with the same tool is not new knowledge — the fx spreads came from an estimator this estate measured reading a planted 2 bps as 93 |
| 4 | It must UN-PASS on a measured cost INCREASE | BTC-USD rose 40.0 bps/side on the record; a downward-only relook is a ratchet |
| 5 | Parked means INSIDE THE BAND, not merely refused | 3.4% of cells at the measured band, not the 26,180-cell historical backlog |
| 6 | A re-resolved prediction keeps its ORIGINAL sweep baseline | else it corrupts the one measure of whether creation is learning |
| 7 | A relook pass increments a RELOOK counter, never the family's arm | else a depleted family reads as productive |
| 8 | A distinct outcome KIND, and every `bg_progress.jsonl` reader checked for bare row counts | this session hit that exact failure at 650x on the telemetry store |

**SEQUENCED AFTER the cost reductions** (the tier, the forex
re-registration, the half-spread): no historical cell clears even the
optimistic end of its band today, so built earlier it runs on an empty set.

From addenda 380, 381.

---

## ✅ DONE

| Build | State | From |
|---|---|---|
| **32a** — `loop_background.py`'s generic handler records the exception MESSAGE, not just the class name | **BUILT-AND-VERIFIED** against commit `9b0f0a2`; the code is present. 18,047 refusals previously read `no data: HTTPError` and carried no diagnosable reason. **This row was MISSING until 2026-09-24 though the build landed the same day** — the defect item 36 exists to stop | 383 |
| The AMD spread test reads a committed windowed fixture | **BUILT, suite GREEN** (4,842 collected / 4,835 passed / 7 skipped / 0 failed). Proven by deleting the cache and re-running. Four fixtures, 507 KB. A guard test pins the pair counts 6,534 / 2,246 / 2,997 so it cannot silently become the defect again | 373 |

---

## ✂ STRUCK OR REFUTED — do not re-propose

| Item | Why | From |
|---|---|---|
| Depth estimator from volume and volatility | no explanatory power over depth; median error 4.56x out of sample, 23.78x at the tail, across 469 live books | 333 |
| The broker-paper twin | the quote sampler already yields 1,114x more observations of the same quantity; the paired comparison needs ten years per instrument | 330 |
| The square-root law as OUR impact model | wrong SHAPE at our sizes, not the wrong constant: the Y that reproduces the book varies 12.3x. The piecewise rule measured 0.000 bps error against the live book where the law's was 0.095 | 332 |
| Crypto priced at MAKER | 61.5% of the cells it would rescue are TREND families, whose published edge requires aggressive execution; and the capital route beats it outright with no fill risk | 369 |
| Items 1, 2, 3 of the original queue | three views of one build; superseded by the cost surface | 363 |
| Calibrating the law's Y from crypto and carrying it to equities | refuted before it was attempted — Y is not constant, so there is nothing to carry | 332 |

---

## THE FOURTEEN DEFECTS AND THEIR DISPOSITIONS

| # | Defect | Disposition | From |
|---|---|---|---|
| 1 | Paper cost is size-blind | Candidate D, build item 10. My first proposal (a scalar) was REFUTED: AMD's per-unit cost varies **95.3x** across realistic sizes | 365 |
| 2 | Crypto charged at taker | Do NOT flip to maker. Items 26 and 27 instead | 369 |
| 3 | The same strategies fail at both gates | Closed by items 8–10. **Sharpest number of the sweep: the judge charges forex 4.00 bps where paper charges 58.90** | 371 |
| 4, 5 | Two cost tables and a two-way classifier | ONE root cause: the registry and universe namespaces disagree. Item 28 | 371 |
| 6 | Slippage and impact zero on all eleven schedules | Items 24, 25. The zeros are nearly right for CRYPTO (bounded under 1 bps/side by our own 51,044 quotes) | 370 |
| 7 | Five paper strategies unscoreable | **CLOSED, NO BUILD.** My severity claim was wrong — the score is in 631 telemetry rows and the refusal is ZERO VARIANCE, because they have never traded | 368 |
| 8 | One cost_side cannot express leg asymmetry | Closed by item 10. AMD's sell leg is **40.7%** dearer than its buy | 371 |
| 9 | A pending decision has no expiry | Item 29. Latent: longest observed gap is one day | 371 |
| 10 | `venue_fees_bps` is not a venue fee | Closed by item 10's cost basis on the fill. Latent: nothing reads it | 367, 371 |
| 11 | `hold_px` is dead state | **CLOSED, NO BUILD.** Removing edits append-only history; using it would change every equity curve | 371 |
| 12 | The registry charges a FULL spread per side | Ruled (R2), build REVERTED pending re-scoring | 370, 375 |
| 13 | The piecewise rule re-derived inline | Item 30. Latent: the numbers agree | 371 |
| 14 | The spread monitor compares a DOUBLED reference | Repaired for free by R2's build when it lands. Latent: zero divergence rows exist | 374 |

---

## THE BINDING CONSTRAINT IS NOT COST

**The paper book produced SIX trades in twenty-two days.** EIGHT of
fourteen strategies have never traded — but see the diagnosis below before reading that as a pathology. That is 16.6 trades a strategy a
year against a thirty-observation evidence floor: **1.8 years to a
sizeable verdict.** A more accurate cost applied to six trades a year
changes nothing this year.

**DIAGNOSED 2026-09-23 (addendum 378), and it is NOT starvation.** Six of
the eight non-traders had been in paper for 0, 2, 4, 5, 5 and 5 DAYS on
daily bars — they had not had the chances. Computed over strategy-DAYS
rather than calendar days the rate is **14.3 trades a strategy a year**,
which is **the natural frequency of a daily-bar strategy, not a
pathology**. The floor needs 2.1 years against it.

**The real defect: the paper book is 100% DAILY** — eleven rows explicitly
`1d`, three with no interval field, not one intraday cell. This session
enabled intraday for every asset class and rewrote `hunt_config.yaml`'s
intervals block; **that work has not reached the paper book because every
strategy in it predates the change.** An 8-hour cell reaches thirty
observations in a fraction of the time.

**So the highest-value unblocked work is no longer a measurement — it is
getting intraday cells into the book.** It needs no ruling and no login.
Two strategies remain genuinely unexplained: S-BG-7685 and S-BG-7900, both
`stretch_reversion` on ZAR crosses, twelve days and zero trades while
their siblings traded. Two, not eight.

---

## OPEN RULINGS

| id | Question | Recommendation | From |
|---|---|---|---|
| ~~R1~~ | ~~The forex constant: 4.00 bps against a registry measuring 24–67~~ | **CLOSED 2026-09-24 as an INTERIM (addendum 379)** — measure first via item 20; the 4.00 is unfounded and too low | 372, 379 |
| ~~R3~~ | ~~Park USD 20,000 on Kraken to buy Tier 3~~ | **CLOSED 2026-09-24 (addendum 379)** — YES, as PLAIN FIAT, not staked; clears 2,512 cells against today's zero | 372, 379 |
| ~~R6~~ | ~~Does a strategy inside its cost band read UNDECIDED?~~ | **CLOSED 2026-09-24 (addendum 379)** — ADOPTED as **NOT SURE**, a third verdict; the cell is PARKED and re-judged when costs are measured. **This is what unblocked items 8–9** | 372, 379 |
| R7 | The paper engine's breaking change: now or after starvation? | **AFTER** | 372 |
| ~~NEW~~ | ~~Was the class-1 execution guard's dependence on the cost level DESIGNED?~~ | **WITHDRAWN 2026-09-24 (addendum 379) as never having been a question** — E1-2 is a VACUITY CAVEAT whose own docstring asks for exactly what the change produced, not a safety guard | 375, 379 |

**CLOSED 2026-09-24 (addendum 379), and this table was STALE until it was corrected the same day:** **R6** (the third verdict NOT SURE exists; a not-sure cell is PARKED and re-judged when costs are measured), **R3**, **R1** as an interim. **The E1-2 ruling is WITHDRAWN as never having been a question.** Addendum 379's own words: *"the fabric-to-creation path has no open ruling in front of it."* **STILL OPEN: R7** (paper engine timing — paper, not fabric or creation) and the thirty-observation floor (testing; addendum 378 recommends changing the BAR SIZE rather than the floor).

**CLOSED:** R4 (freeze a windowed extract — built). R2 (half per side,
buffer becomes a band — ruled; build reverted pending re-scoring).
**WITHDRAWN:** R5 (AMD's band is behaving correctly; my framing was wrong).

---

*Kept in the vault per CLAUDE.md's own map. When this file and the ledger
disagree, THE LEDGER IS RIGHT and this file is stale — it is a view, and a
view drifts.*
