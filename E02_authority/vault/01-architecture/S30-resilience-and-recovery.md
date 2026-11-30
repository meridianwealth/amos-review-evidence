---
section: 30
title: "Resilience And Recovery"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §30 — Resilience And Recovery

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
30. RESILIENCE AND RECOVERY
Failure modes include data loss or staleness, provider outage, duplicate event, partial execution, reconciliation mismatch, policy conflict, security incident, database corruption, operator error, model failure, regime shift and governance unavailability.
Controls: fail closed for non-compensable constraints; reduced exposure or degraded mode for bounded uncertainty.
Checkpointing, bounded retry, idempotency, compensation and rollback where possible.
[AMENDED v1.6] Restart discipline. An execution token does not survive a restart: a token is single use and short lived, and surviving a restart makes it neither. An order in flight at restart is marked UNKNOWN and reconciled before any further order is sent - assuming it unfilled and resending is how one order becomes two, and assuming it filled leaves a position that may not exist. A decision interrupted part-way through the pipeline is ABANDONED and recorded as abandoned, never resumed: a decision half-made under one state and completed under another was made under neither.
Degradation discipline. Components are classified as load-bearing or non-blocking, and the classification is explicit rather than emergent. A decision may not proceed without the governance core (no authority resolution, and revocation is precisely what would not have reached the system), the canonical registry (no cost and no eligibility, both of which raise rather than default), execution permission, or the evidence ledger. The last is the one most often argued about because trading appears possible without it: a decision that cannot be recorded cannot be assessed for any breach afterwards, so every other control silently ceases to apply to it. Absence of a non-blocking component - knowledge and assurance, opportunity laboratory, learning and evolution, programme management - degrades operation and is recorded as degraded, but does not halt trading. Halting for a component that does not bear on the decision is over-conservatism, costs opportunity while appearing prudent, and is a registered risk in its own right.
Independent verification and reconciliation.
Backup, restore, restart and provider-failover tests.
Emergency stop, safe mode and post-incident requalification.
Every incident creates prediction comparison, root-cause, retained safeguard and effectiveness test.
```
