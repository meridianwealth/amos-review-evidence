---
section: 12
title: "Governance And Authority"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §12 — Governance And Authority

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
12. GOVERNANCE AND AUTHORITY
Reserved human authority covers mission ratification, constitutional amendment, Sharia interpretation, capital policy, legal acceptance, live-mode approval, emergency override and material exceptions. Delegated authority is explicit, bounded, monitored, expiring and revocable.
[AMENDED v1.1] Delegated authority expires to A0. No authority class is restored by expiry, renewal, recovery, restart or reconfiguration. Restoration requires explicit re-grant through the gate that originally conferred the class.
Class | Permitted authority
A0 Observe | Read and monitor only.
A1 Recommend | Produce analysis and recommendations.
A2 Assisted Decision | Prepare a decision requiring authorised human approval.
A3 Conditional Execution | Execute pre-approved actions inside an authority envelope.
A4 Supervised Adaptive Operation | Adapt parameters and actions within bounded, monitored rules.
A5 Domain Autonomy | Deferred; requires separate Stage-4 approval and cannot include constitutional or Sharia sovereignty.

Authority Envelope fields: actor, scope, environment, instruments, opportunity classes, action level, capital and risk limits, expected-shortfall limit, concentration, evidence state, Sharia state, monitoring, expiry, escalation and revocation.
Governance is designed to enable fast bounded action. Routine actions inside approved envelopes proceed without repeated senior approval. Escalation is reserved for envelope breach, new instrument, new Sharia issue, new risk class, capital increase, material regime change, irreversible action or exception request.
```
