# Experiment history

Reconstructed on 2026-12-12 from the owner's bench reports and racing43 Git history. Dates below are dates of reports or commits, not necessarily the exact start of each experiment. Raw SDR captures, radio loss logs and original timing samples were not available in the reviewed repositories.

## 2026-11-25 — PCB reverse engineering

The main signals of the PAN7420 car board were traced, including motor inputs, servo, lights, power HOLD, battery ADC and probable IMU bus. See [bench findings](bench-findings.md). This made reflashing the existing MCU preferable to replacing the entire board. SWD access and flash read protection remain unverified.

## By 2026-12-04 — XIAO ESP32-S3 + nRF24L01+ Mini

**Goal:** establish direct PC control and a radio path suitable for eventual bidirectional car telemetry.

**Observed:** binding and driving the stock 1:36 car worked using nRF24L01+ with software XN297-compatible framing. Receiving the stock handset did not work. The handset was used as an available source of RF packets to test reception; receiving the handset itself was a bonus, not a requirement.

**SDR:** the owner reported that the agent decoded handset transmissions using SDR and measured frequency deviation of approximately ±300 kHz. No raw IQ data, measurement procedure, or numeric RX statistics were found in the reviewed repositories.

**Hypothesis:** the stock signal's wider GFSK deviation may be outside the practical reception capability of the nRF24L01+ in its 1 Mbps mode. This is not a proven causal diagnosis; preamble/address synchronization, configuration, receiver implementation and other PHY differences were not conclusively excluded.

**Decision:** use a native XN297-compatible transceiver for a stronger basis for future telemetry. Do not interpret the transition as a failure of nRF24 TX or as a project requirement to receive a handset. Nor does it prove nRF24 cannot receive a deliberately compatible custom signal from a reflashed PAN.

