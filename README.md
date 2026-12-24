# Jiabaile 1:36 / PAN7420 reverse engineering

Engineering notes for the Jiabaile/JBL 1:36 gyro car (3611/3611A family, PAN7420S7FA).

## Goal

- Control the stock car from PC / ROS 2.
- Add bidirectional communication and car telemetry, preferably by reflashing PAN7420.
- Retain the original PCB, power latch, charger, motor driver, servo and lights.
- Raise motor PWM above the audible range if the hardware allows it.

## Bench update — 2026-12-24

The [PAN7420 and XIAO bench notes](docs/experiments.md#motor-wake-and-imu-telemetry) cover the low-duty restart failure, the fixed 2482 MHz link and raw accelerometer readings. The December 12 snapshot below describes the earlier stock-car setup.

## Status — 2026-12-12

| Area | Status |
|---|---|
| Car PCB | Main GPIOs, power latch, battery ADC and probable IMU bus traced |
| PC control | Working on the stock car with XIAO ESP32-S3 + XN297LBW |
| Earlier nRF24L01+ | TX worked; RX test using the stock remote failed |
| Stock remote relay | RX worked with XN297LBW, but packets were lost during TX pauses; abandoned for manual control |
| ROS 2 | Native USB CDC bridge; physical steering calibration recorded on 7 Dec |
| Car telemetry | Not implemented; no car-side ACK or reception confirmation |
| PAN7420 reflashing | Not confirmed; SWD access, flash backup and programming remain open |
| Multiple cars | Not validated with this radio implementation |

Receiving the stock remote was a test of the RX path for future car telemetry, not a primary project goal.

## Documentation

- [Car PCB: bench findings](docs/bench-findings.md) — physical measurements and continuity tests.
- [Transmitter](docs/transmitter.md) — working hardware, wiring, firmware and ROS 2 interface.
- [Radio protocol](docs/radio-protocol.md) — known packet formats, binding and timing.
- [Experiment history](docs/experiments.md) — successful and failed approaches, why decisions were made, historical code links.
- [External research](docs/external-research.md) — datasheets, SDKs and existing implementations.
- [Design notes](docs/design-notes.md) — future work and unverified ideas.

## Original next steps (2026-12-12)

1. Preserve the stock firmware if readable: verify SWD pins, connect non-destructively, identify the MCU and attempt a flash dump before any erase.
2. Develop and validate PAN7420 firmware, including safe startup and actuator control.
3. Implement a scheduled command/response link with real car telemetry; measure turnaround, packet loss and failsafe behavior.

## Related projects

- [racing43](https://github.com/MichaelShulga/racing43) — executable transmitter firmware, ROS 2, calibration and driving code.
- [autonomous-racing](https://github.com/MichaelShulga/autonomous-racing) — research tasks, dynamics, MPC/RL and driving experiments.

This repository records engineering knowledge; executable code stays in racing43. Historical implementation links use commit SHAs.

**Verified** means observed on hardware (including owner-reported results); **implemented** means present in code without necessarily having a physical validation record; **external** means documented by a linked source; **hypothesis** means not established.
