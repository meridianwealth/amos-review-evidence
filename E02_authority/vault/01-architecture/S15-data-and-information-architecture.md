---
section: 15
title: "Data And Information Architecture"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §15 — Data And Information Architecture

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
15. DATA AND INFORMATION ARCHITECTURE
Canonical flow: Observation -> Raw Event -> Qualified Data -> Information -> Evidence -> Knowledge/Belief -> Forecast/Opportunity -> Decision -> Execution -> Outcome -> Learning.
Every material object carries stable ID, type, version, event time, available time, recorded time, owner, source, provenance, confidence, uncertainty, policy version, status and hash.
Raw observations are immutable; derived objects are versioned.
The Data Health Gateway assigns HEALTHY, DEGRADED or UNUSABLE and routes primary, fallback or last-known-good data.
[AMENDED v1.6] Universe viability. Each strategy declares the minimum tradeable universe it requires. Where eligibility lapses, delistings or screen failures reduce the eligible universe below that minimum, a viability event is raised and exposure is not increased. A cross-sectional strategy ranking five names is not the strategy that was validated on fifty: continuing under the same rules on a smaller universe is a different strategy that has never been tested, and it will appear identical in every report. The failure mode is concentrating into what remains rather than recognising that the strategy no longer applies.
Critical checks: schema, missing fields, staleness, completeness, outliers, cross-source disagreement, source integrity and cost-source consistency.
Degraded data reduces exposure, widens uncertainty and raises corroboration requirements; it does not automatically convert unknown into negative evidence.
Data minimisation, retention classes, access controls and licensing constraints are mandatory.
```
