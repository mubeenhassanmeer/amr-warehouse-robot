# Version 3: the digital twin (December 2026)

Version 3 is a working simulation of **shuttle 2 (belt lift)** in its rack. The real controller program is compiled for its processor and runs inside the simulation. It reads simulated sensors, talks to simulated motor drivers over a simulated RS-485 bus, and moves a physics model (MuJoCo) of the shuttle, rack and pallets.

![Moving a pallet in the twin](media/controls.gif)

| Film | Length |
|---|---|
| [All controls](media/controls.mp4) | 2 min 20 s |
| [All 23 faults, one after another](media/faults.mp4) | 5 min 41 s |

In both films an orange frame marks the control being used, and the bar at the bottom says what is happening.

**Status:** simulation only. Nothing has been built yet, so no number below is a measurement on hardware.

---

## The window

![The twin window](media/01_window.jpg)

| Group | Control | What it does |
|---|---|---|
| Map | right-click, left-click | choose the pallet to move (red) and where it goes (blue) |
| Tasks | Move pallet | the whole job: drive there, lift, carry, put down |
| | Drive to blue, Store at blue | drive empty, or carry the pallet on board to a free cell |
| | Pick up here, Put down here | platform up or down in the present cell |
| | Go charge, Unplug charger | drive to the dock and charge |
| | Stop task | brake and drop the job |
| | Find by RFID | drive slowly to the next floor tag to find the position |
| Settings | load, top speed, acceleration | 0 to 150 kg, 0.07 to 0.45 m/s, 0.05 to 0.80 m/s² |
| | Back to design values | 100 kg, 0.40 m/s, 0.50 m/s² |
| Safety | E-STOP, Reset button, Clear fault | as on the real shuttle: release, clear, then reset |
| | Key switch | rack fenced and nobody inside: allows 0.45 m/s in both directions |
| Simulation | Pause, as fast as it can, Restart | controls the simulation, not the shuttle |
| View | Follow, Whole rack, Top, Side, mouse | camera |
| | See inside, Distance beams | hide the platform, show what the 12 distance sensors see |
| Tabs | Readings, Part loads, Break things, Log | live values, the load on each part against its limit, faults, messages |

| | |
|---|---|
| ![See inside](media/02_see_inside.jpg) See inside | ![Distance beams](media/03_distance_beams.jpg) Distance beams |
| ![Moving a pallet](media/04_move_pallet_readings.jpg) Moving a pallet | ![Part loads](media/05_part_loads.jpg) Part loads |
| ![Delivered](media/06_pallet_delivered.jpg) Pallet delivered, with the log | ![Sliders](media/07_sliders.jpg) Load, speed and acceleration |
| ![Pick up](media/08_pick_up.jpg) Pick up | ![Stop task](media/09_stop_task.jpg) Stop task |
| ![Emergency stop](media/10_emergency_stop.jpg) Emergency stop | ![Charging](media/11_charging.jpg) Charging |

## Break things

Every item in the list was switched on in the film. This is what the shuttle did:

