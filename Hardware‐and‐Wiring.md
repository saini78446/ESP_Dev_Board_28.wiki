# Hardware and Wiring

## Tested setup

- ESP32 dev board with an integrated 2.8" 240x320 ST7789 SPI TFT
- Display used in landscape (rotation 1, so the screen is 320x240)
- 5V USB power

If you use a different board or display, the pins and driver in `User_Setup.h` must match your hardware. The layout in the sketch is written for a 320x240 landscape screen.

## Pins (from the repo's `User_Setup.h`)

| Signal | GPIO |
|--------|------|
| MISO | 12 |
| MOSI | 13 |
| SCLK | 14 |
| CS | 15 |
| DC | 2 |
| RST | none (-1) |
| Backlight | 21 (PWM dimmed by the sketch) |

SPI runs at 40 MHz. The colour order is BGR.

## Display driver settings that matter

- `ST7789_DRIVER`, 240 x 320
- Fonts enabled: `LOAD_GLCD`, `LOAD_FONT2`, `LOAD_FONT4`, `LOAD_FONT6`, `LOAD_FONT7`, `LOAD_FONT8`. Without them the screen shows lines and no text.
- Do not define both `TFT_INVERSION_ON` and `TFT_INVERSION_OFF`. The sketch sets inversion itself with `INVERT_DISPLAY`.

## Power and placement tips

- Use a decent 5V USB supply (1A or better). Weak chargers cause random resets and WiFi drops.
- Leave some airflow around the board. It runs cool at 80 MHz, but an airtight box will still warm up.
- The backlight is the part that ages, which is why the sketch dims it at night.
