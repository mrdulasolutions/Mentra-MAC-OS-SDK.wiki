# Developer Workbench

**Mentra Developer Workbench** is the official sample Mac app in this repository. It exercises the public SDK against real hardware.

## Open the project

```bash
cd Examples/MentraDeveloperWorkbench
xcodegen generate
open MentraDeveloperWorkbench.xcodeproj
```

Run scheme **Mentra Developer Workbench**. Bundle ID: `com.mentra.developer-workbench`.

## Tabs

| Tab | Purpose |
|-----|---------|
| Connect | Scan, pair, reconnect, model picker |
| Capabilities | Feature matrix for connected or selected model |
| Wi‑Fi | Mac SSID, glasses scan, provision |
| Display | Text and dashboard (G2 / NIMO) |
| Stream | WHIP URL and start/stop (Live) |
| Media | Photo, video, gallery |
| Audio | Mic, VAD, volume |
| Lighting | RGB LED |
| Device | Gallery mode, hotspot, ADB |
| System | Version, OTA, forget device |
| Logs | SDK `didLog` stream |

## Connect flow

1. Confirm Bluetooth is on (status row).  
2. Choose glasses model → **Scan**.  
3. Select device → **Connect**.  
4. While connected, scan UI is hidden; use **Disconnect** to pair another unit.

## WHIP streaming

The workbench starts the glasses publisher via the SDK. You must run a **WHIP receiver** on your Mac (GStreamer, ffmpeg, or your app) at the URL on the Stream tab, on the same LAN as the glasses.

## Not a second SDK

All behavior comes from `MentraBluetoothSDK`. Copy patterns from `GlassesViewModel.swift` into your app; do not duplicate BLE logic.
