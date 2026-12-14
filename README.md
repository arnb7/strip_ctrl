# StripCtrl (`strip_ctrl`)

Offline Flutter app for controlling ELK-BLEDOM and BLEDOM Bluetooth LE RGB/RGBW LED strips on Android and Linux.

No `INTERNET` permission, no telemetry, and no account required.

## What it does

- Controls color, brightness, power, and all 29 built-in BLEDOM animations over local BLE (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`).
- Remaps RGB channels in software (`GRB` by default) to match controllers labeled `OUTPUT: [ V+ | G | R | B ]`, which otherwise swap red and green. Includes `Test R`, `Test G`, and `Test B` buttons plus `GRB`, `RGB`, `BRG`, and `BGR` presets.
- Music sync (`RECORD_AUDIO` on Android, PipeWire/Pulse loopback on Linux) with Beat Pulse, Frequency Wave, Bass Drop, and Spectrum Dance modes, adjustable sensitivity, noise floor, and smoothing.
- Radial HSV wheel (0-360 deg hue, 0.05-1.0 saturation), White CCT mode (2700K-6500K), quick palettes, and dark `#000000` AMOLED layout.
- Auto-reconnect and rate-limited BLE command queue for controllers like `BE:58:90:00:93:7B`.

## Project layout

```
stripctl/
├── packages/
│   └── led_core/              # Pure Dart core (no Flutter imports)
│       ├── lib/
│       │   ├── src/
│       │   │   ├── codec/     # BLEDOM packet encoder/decoder
│       │   │   ├── crypto/    # ELK-BLEDOM encryption & keystream helpers
│       │   │   ├── models/    # DeviceState, ColorModel, EffectCatalog
│       │   │   └── scheduler/ # BLE command coalescer and throttler
│       │   └── led_core.dart
│       └── test/              # 31 unit & protocol vector tests
├── app/                       # Flutter app (Android + Linux)
│   ├── android/               # Manifest & Gradle config
│   ├── assets/
│   ├── lib/
│   │   ├── main.dart
│   │   └── src/
│   │       ├── ble/           # flutter_blue_plus transport & reconnect
│   │       ├── audio/         # Audio capture & FFT visualizer
│   │       ├── providers/     # State & local preferences persistence
│   │       └── ui/            # Control, Effects, Music, Devices, Diagnostics tabs
│   └── test/                  # Widget tests
└── tool/
    └── check.sh               # Format, analyze, and test runner
```

## Protocol & pin order notes

BLEDOM writes use 8- or 9-byte frames:
- Header: `0x7E`
- Length / command bytes: e.g. `0x07 0x05 0x03` for RGB color
- Payload: `P1 P2 P3` ordered for the controller's physical pins
- Trailer: `0x10 0xEF` (or `0xFF 0x00 0xEF` for power on/off)

Cheap controllers often wire pin headers as:
```
INPUT:   [ V-  | V+ | VCC ]
OUTPUT:  [ V+  | G  | R  | B  ]
           Pin 1 Pin 2 Pin 3 Pin 4
```
Because firmware sends `P1` to Pin 2 (Green) and `P2` to Pin 3 (Red), sending raw RGB swaps red and green. StripCtrl swaps channels before encoding:

```dart
static (int, int, int) mapRgbForPinOrder(int r, int g, int b, String order) {
  switch (order) {
    case 'GRB': return (g, r, b); // P1=Green, P2=Red, P3=Blue
    case 'BRG': return (b, r, g);
    case 'BGR': return (b, g, r);
    case 'RGB':
    default:    return (r, g, b);
  }
}
```
`GRB` is stored as default so colors match out of the box.

## Build & test

Needs Flutter SDK (3.24+), Android SDK with Build-Tools 34+, and JDK 17+.

Run formatting, static analysis, and tests:
```bash
bash tool/check.sh
```

Run in debug mode on a connected device:
```bash
cd app
flutter run
```

Build release APK:
```bash
cd app
flutter build apk --release
```
Output: `app/build/app/outputs/flutter-apk/app-release.apk`

Check permissions on the built APK:
```bash
aapt dump permissions build/app/outputs/flutter-apk/app-release.apk
```

## Permissions

| Permission | Reason |
| :--- | :--- |
| `BLUETOOTH_SCAN` | Find nearby BLEDOM / ELK-BLEDOM controllers |
| `BLUETOOTH_CONNECT` | Connect over GATT and send frames |
| `RECORD_AUDIO` | Audio input for music sync |
| `ACCESS_FINE_LOCATION` | Required by Android 11 and older for BLE scans |
| `INTERNET` | Not in manifest |

## License

MIT
