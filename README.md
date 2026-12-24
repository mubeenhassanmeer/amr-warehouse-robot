# 6-Way Pallet Shuttle — Autonomous AS/RS Robot (Final Year Project)

**One robot. Two travel axes. Every pallet position in the rack.**

A rail-guided shuttle that drives in X and Y, lifts a 100 kg pallet off its rack cell, carries it under the other pallets and sets it down anywhere in the grid. Designed, simulated and checked in SolidWorks before a single part is cut.

**Status:** Version 3 (Dec 2026): two complete shuttle models, down to every screw and wire, and a tested digital twin · build phase next
**Role:** Team Lead: mechanical design, electronics architecture, simulation, sourcing
**Funded by:** Creative Group of Companies · also my Final Year Project (BS Robotics & Intelligent Systems, UCP)

---

## Version 3: the digital twin

The real controller program drives a physics model of shuttle 2 in its rack. The twin wears the real SolidWorks parts and runs the complete circuit: 116 components and 343 wires. Every control and 26 faults are shown on film. 45 of 45 system tests pass.

![Inside the shuttle while it picks up a pallet](v3/media/inside.gif)

[Film: inside, with live electrical values](v3/media/inside.mp4) · [Film: all controls](v3/media/controls.mp4) · [Film: all 26 faults](v3/media/faults.mp4) · **[All details, pictures and test results of version 3](v3/README.md)**

---

## Version 2: two complete shuttles

Same shuttle, two ways to lift: **gears** (shuttle 1) and **belts** (shuttle 2). Every screw, nut, connector and wire is modelled and checked for clashes in SolidWorks.

| Shuttle 1: gear lift | Shuttle 2: belt lift |
|---|---|
| ![Shuttle 1 motion study](v2/media/motion_shuttle1.gif) | ![Shuttle 2 motion study](v2/media/motion_shuttle2.gif) |
| [Video](v2/media/motion_shuttle1.mp4) | [Video](v2/media/motion_shuttle2.mp4) |

**[All details, pictures and checks of version 2](v2/README.md)**

---

## Version 1 (rev 9.0): see it move

**Grid transfer, cell (1,1) to cell (3,3)** — the shuttle drives under stored pallets, changes direction and delivers to the far corner:

https://github.com/mubeenhassanmeer/amr-warehouse-robot/raw/main/media/grid3x3_transfer.mp4

[![3x3 grid transfer](media/grid3x3_transfer_cover.png)](media/grid3x3_transfer.mp4)

| Motion study: wheels, carriages, platform | Pallet transfer on an L-shaped track |
|---|---|
| ![motion study](media/motion_study_shuttle.gif) | ![pallet transfer](media/pallet_transfer_L.gif) |
| **Belt-driven lift (rev 8.1)** | **Carriage lift close-up** |
| ![v8.1 lift](media/motion_study_v81.gif) | ![carriage lift](media/carriage_lift.gif) |

## The problem
Pallet racks waste space on forklift aisles. A 4-way shuttle removes the aisles: it moves in both directions inside the rack and reaches every cell. The four-way pallet shuttle market is small but growing fast, at roughly 18–29 % CAGR on most 2025 estimates ([LP Information](https://www.marketresearch.com/LP-Information-Inc-v4134/Global-Pallet-Shuttle-Growth-39447414), [Market Research Intellect](https://www.marketresearchintellect.com/product/four-way-pallet-shuttle-market/)). Imported units are expensive in Pakistan; this project builds the capability locally.

## How it works
- **Two wheel sets.** X wheels and Y wheels sit at different heights. A carriage lift drops one set onto its rails to change direction: no steering.
- **Pallet lift.** A platform lift raises the pallet clear of the rack supports, the shuttle drives, then lowers it.
- **Control.** STM32G474 motion controller drives 6 BLDC motor drivers over RS-485 Modbus; an ESP32-S3 gateway links to the warehouse server over Wi-Fi/MQTT and reads RFID pallet tags and the battery monitor.
- **Safety.** Category-1 E-stop chain with safety relay, safety edges on all four sides, ToF obstacle sensing, firmware deceleration cap.

![block diagram](media/block_diagram.png)

## Key specs (version 1)
| Item | Value |
|---|---|
| Payload | 100 kg (design load ×1.5) |
| Pallet | 1200 × 1000 mm (also checked: 800 × 600) |
| Shuttle footprint | 1040 × 840 mm, ~61 kg |
| Rack cell | 1400 × 1200 mm |
| Top speed | 0.47 m/s |
| Power | 25.6 V LiFePO4, ~3.1 h run time (half driving) |
| Motors | 4 × wheel BLDC gearmotors, 2 × lift motors (belt to 8 lead screws) |

## Engineering highlights
- **Zero interference** in every rack scene (X/Y mode, empty/loaded) — clearances down to 10 mm, checked in SolidWorks.
- **Found and fixed a fatigue failure before building.** Belt pull was bending the lead screws (242–708 MPa at the thread root). Redesigned with fixed bearing supports and Tr10 screws: stress dropped to **64 MPa, safety factor 2.2**, and 24 parts were removed.
- **FEA (SolidWorks Simulation):** lift bracket SF 4.0, idler brackets SF 4.6–7, screw buckling factor ~10.
- **Tipping study (SolidWorks Motion with contact):** braking tip-over limits matched hand calculations within 3 %. Result: a firmware cap of 1.0 m/s² for Y-mode stops.
- **Full electrical budget:** motor, battery, fuse and 24 V rail checks all pass.
- **Automated CAD workflow:** parts, assemblies, motion studies and checks built through the SolidWorks API with Python scripts.

## Tech stack
SolidWorks (assembly, Motion Analysis, FEA, API automation) · Python · STM32G474 · ESP32-S3 · RS-485 Modbus · BLDC drives · LiFePO4 power · RFID · ToF sensing

## Roadmap
- [x] Concept, CAD, motion study, interference checks
- [x] FEA, tipping and fatigue analysis, design fixes (rev 8.1 → 9.0)
- [x] Version 2: two complete build models with full wiring, 50 Ah battery, carrier board
- [x] Version 3: digital twin tests and control demo
- [ ] Supplier quotes
- [ ] Fabrication and assembly
- [ ] Bench tests: screw fatigue run, jam current limit, braking
- [ ] Firmware and warehouse-server integration

---
*Part of [Muhammad Mubeen Hassan's](https://github.com/mubeenhassanmeer) robotics portfolio.*
