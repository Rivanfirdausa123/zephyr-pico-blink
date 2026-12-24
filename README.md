# Pico Blink

Blinks the on-board LED of a Raspberry Pi Pico using Zephyr RTOS. The LED
toggles every 200 ms.

Based on the `blinky` sample from the Zephyr project. Built with Zephyr 3.7.2
and Zephyr SDK 0.16.9.

## Build

From a Zephyr workspace with the Python virtual environment active:

```bash
west build -p always -b rpi_pico -d build .
```

If this folder is outside the workspace, set `ZEPHYR_BASE` to your Zephyr
source directory first.

## Flash

1. Hold BOOTSEL while plugging in the USB cable.
2. Release the button once the `RPI-RP2` drive shows up.
3. Copy the firmware:

```bash
cp build/zephyr/zephyr.uf2 /media/$USER/RPI-RP2/
```

## Changing the speed

Edit `SLEEP_TIME_MS` in `src/main.c` and build again. A smaller value blinks
faster.

The Pico W is not supported, since its LED is wired to the Wi-Fi chip.

## License

Apache-2.0
