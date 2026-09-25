# Entitlements and privacy

## Required entitlements (typical sandboxed Mac app)

| Entitlement | When |
|-------------|------|
| `com.apple.security.device.bluetooth` | Always |
| `com.apple.security.network.client` | OTA, streams, HTTP uploads |
| `com.apple.security.device.audio-input` | Microphone features |
| Location (when using Wi‑Fi SSID on Mac) | Workbench uses location for SSID; follow Apple guidelines |

Example: see `Examples/MentraDeveloperWorkbench/MentraDeveloperWorkbench/MentraDeveloperWorkbench.entitlements`.

## Info.plist usage descriptions

Add human-readable strings for:

- Bluetooth (`NSBluetoothAlwaysUsageDescription` or macOS equivalent)  
- Microphone if you capture audio  
- Local network if you document LAN streaming  

## Privacy manifest

The SDK bundle includes `PrivacyInfo.xcprivacy` declaring UserDefaults API use (`CA92.1`). Your app may need its own privacy manifest for App Store / notarization.

## Sandbox

If App Sandbox is enabled, all of the above entitlements must be explicitly granted in the target.
