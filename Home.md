# ESP32 IST + UK Clock

A desk clock built on an ESP32 and a 2.8" ST7789 TFT. India (IST) is the big hero time, the UK (GMT/BST) sits underneath, and a bell turns red when any of your systems pushes a notification to a small PHP endpoint.

![Clock](https://raw.githubusercontent.com/YOUR_USER/esp32-ist-uk-clock/main/IMAGE_B.jpeg)

## Start here

| Page | What's in it |
|------|--------------|
| [[Hardware and Wiring]] | Parts, pin table, power |
| [[Setup Guide]] | Step-by-step from zero to a working clock |
| [[Notification API]] | Pushing, clearing and polling notifications, with examples |
| [[Troubleshooting]] | Symptom → cause → fix |
| [[FAQ]] | Common questions |
| [[Roadmap]] | Ideas and version history |
| [[About Me]] | Who built this and why |

## At a glance

- Two time zones from one NTP-synced UTC clock, automatic UK daylight saving
- Notification bell, count badge and bold red message bar
- Several WiFi networks with automatic re-pick when you change floors
- Night dimming, low-memory self-restart, no flash wear: built for 24x7
- Source, license and dev log: see the main repository README
