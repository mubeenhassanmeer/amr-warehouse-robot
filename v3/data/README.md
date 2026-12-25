# Data of the digital twin (26 December 2026)

[Back to version 3](../README.md)

One shuttle (shuttle 2, belt lift) in the whole-system twin: compiled controller, full circuit, MuJoCo mechanics. **Simulated, not measured.**
Times in s, distances in mm unless the column says otherwise.

| File | Content |
|---|---|
| [jobs.csv](jobs.csv) | 30 pallet moves: 10 open rack, 10 fenced, 10 open rack with 0 / 50 / 100 / 150 kg of goods |
| [phases.csv](phases.csv) | every phase of these jobs, begun and ended when the controller changes step (read from its memory); `loaded` = pallet on board |
| [phase_summary.csv](phase_summary.csv) | mean, min and max time and mean energy per kind of phase |
| [drive_time_fit.csv](drive_time_fit.csv) | `extra_s` = c in: drive time = d/v + v/2 (1/a_up + 1/a_down) + c |
| [stopping_distances.csv](stopping_distances.csv) | stops from full speed in X, single runs |
| [friction_cone.csv](friction_cone.csv) | stopping errors with elliptic and pyramidal friction cone; pyramidal has only 2 of 8 stops per run, see below |
| [faults.csv](faults.csv) | the 26 faults: what the shuttle did, whether it noticed, what it needed to go on |
| [system_tests.md](system_tests.md) | the 45 system tests: what was done and what was measured |
| [validation_results.md](validation_results.md) | the twin against hand calculations |

## Rack and route rule
- Pitch 1.4 m (X) and 1.2 m (Y). Storage cells 0..2 x 0..2, free ring at -1 and 3. X rails in every row, Y rails only in columns -1 and 3: axis changes and Y travel only there.
- Route: Dijkstra over (cell, axis), 1 per cell, 5 per axis change. Loaded: no cell with a pallet. Empty: drives underneath. All 30 routes cost what this rule predicts; 7 took another route of equal cost.
- Speeds: open rack 0.40 (X) and 0.18 (Y) m/s, fenced 0.45 both. Acceleration and braking 0.5 m/s2 loaded, 0.8 empty.
- Shuttle 1.04 x 0.84 m, pallet 1.2 x 1.0 m. Clearance to the next cell in X: 0.36 m body to body, 0.204 m bumper to bumper, 0.20 m between loaded pallets. In Y: 0.36, 0.34 and 0.20 m.

## Friction cone
- Elliptic (the twin's setting): all 32 stops worked, worst error 0.49 mm.
- Pyramidal: all 4 runs ended with "stop flag not found" on the third move. Wheels lift off the rail, the contact force jumps up to 130 kN (a wheel normally carries 190 N) and the encoder wheel slips. It is a numerical fault, not physics. Short trials with impratio 1, more solver iterations, simpler wheel contacts and no anti-slip pass did not stop the wheels from lifting. With impratio 1 the first three moves did finish; the full test was not repeated with it.
- On the 8 stops that both cones completed, the cone changed the error by 0.21 mm on average, at most 0.36 mm. Changing only the sensor noise (elliptic, two seeds) changed it by 0.20 mm on average, at most 0.70 mm.
- So +-0.5 mm cannot be confirmed in this simulation: noise alone moves a stop by more than that. It needs a measurement on the real shuttle.
- The elliptic model needs `noslip_iterations = 3`: it keeps the self-locking lift screws from creeping. Without it the carriages sink 10 to 18 mm.

## Limits
- One shuttle only: nothing about a fleet has been simulated.
- In stopping_distances.csv and friction_cone.csv the loaded shuttle starts with the pallet on board and the controller is not told, so it accelerates with its empty settings.
- Whether the pallet slides on the platform during a hard stop was not checked.
- Of the 145 stops in the 30 jobs, 18 were more than 0.5 mm off, the worst 0.81 mm.
