> Online copy of `android/docs/ENPubSub.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENPubSub

## What it is

ENPubSub manages the persistent WebSocket connection between the Android device and the backend. It allows receiving real-time messages (e.g. "there is a document to sign") without polling. It supports automatic reconnection and integrates with the app lifecycle.

## Dependencies

```
ENPubSub
  └── core
```

External dependencies: OkHttp (WebSocket), Conscrypt (TLS).

## Initialization

```kotlin
val pubSub = ENPubSub.Builder()
    .with(
        ENPubSubConfig(
            pubSubReconnectionType = ENPubSubReconnectionType.enabled(
                connectionTimerInterval = 60,   // seconds before retrying if the first connection fails
                reconnectionTimerInterval = 15  // seconds between checks while connected
            ),
            onReconnectionStopped = { reason, error ->
                // main thread: e.g. reason == authenticationRequired -> send the user back to the login
            }
        )
    )
    .build()
ENPubSub.with(pubSub)

// Start the connection (call after core init)
ENPubSub.getInstance().init()
```

`init()` subscribes to the core events:
- `appForegrounded` → reconnects
- `appBackgrounded` → disconnects
- `settingsChanged` → disconnects (reconnection will happen on the next foreground)
- `sdkWillFree` (emitted by `ENMobileSDK.free()`) → disconnects, stops the timer and releases the instance.
  `ENPubSub.free()` and `ENPubSub.with()` with a new instance also release the previous one.
- `reachabilityChanged` → when the network comes back, retries immediately instead of waiting for the next timer run.

## Getting the connection parameters

Before opening the WebSocket, it is often necessary to obtain the URL and token from the server:

```kotlin
// HTTP call to obtain the connection parameters
val connectionParams = ENPubSub.getInstance().requestConnectionParam<MyConnectionParamsModel>(
    ENPubSubConnectionParamConfig(
        url = "https://your-server/api/pubsub/connect",
        headerParameters = mapOf("Authorization" to "Bearer $token"),
        bodyParameters = requestBody,  // OkHttp RequestBody, optional
        oAuth2 = true                  // if true, uses the core's OAuth2
    )
)
```

## Registering message callbacks

```kotlin
ENPubSub.getInstance().callbacks.add(
    ENPubSubCallback { message ->
        // message is the JSON payload received via WebSocket
        println("Received: $message")
    }
)
```

## Checking the connection status

```kotlin
val connected: Boolean = ENPubSub.getInstance().isConnected()
```

## Reconnection types

```kotlin
// Automatic reconnection enabled (values in seconds, these are the defaults)
ENPubSubReconnectionType.enabled(
    connectionTimerInterval = 60,        // first retry when the first connection fails
    reconnectionTimerInterval = 15,      // check while connected and first retry after a drop
    maxReconnectionTimerInterval = 300,  // cap of the exponential backoff
    maxReconnectionAttempts = 0          // consecutive failed attempts before stopping, 0 = no limit
)

// No automatic reconnection
ENPubSubReconnectionType.disabled()
```

## Lost OAuth2 session

If `connectionParams` fails with an OAuth2 error that a retry cannot fix (401, or 400 with `invalid_grant` /
`unauthorized_client` / `invalid_request` / `invalid_client`, or the configuration blocked by the core after a rejected
refresh), PubSub **does not retry**: it stops the timer and calls
`onReconnectionStopped(ENPubSubStopReason.authenticationRequired, error)`. After the new login the app calls
`ENPubSub.getInstance().connect()`; returning to the foreground also tries once.

For one-time grants (e.g. QR code) set `ENOAuth2Config(initialGrantSingleUse = true)`: after the first token the core
drops `bodyParameters`, and if the grant is rejected it blocks OAuth2 (`isReauthenticationRequired`) instead of
resending it. Assigning new `bodyParameters` (new login) unblocks the configuration.

If the app's `connectionParams` lambda catches the exception and returns `null`, PubSub only sees the core block: in the
other cases the error counts as temporary and the backoff applies. Better let the exception propagate.

## Internal flow

1. `init()` calls `firstConnection()`, which makes one connection attempt
2. If it fails and reconnection is enabled, the timer (`ScheduledThreadPoolExecutor`, single runs that reschedule
   themselves) retries after `connectionTimerInterval` seconds
3. While connected the timer runs every `reconnectionTimerInterval` seconds (check + ping in the log); if the connection
   dropped it retries, and after each failure the delay doubles up to `maxReconnectionTimerInterval`. The counter resets
   when the WebSocket opens; when the network comes back it retries immediately
4. Final OAuth2 error or `maxReconnectionAttempts` reached → timer stopped and `onReconnectionStopped`
5. When the app goes to the background, `disconnect()` closes the WebSocket and cancels the timer
6. When it returns to the foreground, `firstConnection()` is called again

## Build

```bash
./gradlew :pubsub:bundleReleaseAar -PparamEnv=prod
```

Output AAR: `libs/ENPubSub-2.0.0-b200000.aar`

## Known bugs / issues

| # | Location | Description |
|---|---|---|
| 1 | `ENPubSub+Extension.kt:125` | HTTP logging (OkHttp `HttpLoggingInterceptor`) is enabled only if `debuggable == true`, but the condition is on a single line without a block — fragile style, potentially confusing during maintenance. |
| 2 | General | ~~No backoff: fixed interval even with a prolonged outage or a lost OAuth2 session.~~ Fixed in 2.0.0: exponential backoff, attempt limit, stop on final OAuth2 errors. |
