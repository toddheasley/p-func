# `PFunc`

__Control Powered Up motors and lights from an `@Observable` Swift interface__

`PFunc` talks to [LEGO® Powered Up](https://www.lego.com/themes/powered-up) hubs over Bluetooth Low Energy (BLE). [Core Bluetooth](https://developer.apple.com/documentation/corebluetooth) does the heavy lifting, managing connections and writing instructions to the hubs.

`PFunc` implements _just_ enough of the [LEGO Wireless Protocol](https://lego.github.io/lego-ble-wireless-protocol-docs) to replace the [88010 Remote Control](https://www.lego.com/product/remote-control-88010) and drive the current generation of Powered Up attachments from the 2- and 4-port consumer hubs.

### Supported Hubs

| [88012&nbsp;Hub](https://www.lego.com/product/technic-hub-88012) | [88009&nbsp;Hub](https://www.lego.com/product/hub-88009) |
| --- | --- |
| ![](https://toddheasley.github.io/p-func/technic-hub-88012.png) | ![](https://toddheasley.github.io/p-func/hub-88009.png) |

### Supported Attachments

| [88011&nbsp;Train&nbsp;Motor](https://www.lego.com/product/train-motor-88011) | [88013&nbsp;Large&nbsp;Motor](https://www.lego.com/product/technic-large-motor-88013) |
| --- | --- |
| ![](https://toddheasley.github.io/p-func/train-motor-88011.png) | ![](https://toddheasley.github.io/p-func/technic-large-motor-88013.png) |

| [45303&nbsp;Motor](https://www.lego.com/product/simple-medium-linear-motor-45303) | [88005&nbsp;Light](https://www.lego.com/product/light-88005) |
| --- | --- |
| ![](https://toddheasley.github.io/p-func/simple-medium-linear-motor-45303.png) | ![](https://toddheasley.github.io/p-func/light-88005.png) |

### Supported Platforms

Written in [Swift](https://developer.apple.com/documentation/swift) for [macOS](https://developer.apple.com/macos), [iOS](https://developer.apple.com/ios)/[iPadOS](https://developer.apple.com/ipad) and [visionOS.](https://developer.apple.com/visionos) Build with [Xcode](https://developer.apple.com/xcode) 27 or newer.

## Instructions

Apps using `PFunc` are using Core Bluetooth. Your app will crash if the project doesn't include `NSBluetoothAlwaysUsageDescription` [privacy description.](https://developer.apple.com/documentation/uikit/protecting_the_user_s_privacy/requesting_access_to_protected_resources)

Enable Bluetooth in app entitlements:

| macOS | iOS, visionOS |
| --- | --- |
| ![](https://toddheasley.github.io/p-func/entitlements-app-sandbox.png) | ![](https://toddheasley.github.io/p-func/entitlements-background-modes.png) |

### Connect Hubs

Add `@Observable PFunc` object to the SwiftUI app environment; connect nearby hubs when Bluetooth is enabled:

```swift
import PFunc
import SwiftUI

@main
struct App: SwiftUI.App {
    @State private var pFunc: PFunc = PFunc()
    
    // MARK: App
    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(pFunc)
                .onChange(of: pFunc.state) {
                    if pFunc.state == .poweredOn {
                        pFunc.connect()
                    }
                }
        }
    }
}
```

All hub property updates are published:

* Advertising name (14-character ASCII string)
* Battery voltage (0-100%)
* Bluetooth signal strength (poor/fair/good w/ relative dbm) and connection status (`CBPeripheralState`)
* Built-in RGB light color (10 named presets or custom RGB 0-255)
* Ports and attached devices (automatically detect/init known `Device` types)

### Control Attached Devices

Detect when a device is attached to a port and operate functions:

```swift
import PFunc
import SwiftUI

struct RemoteControl: View {
    init(hub id: UUID) {
        self.id = id
    }
    
    @Environment(PFunc.self) private var pFunc: PFunc
    private let id: UUID
    
    private var device: Device? { pFunc.hub(id)?.device(at: .external(.a)) }
    
    // MARK: View
    var body: some View {
        Button(action: {
            if let light: LEDLight = device as? LEDLight {
                light.intensity = light.intensity == .off ? .percent(50) : .off
            } else if let motor: Motor = device as? Motor {
                motor.power = motor.power == .float ? .forward(50) : .float)
            }
        }) {
            Text("Toggle Device Function")
        }
        .disabled(device == nil)
    }
}
```

### Change Hub Name and RGB Light

Both advertising name and RGB light color are settable and resettable:

```swift
pFunc.hub(id)?.resetName("New Hub Name")
pFunc.hub(id)?.resetName() // Reset name back to firmware default
```

```swift
pFunc.hub(id)?.rgbLightColor = .red
```

Name changes are persisted on the hub across connections, until changed or reset. RGB light color always starts at hub default on connection. (To remember which hubs were which color last time connected, your app can depend on the Core Bluetooth peripheral `CBUUID` being the same across connections.)

## Thanks

I had a little help from the web:

* [Notes on LEGO wireless BLE protocol](https://virantha.github.io/bricknil/lego_api/lego.html)
* [Powered UP - Community Docs (the missing device docs ...)](https://github.com/sharpbrick/docs)
* [SmartBotKit LWP](https://github.com/smartbotkit/lwp)

`PFunc` is not affiliated with the LEGO Group. LEGO® is a trademark of the LEGO Group, which does not sponsor, authorize or endorse this software.
