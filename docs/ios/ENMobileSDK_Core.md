> Online copy of `ios/docs/ENMobileSDK_Core.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENMobileSDK (Core)

## What it is

ENMobileSDK is the base module of the entire iOS SDK. It provides: the licensing system (JWT), networking with OAuth2, an internal pub/sub event system, logging, graphic theme management, alert/progress UI, and the base classes that the other modules' ViewControllers inherit from. All other modules depend on it.

## Initialization

```swift
let sdk = await ENMobileSDK
    .with(
        enAuthConfig: ENAuthConfig(jwt: "your-jwt-license-key"),
        enMobileSDKConfig: ENMobileSDKConfig(
            enabledLanguages: [.it, .en],
            languageSelectorVisible: true,
            networkConfig: ENNetworkConfig(
                oAuth2: ENOAuth2(url: "https://your-server/oauth2/token",
                                 parameters: OAuth2Parameters(...))
            ),
            keepScreenAlwaysOn: true,
            considerAllSignatureFieldCharacters: false,
            defaultSignatureMode: .graphometricFEA
        )
    )
    .with(customTheme: nil)                          // custom graphic theme (optional)
    .with(certificateOwnerInfo: ENCertificateOwnerInfo())
    .with(logLevel: .debug, logServerSource: .none)
    .with(initCallback: { response in
        // called when initialization completes
    })
    .with(responseCallback: { response in
        // called for generic SDK errors
    })
    .with(authenticable: /* modules */)
    .with(authenticableToEndBuilder: /* last module */)
    .build()
```

`ENMobileSDK.shared` is available anywhere after `build()`.

## Event system

The core implements an internal event bus used by all modules:

```swift
// Publish an event
ENMobileSDK.publish(model: guid, toListenerToEvent: .signDocument(guid: guid))

// Subscribe to an event
let callback = ENMobileSDK.subscribe(toSocketEvent: .signDocument()) { event in
    guard case .signDocument(let guid, _, _, _) = event as? ENMobileSDKEvent else { return }
    // handle the event
}

// Unsubscribe
ENMobileSDK.unsubscribe(callback: callback)
```

> ⚠️ **Subscribe after `build()`.** `ENMobileSDK.with(enAuthConfig:enMobileSDKConfig:)` clears every
> existing subscription, so callbacks registered before initialization never fire (no error is reported).
> Register your `subscribe(...)` calls once the builder has completed, e.g. right after `build()`.

`subscribe`, `unsubscribe` and `publish` are thread-safe. Callbacks run on the thread that publishes the event.

The same calls are also available with the Android names: `ENMobileSDK.emitEvent(_:data:)`,
`ENMobileSDK.subscribeEvent(_:callback:)` and `ENMobileSDK.unSubscribeEvent(_:)` (equivalent, mixable).

### Main event types (`ENMobileSDKEvent`)

| Event | Description |
|---|---|
| `.signDocument(guid:...)` | Request to sign a remote document |
| `.signLocalDocument(document:...)` | Request to sign a local document |
| `.viewDocument` | View a remote document (read-only) |
| `.viewLocalDocument` | View a local document (read-only) |
| `.didSignDocument(...)` | Signature field applied |
| `.canConfirmDocument` | Enables the confirm button |
| `.disableConfirmDocument` | Disables the confirm button |
| `.closedDocument(guid:)` | Document completed |
| `.abortedDocument` | Document cancelled |
| `.viewerDidClose(container:)` | Viewer closed |
| `.viewerIsIdle` | Viewer idle (timeout) |
| `.willEnterForeground` / `.didEnterBackground` | App lifecycle |
| `.sdkInitialized` | SDK initialized successfully |

## Signature modes

```swift
public enum SignatureMode {
    case graphometricFEA                              // FEA graphometric signature
    case graphometricFES                              // FES graphometric signature
    case otpByDocumentGuid(numberOfDigits: Int = 4,   // OTP signature
                           defaultHiddenDigits: Bool = true)
}
```

## License validation

Each module implements `ENAuthenticableProtocol` and is verified via JWT at `build()` time. If the license is not valid, no alert is shown: `build()` reports the error through `initCallback` and every call to an unlicensed module fails with `ENAuthError.licenseNotValid`. To show the SDK's standard alert, call `ENMobileSDK.shared?.manageError(error) { }`.

```swift
// Check whether a module is available and licensed
if let viewer = ENMobileSDK.shared?.viewer, viewer.isLicenseValid {
    // use the viewer
}
```

## Networking

The core handles HTTP calls with automatic OAuth2 support. Modules use `APINetworkService` internally.

## Logging

```swift
ENLogger.shared.v("verbose")
ENLogger.shared.d("debug")
ENLogger.shared.i("info")
ENLogger.shared.e(error)

// Log to a remote server (if configured)
try await ENLogger.shared.logServer(insertLogPayload: InsertLogPayload(...))
```

## Localization

Built-in multi-language support: Italian, English, Greek, Jordanian. The language can be changed at runtime:

```swift
ENMobileSDK.shared?.selectedLanguage = .it
```

## Error handling

The core centralizes error handling for all modules:

```swift
ENMobileSDK.shared?.manageError(error) {
    // retry action
}
```

## Build

```bash
make generateXCFrameworks
# then
bundle exec pod repo push euronovate PodSpecs/ENMobileSDK.podspec --allow-warnings
```

## Known bugs / issues

| # | File | Type | Description |
|---|---|---|---|
| C-1 | `ENMobileSDK.swift` | TODO | The code that shows error alerts (`showAlert`, `showNoConnectionAlert`, etc.) is duplicated across several functions. The inline comment says: "this code is practically identical in all the show[*]Alert functions. Factor it out into a common private function". |
