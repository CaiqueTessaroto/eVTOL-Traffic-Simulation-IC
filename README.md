# eVTOL Traffic Simulator

A Unity-based simulator developed as an undergraduate research project (Iniciação Científica) to identify effective air traffic systems for high-density urban environments.

## Overview

As urban air mobility (UAM) moves toward large-scale operations, airspace organization becomes a central question. This project simulates eVTOL (electric Vertical Take-Off and Landing) traffic over a real city map and compares how different airspace systems affect traffic performance and collision risk.

## Hypothesis

Two aircraft flying in the same direction are less likely to collide. The smaller the angle between two trajectories, the lower the relative speed tends to be and the more time is available for an evasive maneuver, all other conditions being equal.

Systems that reduce the angle between trajectories, such as one-way avenues, are therefore expected to produce fewer conflicts than systems that allow crossing or head-on traffic.

## Airspace Systems

Five systems are tested, each with **200 eVTOLs**. Systems 1 to 3 form the control group (no rules, plus approaches inspired by practices already used in aviation). Systems 4 and 5 are the proposed "Air Highways" systems.

| # | System | Group | Rule |
|---|--------|-------|------|
| 1 | Direct to destination | Control | Each eVTOL flies straight from origin to destination, with no rules |
| 2 | Altitude zones by direction | Control | Altitude band depends on the flight direction |
| 3 | Aerial lines, both directions | Control | Fixed lines used in both directions |
| 4 | One-way avenues | Experimental | Avenues with a single direction of travel, following the existing streets |
| 5 | Mixed one-way avenues | Experimental | One-way avenues combined with the other systems |

## Conflict Metric: Closest Point of Approach (CPA)

Conflicts are detected using the Closest Point of Approach, the smallest predicted distance between two aircraft given their positions and velocities. With relative position `Δp` and relative velocity `Δv`:

```
t_CPA = -(Δp · Δv) / |Δv|²
d_CPA = |Δp + Δv · t_CPA|
```

A pair is counted as a conflict when `d_CPA` falls below a separation threshold within a time horizon.

## Collected Metrics

The same metrics are collected for every system:

- Number of conflicts (CPA-based) and minimum CPA
- Relative speed at conflicts
- Average travel time
- Deviation from the direct route
- Number of evasive maneuvers

To keep the comparison fair, the following stay constant across systems: number of eVTOLs (200), map or region, vehicle model, separation threshold, and the seed that defines origins and destinations.

## Environment

- Real map of the São Paulo metropolitan area, replacing the earlier procedural city generator. Real urban data yields more reliable results.
- Support for running tests on smaller regions of the city.
- Vehicle reference: NASA UAM reference vehicles (6-passenger eVTOLs), see [nasa.gov/reference/uam-refs](https://www.nasa.gov/reference/uam-refs).
- Vehicles are represented with simple geometric shapes for better performance, inspired by the models presented in NASA's work.

## Goals

- Measure and compare traffic performance and collision risk across the five systems.
- Understand how airspace structure affects conflicts and travel efficiency at high vehicle density.

## Roadmap

Estimated duration: 6 to 9 weeks.

1. Project setup and parameter definition
2. Real map integration and street graph (nodes and edges)
3. eVTOL physics prototyping, including analog inconsistencies such as wind noise and motor oscillation
4. Route and waypoint logic
5. Spawn management system
6. Iterative testing of the air traffic systems

Planned enhancements: Google Maps Platform API and OpenStreetMap/Overpass API integration.

## Open Items

- CPA separation threshold and time horizon
- Exact rules for systems 2 and 3 and their equivalents in current aviation
- Composition of system 5 (which systems are mixed, and in what proportion)
- Number of repetitions with different seeds, and how results are aggregated

## Academic Deliverable

Expanded abstract following the SENAI 2026 template (3 to 5 pages, ABNT format).

## Tech Stack

- Unity
- C#
- GitHub

## Status

Work in progress.
