# FAQ

**Can I use other cities or time zones?**
Yes. Change `TZ_UK` and `TZ_IN` to any POSIX time zone string (a POSIX TZ database lists them). Also change the on-screen labels in the sketch. The big clock is the "IN" zone and the card is the "UK" zone, so swap them to taste.

**Does it work without WiFi?**
It needs WiFi at boot to get the time. After that it keeps time on its own and re-syncs automatically when a network returns. Notifications only update while connected.

**Will it work on a different display?**
Possibly, with a matching `User_Setup.h`. The layout is hard-coded for 320x240 landscape, so other resolutions need layout changes.

**Why PHP and not MQTT or a cloud service?**
A single PHP file runs on almost any cheap host, needs no database or broker, and any system that can make an HTTP request can use it.

**Why does the sketch skip TLS certificate checks?**
`setInsecure()` keeps CPU and memory use low on the ESP32. The data is a short notification line. If you want stricter checks, pin your server's CA certificate.

**Why 80 MHz?**
It is plenty for this job and keeps the board cooler and lighter on power for 24x7 running.

**Is it safe to leave on all the time?**
That is the design goal. The backlight dims at night, WiFi settings are not written to flash, and the sketch restarts itself if memory stays low. It also keeps the right time while offline.

**Why is there no automatic reboot?**
It is available as `DAILY_REBOOT`, but off by default. A reboot while WiFi is down would leave the screen waiting for a network until one returns.

**Can I add more WiFi networks?**
Yes, add lines to `WIFI_LIST`. The clock joins the strongest known network in range and re-picks if the signal stays weak.

**How do I change the night dimming hours?**
Edit `NIGHT_START`, `NIGHT_END`, `BRIGHT_DAY` and `BRIGHT_NIGHT` near the top of the sketch. Hours are in IST.

**Emoji in notifications?**
Not supported. Only printable ASCII is displayed.
