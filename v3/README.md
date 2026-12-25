# Version 3: the digital twin (December 2026)

[All versions](../README.md) · **Version 3** · [Version 2](../v2/README.md) · [Version 1](../v1/README.md)

Version 3 is a working simulation of **shuttle 2 (belt lift)** in its rack. The real controller program is compiled for its processor and runs inside the simulation. It reads simulated sensors, talks to simulated motor drivers over a simulated RS-485 bus, and moves a physics model (MuJoCo) of the shuttle, rack and pallets.

**Updated 25 December 2026:** the twin now wears the real SolidWorks parts of version 2 and runs the complete circuit, wire by wire.

![Inside the shuttle while it picks up a pallet](media/inside.gif)

*The real controller program at work: sideways drive, change of axis, forward drive, lifting a pallet with 100 kg on it. The platform plate is left out, pallet and beams are see-through. The table shows live values from the simulated circuit.*

| Film | Length |
|---|---|
| [Inside the shuttle, with live electrical values](media/inside.mp4) | 18 s |
| [All controls](media/controls.mp4) | 2 min 36 s |
| [All 26 faults, one after another](media/faults.mp4) | 6 min 2 s |

In the last two films an orange frame marks the control being used, and the bar at the bottom says what is happening.

**Status:** simulation only. Nothing has been built yet, so no number below is a measurement on hardware.

## What is new

- **Real body.** 1,902 components from the SolidWorks model, each moving with its own wheel, carriage, screw or platform. Simple hidden shapes do the contact physics, so the numbers stay the same with and without the detailed body.
- **Complete circuit.** 116 electrical components and all 343 wires with their size and length; 327 of the lengths are measured in the CAD model. Every volt, amp and watt is solved from the whole circuit 2,000 times per simulated second.
- **Two new tabs.** *Electrical* shows every component live, with its values and where they come from. *Wires* shows current and voltage drop of every wire; any wire can be broken and joined again.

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
| | Electrical | volts, amps, watts and used share of the limit of 116 components; click one for its curves and values |
| | Wires | all 343 wires: size, length, current, voltage drop; Break this wire, Join it again, Join all |

| | |
|---|---|
| ![See inside](media/02_see_inside.jpg) See inside | ![Distance beams](media/03_distance_beams.jpg) Distance beams |
| ![Moving a pallet](media/04_move_pallet_readings.jpg) Moving a pallet | ![Part loads](media/05_part_loads.jpg) Part loads |
| ![Delivered](media/06_pallet_delivered.jpg) Pallet delivered, with the log | ![Sliders](media/07_sliders.jpg) Load, speed and acceleration |
| ![Pick up](media/08_pick_up.jpg) Pick up | ![Stop task](media/09_stop_task.jpg) Stop task |
| ![Emergency stop](media/10_emergency_stop.jpg) Emergency stop | ![Charging](media/11_charging.jpg) Charging |
| ![Electrical tab](media/12_electrical.jpg) Electrical: every component live | ![Wires tab](media/13_wires.jpg) Wires: the chosen one lights up pink |
| ![Broken wire](media/14_broken_wire.jpg) One wire of the emergency-stop chain is cut while driving: motor power is off after 1 s | |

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
| 9 | [Drive motor fuse blown](media/fault_09.jpg) | stopped: driver alarm |
| 10 | [Main fuse blown](media/fault_10.jpg) | motor power cut, no signal |
| 11 | [RS-485 cable cut](media/fault_11.jpg) | motor power cut: driver communication lost |
| 12 | [Driver dead](media/fault_12.jpg) | stopped: driver communication lost |
| 13 | [Motor Hall plug loose](media/fault_13.jpg) | stopped: driver alarm |
| 14 | [5 V converter dead](media/fault_14.jpg) | motor power cut, no signal |
| 15 | [24 V converter dead](media/fault_15.jpg) | motor power cut: driver alarm |
| 16 | [Battery electronics (BMS) switch off](media/fault_16.jpg) | motor power cut, no signal |
| 17 | [Wire of E-stop channel 1 off](media/fault_17.jpg) | **drove on for 1 s** until the contactor cut the motor power, then driver alarm |
| 18 | [Contactor coil open](media/fault_18.jpg) | motor power cut: driver alarm |
| 19 | [Controller software frozen](media/fault_19.jpg) | watchdog restart, motor power cut, waited for reset |
| 20 | [Front distance sensor dead](media/fault_20.jpg) | stopped: distance sensor silent |
| 21 | [Stop-flag sensor dead](media/fault_21.jpg) | stopped: stop flag not found |
| 22 | [Encoder cable off](media/fault_22.jpg) | stopped: wheels or encoder not moving |
| 23 | [Carriage limit wire broken](media/fault_23.jpg) | stopped: carriage lift or its limit switch |
| 24 | [Cell sensor dead](media/fault_24.jpg) | **not noticed** during this drive |
| 25 | [RFID reader dead](media/fault_25.jpg) | finished the drive, reported that no tag was read |
| 26 | [RFID tag dead](media/fault_26.jpg) | finished the drive, reported that no tag was read |

