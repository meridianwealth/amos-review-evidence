---
section: 24
title: "Control And Feedback"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §24 — Control And Feedback

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
24. CONTROL AND FEEDBACK
Control records reference state, current state, error, disturbance, policy, action, outcome and feedback. Control is slower than noise and faster than material risk. Not every deviation requires correction.
Rate limits, bounds, drawdown limits, expected-shortfall limits, concentration, liquidity, kill switches and automatic reversion are explicit.
[AMENDED v1.6] Expected market impact is added to cost BEFORE the net-edge test, not discovered at the fill. An order that clears the edge threshold on quoted price and fails it once impact is applied should never have been sent, and an impact discovered after execution is an explanation rather than a control. Order size is additionally bounded by recorded available depth: sizing from capital alone ignores whether the market can absorb the position.
Reaction triggers are pre-declared in the Predict-React-Learn Contract.
Regime change reduces stale-model authority, shortens evidence expiry, activates challengers and prevents scaling; it does not create blanket shutdown.
Control policies are versioned, simulated, shadow-tested, monitored and retirable.
```
