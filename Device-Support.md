# Device support

Capabilities vary by glasses model. Gate your UI the way the [Developer Workbench](../Examples/MentraDeveloperWorkbench/) does with `GlassesCapabilities`.

## Summary matrix

| Feature | Mentra Live | G2 / Even | NIMO | Frame |
|---------|-------------|-----------|------|-------|
| BLE connect | Yes | Yes | Yes | Limited / stub |
| HUD `displayText` | No | Yes | Yes | Stub |
| Dashboard | No | Yes | No | — |
| Wi‑Fi provision | Yes | No | No | — |
| WHIP stream | Yes | No | No | — |
| Photo / video | Yes | Varies | No | — |
| RGB LED | Yes | No | No | — |
| Mic / LC3 | Yes | Yes | Yes | — |
| OTA | Yes | Varies | Varies | — |

Always check `GlassesRuntimeState` and thrown errors at runtime — firmware revisions can extend behavior.

## Scan model picker

Use the correct `DeviceModel` when scanning:

- `.mentraLive` — Live, K900 naming (`MENTRA_LIVE_*`, `XyBLE_*`, …)  
- `.g2` — G2 / Even  
- `.nimo` — NIMO  
- `.frame` — experimental  

## macOS discovery

On Mac, BLE advertisements may not populate `CBPeripheral.name` until after connect. The SDK resolves **local name** from advertisement data for Mentra Live discovery.

## One host at a time

Disconnect glasses from the Mentra iPhone app before connecting from your Mac — only one BLE central session is practical for development.

## Reference

Workbench **Capabilities** tab mirrors this matrix for manual QA.
