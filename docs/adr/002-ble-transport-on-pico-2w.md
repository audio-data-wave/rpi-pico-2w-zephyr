# ADR-002: Choose how to get Bluetooth working on the Pico 2W

## Status

Proposed. Blocks [ADR-001](001-provision-wifi-credentials-over-ble.md).

## Date

2026-12-28

## Context

**Zephyr v4.5.1 cannot use Bluetooth on the Pico 2W.** The CYW43439 radio chip carries Bluetooth over the same SPI bus
as WiFi. Zephyr's Bluetooth driver for this chip only supports a UART connection, which this board does not have.

As of 2026-12-28:

- The gap is tracked in [Zephyr issue #111811](https://github.com/zephyrproject-rtos/zephyr/issues/111811), still open.
  Maintainers have not agreed on the design, and the `main` branch has no driver for it either.
- The issue links working but unmerged implementations:
  [tyeth/zephyr#1](https://github.com/tyeth/zephyr/pull/1) and
  [adafruit/zephyr#12](https://github.com/adafruit/zephyr/pull/12). We have not reviewed or run them.
- The issue author reports a 2-hour WiFi and BLE test on a Pico 2W without faults, after four fixes. One fix enables a
  radio setting without which the BLE signal is almost undetectable.

## Decision

Run a **time-boxed proof of concept (2 days)** in `./experiments` that applies one of the unmerged implementations to
Zephyr v4.5.1. Keep it only if all of these pass on our board:

1. nRF Connect finds the board from 2 m away after 10 out of 10 cold starts.
2. The phone pairs with a passkey and writes a 63-character value.
3. WiFi still connects after a restart into normal mode.

If it passes, pin the exact commit and keep our changes as patches until Zephyr supports this officially. If it fails,
return to this ADR and choose between the alternatives below.

## Alternatives Considered

### Raspberry Pi Pico SDK instead of Zephyr

- Pros: Raspberry Pi provides Bluetooth for this board through the BTstack library.
- Cons: drops Zephyr and its storage and security subsystems. The licence terms of BTstack and `libcyw43` need review.
- Fallback if BLE matters more than Zephyr.

### Different hardware

- Pros: a board whose Bluetooth is supported by Zephyr removes the problem.
- Cons: new purchase, and the audio input and WiFi work must be validated again.
- Fallback if Zephyr matters more than the Pico 2W.

### Provision over USB serial instead of BLE

- Pros: needs no radio driver, and access is physical by design.
- Cons: needs a computer and cable, so it does not meet the phone requirement.
- Useful as a temporary path, so WiFi work is not blocked by BLE.

### Wait for official Zephyr support

- Pros: no code to maintain.
- Cons: no agreed design or release date.
- Rejected: it blocks the project for an unknown time.

## Consequences

- We maintain third-party driver patches, and every Zephyr upgrade needs a retest.
- Security fixes for that driver will not arrive through Zephyr releases.
- ADR-001 keeps BLE and WiFi in separate boots, which avoids the shared-bus problems described in the issue.
