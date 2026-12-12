# Jiabaile 1:36 radio protocol

Working stock-car TX profile, as implemented in racing43 [Protocol.h](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/firmware/jiabaile36/Protocol.h). This is adapted from [DIY-Multiprotocol JIABAILE_GYRO](https://github.com/pascallanger/DIY-Multiprotocol-TX-Module/blob/master/Multiprotocol/JIABAILE_nrf24l01.ino). It is not a complete reverse engineering of every stock RF feature.

## Radio and binding

| Parameter | Value |
|---|---|
| PHY / packet mode | 1 Mbps, native XN297L scrambling + RF CRC |
| Payload length | 8 bytes |
| Address length | 4 bytes |
| Drive period | 8205 us (~121.88 Hz) |
| Bind channel | 41 (2441 MHz) |
| Bind address | 14 41 11 13 |
| Bind count | 40 (about 328 ms at the nominal period) |
| XIAO transmitter ID | 57 6E 2F C1 |
| XIAO drive channels | 12 / 32 / 52 (2412/2432/2452 MHz) |
| Recorded stock 1:36 handset ID | 4A B5 1F FD |
| Stock handset drive channels | 15 / 30 / 60 |

The current transmitter ID is advertised at bind, then used as the TX address for driving; it is not an immutable identifier read from the car. Current main sends bind at startup and repeats bind packets between drive slots when time permits. The two profiles above are distinct; do not confuse the donor 1:43 handset PCB with the stock 1:36 handset being tested.

The bind packet contains 4 ID bytes, the second and third hop channels, inverted sum of bytes 0–5, and 0x55. Working profile: `57 6E 2F C1 20 34 F6 55`. The recorded stock bind: `4A B5 1F FD 1E 3C 8A 55`. Source: [bench test README](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/firmware/jiabaile36_xn297_test/README.md).

## Drive payload (current main)

| Byte (zero-based) | Value / meaning |
|---|---|
| 0 | Throttle, 0x60..0xA0; neutral 0x80 |
| 1 | Steering, 0x40..0xC0 accepted; neutral 0x7F |
| 2 | 0x01 (middle speed in current code) |
| 3 | 0xFF (gyro off in current implementation) |
| 4 | 0x94 fixed in current implementation; light/trim flags not fully characterized here |
| 5–6 | 0x00, meaning unknown |
| 7 | Inverted 8-bit sum of bytes 0–6 |

Example neutral payload: `80 7F 01 FF 94 00 00 6C`. This is the application checksum, separate from RF CRC. [Packet unit test](https://github.com/MichaelShulga/racing43/blob/d1f7e61d6134fe3e1555ed31a92c22b5123b4fc0/tests/jiabaile36_protocol.cpp).

The ROS mapping uses steering codes 0x40..0xBE (127 ±63), throttle 0x60..0xA0. The decoder accepts the wider steering range above. Do not assume every possible code or flag has been physically tested.

Historical direct mode used 0x02 in byte 2. The 7 Dec steering calibration comment also says speed mode 2; current code uses 0x01. This discrepancy must be resolved before claiming an exact reproduction of that calibration.

## RF compatibility and open questions

- TX with nRF24L01+ software emulation and native XN297LBW both worked, per owner. The working commands establish XN297-compatible TX interoperability with the PAN7420 car, not identical PHY behavior in every direction.
- The owner reported SDR measurement of stock handset deviation around ±300 kHz. nRF24 reception failed; the wider deviation remains a hypothesis for the failure, not a proven diagnosis. See [experiment history](experiments.md).
- Stock handset reception with XN297LBW worked, but the half-duplex relay lost packets during TX pauses.
- Current stock-car profile uses normal burst and no auto-ACK. No car-originated telemetry protocol is established.
- The 1:43 non-gyro and 1:36 gyro stock handsets did not cross-bind in the owner's tests. This does not establish a different PHY; the packet and binding formats can differ.
- Multiple simultaneously controlled cars, complete light/trim semantics, actual car failsafe and supported custom telemetry modes remain to be tested.
