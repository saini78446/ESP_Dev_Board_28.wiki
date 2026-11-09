# Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Only a thin line on screen, no text | Fonts not enabled in `User_Setup.h` | Enable `LOAD_GLCD`, `LOAD_FONT2/4/6/7/8` |
| Colours look like a negative (white background) | Inversion set the wrong way | Flip `INVERT_DISPLAY` in the sketch. Remove any `TFT_INVERSION_ON/OFF` defines from `User_Setup.h` |
| Red and blue swapped | Colour order | Toggle `TFT_RGB_ORDER` between `TFT_BGR` and `TFT_RGB` |
| Blank, backlight off | Wrong backlight pin | Check `TFT_BL` in `User_Setup.h` |
| Stuck on "Searching for WiFi..." | Wrong SSID or password, or out of range | Recheck the `WIFI_LIST` block. The router must be 2.4 GHz |
| Stuck on "Syncing time..." | No internet, or NTP blocked | Check the network has internet access and allows UDP port 123 |
| "Time sync failed, retrying..." | NTP timeout | Usually resolves itself. Try another network |
| Bell never lights | Wrong key or URL in `NOTIF_URL`, or nothing pushed | Run `a=list` with the write key to see what is stored, and `a=poll` with the read key to see what the clock sees |
| Push says `forbidden` | Wrong key | Keys in the PHP file and your request must match exactly |
| Message looks cut off | Longer than the bar | It is truncated with `...`. Keep messages short |
| Message has odd characters | Non-ASCII text | The PHP strips non-ASCII because the TFT fonts cannot draw it |
| Clock reads wrong by an hour in UK summer | Outdated TZ string | Keep `TZ_UK` as `GMT0BST,M3.5.0/1,M10.5.0/2` |
| Random resets | Weak power supply | Use a better 5V USB supply and cable |
| Clock frozen after weeks | Should not happen, but memory exhaustion is the usual suspect | The sketch restarts itself on sustained low memory. If it still freezes, open an issue with details |

## Useful checks

- Unplug and replug the board to see the boot sequence: "Searching for WiFi...", "Syncing time...", then the clock.
- Test the server from a browser or `curl` before blaming the firmware.
- If a problem started after changing `User_Setup.h`, undo that change first.
