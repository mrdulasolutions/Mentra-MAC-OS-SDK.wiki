# Installation

## Swift Package Manager (recommended)

**Package URL**

```
https://github.com/mrdulasolutions/Mentra-MAC-OS-SDK.git
```

**Branch:** `main` (pin to a release tag when available)

**Product:** `MentraBluetoothSDK`

**Platforms:** macOS 13+

### Package.swift

```swift
dependencies: [
    .package(url: "https://github.com/mrdulasolutions/Mentra-MAC-OS-SDK.git", branch: "main"),
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "MentraBluetoothSDK", package: "Mentra-MAC-OS-SDK"),
        ]
    ),
]
```

## Local path (monorepo / fork)

```swift
.package(path: "../Mentra-MAC-OS-SDK"),
```

## Verify

```bash
swift build
swift test
```

## Xcode version

Use Xcode 15 or newer with Swift 5.9+.

## Updating

When upgrading the package, run your hardware smoke tests (scan, connect, one feature per model you support). Check [NOTICE](../NOTICE) for upstream lineage changes.
