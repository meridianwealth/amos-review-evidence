---
section: 31
title: "Component Catalogue"
source: ARCH-06 v1.6
tags: [architecture, arch-06]
---

# §31 — Component Catalogue

> Source of truth: ARCH-06 v1.6. This governs. Where Apex code and this
> section disagree, **the code changes.**

```
31. COMPONENT CATALOGUE
Identifier | Component | Source | Purpose
ARCH-06-COMP-001 | Mission and Governance Core | ARCH-03/01/04 | Own mission, milestones, constitutional constraints, Constitutional Capital Ledger, authority envelopes, Sharia eligibility, risk appetite, reserved decisions, and the stage/gate/exposure/authority/environment mapping table as a versioned canonical object. [AMENDED v1.1]
ARCH-06-COMP-002 | Canonical Registry | ARCH-02/04 | Own canonical object identity, versions, owners, states, dependencies, lineage, definitions, policies, parameters, the canonical cost registry, and the effective_sample property. [AMENDED v1.1]
ARCH-06-COMP-003 | Knowledge and Assurance Module | ARCH-01/03 | Own sources, principles, assumptions, evidence, models, challenge, Semantic Decision Laboratory, perspectives and decision records.
ARCH-06-COMP-004 | Data Qualification Module | ARCH-02/04 | Own ingestion, timestamps, Data Health Gateway, source routing, quality, transformation, retention and data eligibility.
ARCH-06-COMP-005 | Opportunity and Edge Laboratory | ARCH-04/05 | Own hypotheses, replay, experiments, simple benchmarks, exploration portfolio, edge evidence, capacity and decay.
ARCH-06-COMP-006 | Decision Kernel | ARCH-05/02/04 | Own forecasts, expected evidence, EMV optimisation, evidence-aware routing, exposure ladder, sizing, constraints and decisions. Consumes cost from COMP-002; does not own the cost definition. [AMENDED v1.1]
ARCH-06-COMP-007 | Execution Permission and Planner | ARCH-02/03 | Own preflight, authority envelope resolution, exposure limit, permission, plan, reservation, expiry, timeout and retry policy. Resolves against the COMP-001 mapping table at preflight and refuses on violation. [AMENDED v1.1]
ARCH-06-COMP-008 | Paper and Replay Runtime | ARCH-05 | Own deterministic replay, simulation, paper execution, common scenario fixtures and reference baseline execution.
ARCH-06-COMP-009 | Provider Adapter and Reconciler | ARCH-05/02 | Own data/broker adapters, execution verification, order/position/balance/risk reconciliation, compensation and provider health.
ARCH-06-COMP-010 | Observability and Evidence Ledger | ARCH-02/05 | Own events, logs, metrics, immutable evidence, qualified reports, missed-opportunity ledger and learning-cycle evidence.
ARCH-06-COMP-011 | Security Control Plane | NEW HYBRID COMPONENT | Own identity, secrets, access, environment separation, release controls, security monitoring, incident response and emergency stop.
[AMENDED v1.4] Under D7, COMP-012 emits adaptive proposals, COMP-002 registers them as canonical objects, and COMP-006 does not consume them for any decision while below A4.
ARCH-06-COMP-012 | Learning and Evolution Manager | ARCH-03/04 | Own Predict-React-Learn closure, outcome decomposition, calibration, drift, regime detection, improvements, retirement, debt and architecture diffs.
ARCH-06-COMP-013 | Programme and Readiness Manager | ARCH-03 | Own dependency map, work packages, stage gates, stress harness, commercial validation, resource priorities, risks and board evidence.

Executable component contract
Every component specification shall define: identifier, source, rationale, purpose, mission and commercial outcomes, responsibilities, non-responsibilities, inputs, outputs, state, owned data, dependencies, interfaces, events, human authority, AI authority, governance, security, audit, performance, reliability, failure, fallback, recovery, implementation stage, resources, cost categories, tests, acceptance, exit criteria, probability risks, learning contract and related milestones.
```
