# Getting started

## 1. Add the package

In Xcode: **File → Add Package Dependencies** →  
`https://github.com/mrdulasolutions/Mentra-MAC-OS-SDK.git`

Add product **MentraBluetoothSDK** to your app target.

## 2. Entitlements

Enable Bluetooth for your Mac app target. See [entitlements-and-privacy.md](entitlements-and-privacy.md).

## 3. Create a client on the main actor

`MentraBluetoothSDK` and `MentraBluetoothSDKDelegate` are `@MainActor`. Keep UI and delegate methods on the main thread.

```swift
import MentraBluetoothSDK

@MainActor
final class GlassesController: NSObject, ObservableObject, MentraBluetoothSDKDelegate {
    private let sdk = MentraBluetoothSDK()
    @Published var devices: [Device] = []
    @Published var connected = false

    override init() {
        super.init()
        sdk.delegate = self
    }

    func scan() throws {
        try sdk.scan(model: .mentraLive, timeout: 30) { [weak self] found in
            self?.devices = found
        }
    }

    func connect(to device: Device) throws {
        try sdk.connect(to: device, options: ConnectOptions(
            saveAsDefault: true,
            cancelExistingConnectionAttempt: true,
            requiresAncs: false
        ))
    }

    func mentraBluetoothSDK(_ sdk: MentraBluetoothSDK, didUpdateGlasses glasses: GlassesRuntimeState) {
        connected = glasses.connection.isConnected
    }

    func mentraBluetoothSDK(_ sdk: MentraBluetoothSDK, didLog message: String) {
        // Route to your logger; SDK also writes to Console via NSLog
    }
}
```

## 4. Scan → connect → act

1. Pick `DeviceModel` matching your hardware (`.mentraLive`, `.g2`, `.nimo`).  
2. Call `scan(model:timeout:onResults:)` or `startScan(model:)`.  
3. Call `connect(to:options:)` or `connectDefault(options:)`.  
4. Use async APIs (`displayText`, `requestWifiScan`, `startStream`, etc.) after `glasses.connection.isConnected`.

## 5. Try the workbench

Before wiring your own UI, validate hardware with [Developer Workbench](developer-workbench.md).

## Next

- [API overview](api-overview.md)  
- [Bluetooth troubleshooting](bluetooth-troubleshooting.md)  
