- Board: Raspberry Pi Pico 2W
- Enable: BLE, TCP stack for a WS application, ADC port for microphone input

## Boot sequence

- **Normal boot**: connect USB without pressing `BOOTSEL`. The board runs the application stored in flash.
- **Flash mode (`BOOTSEL`)**: used to load new firmware.
  1. Disconnect USB.
  2. Hold the `BOOTSEL` button and connect USB, then release the button.
  3. A USB drive named `RP2350` appears. A drive named `RPI-RP2` means the board is a first-generation Pico.
  4. Copy the `.uf2` file to the drive. The board reboots by itself and the drive disappears.

`BOOTSEL` mode is stored in read-only memory, so faulty firmware cannot remove it. See the
[Raspberry Pi Pico documentation](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html).

## WiFi provisioning

**Goal**: the user sets the WiFi network name (SSID) and password from a phone over BLE, for example with nRF Connect.

- **First setup**: with no stored credentials, the board starts in provisioning mode and waits for the user.
- **Persistence**: credentials survive restarts and power loss. They are stored in the board's flash memory.
- **Secure storage**: credentials are encrypted in flash. The password is never logged and cannot be read back over BLE.
- **Secure transfer**: credentials are accepted only over an encrypted, authenticated BLE connection.
- **Overwrite**: credentials can be replaced only at boot, by a deliberate physical action.
- **Failure safety**: an interrupted or invalid update keeps the previous credentials.

**Blocker**: Zephyr v4.5.1 has no Bluetooth driver for the way the Pico 2W connects its radio chip.

Proposed decisions, waiting for review:

- [ADR-001: Provision WiFi credentials over BLE](docs/adr/001-provision-wifi-credentials-over-ble.md)
- [ADR-002: Bluetooth on the Pico 2W](docs/adr/002-ble-transport-on-pico-2w.md)

## Smoke test results

**Goal**: build Zephyr, flash it to the Pico 2W and blink the onboard LED. BLE and WiFi are not tested.

| Check | Result (2026-12-28) |
| :--- | :--- |
| Build `blinky` (since renamed to [`audio-node`](audio-node/)) | Pass: 374,796 B flash, 100,896 B RAM |
| Flash over `BOOTSEL` | Pass: file copied, board left flash mode by itself |
| LED toggles every 0.5 s | **Pending**: needs a visual check |

- **Versions**: Zephyr v4.5.1, Zephyr SDK 1.0.1, west 1.5.0.
- **Board target**: `rpi_pico2/rp2350a/m33_0/w`.
- **LED wiring**: the LED is connected to the CYW43439 WiFi chip, not to an RP2350 pin. The build therefore includes
  the WiFi driver and its firmware, but the application never scans or connects.
- **Logs**: available on the UART pins only. The board does not show up as a USB device while this application runs.
