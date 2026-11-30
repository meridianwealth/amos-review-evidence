---
section: 28
title: "Infrastructure And Deployment"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §28 — Infrastructure And Deployment

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
28. INFRASTRUCTURE AND DEPLOYMENT
Stages 0-1 use a modular monolith: typed Python packages, relational or durable embedded database, object storage for immutable artefacts, containerised reproducible environment, CI, and a queue only where evidence proves need.
Stage 2+ may separate security, authority, reconciliation, data ingestion or high-load services only where authority isolation, scaling or failure containment justifies the operational burden. There is no mandatory microservice decomposition.
Environments: LOCAL, DEVELOPMENT, TEST, REPLAY, SHADOW, PAPER, MICRO_LIVE, CONTROLLED and RECOVERY.
[AMENDED v1.1] Stage-to-environment and stage-to-authority ceilings. Each cell is a maximum, not a typical value.
Stage | Environments permitted | Max action level | Max authority
0 | LOCAL, DEVELOPMENT, TEST, REPLAY | Research | A1
1 | plus SHADOW, PAPER | Paper/Shadow | A2
2 | plus MICRO_LIVE, CONTROLLED | Controlled | A3
3 | unchanged | Scaled | A4
4 | unchanged | Scaled | A5 (deferred)
RECOVERY | RECOVERY | Observe | A0
RECOVERY operates at A0 and action level Observe irrespective of the stage from which recovery was entered.
[AMENDED v1.3] D6. RECOVERY is an environment reachable from every stage, not a stage in its own right. The row above states the ceiling that applies while in it, not a stage that must be entered.
[AMENDED v1.3] D5. Authority is capped by ENVIRONMENT as well as by stage. The effective ceiling is the lower of the two. Changing environment lowers held authority to the new ceiling; authority is never stranded above the ceiling of the environment it sits in.
Environment | Maximum authority
LOCAL, DEVELOPMENT, TEST, REPLAY | A1
SHADOW, PAPER | A2
MICRO_LIVE | A3
CONTROLLED | A4
RECOVERY | A0
Rationale: authority class governs what the system may do without human approval. Without D5 the system could hold A3 in the PAPER environment by a legal transition sequence, so that only environment routing stood between supervised autonomous execution and live execution. The authority envelope must fail closed independently of routing. Exhaustive re-enumeration with D5 and D6 applied returns 12,022 reachable states and zero invariant violations, with all nine previously closed properties still closed.
Configuration is executable behaviour: versioned, reviewed, hashed, approved, monitored and reversible.
Backups are unqualified until restore tests pass.
Recovery returns to safe mode and never automatically restores any authority class or action level above A0. [AMENDED v1.1]
[AMENDED v1.7] (ruled by Hussain 2026-10-28, MILESTONE_LEDGER.md addendum 932; grounds and evidence in 03-decisions/DRAFT-ARCH06-Amendment-S28-integration-and-release-flow.md)
[AMENDED v1.7] Integration and release flow.

28.A  THREE LINES. The code of this system lives on three named lines, each with one writer and one way of moving.
      (i)   The WORKING LINE: the branch engineering commits to. It may be red. Every build lands here first.
      (ii)  The LIVE-READY LINE: a reference that moves only by a tested fast-forward to one commit of the
            working line whose PROMOTION GATE passed on that exact commit. It is never edited, merged into,
            rewound or re-pointed. Each movement is recorded by an immutable annotated tag naming the commit and
            the gate record's digest, and by one row on a locked promotion chain. The live-ready line is the
            only source a release export may be built from.
      (iii) The CURRENT RELEASE: the frozen export the standing loops run, adopted from the live-ready line under
            the adoption authority already ruled (F109). Nothing in this amendment changes who adopts.

