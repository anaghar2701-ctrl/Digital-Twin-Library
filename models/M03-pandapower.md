---
id: M03
name: pandapower
type: tool
category: [power system and components]
tool: pandapower
version: 3.5.6
format: Python library (JSON, Excel and MATPOWER cases)
time_domain: [steady state]
time_resolution: snapshot or time series, set by the user
time_horizon: set by the user
area: general
voltage_levels: [HV, MV, LV]
phases: balanced and unbalanced three-phase
datasets_needed: network data for the area studied
use_cases: ["1.1", "1.2", "1.3"]
access: open
licence: BSD-3-Clause
terms: none
rts_format: no
rts_tested: no
validation: not yet checked
owner: University of Kassel and Fraunhofer IEE
source: https://github.com/e2nIEE/pandapower
---

# M03 — pandapower

[← Use-case index](../README.md)

pandapower is an open-source Python library for modelling and analysing electrical power networks, developed by the University of Kassel and Fraunhofer IEE.

It supports balanced and unbalanced three-phase power-flow calculations, optimal power flow, short-circuit calculations and time-series simulations. It can be applied to high-, medium- and low-voltage networks using appropriate network data.

## Use cases

- [UC 1.1](../use-cases/UC-1.1.md) — Calculates steady-state power flows, equipment loading and network capacity utilisation.
- [UC 1.2](../use-cases/UC-1.2.md) — Performs voltage, network-loss and unbalance analysis using medium- and low-voltage network data. Harmonic analysis is not included.
- [UC 1.3](../use-cases/UC-1.3.md) — Analyses power flows, voltage conditions and network loading associated with new industrial and other large-load connections.

[Project repository](https://github.com/e2nIEE/pandapower)
