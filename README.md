
# BeaconMeshSDK

iOS SDK for discovering beacons and enabling peer-to-peer mesh communication between nearby devices.

---

## Requirements

Before using the SDK, make sure your app is configured correctly:

1. **Enable Background Mode**:
   - Go to **Capabilities → Background Modes → Use Bluetooth LE Accessories**.
2. **Add permissions to Info.plist**:
   - **Bluetooth**:
     ```xml
     <key>NSBluetoothAlwaysUsageDescription</key>
     <string>This app requires Bluetooth access to detect nearby devices.</string>
     ```
   - **Location (When in Use)**:
     ```xml
     <key>NSLocationWhenInUseUsageDescription</key>
     <string>This app requires location access to detect nearby beacons.</string>
     ```

---

## Installation

Add the SDK to your project using **Swift Package Manager**:

1. In Xcode, go to **File → Add Packages → Add Package Dependency**.
2. Enter your repository URL: https://github.com/bridgefy/BeaconMeshSDK-iOS
3. Choose the version tag (for example, `1.0.0`) and add it to your project.
4. Import the SDK in your Swift files:
```swift
import BeaconMeshSDK
```


## Usage
**Initialize the SDK**


```swift
let client = try BeaconMeshClient(apiKey: "YOUR_API_KEY")
client.delegate = self
```

**Start the SDK**

You can optionally provide a user identity. If not provided, the SDK will generate one automatically.

```swift
let client = BeaconMeshClient()
client.delegate = self

Task {
    do {
        try await client.start()
    } catch {
        print("Failed to start BeaconMeshSDK:", error)
    }
}
```

Or with a specific user ID:
```swift
try await client.start(userId: myUUID)
```

**Stop the SDK**
```swift
client.stop()
```

**Current UUID**

Unique identifier used for mesh communication.
```swift
let uuid = client.currentUUID
```
The UUID:

* Generated automatically if no userId is provided in start()
* Can be manually controlled via start(userId:)
* persists across app launches
* changes only after calling resetSession()

**Connected Nodes**

Returns an array of `UUID` representing connected peers.
```swift
let connectedNodes = client.connectedNodes
```

**Reset Session**

Reset the current SDK identity and generate a new UUID on the next start.
```swift
client.resetSession()

try await client.start()

print(client.currentUUID) // new UUID
```

Use cases:

* user logout
* switching accounts
* resetting corrupted sessions

## Sending Messages
**Peer-to-Peer Message**

```swift
let payload = "Hello".data(using: .utf8)!
let peerUUID: UUID = ...

do {
    let messageId = try client.sendP2PMessage(payload, to: peerUUID)
    print("Message sent with id:", messageId)
} catch {
    print("Failed to send P2P message:", error)
}
```

**Broadcast Message**
```swift
let payload = "Hello everyone".data(using: .utf8)!

do {
    let messageId = try client.sendBroadcastMessage(payload)
    print("Broadcast sent with id:", messageId)
} catch {
    print("Failed to send broadcast message:", error)
}
```

## Delegate Methods

**Implement the BeaconMeshClientDelegate to receive events:**

```swift
extension MyClass: BeaconMeshClientDelegate {

    // MARK: Lifecycle Events
    func beaconMeshClientDidStart(_ client: BeaconMeshClient) {
        print("The SDK has successfully started and is ready to operate.")
    }

    func beaconMeshClientDidStop(_ client: BeaconMeshClient) {
        print("The SDK has successfully stoped.")
    }

    // MARK: Messages
    
    func beaconMeshClient(
        _ client: BeaconMeshClient,
        didReceiveP2PMessage payload: Data,
        with messageId: UUID,
        from peerID: UUID
    ) {
        print("P2P message from:", peerID)
    }

    func beaconMeshClient(
        _ client: BeaconMeshClient,
        didReceiveBroadcastMessage payload: Data,
        with messageId: UUID,
        from peerID: UUID
    ) {
        print("Broadcast message from:", peerID)
    }

    // MARK: Beacons
    
    func beaconMeshClient(
        _ client: BeaconMeshClient,
        didDetectBeacon beacon: Beacon
    ) {
        print("Beacon detected:", beacon)
    }

    func beaconMeshClient(
        _ client: BeaconMeshClient,
        didLoseBeacon beacon: Beacon
    ) {
        print("Beacon lost:", beacon)
    }

    // MARK: Peers
    
    func beaconMeshClient(
        _ client: BeaconMeshClient,
        peerDidConnect peerUUID: UUID
    ) {
        print("Peer connected:", peerUUID)
    }

    func beaconMeshClient(
        _ client: BeaconMeshClient,
        peerDidDisconnect peerUUID: UUID
    ) {
        print("Peer disconnected:", peerUUID)
    }

    // MARK: Errors
    
    func beaconMeshClient(
        _ client: BeaconMeshClient,
        didEncounterError error: BeaconMeshClientError
    ) {
        print("SDK error:", error)
    }
}
```

# Background
#### Background Support with Live Activity ####
Your app only needs to **declare support, create the Widget Extension with the UI, and enable the flag when calling `start`**.

### Step 1: Declare `NSSupportsLiveActivities` in Info.plist

In the **main app target's** `Info.plist` (not the widget's):

```xml
<key>NSSupportsLiveActivities</key>
<true/>
```

Also make sure you still have the Bluetooth usage description the SDK already requires (`NSBluetoothAlwaysUsageDescription`).