Historical implementation: [Radio.h](https://github.com/MichaelShulga/racing43/blob/3249c88aab67d99e61ed388ddd5337e38c084de3/firmware/jiabaile36/Radio.h), [README and build flag](https://github.com/MichaelShulga/racing43/blob/3249c88aab67d99e61ed388ddd5337e38c084de3/firmware/jiabaile36/README.md), [snapshot commit](https://github.com/MichaelShulga/racing43/commit/3249c88aab67d99e61ed388ddd5337e38c084de3). This code uses 4 MHz hardware SPI, software XN297 framing/CRC and a raw RX capture path; the existence of RX code is not proof of working reception.

## 2026-12-04–05 — Native XN297LBW donor board

**Goal:** use a radio with native XN297 packet handling without designing a new 2.4 GHz PCB.

**Observed by owner:** Jiabaile 1:43 non-gyro handset PCB contains XN297LBW (SOP-8), its crystal and antenna, and a separate PAS11A MCU (SOP-16). The board is powered at approximately 5 V; both ICs operate at 3.3 V. CSN/SCK/DATA connect directly between the ICs. The owner removed PAS11A.

**Result:** direct PC control of the stock 1:36 works with XIAO + the donor board. Native XN297 packet handling replaces software emulation. Handset reception also worked, according to the owner.

**Implementation:** three-wire SPI is bit-banged; the radio performs scrambling and RF CRC. The SOP-8 part has specific CE/standby and no-SPI-during-TX requirements; see [transmitter](transmitter.md).

Sources: [standalone hardware test](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/firmware/jiabaile36_xn297_test/README.md), [working driver](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/firmware/jiabaile36/Xn297lbw.h).

## 2026-12-05 — Handset relay experiment (not retained)

**Goal:** optionally reuse the stock handset as a manual input device while the PC/XIAO controls the car.

**Implementation:** a single XN297LBW alternated between RX of the handset and TX of commands to the car. RX used one of the handset's three hopping channels (nominal fresh sample every 24.615 ms); TX continued every 8.205 ms. The relay code aligned its schedule with the incoming packets, adjusted phase and attempted reacquisition after loss. Expected rates in the historical README were about 41 RX/s and 122 TX/s, not measured success rates. RX→TX→RX up to 2.5 ms was a simulation result, not a measured physical turnaround.

**Observed failure (owner):** handset packets were lost during interruptions in reception while the radio was transmitting. The relay was not a satisfactory manual control solution. No measured loss percentage or gap distribution was preserved.

**Decision:** stop relying on simultaneous handset reception and car command transmission on one radio for manual control. Use a separate BLE controller (ESP32-C3) or keyboard through ROS 2.

This failure does not invalidate XN297LBW for future car telemetry. The handset and dongle used independent schedules; with custom firmware at both ends a response window can be deliberately reserved. Such a scheduled bidirectional link is still untested.

Historical source: [relay implementation and timing notes](https://github.com/MichaelShulga/racing43/blob/3249c88aab67d99e61ed388ddd5337e38c084de3/firmware/jiabaile36/README.md), [Link.h](https://github.com/MichaelShulga/racing43/blob/3249c88aab67d99e61ed388ddd5337e38c084de3/firmware/jiabaile36/Link.h).

## 2026-12-05–06 — USB HID and CDC

An intermediate firmware exposed the received handset as a standard USB HID gamepad (report ID 3) and offered a vendor HID command/report (ID 6, two radio-code bytes). Its README explicitly notes handset packet loss during TX. It is preserved in [5 Dec HID snapshot](https://github.com/MichaelShulga/racing43/blob/40988c17a16838b708698a6ea748f34df161dae0/firmware/jiabaile36/README.md).

The separate earlier CDC implementation documented 120 idle USB status round trips: median 0.97 ms, p95 1.30 ms. These are host↔XIAO measurements, not RF reception or actuator latency. Raw samples are not available here. [Historical timing notes](https://github.com/MichaelShulga/racing43/blob/3249c88aab67d99e61ed388ddd5337e38c084de3/firmware/jiabaile36/README.md).

By 6 Dec, main moved to native USB Serial/JTAG CDC with a three-byte binary frame and a standard ROS teleop pipeline. [CDC integration commit](https://github.com/MichaelShulga/racing43/commit/fcc45da9624bd91265d72e5345ccb646abc0f832). **Reason for switching (owner, confirmed 12 Dec):** firmware uploads with the HID configuration required physically pressing the board's button to enter the flashing mode. With the native USB Serial/JTAG CDC configuration, uploads can be initiated from the host without pressing a button. CDC was chosen for easier firmware iteration, not because HID control failed or was shown to be slower. No controlled HID-vs-CDC latency comparison is available. The current bridge does not receive the stock handset.

## 2026-12-07 — Physical calibration and driving integration

The current [car configuration](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/configs/jiabaile36.yaml) records a 76 mm wheelbase, measured optical markers, a preliminary dynamics fit, and 29 steering/curvature points (mean of two RF measurements per code at target 0.30 m/s). This establishes practical use of the direct control path beyond binding on the bench.

**Reproduction caveat:** the calibration comment specifies speed mode 2, but the current [Protocol.h](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/firmware/jiabaile36/Protocol.h) sends 0x01 (middle speed). The exact calibration firmware/setting needs confirmation before comparing results. Raw calibration runs and successful full MPC laps were not found in the reviewed repositories.

## Outstanding tests at the time of the stock-car experiments

- Non-destructive PAN7420 SWD connection and original flash backup.
- Car-side firmware and actual bidirectional command/telemetry link.
- Measured RX/TX turnaround, loss rate, end-to-end delay, recovery and failsafe.
- Multiple cars and realistic per-car update rates.

A local TX_DS flag is not an ACK from the car. Lack of telemetry from the stock car is not evidence that the radio cannot receive.

## Motor wake and IMU telemetry

On 2026-12-24 three LMS runs lost drive after the first 100 ms command at duty 1/1000. The receiver continued to acknowledge packets. With all wheels lifted, the operator tested 300 → d → 300 → 0 → 300 using [motor_wake.py](https://github.com/MichaelShulga/racing43/blob/116e90ea438aa11f9046478b6b99759f69771366/tools/motor_wake.py). Only d = 1 failed to resume until the explicit zero. Values 0, 2, 3, 5 and 10 worked.

At approximately 24 kHz one timer count lasts about 42 ns. Remote60 generates a first period with at least 601 counts on a traction start from two zero compare registers. A tiny pulse may let the bridge sleep while the nonzero register prevents that start sequence. The sleep state and pin waveform were not measured.

The [firmware revision](https://github.com/MichaelShulga/racing43/commit/116e90ea438aa11f9046478b6b99759f69771366) maps 1 and 2 to zero before the start check on PAN7420. The extra count is a margin. Both stock handset traction paths and XIAO use this rule. Equal XIAO brake inputs use the same threshold. Radio telemetry still reports the transmitted command. The firmware passed emulated motor checks. Repeat the lifted-wheel test with the battery connected before driving.

XIAO uses fixed channel 82 (2482 MHz), with the stock transmitter on 15. The 12-byte reply appends two signed SC7I22 readings from registers 0x0C–0x0F to the original counter, gyro Z, ADC and sequence echo. The 28-byte USB report carries these to ROS. Since [225ed7f](https://github.com/MichaelShulga/racing43/commit/225ed7f7f6f943d8b65ffe7692054393e5511876), ROS includes raw ax and ay in /telemetry. Use both only when ack is true. Sensor axes, scale and independent sample rate still need calibration.

Both devices were backed up, programmed and verified by readback. With the battery disconnected and the car powered from ST-Link, a four-second neutral test returned 1597 matching replies in 1601 attempts with no USB sequence gaps.
