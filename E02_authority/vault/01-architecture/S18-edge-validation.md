---
section: 18
title: "Edge Validation"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §18 — Edge Validation

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
18. EDGE VALIDATION
A passing backtest is not a validated edge. Validation requires point-in-time correctness, leakage control, simple and no-action benchmarks, realistic costs, repeatability, regime analysis, execution, capacity, risk, Sharia admissibility and reproducibility.
Specify theory, mechanism and competing hypotheses.
Pre-register outcome, horizon, data, costs, benchmark and failure criteria.
[AMENDED v1.1] Pre-registration additionally requires four mandatory fields: effective_n_planned (expected effective observations, with deflation basis and estimate); detection_power (computed power at the registered effect size and threshold); k_eff_at_registration (cumulative effective hypothesis count, monotonic across the programme, never reset between sessions, projects or analysts); and deflated_threshold (the significance threshold after multiple-testing deflation for k_eff). A hypothesis is not registered until all four are populated. Where detection_power is below 0.80 the hypothesis may be registered only as exploratory: its result carries no confirmatory weight, cannot promote an edge through section 19, and cannot be reclassified as confirmatory after the result is observed. A low-power negative result is not evidence of absence and shall not be recorded as one. Effective observation count is n/(1+(n-1)*rho-bar), which converges to 1/rho-bar; universe expansion does not relax a correlation constraint.
Run historical, out-of-sample, walk-forward, replay, paper, stress and adversarial tests as proportionate.
Assess selection bias, multiple testing, parameter sensitivity and regime dependence.
Validate execution cost, liquidity, capacity, concentration and tail loss.
Create an immutable evidence package and independent challenge.
Promote only through authorised lifecycle decision; monitor decay and retire when evidence fails.
```
