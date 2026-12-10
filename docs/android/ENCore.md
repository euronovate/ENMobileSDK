> Online copy of `android/docs/ENCore.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENCore (ENMobileSDK)

## What it is

ENCore is the base module of the entire SDK. It provides: Android context management, the licensing system, networking (OkHttp + OAuth2), the event system, logging, and the base classes that the other modules' Activities inherit from. All other modules depend on it.

## Package

`com.euronovate.mobilesdk` — the module is named `core` in the project, but the package and AAR name are `ENMobileSDK`.

## Main external dependencies

OkHttp, BouncyCastle, JJWT (JWT), androidx.security.crypto, Gson.

## Initialization

```kotlin
val mobileSDK = ENMobileSDK.Builder()
    .with(
        ENMobileSDKConfig(
            licenseKey = "your-license-key",
            defaultSignatureMode = SignatureMode.GraphometricFea,
            enableSignatureOverwrite = false,
            // other options
        )
    )
    .build()
ENMobileSDK.with(mobileSDK)
```

## Main features

### Context management

```kotlin
// Get the application context from anywhere
ENContextManager.obtainContext()
```

### Event system

The core implements an internal event bus used by all modules:

```kotlin
// Emit an event
ENMobileSDK.emitEvent(ENEventType.signDocument, signDocumentPayload)

// Subscribe to an event
ENMobileSDK.subscribeEvent(
    ENEventCallback(ENEventType.signDocument) { payload ->
        val signDocument = payload as ENSignDocument
        // handle the event
    }
)
```

Main event types (`ENEventType`):
- `signDocument` — document signing request
- `viewDocument` — document viewing request
- `viewerDidClose` — viewer closed
- `viewerIsIdle` — viewer idle (timeout)
- `closedDocument` — document completed
- `abortedDocument` — document aborted
- `appForegrounded` / `appBackgrounded` — app lifecycle
- `settingsChanged` — configuration changed

### License validation

```kotlin
// Check whether a module is licensed
ENMobileSDK.getInstance().validateSDK(ENMobileSdkModules.viewer.subcode)
```

Each module calls this method in its own `getInstance()` before returning the singleton.

### Networking

```kotlin
// Make an authenticated HTTP request (with OAuth2 if configured)
val response = ENMobileSDK.getInstance()
    .getNetworkRequestManager()
    .makeRequest(requestBuilder = requestBuilder, skipOAuth2 = false)
```

### Logging

```kotlin
ENLogger.getInstance().d(TAG, "debug message")
ENLogger.getInstance().e(TAG, "error message", exception)
ENLogger.getInstance().i(TAG, "info message")
ENLogger.getInstance().w(TAG, "warning message")

// Log to a remote server
ENLogger.getInstance().logServer(InsertLogPayload(...))
```

## Build

```bash
./gradlew :core:bundleReleaseAar -PparamEnv=prod
```

Output AAR: `libs/ENMobileSDK-2.0.0-b200000.aar`

## Known bugs / issues

No explicit TODO/FIXME found in the main source code. The module is stable and well structured.