### Step 2: Enable Bluetooth Background Modes

Live Activities alone do not keep the mesh running while the app is in the background. The app must also declare the Bluetooth background modes, otherwise iOS suspends the app when the screen locks and `connectedDevices` stops updating.

In the **main app target's** *Signing & Capabilities* tab (not the widget's):

1. Click **+ Capability** and add **Background Modes**.
2. Check both options:
   - **Uses Bluetooth LE accessories** (`bluetooth-central`): lets the app scan and connect to other nodes.
   - **Acts as a Bluetooth LE accessory** (`bluetooth-peripheral`): lets the app advertise itself so other nodes can discover it.

Or add them directly to the main app's `Info.plist`:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>bluetooth-central</string>
    <string>bluetooth-peripheral</string>
</array>
```

> Both modes are required for a mesh node. With only `bluetooth-central`, the device can scan in the background but other nodes will not be able to discover it.


### Step 3: Create the Widget Extension

1. **File → New → Target → Widget Extension**.
2. Name it, for example, `MeshLiveActivity`.
3. Check **Include Live Activity**. If you don't see it, you'll write it by hand in Step 4.
4. Uncheck "Include Configuration App Intent" if you don't need it.
5. When Xcode asks to activate the scheme, accept.



### Step 4: Add the SDK to the Widget Extension

The widget needs access to `BLEActivityAttributes`, which lives in the SDK:

- widget target → *General → Frameworks and Libraries* → add `BeaconMesh`.

Also make sure the widget's **deployment target** is iOS 26, or use `@available(iOS 26, *)` as shown below.

### Step 5: Write the Live Activity UI
Create `MeshLiveActivity.swift` in the widget extension:

```swift
import WidgetKit
import SwiftUI
import ActivityKit
import BridgefySDK

@available(iOS 26, *)
struct MeshLiveActivity: Widget {
    var body: some WidgetConfiguration {
        ActivityConfiguration(for: BLEActivityAttributes.self) { context in
            // Lock Screen / banner
            HStack(spacing: 12) {
                Image(systemName: "antenna.radiowaves.left.and.right")
                    .font(.title2)
                VStack(alignment: .leading) {
                    Text("Mesh network active")
                        .font(.headline)
                    Text("\(context.state.connectedDevices) connected devices")
                        .font(.subheadline)
                        .foregroundStyle(.secondary)
                }
                Spacer()
            }
            .padding()
        } dynamicIsland: { context in
            DynamicIsland {
                DynamicIslandExpandedRegion(.leading) {
                    Image(systemName: "antenna.radiowaves.left.and.right")
                }
                DynamicIslandExpandedRegion(.trailing) {
                    Text("\(context.state.connectedDevices)")
                        .font(.title2.bold())
                }
                DynamicIslandExpandedRegion(.bottom) {
                    Text("Connected devices")
                        .font(.caption)
                }
            } compactLeading: {
                Image(systemName: "antenna.radiowaves.left.and.right")
            } compactTrailing: {
                Text("\(context.state.connectedDevices)")
            } minimal: {
                Image(systemName: "antenna.radiowaves.left.and.right")
            }
        }
    }
}
```

### Step 6: Register the widget in the bundle
n the widget extension's `@main` file (the one Xcode generated, usually `...Bundle.swift`):

```swift
import WidgetKit
import SwiftUI

@main
struct MeshyWidgetBundle: WidgetBundle {
    var body: some Widget {
        if #available(iOS 26, *) {
            MeshLiveActivity()
        }
    }
}
```
### Step 7: Start the SDK with `supportsBackgroundScanning`

In your app:

```swift
beaconMeshClient.start(userId: uuid, supportsBackgroundScanning: true)
```

With `true`, the SDK launches the Live Activity automatically. On iOS 18 and earlier it has no effect.

### Step 8 (optional): Implement the delegate methods

```swift
extension MyViewModel: BeaconMeshClientDelegate {
    func beaconMeshClientDidStartLiveActivity(_ client: BeaconMeshClient) {
        print("Live Activity started")
    }

    func beaconMeshClientDidDismissLiveActivity(_ client: BeaconMeshClient) {
        print("User dismissed the Live Activity")
        // You could show a notice or restart it
    }

    func beaconMeshClient(_ client: BeaconMeshClient, didFailToStartLiveActivityWithError error: Error) {
        print("Failed to start Live Activity: \(error)")
        // e.g. ActivityAuthorizationError if the user disabled them
    }
}
```

### Step 9 (optional): Restart 

```swift
if #available(iOS 26, *) {
    beaconMeshClient.restartLiveActivity()
}
```

## Testing and tips

- **Test on a physical device** running iOS 26+; Bluetooth and Live Activities don't work well in the simulator.
- The user must have **Settings → your app → Live Activities** enabled, otherwise you'll receive `bridgefyDidFailToStartLiveActivity`.
- If the user dismisses the activity, the app loses background scanning privileges until you call `restartLiveActivity()`. A good moment to do this is when the app returns to the foreground.
- You don't need to create or update the activity with `Activity.request(...)` yourself: the SDK handles that and updates `connectedDevices` automatically.

## Notes

Make sure Bluetooth and Location permissions are granted at runtime.

The SDK uses background Bluetooth scanning to detect nearby devices and beacons.

The start(apiKey:) method must be called before sending or receiving messages.

UUID is only available after the SDK starts

Resetting the session invalidates the current identity
