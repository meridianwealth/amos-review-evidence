---
section: 26
title: "Security And Access Control"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §26 — Security And Access Control

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
26. SECURITY AND ACCESS CONTROL
The Security Control Plane is a new hybrid component required because no source architecture supplied an adequate integrated implementation.
Identity-based access and least privilege.
Environment and credential separation.
Managed secrets, rotation and secret scanning.
No secret-prefix or sensitive-value logging.
Network egress control and provider allowlists.
Signed releases and dependency locking.
Vulnerability, dependency and configuration scanning.
Tamper-evident audit and encrypted backups.
Independent emergency stop, safe mode and incident response.
AI and model providers isolated from live execution credentials.
```
