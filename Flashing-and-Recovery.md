# Flashing and Recovery

Waveshare ESP32-C5-Touch-LCD-3.5, chip rev v1.2. Everything here is hardware-verified unless marked otherwise. Deep detail lives in [HARDWARE-FINDINGS.md](https://github.com/slickrick773/ESP32-C5-BSP/blob/main/docs/HARDWARE-FINDINGS.md).

## TL;DR
- **Everyday dev:** `pio run -e <env> -t upload` over native USB.
- **Big images stall or fail mid-write:** use [`tools/c5flash`](https://github.com/slickrick773/ESP32-C5-BSP/tree/main/tools/c5flash).
- **Dark screen after a flash:** read the ROM log *before* touching display code. It's almost always the flash-mode trap below.

## Port and console
- One native **USB-Serial-JTAG** port, **115200**. No USB-UART bridge chip.
  - macOS `/dev/cu.usbmodem*` · Linux `/dev/ttyACM*`
- Arduino `Serial` only lands on that port with `-DARDUINO_USB_CDC_ON_BOOT=1`. Without it, your logs go to UART0 on a header pin and the USB port looks silent.
- **Never put a UART on GPIO13/14.** Those pins are the USB D-/D+ lines. The board drops off USB and auto-download breaks.
- Reading logs: `python3 -m serial.tools.miniterm <port> 115200`. For scripts, use pyserial; `pio device monitor` needs a TTY.

## Entering download mode
Auto-reset depends on the running firmware:
- **Hands-free:** on firmware that leaves USB alone, esptool `--before usb-reset` enters download mode with no buttons (flashed dozens of times this way).
- **When it won't:** a build that hijacks **GPIO13/14** (a UART GPS — the case on upstream `develop`) kills native USB, so esptool fails with `No serial data received`. Then do it by hand: hold **BOOT**, tap **RST**, release **BOOT**.
- **Tip:** run the board through a **powered USB hub**. Unplugging the host cable then isn't a cold boot, so the board stays up for the next flash.

## c5flash: why it exists
On rev v1.2 over native USB:
- The **esptool stub crashes** (at baud change and on reads), so everything runs on the ROM loader (`--no-stub`).
- The ROM loader **stalls deterministically at fixed addresses** on large transfers (`Packet content transfer stopped` / `chip stopped responding`). It's the same block every time, so it's not the cable.
- A single large erase (~2 MB) drops USB; 512 KB erases are fine.

`c5flash` keeps every operation small and retries only the failing piece:

```
./c5flash.py write <addr> <file> [<addr> <file> ...]   # 512 KB segments, retry, then verify-flash
./c5flash.py read  <start> <end> <out.bin>             # 64 KB windows, 4 KB fallback
./c5flash.py info                                      # chip type + base MAC
```

Full image, no buttons, about 33 s:

```
./c5flash.py write 0x0 bootloader.bin 0x8000 partitions.bin 0xe000 boot_app0.bin 0x10000 app.bin
```

- Needs Python 3 + **esptool 5.x** (`pip install esptool`, or set `C5FLASH_ESPTOOL`).
- Overrides: `C5FLASH_MODE`, `C5FLASH_FREQ`, `C5FLASH_SIZE`.
- Status: **write + verify** is well exercised. **read** works but is less proven.

## The flash-mode trap (dark screen on every build)
Writing the bootloader at `0x0` with `--flash-mode keep` leaves a **bad flash-mode byte** in the image header. The ROM rejects it:

```
invalid header: 0x....
```

That triggers an `ets_flash_boot` assert and a watchdog reboot loop. The app never runs, so **every build looks like a display bug.**

**Fix:** always write with explicit **`--flash-mode dio --flash-freq 80m`**. `c5flash` does this by default. If you drive esptool yourself, pass them on every write that touches `0x0`.

## Dark-screen triage, in order
1. **Read the console at 115200.**
   - `invalid header` / boot loop → it's the flash-mode trap. Reflash with explicit mode.
   - No output at all → check `ARDUINO_USB_CDC_ON_BOOT`, and make sure nothing claims GPIO13/14.
2. **App logs run but the panel is black (backlight on) right after a USB reset** → the **NeoPixel on GPIO27** (= I²C SDA) corrupts the bus on reset. Disabling NeoPixel (Marauder [#1665](https://github.com/justcallmekoko/ESP32Marauder/pull/1665)) fixes it. Press **RST** to clear a stuck panel in the meantime.
3. **Panel black on a USB→battery power switch** → a *separate* symptom, cause still unverified (power-rail dip suspected; #1665 isn't confirmed to cover it). Press **RST**.
4. Only after those check out, start suspecting display/SPI init.
