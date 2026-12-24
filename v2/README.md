# Version 2: two complete shuttles (design rev 10, December 2026)

[All versions](../README.md) · [Version 3](../v3/README.md) · **Version 2** · [Version 1](../v1/README.md)

Version 2 is the full build model. Every screw, nut, washer, connector and wire is in it, so the CAD matches what will be assembled on the bench. It covers **two shuttles that differ only in how they lift**, so both mechanisms can be built and compared.

| Shuttle 1: gear lift | Shuttle 2: belt lift |
|---|---|
| ![Shuttle 1](media/shuttle1_iso.png) | ![Shuttle 2](media/shuttle2_iso.png) |
| 4 lift motors, 12 spur gears | 2 lift motors, 2 toothed belts |

*Platform hidden in these pictures. With the platform on: [shuttle 1](media/shuttle1_all.png), [shuttle 2](media/shuttle2_all.png).*

**Status:** design model complete and checked. Nothing has been built yet; all numbers below come from CAD and calculation.

---

## Motion study

Made in SolidWorks with a motor on every turning shaft, at the true gear, belt and screw ratios. White and red marks are painted on the wheels, gears and pulleys so the turning can be seen. At the end every shaft is within 0.3° of its calculated angle.

| Shuttle 1: gear lift | Shuttle 2: belt lift |
|---|---|
| ![Motion study, shuttle 1](media/motion_shuttle1.gif) | ![Motion study, shuttle 2](media/motion_shuttle2.gif) |
| [Full video (MP4)](media/motion_shuttle1.mp4) | [Full video (MP4)](media/motion_shuttle2.mp4) |

| Step | What happens | Turns |
|---|---|---|
| 1 | X wheels drive one rack cell, 1.4 m | wheel 5.57 |
| 2 | Both carriages go down 20 mm. The Y wheels land on their rails and the chassis rises 10 mm, which frees the X wheels | screw 10 |
| 3 | Y wheels drive one rack cell, 1.2 m | wheel 4.77 |
| 4 | The platform goes up 30 mm and lifts the pallet off the rack | screw 15 |

The video is not in real time. In the study the chassis stands still and the parts move. The cables are drawn at rest and do not bend with the carriages.

## The two lifts

Both use four Tr10x2 lead screws for the carriages and four for the platform, each held by a fixed bearing support.

| | Shuttle 1: gears | Shuttle 2: belts |
|---|---|---|
| Lift motors | 4 (one per pair of screws) | 2 (one per lift) |
| Transmission | 60 : 60 spur gears, module 1.5 | HTD 5M belts, 15 mm wide: 20 : 30 teeth on the carriages, 20 : 24 on the platform |
| Motor turns for a carriage move | 10 at the gear | 15 at the pulley |
| Motor turns for a platform move | 15 at the gear | 18 at the pulley |
| Motor drivers | 8 | 6 |
| End switches | 8 | 4 |
| How the lift stays level | the two motors on one lift must be matched by the controller | the belt ties all four screws together |

Lift motor on both: 24 V, 172 W brushless motor with a 5 : 1 right-angle gearbox.

## Main data

| Item | Value |
|---|---|
| Payload | 100 kg |
| Footprint | 1040 x 840 mm |
| Mass | about 77 kg (estimate, shuttle 2) |
| Rack cell | 1400 x 1200 mm |
| Drive | 4 brushless gearmotors, 24 V, 101 W, 26.8 : 1; two for X and two for Y, on opposite corners |
| Wheels | 8, polyurethane, 80 mm |
| Battery | 25.6 V 50 Ah LiFePO4 pack with built-in protection |
| Platform lift, shuttle 2 | 30 mm in 2.4 s with a loaded pallet (simulated in the digital twin) |
| Carriage lift, shuttle 2 | 20 mm in 2.1 s (simulated in the digital twin) |

## Electronics

| Part | What it does |
|---|---|
| STM32 NUCLEO-H723ZG | main controller: drives, lifts, sensors |
| ESP32-S3 | Wi-Fi link to the warehouse computer |
| Carrier board (KiCad) | plugs both controllers together and brings all signals to screw terminals. 0 rule violations, 0 unconnected pads |
| BLD-515C drivers | one per motor, on one isolated RS-485 bus |
| RFID reader | reads floor tags, so the shuttle knows its cell |
| 2 encoders, 2 inductive stop sensors | distance travelled and the exact stopping point in X and Y |
| 12 distance sensors | see obstacles and the space around the shuttle |
| 2 infrared sensors | pallet detection |
| Safety edges, emergency stop, safety relay, contactor | cut motor power without needing software |
| Timer relay | lets the motors brake first, then removes the power |
| Current and voltage monitor, motion sensor | battery state and tilt |

![Carrier board](media/carrier_board.png)

## What is in the CAD

| | Shuttle 1 | Shuttle 2 |
|---|---|---|
| Parts in the assembly | 2,116 | 1,921 |
| Different parts | 193 | 200 |
| Screws, nuts, washers and other standard parts | 1,646 | 1,462 |
| Wires and cables | 187 | 163 |
| Wire length, all cores | about 104 m | about 77 m |

## Checks

| Check | Result |
|---|---|
| SolidWorks interference check, whole shuttle | no solid part runs into another. What remains is each wire inside its own terminal or plug, and light touches below 1 mm³ |
| Wires against wires | wires in a bundle lie against each other. In six places, on both shuttles together, neighbours press 0.4 to 1.6 mm into each other; real wires give way there |
| Movement check | no clash with the X wheels down, with the Y wheels down, or with the platform up |
| Wiring | every wire is compared with the circuit plan, end to end |
| Baseplate strength (own calculation, X travel) | safety factor 3.9 on shuttle 1 and 5.9 on shuttle 2, with two stiffening ribs |

Faults these checks found, now fixed:

- A cable gland sat in front of a motor plug on shuttle 1, and the motor wires ran through it.
- A main power wire cut the corner of the contactor on both shuttles.
- The Y stop sensor was too far from its flag, because the chassis rises when the Y wheels take over. It now sits on the carriage, which keeps its height.

## Next

- Done in [version 3](../v3/README.md): digital twin (MuJoCo) with the 50 Ah battery and the new sensor positions, tests and a demo of all controls
- Order parts, build, and measure on the bench
