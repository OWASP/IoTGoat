# 0004: Reference board: Raspberry Pi Zero 2 W

- **Status:** Decided
- **Date:** 2026-12-13
- **Deciders:** IoTGoat project leaders
- **Discussion:** the v2 RFC issue

## Context

Alongside QEMU, v2 needs one physical ARM board for the hardware challenges. It should be the simplest option: cheap, easy to buy, supported by a maintained Yocto layer, with a serial console and Bluetooth Low Energy for the pairing challenge.

## Decision

Raspberry Pi Zero 2 W, built as the `raspberrypi0-2w-64` machine from the official `meta-raspberrypi` Yocto layer.

- Quad-core 64-bit Arm Cortex-A53 at 1 GHz, 512 MB RAM
- Wi-Fi and Bluetooth LE built in, so the BLE challenge runs on real radio
- About $15 list price; $17 to $21 at retailers, more with headers soldered
- Raspberry Pi lists it in production until at least January 2028
- v1 already supported a Raspberry Pi (the Pi 2), so the community knows the family

## Learner kit (about $35)

| Item | Why |
| --- | --- |
| Raspberry Pi Zero 2 WH (headers soldered) | The device |
| microSD card | Holds the IoTGoat image |
| 5 V micro-USB power supply | Power |
| 3.3 V USB-to-serial adapter | The serial-console challenge |

## Consequences

- The serial console uses the header's UART pins. v2.0 is serial-console only; JTAG may come later (decision 0006).
- 512 MB of RAM limits the on-device AI model's size; it must also run in QEMU, so this is acceptable.
- Every hardware challenge must also work in QEMU, so learners without a board are never blocked.

## References

- [meta-raspberrypi supported machines](https://meta-raspberrypi.readthedocs.io/en/latest/layer-contents.html)
- [Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)
