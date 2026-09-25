# Production checklist

Use this before shipping a Mac app that embeds **MentraBluetoothSDK**.

## Legal & attribution

- [ ] `LICENSE` and `NOTICE` included in distributions  
- [ ] [licensing-and-attribution.md](licensing-and-attribution.md) reviewed with counsel  
- [ ] No implied endorsement by Mentra Labs, Inc. in your marketing  

## Build & test

- [ ] `swift test` passes on CI  
- [ ] Hardware smoke test per supported model (scan, connect, one feature each)  
- [ ] Clean Xcode archive / notarization with correct entitlements  

## Runtime

- [ ] Delegate on `@MainActor`  
- [ ] `ConnectOptions(requiresAncs: false)` on macOS  
- [ ] Analytics disabled unless explicitly opted in and disclosed  
- [ ] `didLog` filtered or disabled for end users  
- [ ] Errors surfaced via `didFail` and user-visible copy  

## Bluetooth UX

- [ ] Handle unauthorized / powered off Bluetooth  
- [ ] Disconnect path stops scans and clears state  
- [ ] Copy does not ask users to "scan" when already connected  

## Support

- [ ] Document supported models and firmware expectations  
- [ ] Provide a way to export diagnostic logs (with user consent)  