Still open, both found with the twin:

- **Faults 7 and 8:** the controller should raise an alarm when one motor of a pair does no work.
- **Fault 17:** when only one of the two emergency-stop channels opens (a broken wire), the safety relay drops at once, but the controller does not see it. It drives on until the delayed contactor cuts the power, and the shuttle stops after 0.47 m instead of 0.03 m. Pressing the button opens both channels and works as intended.

## Test results

**Data to check or reuse:** [30 pallet moves timed phase by phase, stopping distances, all faults, the 45 tests and the comparison with hand calculations](data/README.md).

**45 of 45 system tests pass.** They run the compiled controller program through normal jobs, faults and wrong inputs.

| Test | Result |
|---|---|
| Move a 121 kg loaded pallet from cell (0,2) to cell (2,0) | 73 s in an open rack, 56 s in a fenced one, 0.09 % of the battery |
| Stopping accuracy in these moves | never more than 0.75 mm off |
| Emergency stop | stopped in 0.13 s and 28 mm |
| 0.3 m box appears 0.55 m ahead | stopped with 108 mm to spare, went on when it was removed |
| 6 cm box in the gap between two distance sensors | only the bumper sees it: stopped in 0.14 s, 30 of its 70 mm travel used |
| Loaded shuttle hits a low object at 0.40 m/s | 34 of 70 mm bumper travel used |
| Lift times, loaded | platform 2.5 s, carriages 2.1 s |
| Wi-Fi link lost while driving | stopped by itself |

### What the real parts showed

The detailed body was moved through 10,083 positions in the rack, empty and loaded, and through 7 positions of its own lifts. No moving part touches another inside the shuttle. Against the rack it found four things:

| Finding | What to do |
|---|---|
| The two cables of the floor-tag reader hang about 5 mm below the rail top | **still open in the CAD:** lead them out sideways at the reader board |
| The Y motor mounts touch the guide strips on the X rails by 1 mm | solved: strips end 355 mm from the cell centre |
| The X motor mounts touch the guide strips on the Y rails by 1 mm | solved: strips end 275 mm from the cell centre |
| The side rollers touch the stop flags by 1 mm | solved: flags level with the rail top |

### Twin against hand calculations

17 of 18 comparisons are within tolerance. Two results need care:

- **Heaviest wheel load when braking sideways:** the twin gives 1,134 N and the hand calculation 1,246 N, 9.0 % apart with a limit of 8 %. The higher figure is used for the design.
- **Stopping accuracy:** the average error is 0.18 mm, but the largest is 0.95 mm, outside the ±0.5 mm target. The check itself allows up to twice the target. That recording uses the earlier Python controller. With the compiled controller and the real body, the largest error in the three test moves is 0.75 mm, so the target is not met yet on every stop.

## Anatomy of the simulated shuttle

| | |
|---|---|
| ![Taken apart](media/anatomy_exploded.jpg) | ![Inside](media/anatomy_inside.jpg) |
| ![Underneath](media/anatomy_underneath.jpg) | ![Wiring](media/anatomy_wiring.jpg) |

## What the twin does not show

- Some values are estimates because the maker does not publish them, for example the mass of the finished shuttle and some motor data.
- 114 of the 218 electrical values are estimates, because no published figure was found. They are marked in the window.
- 16 of the 343 wires were added after the CAD model. They work in the circuit but are not drawn.
- The 20 kHz switching of the motor drivers is averaged, not simulated pulse by pulse.
- Only shuttle 2 is in the twin.
- Location comes from RFID floor tags. The lidar is not used.
- It runs at about a third of real time on an ordinary PC, because the controller's processor and the whole circuit are calculated along. The films are partly sped up; the factor is shown at the bottom right.
