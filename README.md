# TIDAL & HiBy Music — Discord Rich Presence for Android

A full-featured Discord Rich Presence client for Android that syncs playback status from **TIDAL** and **HiBy Music** (including Bit-Perfect mode).

## Features
- 🎵 Support for **TIDAL** and **HiBy Music** players.
- 🖼️ Automatic track cover art fetching and display (iTunes Search API + Discord Proxy).
- ⏱️ Live track progress bar.
- ⏸️ Accurate paused status display without resetting the Rich Presence card.
- 🔗 Quick-search button to find the track on YouTube.
- 🚀 Networking core written in **Go (Golang)** using WebSocket Gateway v10, compiled via `gomobile`.

## Installation
1. Download TidalDiscord-v1.3..apk below.
2. Grant Notification Access in Android settings.
3. Open and log into Discord in your browser on tour PC.
4. Press F12 to open developer options. Navigate to **Network** and set filter **api** here.
Choose any connection, for example **Science** . In **Headers** find **Request headers** and copy **Authorization** token.
5. Paste your Discord Token and tap Save & Connect
   
### Development Notes
This project was built as an experimental bridge between Go (`gomobile`) and native Android APIs. While the native Kotlin components (such as notification listener services) were generated with the help of AI tools, my work focused on designing the architecture, wiring the Go-to-Android bridge, troubleshooting background network/battery restrictions on real devices, and managing the build and release pipeline.

