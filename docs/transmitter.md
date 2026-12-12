# Working PC transmitter

Status as of 2026-12-12. The reference implementation is racing43 main at [d1f7e61d](https://github.com/MichaelShulga/racing43/commit/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0).

## Hardware

```text
PC / ROS 2
  | native USB CDC
XIAO ESP32-S3
  | 3-wire SPI
XN297LBW on donor Jiabaile 1:43 handset PCB
  | 2.4 GHz
Jiabaile 1:36 / stock PAN7420 firmware
```

The donor handset originally had a separate PAS11A SOP-16 MCU. The owner removed it. Keep the existing radio crystal, RF components, PCB antenna and regulator. Owner measurements: approximately 5 V board input; 3.3 V at both original MCU and radio; digital lines connected directly.

| XIAO pin | Donor PCB connection |
|---|---|
| 5V (USB powered) | Original ~5 V board input, before regulator |
| GND | Common ground (XN297LBW pin 7) |
| D0 / GPIO1 | CSN (XN297LBW pin 1) |
| D8 / GPIO7 | SCK (XN297LBW pin 2) |
| D10 / GPIO9 | Bidirectional DATA (XN297LBW pin 3) |
| D9 / GPIO8 | Not used |

XN297LBW pin 4 VDD remains powered by the donor board's 3.3 V rail. Do not feed 5 V into it or connect the donor battery simultaneously with USB power. Ensure the old MCU is disconnected from the bus, and check VDD after modifications. No level shifter is needed for the observed 3.3 V signals.

Sources: [XIAO pinout](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/), [Panchip XN297L specification](https://www.panchip.com/static/upload/file/20220915/1663227068200329.pdf), [bench test wiring](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/firmware/jiabaile36_xn297_test/README.md).

## Driver details

[Current Xn297lbw.h](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/firmware/jiabaile36/Xn297lbw.h) is the authoritative code.

- Software three-wire SPI, MSB first, with DATA released to input before the final falling edge of a read command.
- Reset sequence and SPI register/address read-back during initialization.
- 1 Mbps analog settings taken from [IOsetting's XN297LBW example](https://github.com/IOsetting/py32f0-template/tree/main/Examples/PY32F0xx/LL/GPIO/XN297LBW_Wireless).
- Native scrambling and hardware radio CRC; fixed payload, auto-ACK disabled in the current stock-car implementation.
- CE controlled through SPI commands; no separate CE GPIO.
- SOP-8 initialization: 10 ms oscillator settling with CE enabled and TX FIFO empty. On TX, CE is enabled before loading the payload; wait 1.2 ms before polling STATUS; change channel in standby I. These precautions reflect [Panchip's SOP8 guidance](https://bbs.panchip.com/forum.php?mod=viewthread&tid=8269) and the existing implementation.
- RX functions exist, but the current control loop does not invoke them for car telemetry.

The [standalone test firmware](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/firmware/jiabaile36_xn297_test/README.md) includes SPI initialization checks, drive/steering tests, stock-profile tests and passive handset RX tests. Its local TX counters only establish transmission, not reception by the car. Use observed steering/motor behavior to confirm control.

## Current firmware and host interface

[Build / wiring README](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/firmware/jiabaile36/README.md), [firmware](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/firmware/jiabaile36/jiabaile36.ino), [ROS bridge](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/nodes/xiao.py), [command mapping](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/core/jiabaile36.py).

```sh
arduino-cli compile --fqbn esp32:esp32:XIAO_ESP32S3:USBMode=hwcdc,CDCOnBoot=default firmware/jiabaile36
```

Native USB Serial/JTAG CDC, not a CH340 bridge and not the earlier HID implementation. Host uses Python rclpy + pyserial. The nominal 115200 baud setting is not a physical UART bottleneck in this path.

Both directions use a three-byte frame:

```text
[0x06, steering_code, throttle_code]
```

ROS input: /cmd_vel (linear.x throttle, angular.z steering, both normalized to -1..+1). The host clips finite commands, converts steering to 127 + round(63*u), throttle to 128 + round(32*u). Invalid non-finite commands become neutral. The firmware retains the latest valid command, schedules radio slots locally with esp_timer_get_time, and uses neutral after 120 ms without a valid USB command. Three consecutive drive TX errors disable radioReady in the current code.

After a local TX_DS, the firmware can return the three-byte frame. The host publishes /actuation/command as TwistStamped, timestamped when the host reads the report. It is NOT car telemetry, NOT an ACK, and NOT an RF reception or actuator timestamp. The 1 ms host polling timer and USB buffering are additional sources of report timing uncertainty; reports can be overwritten when USB is busy.

Current manual control uses a separate ESP32-C3 BLE controller (ROS joy/teleop), or a keyboard. [Launch commands](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/COMMANDS.md), [teleop settings](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/configs/jiabaile36_teleop.yaml).

## Timing

| Quantity | Value / evidence |
|---|---|
| Drive slot | 8.205 ms (~121.88 Hz), implemented |
| Wait for next slot | 0–8.205 ms nominal, mean 4.1025 ms if independent arrival; excludes host/processing jitter |
| USB status RTT | Median 0.97 ms, p95 1.30 ms (120 idle requests, historical CDC implementation) |
| Quiet time after TX FIFO load | 1.2 ms, implemented |
| RX→TX→RX | Up to 2.5 ms in historical simulation only |
| End-to-end command-to-motion | Not measured here |

See [historical timing notes](https://github.com/MichaelShulga/racing43/blob/3249c88aab67d99e61ed388ddd5337e38c084de3/firmware/jiabaile36/README.md) and [experiment history](experiments.md). Historical HID/relay/nRF24 implementations should not be confused with the current CDC driver.

## Car-side telemetry

Not implemented. The current driver disables auto-ACK and the stock car is not documented as returning telemetry. A custom PAN firmware and a coordinated command/response protocol are future work. See [design notes](design-notes.md).