28.B  THE PROMOTION GATE. A commit is promoted only when, on that commit's own bytes: the sealed suite passes in
      both lanes (the hermetic lane on the commit's fixtures; the live lane read-only on the live stores); every
      changed module's simulation gate passes; and the decision replay against the current release has been
      recorded. A failing node carried from the previous promotion is carried BY NAME with its fault id, and the
      set of carried nodes may only shrink. A promotion of a commit that is not a descendant of the live-ready
      line, or whose gate record is for other bytes, is refused.

28.C  WHO PROMOTES. Promotion is delegated to engineering as a bounded A3 act: it is taken only through the one
      promotion tool, only on a PASS record, and is monitored nightly by a reader that compares the live-ready
      reference, the tags and the chain and names any disagreement. It is revocable by ruling. Adoption remains
      reserved to the named human authority (§12 "live-mode approval"; F109).

28.D  THE SESSION-START DUTY. Before a session is handed new work, the state of the lines is read and recorded on
      the hand: a working head with a passing gate that is not promoted is promoted first; the newest failed
      promotion is attributed by changed module first, and the cluster owning that module owns the failure; a
      promoted commit with no release raises the export and the adoption ask in the same hand. Only then is new
      work handed.

28.E  CADENCE. A promotion is attempted at least once a day, by the nightly on the committed working head and on
      demand at a build's close. Adoption keeps the ruled cadence: weekly, plus urgent fixes, where an urgent fix
      is one more commit landed on the working line, promoted and adopted by the same acts.

28.F  ONE SESSION, ONE TREE. Each engineering agent works in its own checkout: a plain git worktree sharing the
      one repository, with no link of any kind from it onto the live stores. The one resolver of "where is the
      live tree" answers the main working tree when asked from a worktree, so the control records (the claims,
      the assignment board, the release and promotion chains) are one copy for every agent. The suite in a
      worktree runs its hermetic lane; the live lane runs only through the sealed suite's own export.
      (i)   BINDING. A session's identity is its declared name AND the tree it was handed on. The hand records
            the tree; a session changes tree only by a recorded rebind.
      (ii)  REFUSED, by the commit route and the claim route: a landing or a claim from any tree other than the
            session's own; from a tree bound to another session; by a session with no hand; from a worktree of
            another repository; from the shared tree after the migration below; and a landing that conflicts
            textually with the working head, which is refused and names the peer. File and function claims are
            taken before a build and released after it, because two agents editing different functions of one
            file conflict in meaning and not in text.
      (iii) DETECTED, not prevented, while one account runs everything: a commit outside the route, an agent
            declaring another's name from that agent's own tree, a git act run against another agent's tree, and
            a bound tree removed by hand. Each is named by the nightly against the board.
            *(Amended 2026-11-11, ledger addendum 1147, CL-656: an act while another live session runs under the
            same name is REFUSED by the commit, claim and close routes; a declared other name stays DETECTED.)*
      (iv)  REMOVAL. A worktree is removed only through the estate's one tool, never by the plain git command,
            which deletes through any link it finds. The standing rule of 2026-10-12 is extended by that line.
      (v)   MIGRATION. Sessions handed before this amendment finish in the shared tree, each by name; after the
            last of them closes, the shared tree is the integration checkout and takes no engineering commit.
      These rules apply to every agent regardless of its vendor or model; an agent that cannot use the estate's
      message channel hands off by writing its report file for the assistant to record.
      *(Corrected 2026-10-28 before any ruling: the first draft of this clause reached the live stores through
      the release's junction set. `research/R-GIT-4-WORKTREE-SESSION-BINDING.md` E1 and E6 measured that a
      junctioned worktree rewrites the live tree's tracked files on a checkout and deletes the store behind a
      junction on removal; the clause now says no link.)*

28.G  PREVENTION WAITS ON A SECOND IDENTITY. While one account runs everything, promotion and adoption are
      DETECTED by the nightly readers, not prevented. A refusing integration repository (a push hook on the
      live-ready reference) is the prevented form and is BLOCKED (§51.6) on the second account already deferred
      under F109; this is disclosed wherever the architecture would otherwise read as complete.
```
