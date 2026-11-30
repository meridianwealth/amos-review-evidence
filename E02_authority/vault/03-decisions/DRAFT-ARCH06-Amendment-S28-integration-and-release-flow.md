---
title: "DRAFT — ARCH-06 Amendment to §28: Integration and Release Flow (the live-ready line)"
status: RULED — Hussain, "yes", 2026-10-28, MILESTONE_LEDGER.md addendum 932 — ARCH-06 v1.7; the text below is appended to S28 as [AMENDED v1.7] (was: DRAFT — UNSIGNED — governs nothing)
raised_by: amos-assistant (engineering), 2026-10-27
grounds: §51.1(a) SILENT and §51.1(e) EXTENSION
evidence: Adaptive_Apex_OneClick_Prod/research/R-GIT-MULTI-AGENT-AND-LIVE-PROMOTION.md §1, §6; research/R-GIT-4-WORKTREE-SESSION-BINDING.md §1, §4 (28.F)
rules: Hussain (§51.3). The dated MILESTONE_LEDGER.md entry is the record; this note is narrative.
tags: [architecture, arch-06, amendment, draft, release, git]
---

# DRAFT — Amendment to §28 Infrastructure And Deployment: Integration and Release Flow

> ~~**This is an unsigned draft.** Under this estate's standing rule an unsigned draft governs nothing, however
> complete it reads. It becomes an amendment only when `MILESTONE_LEDGER.md` carries Hussain's dated ruling on it,
> and §01 records the change. Engineering raised it; it may not rule on it (§51.3).~~
> *(Struck 2026-10-28: RULED by Hussain, "yes", ledger addendum 932. ARCH-06 is v1.7; the proposed text below,
> as corrected the same day, is the [AMENDED v1.7] block of `01-architecture/S28-infrastructure-and-deployment.md`,
> which is the governing copy. This note is the record of the grounds and the evidence.)*

## Grounds and evidence (§51.1, §51.2)

**(a) SILENT.** §28 names the environments and says configuration is *"versioned, reviewed, hashed, approved,
monitored and reversible"*; §39 requires *"reproducible from a clean release manifest"*; §12 reserves *"live-mode
approval"* to human authority. None states how code moves from the line engineering commits to into the environment
the standing loops run, which commit may be the manifest's source, who names it, or what a session owes before it
begins new work. Behaviour is required (code reaches the loops today) and none is specified, so §51.8 applies:
*"Existing code behaviour in an unspecified area is a description of what is, not a specification of what should
be."*

**(e) EXTENSION.** Two objects are added: the LIVE-READY LINE and the PROMOTION act.

**Evidence, recorded at the time (§51.2):** measurements of this system with method stated, and dated records —
research note §1: one integration branch written by nine concurrent sessions in one working tree; zero tags; 40 to
90 commits a day with no tested integration step; two releases (`r20261020-0f2d6e1`, `r20261020-2cda514`) whose
gates FAILED on batches of 60 to 90 commits, 7 or more of 11 failing nodes reading live state, git or the ledger
rather than code; the current release ten days behind the line. External sources are cited in the research note to
identify the CLASS of fault only (§51.2).

**Correction or restatement (§51.4):** an extension. No threshold, floor, criterion or scope moves. The gate's
content is the one ruling 717 already states.

## Proposed text (to be appended to §28 as [AMENDED v1.7] if ruled)

```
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

## What this amendment does NOT do

- It does not change the release export, `verify`, `adopt`, `rollback`, the stamp, the junctions or the adopt
  authority. Those stand as ruled (addenda 717, 783, 786–791, 874).
- It does not move any threshold, scenario or criterion; it does not touch the scheduled task; it places no order.
- It does not move the nine running sessions into worktrees; §28.F applies to sessions started after the ruling.

## Blocked (§51.6)

- §28.G: the prevented form of promotion and adoption, blocked on the second Windows account (F109, addendum 874).
  What would unblock it: the account exists and holds the only write permission on the live-ready reference.

## Reversal

One ruling: the live-ready reference is deleted, `build` exports any commit again, and the session-start duty is
struck from `FIX_DRILL.md` by dated note. The tags and the chain stay as record.
