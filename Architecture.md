# Architecture

## Two layers in this repository

| Layer | Path | Role |
|-------|------|------|
| **SDK** | `Sources/MentraBluetoothSDK/` | Shippable SwiftPM library; BLE, GATT, device models |
| **Developer Workbench** | `Examples/MentraDeveloperWorkbench/` | Reference Mac app; consumes public API only |

Third-party apps should depend only on **MentraBluetoothSDK** and public types — not `DeviceStore`, `Bridge`, or `sgcs/` internals.

## Public entry point

- `MentraBluetoothSDK` — scan, connect, hardware commands, `state` snapshot  
- `MentraBluetoothSDKDelegate` — state, scan, events, mic frames, logs, errors  
- `MentraBluetoothSDKConfiguration` — analytics opt-in (default off)  

## Internal layout (integrators: do not import)

- `sgcs/` — per-model managers (`MentraLive`, `G2`, `Nimo`, …)  
- `DeviceManager` — routes model to SGC  
- `DeviceStore` / `Bridge` — legacy React Native event bridge (still drives state on Mac)  
- `Connection/ScanSession.swift` — scan lifecycle  

## Threading

- SDK facade and delegate: **MainActor**  
- CoreBluetooth callbacks hop to main before mutating connection state  

## macOS vs upstream iOS

| Concern | macOS this repo | Upstream iOS |
|---------|-----------------|--------------|
| Audio | Core Audio / AVAudioEngine | AVAudioSession |
| ANCS connect | Ignored (`requiresAncs: false` default) | Optional |
| Notifications | `configureNativeNotifications` → unsupported | ANCS / relay |
| BLE scan names | `BlePeripheralDisplayName` + local name key | Often `peripheral.name` |

## Upstream

Behavior and wire protocol align with [mentra-bluetooth-sdk-ios](https://github.com/Mentra-Community/mentra-bluetooth-sdk-ios). This repo is a **macOS-only derivative** maintained by M.R. Dula Enterprise, LLC.
