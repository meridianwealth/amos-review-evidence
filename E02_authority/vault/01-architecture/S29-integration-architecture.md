---
section: 29
title: "Integration Architecture"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §29 — Integration Architecture

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
29. INTEGRATION ARCHITECTURE
Interfaces are versioned commands, queries and events. Internal calls may remain in-process while obeying the same contracts. Adapters isolate providers and domain-specific details.
One canonical object envelope and identifier namespace.
One active cost source, Sharia eligibility source, authority model and execution state model.
[AMENDED v1.6] Verified fast paths. A check may be verified once and its result reused only where the thing it checks changes on a SCHEDULE. A check of something that changes every time the system acts is re-evaluated on every decision, without exception.
Cacheable, with validity: Sharia eligibility 120 days; ethical and sanctions status 30 days; instrument identity, venue route and contract approval 365 days; universe membership 30 days.
Never cacheable, and the attempt shall raise rather than warn: available quantity, eligible cash, current exposure, risk-limit headroom, data freshness, kill-switch state, authority envelope, possession state. Each of these changes at the moment the system acts, and no efficiency argument overrides the rule.
Three conditions govern any fast path. The routing decision derives only from information already captured, so that a replay reproduces which route was taken. Taking the fast path is recorded. And a random sample of fast-path-eligible decisions is executed BOTH ways and compared: on any divergence the fast path is disabled for that check until reviewed. The sampling is seeded so replay is unaffected. Without the third condition a shortcut is an assumption rather than an optimisation.
The universe funnel serves the same purpose - expensive checks on small sets, cheap checks on large ones - but narrowing is not itself a shortcut. An asset reaching the live ring fence receives every live check on every decision however many layers it passed. Passing the funnel earns cheaper standing checks; it never earns fewer live ones.
[AMENDED v1.1] The one active cost source is the canonical cost registry owned by COMP-002. Resolution is bitemporal: every lookup supplies an as-of timestamp and resolves against the schedule version whose effective window contains it and whose recorded_at precedes the decision. Absence of a covering version raises; no default, nearest-neighbour or most-recent fallback is permitted. No component may hold a cost constant; literal cost values in code, configuration, fixtures or tests are non-conformant. Cost is returned as a distribution, not a scalar. Components that do not apply under the long-only, spot-only, no-leverage, no-shorting mandate (borrow cost, financing cost) are absent from the schema, not zero-valued. The purification component remains unpopulated pending a Sharia Authority ruling; until then every net-edge figure carries the stated exclusion "purification cost not modelled".
Contract tests for every boundary.
Interface-specific idempotency, timeout, retry, ordering and reconciliation policies.
Breaking changes require versioning, impact analysis and migration.
No duplicate source of truth or competing governance authority.
```
