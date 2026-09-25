# Analytics and telemetry

## Default: off

`MentraBluetoothSDKConfiguration.default` disables SDK analytics. No network telemetry is sent until you opt in.

## Opt in

```swift
let config = MentraBluetoothSDKConfiguration(
    analytics: BluetoothSdkAnalyticsConfiguration(enabled: true)
)
let sdk = MentraBluetoothSDK(configuration: config)
```

## Force off (Info.plist)

Set `MentraBluetoothSdkAnalyticsDisabled` to `true` in your app Info.plist to disable analytics even if enabled in code.

## What gets sent when enabled

When enabled, the SDK may send usage events to PostHog infrastructure (see upstream implementation in `Internal/BluetoothSdkAnalytics*.swift`). Review that code before enabling in production apps and disclose in your privacy policy.

## Recommendation

Keep analytics **disabled** for enterprise Mac apps unless you have explicit approval and privacy review.
