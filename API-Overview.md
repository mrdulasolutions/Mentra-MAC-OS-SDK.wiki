# API overview

All APIs below are on `MentraBluetoothSDK` unless noted. Errors throw `BluetoothSdkError`.

## Connection

| API | Description |
|-----|-------------|
| `scan(model:timeout:onResults:onDiagnostic:onComplete:)` | Returns `ScanSession`; incremental results |
| `startScan(model:)` / `stopScan()` | Imperative scan |
| `connect(to:options:)` | Connect to `Device` from scan |
| `connectDefault(options:)` | Reconnect saved default |
| `disconnect()` / `forget()` | Tear down / clear saved device |
| `getDefaultDevice()` / `setDefaultDevice(_:)` | Persisted pairing target |

`ConnectOptions`: `saveAsDefault`, `cancelExistingConnectionAttempt`, `requiresAncs` (macOS: use `false`).

## State

| Property | Description |
|----------|-------------|
| `state` | `MentraBluetoothState` (glasses + scan + SDK) |
| `glasses` | `GlassesRuntimeState` |
| `scanState` | Active scan + devices |

## Display (G2, NIMO — not Live HUD)

| API | Description |
|-----|-------------|
| `displayText(_:)` / `DisplayTextRequest` | HUD line |
| `clearDisplay()` | Clear HUD |
| `setDashboardContent` / `showDashboard` | Dashboard |

## Wi‑Fi (Mentra Live)

| API | Description |
|-----|-------------|
| `requestWifiScan()` | SSIDs visible to glasses |
| `sendWifiCredentials(ssid:password:)` | Provision |
| `forgetWifiNetwork` / `getSavedWifiNetworks` | Network management |
| `setHotspotState` / `setWifiAdbState` | Device settings |

## Stream & media (Live)

| API | Description |
|-----|-------------|
| `startStream` / `stopStream` | WHIP publisher on glasses |
| `requestPhoto` / video APIs | Camera |
| `queryGalleryStatus` | Gallery |

## Audio & lighting

| API | Description |
|-----|-------------|
| `setMicState` / VAD / volume | Microphone path |
| `rgbLedControl` | RGB LED |

## System

| API | Description |
|-----|-------------|
| Version / OTA helpers | Firmware and updates |
| `configureNativeNotifications` | **Unsupported on macOS** (status API) |

## Delegate (`MentraBluetoothSDKDelegate`)

Required pattern: implement on `@MainActor`. Optional methods have default empty implementations.

Key callbacks: `didUpdateGlasses`, `didDiscover`, `didReceive` (`BluetoothEvent`), `didReceiveMicPcm` / `didReceiveMicLc3`, `didLog`, `didFail`.

See header `MentraBluetoothSDK.swift` and `Events/BluetoothEvents.swift` in the package for the full list.
