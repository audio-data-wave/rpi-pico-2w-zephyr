# ADR-001: Provision WiFi credentials over BLE and store them encrypted in flash

## Status

Proposed. Depends on [ADR-002](002-ble-transport-on-pico-2w.md): Zephyr v4.5.1 has no working Bluetooth on this board.

## Date

2026-12-28

## Context

The audio node needs a WiFi network name (SSID) and password. The user sets them from a phone, for example with the
nRF Connect app. They must survive restarts, be stored securely, and be replaceable only at boot.

Facts that shape the design, checked in the Zephyr v4.5.1 source unless noted:

- **Persistent storage is flash.** The board has 4 MB of flash outside the RP2350 chip. The default partition table
  gives all of it to code, so a storage partition must be added.
- **Zephyr's `wifi_credentials` library does not fit.** Its Settings backend stores the password unencrypted. Its PSA
  backend requires TF-M, and Zephyr defines no TF-M target for this board.
- **Zephyr's `secure_storage` subsystem encrypts and authenticates data** (AES-GCM by default). Its built-in key
  providers derive the key from a device ID or an entry ID, and Zephyr itself labels both "not secure".
- **`BOOTSEL` cannot be the "change WiFi" button.** Holding it at power-on starts the ROM flash mode, not our
  application.
- **The board has no screen or keypad**, which limits how a phone can prove it is talking to the right device.

## Decision

### Boot flow

1. Read the stored credentials and the provisioning pin.
2. If there are no valid credentials, or the pin is connected to GND, enter **provisioning mode**.
3. Otherwise enter **normal mode**: connect to WiFi. Bluetooth stays off, so credentials cannot be changed.

Provisioning mode ends with a restart, so BLE and WiFi traffic never run at the same time.

If provisioning was forced by the pin and nothing is saved within 5 minutes, the board restarts and the old
credentials stay valid. The pin must be released first, otherwise provisioning starts again.

### Overwriting credentials

Connect one GPIO pin (proposed: GP15) to GND with a button or jumper wire while the board powers on. This requires
physical access and is only checked at boot.

### Main loop

The main thread runs a `while (1)` loop that **sleeps until an event arrives** (connected, value written, save
requested, timeout). It does not poll, because Zephyr delivers BLE writes through callbacks.

### BLE interface

One custom GATT service. Every characteristic requires an encrypted link with an authenticated pairing.

| Characteristic | Access | Content |
| :--- | :--- | :--- |
| SSID | Write | 1 to 32 bytes |
| Password | Write only | 8 to 63 characters, or empty for an open network |
| Command | Write | `0x01` = validate and save |
| Status | Read, notify | Idle, saved, invalid SSID, invalid password, storage error |

- New values stay in RAM until the save command. SSID and password are then written as **one record**, so a power cut
  cannot leave a new SSID paired with an old password.
- The password can never be read back over BLE and is never logged.
- Status reports that values were saved, not that the network accepted them. A wrong password only shows up after the
  restart.

### Pairing

Use LE Secure Connections only, with a random 6-digit passkey for each pairing, shown on the serial console. The phone
asks for the passkey. Exposing the console over USB would avoid a separate UART adapter.

### Storage

- Reserve the last 64 KB of flash as a storage partition and shrink the code partition to match.
- Save the record with the PSA Internal Trusted Storage API, provided by `secure_storage`.
- Remove `CONFIG_TEST_RANDOM_GENERATOR` from `prj.conf`. Encryption and pairing must use the RP2350 hardware random
  number generator, which Zephyr supports.

"Stored securely" has two levels:

| Level | Encryption key | Protects against | Does not protect against |
| :--- | :--- | :--- | :--- |
| **1: development** | Derived from the device ID | Reading the password directly from a flash dump | Anyone with the board who derives the key |
| **2: deployment** | Random, in RP2350 one-time-programmable (OTP) memory, with signed boot | Also a stolen board, subject to review | To be defined in its own ADR |

This ADR proposes **level 1 now** and level 2 before any board leaves our control. OTP writes are permanent and a
mistake can make a board unusable, so level 2 needs its own ADR and a spare board.

## Alternatives Considered

### How to trigger an overwrite

- **Provisioning window at every boot** (for example 60 seconds): needs no extra parts. Rejected because every power
  cut opens the device to anyone in radio range and delays normal start.
- **Several quick power cycles**: needs no extra parts. Rejected because an unstable power supply can trigger it.
- **Erase and reflash over `BOOTSEL`**: always available as a last resort, but not a user flow.

### How to pair

- **"Just Works" pairing** (no passkey): simplest. Rejected because it does not prevent a nearby attacker from
  impersonating the device and capturing the password.
- **Fixed passkey printed on a label**: no console needed. Rejected for now because a fixed passkey can be learned by
  an attacker over repeated pairing attempts.

### Where to store

- **Settings subsystem or `wifi_credentials`, unencrypted**: least code. Rejected because it does not meet the "stored
  securely" requirement.
- **Credentials compiled into the firmware**: rejected because users cannot change them.

## Consequences

- Changing the network requires physical access, a restart, and the serial console for the passkey.
- Restarting between BLE and WiFi avoids running both radios together, at the cost of no immediate feedback on a wrong
  password.
- Level 1 must not be described as protection against a stolen board.
- Flash storage may keep old encrypted records until their area is erased. Overwriting is not guaranteed deletion.
- Replacing the storage key later (level 1 to level 2) makes stored credentials unreadable, so users must provision
  again.
- Passwords longer than the default BLE packet need a larger MTU or long writes. This must be tested from a phone.

## Open Questions

1. Is a button or jumper wire on GP15 acceptable, and is that pin free in the final wiring?
2. Can the user see a serial console during setup? If not, the pairing method must change.
3. Is level 1 storage enough for this stage?
4. Is WPA2/WPA3-Personal enough, or are enterprise networks (user name or certificate) needed?
