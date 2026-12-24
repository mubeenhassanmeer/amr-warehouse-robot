# Version 1: the first complete design (rev 9.0, December 2026)

[All versions](../README.md) · [Version 3](../v3/README.md) · [Version 2](../v2/README.md) · **Version 1**

The first full SolidWorks design of the shuttle, checked by motion study, stress analysis and tipping study.

## See it move

**Grid transfer, cell (1,1) to cell (3,3)** — the shuttle drives under stored pallets, changes direction and delivers to the far corner:

[![3x3 grid transfer](../media/grid3x3_transfer_cover.png)](../media/grid3x3_transfer.mp4)

| Motion study: wheels, carriages, platform | Pallet transfer on an L-shaped track |
|---|---|
| ![motion study](../media/motion_study_shuttle.gif) | ![pallet transfer](../media/pallet_transfer_L.gif) |
| **Belt-driven lift (rev 8.1)** | **Carriage lift close-up** |
| ![v8.1 lift](../media/motion_study_v81.gif) | ![carriage lift](../media/carriage_lift.gif) |

## Key specs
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
