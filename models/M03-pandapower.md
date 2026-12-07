---
Id: M03
Name: pandapower
Type: tool
Category: [power system and components]
Tool: pandapower
Version: 3.5.6
Format: Python library (JSON, Excel and MATPOWER cases)
Time_domain: [steady state]
Time_resolution: snapshot or time series, set by the user
Time_horizon: set by the user
Area: general
Voltage_levels: [HV, MV, LV]
Phases: balanced and unbalanced three-phase
Datasets_needed: network data for the area studied
Use_cases: ["1.1", "1.2", "1.3"]
Access: open
Licence: BSD-3-Clause
Terms: none
Rts_format: no
Rts_tested: no
Validation: not yet checked
Owner: University of Kassel and Fraunhofer IEE
Source: https://github.com/e2nIEE/pandapower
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
