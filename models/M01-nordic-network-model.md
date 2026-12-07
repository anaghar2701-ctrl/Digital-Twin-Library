---
id: M01
name: Nordic network model
type: model and data
category: [power system and components]
tool: PowerFactory
version:
format: CGMES case
time_domain: [steady state]
time_resolution:
time_horizon:
area: Nordic synchronous area
voltage_levels: [HV]
phases:
datasets_needed:
use_cases: ["1.1", "1.3", "3.1", "3.2", "5.1", "5.2"]
access:
licence:
terms: Internal, terms to settle
rts_format:
rts_tested:
validation:
owner: RISE
source:
---

# M01 — Nordic network model

[← Use-case index](../README.md)

The Nordic network model is a steady-state representation of the Nordic synchronous power system, developed by RISE.

The model comprises 695 busbars and 19 HVDC links and represents the high-voltage transmission network. The network data is available in CGMES format and is associated with PowerFactory.

## Use cases

- [UC 1.1](../use-cases/UC-1.1.md) — Provides the network representation for analysing power flows, transmission-line loading, congestion and available network capacity.
- [UC 1.3](../use-cases/UC-1.3.md) — Supports the assessment of transmission-network constraints associated with connecting new industrial and other large loads.
- UC 3.1 — Frequency stability and system balance.
- UC 3.2 — Disturbances, outages and restoration.
- UC 5.1 — Future network scenarios.
- UC 5.2 — Network development and reinvestment planning.
