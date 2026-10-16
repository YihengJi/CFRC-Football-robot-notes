# CRFC Football Robot Development Notes

Personal build and debugging records by **Yiheng Ji** for a University of Evansville Collegiate Robotic Football Conference (CRFC) team robot, with faculty guidance from **Professors Yishu Bai and John MacDonald**.

This repository covers the early **Raspberry Pi Pico W** platform: firmware setup, assembly, driving tests and command-timeout modifications. The later course implementation is in [EE454 ESP32 Robot Final Project](https://github.com/YihengJi/EE454-ESP32-Robot-Final-Project).

## My contributions

- Configured WSL/Ubuntu, built existing starter firmware using CMake and ARM GCC, and flashed the Pico W.
- Made a temporary wooden base, assembled and wired the drive platform, and tested forward, reverse and turning behavior.
- Investigated reverse drift, intermittent wiring, power-related connection problems and mechanical fit during chassis transfer.
- Added and compiled a report-age timeout check intended to stop commanded motion when controller reports were absent for more than 300 ms, alongside existing disconnection handling.
- Maintained dated observations, photographs, code-change notes and development plans.

This was a team engineering project built on starter firmware. These records describe my contributions, not sole authorship of the complete robot or firmware.

## Development milestones

| Period | Documented work |
| --- | --- |
| March 26, 2026 | Toolchain setup, dependency troubleshooting and successful firmware build. |
| March 27 | Firmware flashing and temporary wooden-base assembly. |
| March 28 | Driving tests, motor/wheel changes, reverse drift and a loss-of-control incident. |
| March 29 | Report-timing and motion-timeout code changes documented. |
| April 2 | Power/wiring checks; original incident not reproduced; full timeout testing incomplete. |
| April 3-5 | Plastic-chassis transfer, mechanical rework and wiring diagnosis. |
| Later in Spring 2026 | ESP32 and three-sensor extension for EE-454; see the separate repository. |

## October 15, 2026: completed test clarification

Yiheng Ji subsequently confirmed a deliberate controller-disconnection fault-injection test: operator control was lost after the connection was broken, and all drive-motor PWM outputs returned to zero with the control timeout configured to 300 ms, ending powered motion. This updates earlier general statements that fault-injection validation was incomplete. The test date, firmware revision and raw timing trace were not supplied in this clarification; it should not be assigned to the April 2 entry or used to claim that the original March incident was reproduced.

The separate [ESP32 test notes](https://github.com/YihengJi/EE454-ESP32-Robot-Final-Project/blob/main/testing-and-limitations.md) explain the distinction between a deliberate disconnection and stale input while still connected. Three VL53L0X sensors and Boost with joystick-priority manual takeover are documented in the ESP32 source.

## Results and limitations

The robot was assembled and driven, and the modified Pico W firmware compiled. Follow-up wire-disconnection tests using the original firmware stopped motion instead of reproducing the continued-turning event. The original cause remained unresolved and those tests did not fully exercise the new timeout mechanism.

Early entries call the event a controller "disconnect." This was an initial interpretation of observed loss of control, not a confirmed diagnosis. A clarification is included in the [build log](build_log.md), while the original entries remain intact.

## Documentation

- [Build log](build_log.md): dated work, observations, hypotheses and photographs.
- [Code update notes](code_update_notes.md): Pico W report-timing and timeout modifications.
- [Project status and next steps](project_plan.md): completed work and unresolved questions.
- [Center mechanical design](center_design.md): ongoing layout, interference investigation and structural-connection work.
- [ESP32 code and limitations](https://github.com/YihengJi/EE454-ESP32-Robot-Final-Project): subsequent course implementation.

### Temporary test platform

![Wooden-base test platform, March 27, 2026](images/hardware/temp_base_setup_2026_03_27.jpg)

### Chassis transfer

![Plastic-chassis rebuild, April 5, 2026](images/hardware/new_chassis_transfer_2026_04_05.jpg)

## Scope

This is a development-notes repository, not a complete Pico W firmware distribution. Original starter source, build configuration and dependencies are not included, so these notes alone cannot reproduce a firmware build. The deliberate disconnection test is described above; no automated fault-injection harness, quantitative reliability dataset or speed-adaptive braking implementation is included.

The later vision/AI quarterback senior design is separate. As of September 2026, my vision/AI component is in planning and implementation has not begun. No results from that project are claimed here.

Overview updated October 15, 2026; original dated observations are retained with the subsequent test clarification above.
