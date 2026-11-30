---
section: 51
title: "Amendment Of This Architecture"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §51 — Amendment Of This Architecture

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
51. AMENDMENT OF THIS ARCHITECTURE
This section governs how any section of this architecture is added to, changed, or retired. It applies to every section, including itself. Section 01 records what was changed; this section governs whether a change is permitted.

51.1 GROUNDS
A section may be amended on one of five grounds, and the ground shall be stated.

(a) SILENT. The architecture specifies no behaviour where behaviour is required. The system cannot be built to a standard that does not exist, and a scenario testing it cannot be registered.
(b) FAULTY. A specification exists and is wrong: it contradicts another clause, cannot be implemented as written, routes to a clause that does not exist, or defines a choice that has only one legal value.
(c) UNREPRODUCIBLE. A figure, threshold or claim has no basis that can be re-derived. A number nobody can reproduce is not a specification.
(d) SUPERSEDED. The clause describes a procedure no longer performed, or a state of the system that is no longer the case.
(e) EXTENSION. A new component, capability or object is added to the system and the architecture must specify it. This is the ordinary growth of the architecture and is not a defect.

DIFFICULTY IS NOT A GROUND. That a clause is hard to satisfy, expensive to satisfy, or currently unsatisfied is not grounds for amending it. Where a criterion cannot be met, that is a finding about the system and shall be recorded as one.

51.2 EVIDENCE
An amendment is raised with evidence recorded at the time, stating in plain terms what is wrong or what is being added, and how it was established. Evidence is one of:
- a clause of this architecture, quoted;
- a measurement of this system, with the method stated;
- a record of what occurred, dated.

External research may be cited to identify a CLASS of fault - a defect known to occur in comparable systems - but never as evidence that this architecture carries it. That this system has the fault must be established from this system. A claim that cannot be checked here is not evidence here.

51.3 WHO RULES
Engineering raises. The named governance authority rules. Engineering may not amend this architecture on its own judgement, whatever the evidence, because a system that can rewrite its own constraints has no constraints.

51.4 CORRECTION AND RESTATEMENT
Where results are known at the time of amendment, the amendment shall state whether it is a correction or a restatement, and why.

A CORRECTION changes what a section says about itself and leaves every threshold, floor, criterion and scope where it was. A RESTATEMENT moves one of those. A restatement made after results are observed is rationalisation irrespective of its merit, and the argument for it will sound reasonable.

The test is: would the same amendment have been made before the results were known? If not, it is a restatement.

51.5 RETIREMENT
A section or clause may be retired where it is unreproducible, superseded, or governs nothing that exists. Retirement is subject to the same grounds, evidence, ruling and correction test as an amendment. Retired text is recorded as retired rather than deleted, so that what was removed and why remains checkable.

51.6 BLOCKED
Where a gap is established but the specification cannot yet be written - because the measurement, the definition or the operating experience it would rest on does not exist - the gap is RECORDED AS BLOCKED, naming what is missing and what would unblock it. A blocked gap is not a silence. It is not left implicit, and its absence is disclosed wherever the architecture would otherwise be read as complete.

51.7 OPEN LISTS
Where a section carries a list the architecture expects to grow - an object model, a component catalogue, an event catalogue - that list is OPEN unless it declares itself closed. An open list may be extended under 51.1(e) without the extension being treated as a defect in what came before.

The absence of an item from an open list is a GAP TO BE RAISED, never a decision already taken. A reader may not infer from absence that the item was considered and excluded. Where an item has been considered and excluded, that exclusion is recorded in the section, and the list is closed to that item specifically.

51.8 SILENCE IS NOT A DEFAULT
Where this architecture is silent, no behaviour is thereby authorised. Silence is a gap to be raised under 51.1(a), not permission for whatever the implementation happens to do. Existing code behaviour in an unspecified area is a description of what is, not a specification of what should be, and shall not be cited as one.

51.9 REVERSAL
An amendment is reversed where the ground it rested on is later established not to hold. An amendment records a judgement, not a permanent state.

51.10 RECORD
Every amendment carries a dated entry recording the ground, the evidence, the ruling, and the correction-or-restatement declaration. The dated entry is the record of whether an amendment is in force; a draft, a note, or a description of a decision is not.
```
