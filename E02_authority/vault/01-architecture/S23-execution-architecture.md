---
section: 23
title: "Execution Architecture"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §23 — Execution Architecture

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
23. EXECUTION ARCHITECTURE
Execution sequence: authorised decision -> execution intent -> preflight -> scoped permission -> plan/tasks -> reservation -> adapter request -> acknowledgement -> observed result -> independent verification -> reconciliation -> closure, compensation or recovery.
The remediated ARCH-05 RuntimePipeline is the initial replay and paper kernel.
Commands carry identity, authority, idempotency key, expiry, expected state, limits and correlation/causation IDs.
Retries are bounded and operation-specific. Exactly-once delivery is not assumed.
Actor-reported success is a claim until verified.
Material execution closes only after verification, reconciliation, outcome record and Predict-React-Learn linkage.
Micro-live and controlled modes require separate capital, legal, Sharia, security and recovery gates.
```
