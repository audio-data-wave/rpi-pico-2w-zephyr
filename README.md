# 🧪 Spike: Zephyr on the Raspberry Pi Pico 2W

> [!CAUTION]
> ## 🛑 Zephyr v4.5.1 cannot use Bluetooth on the Pico 2W
>
> **Do not choose the Pico 2W for a Zephyr project that needs BLE.** 🚫 This repository is a finished
> proof of concept, kept as a record. Do not build a product on it.

## 📋 Result (2026-12-28)

| Capability | Result |
| :--- | :--- |
| 🔨 Build and flash Zephyr | ✅ Works. LED blink not yet confirmed by eye |
| 📡 BLE | ❌ **Not available**: Zephyr has no driver for this board's Bluetooth connection |
| 📶 WiFi | ⚪ Not tested. Zephyr includes a driver |
| 🎤 Microphone input (ADC) | ⚪ Not tested |

## 🔍 Why BLE does not work

- The board's radio chip (CYW43439) carries Bluetooth over the **same SPI bus as WiFi**.
- Zephyr's Bluetooth driver for this chip only supports a **UART** connection, which this board does not have.
- **No setting fixes this.** Enabling Bluetooth options in `prj.conf` does not add the missing driver.

The gap is in Zephyr, not in the hardware. We found it by reading the Zephyr source and
[Zephyr issue #111811](https://github.com/zephyrproject-rtos/zephyr/issues/111811), not by running a BLE test.

## 🧭 What to do instead

- **Need Zephyr and BLE?** Pick a board whose Bluetooth is listed as supported in the
  [Zephyr board documentation](https://docs.zephyrproject.org/latest/boards/index.html). Run a BLE sample on it before
  committing to it.
- **Must use the Pico 2W with BLE?** Use the Raspberry Pi Pico SDK instead of Zephyr, and review its Bluetooth licence
  terms first.
- **Thinking of the unmerged community drivers?** They exist, but we have not tested them, and you would have to
  maintain them yourself. See [ADR-002](docs/adr/002-ble-transport-on-pico-2w.md).

🔄 **Revisit only if** issue #111811 is closed by a merged driver that ships in a Zephyr release.

## Components List

| Component | Price |
| :--- | :---: |
| [Raspberry Pi Pico 2W (soldered pins)](https://www.optimusdigital.ro/en/raspberry-pi-boards/13534-raspberry-pi-pico-2w-cu-header-de-pini-5056561803982.html?search_query=pico&results=45) | ~46 lei |
| [400p HQ Breadboard](https://www.optimusdigital.ro/en/breadboards/44-400p-hq-breadboard.html?search_query=breadboard&results=187) | ~5 lei |
| [Amplificator de microfon, Cu microfon, 20 Hz - 20 KHz, THD scazut, Mov, Negru, Alb](https://www.emag.ro/amplificator-de-microfon-cu-microfon-20-hz-20-khz-thd-scazut-mov-negru-alb-5904162800209/pd/D97HKLMBM/?ref=history-shopping_419251505_116388_1) | ~30 lei |
| [Cablu USB 2.0 A - micro USB HAMA 200607, 0.75m, negru](https://altex.ro/cablu-usb-2-0-a-micro-usb-hama-200607-0-75m-negru/cpd/CAB200607/) | ~30 lei |
