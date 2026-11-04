# eVTOL Traffic Simulator

A Unity-based simulator developed as an undergraduate research project (Iniciação Científica) to identify effective air traffic systems for high-density urban environments.

## Overview

As urban air mobility (UAM) moves toward large-scale operations, airspace organization becomes a central question. This project simulates eVTOL (electric Vertical Take-Off and Landing) traffic over a real city map and compares how different airspace architectures affect traffic performance.

## Airspace Scenarios

1. **Altitude corridors ("Air Highways")**: airspace divided into altitude-based lanes, analogous to road lanes.
2. **Street-following**: routes structured along the existing street network.
3. **Mixed**: a combination of both approaches.

## Environment

- Real map of the São Paulo metropolitan area, replacing the earlier procedural city generator. Real urban data yields more reliable results.
- Support for running tests on smaller regions of the city.
- Vehicle reference: NASA UAM reference vehicles (6-passenger eVTOLs), see [nasa.gov/reference/uam-refs](https://www.nasa.gov/reference/uam-refs).

## Goals

- Measure and compare traffic performance across the three scenarios.
- Understand how airspace structure impacts throughput and congestion at high vehicle density.

## Initial Hypothesis

The street-following scenario is expected to perform best, with fewer conflicts and a lower collision risk. Metrics and final analysis are still to be defined.

## Roadmap

Estimated duration: 6 to 9 weeks.

1. Project setup and parameter definition
2. Real map integration and street graph (nodes and edges)
3. eVTOL physics prototyping, including analog inconsistencies such as wind noise and motor oscillation
4. Route and waypoint logic
5. Spawn management system
6. Iterative testing of the air traffic architectures

Planned enhancements: Google Maps Platform API and OpenStreetMap/Overpass API integration.

## Academic Deliverable

Expanded abstract following the SENAI 2026 template (3 to 5 pages, ABNT format).

## Tech Stack

- Unity
- C#
- GitHub

## Status

Work in progress.