| # | Fault | What the shuttle did |
|---|---|---|
| 1 | [Box 0.55 m ahead](media/fault_01.jpg) | stopped, waited until the way was free |
| 2 | [Bumper pressed](media/fault_02.jpg) | motor power cut, waited for the reset button |
| 3 | [Platform belt broken](media/fault_03.jpg) | stopped: platform lift or its limit switch |
| 4 | [Carriage belt broken](media/fault_04.jpg) | stopped: carriage lift or its limit switch |
| 5 | [Platform guide seized](media/fault_05.jpg) | stopped: driver alarm |
| 6 | [Carriage guide seized](media/fault_06.jpg) | stopped: driver alarm |
| 7 | [Drive coupling 1 sheared (X)](media/fault_07.jpg) | **not noticed**, the other motor finished the job |
| 8 | [Drive coupling 3 sheared (Y)](media/fault_08.jpg) | **not noticed**, the other motor finished the job |
| 9 | [Drive motor fuse blown](media/fault_09.jpg) | stopped: driver communication lost |
| 10 | [Main fuse blown](media/fault_10.jpg) | motor power cut, no signal |
| 11 | [RS-485 cable cut](media/fault_11.jpg) | motor power cut: driver communication lost |
| 12 | [Driver dead](media/fault_12.jpg) | stopped: driver communication lost |
| 13 | [Motor Hall plug loose](media/fault_13.jpg) | stopped: driver alarm |
| 14 | [5 V converter dead](media/fault_14.jpg) | motor power cut, no signal |
| 15 | [Contactor coil open](media/fault_15.jpg) | refused to start: driver communication lost |
| 16 | [Controller software frozen](media/fault_16.jpg) | watchdog restart, motor power cut, waited for reset |
| 17 | [Front distance sensor dead](media/fault_17.jpg) | stopped: distance sensor silent |
| 18 | [Stop-flag sensor dead](media/fault_18.jpg) | stopped: stop flag not found |
| 19 | [Encoder cable off](media/fault_19.jpg) | stopped: wheels or encoder not moving |
| 20 | [Carriage limit wire broken](media/fault_20.jpg) | stopped: carriage lift or its limit switch |
| 21 | [Cell sensor dead](media/fault_21.jpg) | **not noticed** during this drive |
| 22 | [RFID reader dead](media/fault_22.jpg) | finished the drive, reported that no tag was read |
| 23 | [RFID tag dead](media/fault_23.jpg) | finished the drive, reported that no tag was read |

Still open: the controller should raise an alarm when one motor of a pair does no work (faults 7 and 8).

## Test results

**45 of 45 system tests pass.** They run the compiled controller program through normal jobs, faults and wrong inputs.

| Test | Result |
|---|---|
| Move a 121 kg loaded pallet from cell (0,2) to cell (2,0) | 73 s, 0.10 % of the battery |
| Emergency stop | stopped in 0.20 s and 37 mm |
| 0.3 m box appears 0.55 m ahead | stopped with 114 mm to spare, went on when it was removed |
| 6 cm box in the gap between two distance sensors | only the bumper sees it: stopped in 0.19 s, 43 of its 70 mm travel used |
| Loaded shuttle hits a low object at 0.40 m/s | 52 of 70 mm bumper travel used |
| Lift times, loaded | platform 2.4 s, carriages 2.1 s |
| Wi-Fi link lost while driving | stopped by itself |

Collision sweep: no part of the shuttle overlaps the rack or a pallet in 10,083 positions, empty and loaded.

### Twin against hand calculations

17 of 18 comparisons are within tolerance. Two results need care:

- **Heaviest wheel load when braking sideways:** the twin gives 1,146 N and the hand calculation 1,246 N, 8.1 % apart with a limit of 8 %. The higher figure is used for the design.
- **Stopping accuracy:** the average error is 0.18 mm, but the largest is 0.95 mm, outside the ±0.5 mm target. The check itself allows up to twice the target. This recording uses the earlier Python controller, not the compiled one.

## Anatomy of the simulated shuttle

| | |
|---|---|
| ![Taken apart](media/anatomy_exploded.jpg) | ![Inside](media/anatomy_inside.jpg) |
| ![Underneath](media/anatomy_underneath.jpg) | ![Wiring](media/anatomy_wiring.jpg) |

## What the twin does not show

- Some values are estimates because the maker does not publish them, for example the mass of the finished shuttle (77 kg) and some motor data.
- The positions of the electronics follow an earlier layout. The exact build layout is in the [version 2 CAD](../v2/README.md).
- Location comes from RFID floor tags. The lidar is not used.
- It runs at about half of real time on an ordinary PC, because the controller's processor is emulated. The films are partly sped up; the factor is shown at the bottom right.
