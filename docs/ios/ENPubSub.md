> Online copy of `ios/docs/ENPubSub.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENPubSub

## What it is

ENPubSub manages the persistent WebSocket connection between the iOS device and the backend. It supports SignalR and Socket.IO (through `SwiftSignalRClient`), handles automatic reconnection with exponential backoff (stopping on OAuth2 errors that need a new login), and integrates with the app lifecycle.

## Dependencies

```
ENPubSub
  └── ENMobileSDK (core)
```

CocoaPods dependencies: `SwiftSignalRClient`, `AnyCodable-FlightSchool`.

## Initialization

```swift
// Simple configuration
let pubsub = ENPubSub
    .with(pubsubConfig: DefaultPubSubConfig(
        url: "wss://your-server/hub",
        token: "your-token",
        pubSubReconnectionType: .enabled(connectionTimerInterval: 60, reconnectionTimerInterval: 15),
        pubSubServiceType: .signalR,
        messagePath: ["payload", "data"]  // JSON path used to extract the message
    ))
    .build()

// NBG configuration (Azure SignalR)
let pubsub = ENPubSub
    .with(pubsubConfig: NBGPubSubConfig(
        pubSubServiceType: .signalR,
        messagePath: ["payload"]
    ))
    .build()
```

## Starting the connection

```swift
ENMobileSDK.shared?.pubsub?.start()

// With a new configuration
ENMobileSDK.shared?.pubsub?.start(withNewPubSubConfig: newConfig)
```

## Stopping the connection

```swift
ENMobileSDK.shared?.pubsub?.stop()
```

`start()` also re-enables the automatic reconnection after it stopped (see below). `stop()` disables it until the next
`start()`. Both must be called on the main thread. ENPubSub stops when the app enters the background and starts again when
it returns to the foreground (same as Android `appBackgrounded` / `appForegrounded`).

## Delegate

```swift
class MyDelegate: ENPubSubDelegate {
    func startSignDocument(withGuid guid: String) {
        // document to sign received
    }
    func ping() { }
    func didConnected() { }
    func didDisconnected() { }
    func failedConnecting() { }
    func didReceive(message: [String: Any]) {
        // generic message received
    }
    // optional (default implementation provided)
    func reconnectionStopped(reason: ENPubSubStopReason, error: Error?) {
        // e.g. reason == .authenticationRequired -> send the user back to the login
    }
}

ENMobileSDK.shared?.pubsub?.delegate = myDelegate

// or with a closure (Android: ENPubSubConfig.onReconnectionStopped)
ENMobileSDK.shared?.pubsub?.onReconnectionStopped = { reason, error in }
```

## Service types

```swift
ENPubSubServiceType.signalR   // Microsoft SignalR
ENPubSubServiceType.socketIO  // Socket.IO (still uses PureWebSocketService internally)
```

## Reconnection types

```swift
// Automatic reconnection (seconds; same parameters and defaults as Android)
ENPubSubReconnectionType.enabled(
    connectionTimerInterval: 60,        // first retry when the first attempt fails
    reconnectionTimerInterval: 15,      // first retry after the connection drops
    maxReconnectionTimerInterval: 300,  // cap of the exponential backoff (default 300)
    maxReconnectionAttempts: 0          // consecutive failed attempts before stopping, 0 = no limit (default)
)

// No reconnection: a single attempt per start()
ENPubSubReconnectionType.disabled
```

After each failed attempt the delay doubles up to `maxReconnectionTimerInterval`; it goes back to the base interval once
the socket opens. When the network comes back, ENPubSub retries immediately.

## Lost OAuth2 session

If `getTokenAndURL()` fails with an OAuth2 error that a retry cannot fix (401, or 400 with `invalid_grant` /
`unauthorized_client` / `invalid_request` / `invalid_client`, or the core blocked the configuration after a rejected
refresh), ENPubSub **does not retry**: it stops and calls `onReconnectionStopped(.authenticationRequired, error)` and the
delegate `reconnectionStopped`. After the new login the app calls `start()`.

For one-time grants (e.g. QR code) set `ENOAuth2(..., initialGrantSingleUse: true)`: after the first token the core does
not send the grant again, and if the grant is rejected it blocks OAuth2 (`isReauthenticationRequired`) instead of
resending it. Assigning new `parameters` (new login) unblocks the configuration.

A custom `ENPubSubConfig.getTokenAndURL()` should rethrow `ENOAuth2Error` (as `NBGPubSubConfig` does): if it maps every
error to `ENPubSubError.unableToGetToken`, ENPubSub only sees the core block and otherwise treats the error as temporary
(backoff applies).

## Message flow

When a WebSocket message arrives:
1. The service passes it to ENPubSub's internal callback
2. ENPubSub walks the `messagePath` to extract the payload
3. If the payload contains `action: "startSign"` with `documentGuid`, it emits the `.signDocument` event on the core
4. It also supports the NBG format with `signDetails` (watermark, ordered rows)
5. For generic messages, it calls `delegate?.didReceive(message:)`

## Certificate Pinning

ENPubSub implements `URLSessionDelegate` with certificate pinning: it compares the server certificate with the `cert.der` included in the bundle. If they do not match, the connection is rejected.

## Build

```bash
bundle exec pod repo push euronovate PodSpecs/ENPubSub.podspec --allow-warnings
```

## Known bugs / issues

| # | File | Type | Description |
|---|---|---|---|
| PS-1 | `ENPubSubBuilder.swift` | Design | Both `.signalR` and `.socketIO` use `PureWebSocketService` — the `.socketIO` type has no distinct implementation. The `exclude/SocketIOService.swift` file is excluded from the project. |
| PS-2 | `ENPubSub.swift` | Design | Certificate pinning compares the certificate against a `cert.der` file hardcoded in the bundle. It cannot be configured externally. |
