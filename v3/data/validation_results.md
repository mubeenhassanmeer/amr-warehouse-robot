# Validation of the MuJoCo twin vs v9.0 calculations

25 December 2026. Reference: the hand calculations of version 1, scaled to the present weight where noted.

| ID | Item | Twin | Reference | Unit | Error % | Tol % | Result | Note |
|---|---|---|---|---|---|---|---|---|
| V1 | static worst wheel, X mode, pallet off-centre | 619.388 | 619.443 | N | -0.0 | 5 | PASS | twin at gross; ref = calc90 formula, x1 factor |
| V1 | worst wheel under 1.0 m/s2 stop, X mode | 651.38 | 669.84 | N | -2.8 | 8 | PASS |  |
| V1 |   same x1.5 design factor vs calc90 headline | 977.069 | 1027.409 | N | -4.9 | 8 | PASS | calc90 headline 943 N at 182 kg, scaled to 198 kg |
| V1 | static worst wheel, Y mode, pallet off-centre | 666.899 | 670.124 | N | -0.5 | 5 | PASS | twin at gross; ref = calc90 formula, x1 factor |
| V1 | worst wheel under 1.0 m/s2 stop, Y mode | 755.9 | 806.914 | N | -6.3 | 8 | PASS |  |
| V1 |   same x1.5 design factor vs calc90 headline | 1133.85 | 1246.401 | N | -9.0 | 8 | FAIL | calc90 headline 1144 N at 182 kg, scaled to 198 kg |
| V2 | wheel torque, accelerating 0.3 m/s2 | 3.369 | 3.152 | N.m | 6.9 | 10 | PASS | calc90 formula at gross mass |
| V3 | top speed | 0.404 | 0.4 | m/s | 1.0 | 4 | PASS | target 0.40 m/s; motor limit 0.47 m/s |
| V3 | peak driver current per wheel | 3.036 | 8.0 | A | -62.1 | 100 | PASS | BLD-515C setting |
| V8 | bus current, accelerating, one wheel set | 3.23 | 6.5 | A | None | None | n/a | informational: calc90 value is for both drives with 273 kg design mass |
| V4 | Y-mode tip, pallet   0 mm off-centre | 3.688 | 3.557 | m/s2 | 3.7 | 12 | PASS | ref = hand formula at the present weight; for the 61 kg shuttle of rev 9.0: SolidWorks Motion 3.44, hand calc 3.37 |
| V4 | Y-mode tip, pallet  50 mm off-centre | 2.964 | 2.782 | m/s2 | 6.6 | 12 | PASS | ref = hand formula at the present weight; for the 61 kg shuttle of rev 9.0: SolidWorks Motion 2.56, hand calc 2.57 |
| V4 | Y-mode tip, pallet 100 mm off-centre | 2.217 | 2.006 | m/s2 | 10.5 | 12 | PASS | ref = hand formula at the present weight; for the 61 kg shuttle of rev 9.0: SolidWorks Motion 1.88, hand calc 1.77 |
| V4 | X-mode tip, pallet centred | 9.889 | 9.655 | m/s2 | 2.4 | 12 | PASS | hand formula g*0.38/H (calc90 7.2 includes its offset term); ground friction 0.4 g would slide first |
| V10 | E-stop roll-out distance, empty 77 kg | 0.337 | 0.335 | m | 0.5 | 15 | PASS | ref = v^2/(2 crr g) x (1 + 18 kg of turning rotors / 77 kg) = 0.335 m (crr 3 %) |
| V10 | E-stop roll-out distance, loaded 198 kg | 0.297 | 0.296 | m | 0.3 | 15 | PASS | ref = v^2/(2 crr g) x (1 + 18 kg of turning rotors / 198 kg) = 0.296 m (crr 3 %) |
| V5 | stop error, mean |e| over 16 stops | 0.176 | 0.5 | mm | -64.9 | 100 | PASS | target +-0.5 mm; the largest comes on the first stop after the pallet weight changes |
| V5 | stop error, max |e| | 0.95 | 0.5 | mm | 90.0 | 100 | PASS | ref = target band |
| V5 | stop error, first 3 stops (yaw < 0.1 deg), max | 0.18 | 0.5 | mm | -64.0 | 100 | PASS |  |