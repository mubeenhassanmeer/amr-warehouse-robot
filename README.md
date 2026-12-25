# 6-Way Pallet Shuttle — Autonomous AS/RS Robot (Final Year Project)

**One robot. Two travel axes. Every pallet position in the rack.**

A rail-guided shuttle that drives in X and Y, lifts a 100 kg pallet off its rack cell, carries it under the other pallets and sets it down anywhere in the grid. Designed, simulated and checked in SolidWorks before a single part is cut.

- **Status:** design, simulation and digital twin complete (December 2026) · build phase next
- **Role:** Team Lead: mechanical design, electronics architecture, simulation, sourcing
- **Funded by:** Creative Group of Companies · also my Final Year Project (BS Robotics & Intelligent Systems, UCP)

---

## Choose a version

Latest first. Click a picture to open it.

<table>
<tr>
<td width="50%"><a href="v3/README.md"><img src="media/cover_v3.jpg" alt="Open version 3" width="100%"></a></td>
<td width="50%" valign="top">
<h3><a href="v3/README.md">Version 3: the digital twin</a></h3>
<p><i>25 December 2026 · latest</i></p>
<p>The real controller program drives a physics model of the shuttle in its rack. It wears the real SolidWorks parts and runs the complete circuit of 116 components and 343 wires. 45 of 45 system tests pass.</p>
<p><a href="v3/media/inside.mp4">Film: inside</a> · <a href="v3/media/controls.mp4">Film: all controls</a> · <a href="v3/media/faults.mp4">Film: 26 faults</a> · <a href="v3/data/README.md">Test data</a></p>
<p><b><a href="v3/README.md">Open version 3 →</a></b></p>
</td>
</tr>
<tr>
<td width="50%"><a href="v2/README.md"><img src="media/cover_v2.jpg" alt="Open version 2" width="100%"></a></td>
<td width="50%" valign="top">
<h3><a href="v2/README.md">Version 2: two complete shuttles</a></h3>
<p><i>24 December 2026 · rev 10</i></p>
<p>The full build model, down to every screw and wire. Two shuttles that differ only in how they lift: gears or belts. Both have a motion study.</p>
<p><a href="v2/media/motion_shuttle1.mp4">Film: gear lift</a> · <a href="v2/media/motion_shuttle2.mp4">Film: belt lift</a></p>
<p><b><a href="v2/README.md">Open version 2 →</a></b></p>
</td>
</tr>
<tr>
<td width="50%"><a href="v1/README.md"><img src="media/cover_v1.jpg" alt="Open version 1" width="100%"></a></td>
<td width="50%" valign="top">
<h3><a href="v1/README.md">Version 1: the first complete design</a></h3>
<p><i>8 December 2026 · rev 9.0</i></p>
<p>The first full SolidWorks design, with motion studies in the rack, stress analysis and a tipping study. A fatigue failure in the lead screws was found and fixed here.</p>
<p><a href="media/grid3x3_transfer.mp4">Film: pallet transfer in a 3x3 rack</a></p>
<p><b><a href="v1/README.md">Open version 1 →</a></b></p>
</td>
</tr>
</table>

---

## The problem
Pallet racks waste space on forklift aisles. A 4-way shuttle removes the aisles: it moves in both directions inside the rack and reaches every cell. The four-way pallet shuttle market is small but growing fast, at roughly 18–29 % CAGR on most 2025 estimates ([LP Information](https://www.marketresearch.com/LP-Information-Inc-v4134/Global-Pallet-Shuttle-Growth-39447414), [Market Research Intellect](https://www.marketresearchintellect.com/product/four-way-pallet-shuttle-market/)). Imported units are expensive in Pakistan; this project builds the capability locally.

## How it works
- **Two wheel sets.** X wheels and Y wheels sit at different heights. A carriage lift drops one set onto its rails to change direction: no steering.
- **Pallet lift.** A platform lift raises the pallet clear of the rack supports, the shuttle drives, then lowers it.
- **Control.** STM32G474 motion controller drives 6 BLDC motor drivers over RS-485 Modbus; an ESP32-S3 gateway links to the warehouse server over Wi-Fi/MQTT and reads RFID pallet tags and the battery monitor.
- **Safety.** Category-1 E-stop chain with safety relay, safety edges on all four sides, ToF obstacle sensing, firmware deceleration cap.

![block diagram](media/block_diagram.png)

## Tech stack
SolidWorks (assembly, Motion Analysis, FEA, API automation) · MuJoCo (digital twin) · Python · STM32G474 · ESP32-S3 · RS-485 Modbus · BLDC drives · LiFePO4 power · RFID · ToF sensing

## Roadmap
- [x] Version 1: concept, CAD, motion study, FEA, tipping and fatigue analysis
- [x] Version 2: two complete build models with full wiring, 50 Ah battery, carrier board
- [x] Version 3: digital twin with tests and control demo
- [ ] Supplier quotes
- [ ] Fabrication and assembly
- [ ] Bench tests: screw fatigue run, jam current limit, braking
- [ ] Firmware and warehouse-server integration

---
*Part of [Muhammad Mubeen Hassan's](https://github.com/mubeenhassanmeer) robotics portfolio.*
