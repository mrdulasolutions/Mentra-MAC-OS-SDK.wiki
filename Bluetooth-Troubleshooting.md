# Bluetooth troubleshooting

## macOS permission

- System Settings → **Privacy & Security** → **Bluetooth** → enable your app.  
- Workbench: **Open Bluetooth settings** on Connect when adapter is unauthorized.

## Scan finds nothing

1. Correct **model** in the picker (Live vs G2 vs NIMO).  
2. Glasses powered; within a few meters.  
3. Disconnect from Mentra **iPhone** app (single host).  
4. Pairing mode for secure Live firmware when required.  
5. Clean rebuild after SDK updates (⌘⇧K, ⌘R).  

Look for log lines: `Starting BLE scan` → `Found compatible … glasses device`.

## macOS name is nil during scan

Expected on Mac. The SDK uses advertisement **local name** for Mentra Live. If you fork discovery code, use `BlePeripheralDisplayName`.

## Connect drops or `write_dropped`

- Ensure you are not scanning with readiness loops before GATT is up (fixed in current SDK: readiness after service discovery).  
- Retry connect; check battery and interference.

## Logs say "phone"

Upstream messages refer to the **host device**. On Mac, that means your computer.

## Still stuck

Open a GitHub Issue with:

- macOS version  
- Glasses model + firmware if known  
- Redacted log excerpt from workbench **Logs** or `didLog`  
