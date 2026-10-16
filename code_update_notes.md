# Code Update Notes

> Scope: these notes describe the early Pico W modification, not the later ESP32 code. The configured timeout was 300 ms. Compilation succeeded, but follow-up tests did not fully validate the protection against the original incident. The changed Pico W source files are not included in this notes repository.

## October 15, 2026: completed test clarification

Yiheng Ji subsequently confirmed a deliberate controller-disconnection fault-injection test: operator control was lost after the connection was broken, and all drive-motor PWM outputs returned to zero with the control timeout configured to 300 ms, ending powered motion. This updates earlier general statements that fault-injection validation was incomplete. The test date, firmware revision and raw timing trace were not supplied in this clarification; it should not be assigned to the April 2 entry or used to claim that the original March incident was reproduced.

The separate [ESP32 test notes](https://github.com/YihengJi/EE454-ESP32-Robot-Final-Project/blob/main/testing-and-limitations.md) explain the distinction between a deliberate disconnection and stale input while still connected. Three VL53L0X sensors and Boost with joystick-priority manual takeover are documented in the ESP32 source.

## 2026-03-29

### Safety logic update

#### Files changed
- `bt_hid.h`
- `bt_hid.c`
- `main_app.c`

#### Main changes
- Added a new function declaration in `bt_hid.h` for checking the time since the most recent controller report
- Added tracking of the most recent HID report time in `bt_hid.c`
- Updated the Bluetooth input handling code so the report timestamp is refreshed whenever a new controller report is received
- Added a function in `bt_hid.c` to measure how long it has been since the last controller report
- Updated `main_app.c` to add a timeout-based safety check during motion
- Limited the timeout-based stop condition so it only applies when the robot is currently being commanded to move
- Kept the original disconnect-based stop behavior from the older code

#### New logic added
- A timestamp is now stored whenever a new HID controller report is received
- The code can now measure the elapsed time since the last valid controller update
- If controller reports stop updating for longer than the timeout period while the robot is still moving, the motors are forced to stop
- Normal idle state is not treated as a fault condition
