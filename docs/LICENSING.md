> Online copy of `docs/LICENSING.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENMobileSDK — License and server configuration

## Two separate systems (do not confuse them)

| System | Parameters | Purpose |
|---|---|---|
| **ENAuth** | `serverUrl` (enauth URL) + `licenseKey` (UUID) **or** `jwt` (offline token) | SDK license activation/validation |
| **SoftServer** | `serverUrl` (SoftServer URL) + `licenseCode` (base64 string) | Document backend (download/upload/remote signing) |

Online ENAuth example: `serverUrl = https://services.euronovate.com/`, `licenseKey = <license-key>`.

ENAuth modes:
- **Online**: `licenseKey` (UUID) + `serverUrl` (enauth) → the SDK activates the license by contacting the server.
- **Offline**: `jwt` (signed token) → no network calls, `licenseKey` and `serverUrl` empty.

> ⚠️ **The native demos (`sample/app`, `DemoLocalSign`) run OFFLINE by default.** They expose three
> license variables (`licenseJwt`, `licenseKey`, `licenseUrl`) **delivered empty** (`""`) and already
> wired into `ENAuthConfig`: set `licenseJwt` for offline, or `licenseKey`+`licenseUrl`
> for **online** ENAuth activation. There is no license bypass: without a valid license every module
> returns `licenseNotValid`. SoftServer remains unwired. The Flutter package
> is delivered with **empty** fields (`""`).

---

## How the online license is checked (ENAuth)

Online mode only: in offline mode (`jwt`) the SDK never calls the network.

**When the SDK contacts ENAuth.** Not at every initialization. After the first activation the SDK
stores the JWT on the device (Android: app preferences, iOS: Keychain) and reuses it. It calls
`activatelicense` again only when:

- there is no stored JWT (first launch, app data cleared);
- the requested modules change (on Android also when the license key changes);
- a module expires within **30 days**, a module has expired, or the token has expired;
- more than **4 hours** have passed since the last check.

**If ENAuth answers KO, or cannot be reached.**

- The SDK does not stop and shows **no alert**.
- Initialization ends with an error: `ENMobileSDKResponse.error` in the initialization callback
  (Android), `.error` in `initCallback` (iOS).
- Every module stays unlicensed: each call fails with `licenseNotValid` ("Check license of <module>").
- Telling the user is up to the app. On iOS, `ENMobileSDK.shared?.manageError(error) { }` shows the
  SDK's standard alert for license errors.
- **Flutter**: `initializeOnline` / `initializeOffline` complete without waiting for the license check,
  so a KO is not reported there: it shows up as `licenseNotValid` on the first module call.

> **If ENAuth cannot be reached during a renewal** (no network, DNS error, timeout, connection refused,
> or a 502/503/504 from a gateway), the SDK keeps using the stored JWT as long as no module and no token
> has expired, and tries to renew again at the next initialization. Once a module or the token has
> expired, ENAuth must be reachable (or use offline mode, `jwt`). A real error answer from ENAuth
> (e.g. license not valid) is never replaced by the stored JWT.

---

## Native Android

The `sample/app` demo signs locally, **OFFLINE**. Everything (init, license) is in the single file
`app/src/main/kotlin/com/euronovate/demolocalsign/MainActivity.kt`. The three license variables are at
the top of the class, delivered **empty** (`""`) and already wired into `ENAuthConfig`:

```kotlin
// At the top of MainActivity — delivered empty, fill in your own
private val licenseJwt = ""   // OFFLINE: signed JWT token
private val licenseKey = ""   // ONLINE: license UUID
private val licenseUrl = ""   // ONLINE: enauth URL (e.g. https://services.euronovate.com/)

// in init (already wired to the variables):
.with(ENAuthConfig(licenseKey = licenseKey, serverUrl = licenseUrl, jwt = licenseJwt))
```

### Switching to ONLINE (ENAuth activation) or SoftServer

`ENAuthConfig` is already wired to the variables: just fill them in.

- **ONLINE**: `licenseKey` (UUID) + `licenseUrl` (enauth), `licenseJwt = ""`.
- **OFFLINE**: `licenseJwt` (token), `licenseKey`/`licenseUrl = ""`.

The document backend (SoftServer) is **not wired** in the minimal demo; to use it, add the module:

```kotlin
.with(ENSoftServer.Builder().with(ENSoftServerConfig(
    baseUrl = "<url-softserver>",
    "<licenseCode-base64>")).build())
```

> Configure ONLINE mode (`licenseKey`+`serverUrl`) **or** OFFLINE mode (`jwt`), never both.

---

## Native iOS

The `DemoLocalSign` demo signs locally, **OFFLINE**. Everything (init, license) is in the single file
`DemoLocalSign/DocumentListViewController.swift`. The three license variables are at the top of the class,
delivered **empty** (`""`) and already wired into `ENAuthConfig`:

```swift
// At the top of DocumentListViewController — delivered empty, fill in your own
private let licenseJwt = ""   // OFFLINE: signed JWT token
private let licenseKey = ""   // ONLINE: license UUID
private let licenseUrl = ""   // ONLINE: enauth URL (e.g. https://services.euronovate.com/)

// in the builder (already wired to the variables):
.with(enAuthConfig: ENAuthConfig(baseUrl: licenseUrl, license: licenseKey, jwt: licenseJwt),
      enMobileSDKConfig: ...)
```

### Switching to ONLINE (ENAuth activation) or SoftServer

`ENAuthConfig` is already wired to the variables: just fill them in.

- **ONLINE**: `licenseKey` (UUID) + `licenseUrl` (enauth), `licenseJwt = ""`.
- **OFFLINE**: `licenseJwt` (token), `licenseKey`/`licenseUrl = ""`.

The document backend (SoftServer) is **not wired** in the minimal demo; to use it, add the module
to the builder with an `ENSoftServerConfig(baseURL:licenseCode:userID:)`.

> ⚠️ **ONLINE with `jwt = ""` requires the SDK aligned with Android.** `ENAuthConfig.jwt` is `String?`.
> In `verify()` (`APIJWTRepository.swift`) the branch for the config-supplied jwt is now
> `if let jwtString = jwtString, !jwtString.isEmpty`, as on Android
> (`ENAuthManager`: `if(!authConfig.jwt.isNullOrEmpty())`). This way an **empty** `jwt` is treated as
> absent and online activation against `enauthUrl` starts. **Without** this `!isEmpty` (earlier SDK
> versions), with `""` the SDK went into JWT decoding and failed with `ENAuthError.unableToParseJWTData`
> (error 10), never activating online. Typical symptom: license not activated, every module returns
> `licenseNotValid` ("Check license of ENPDFMiddleware").

---

## Flutter (plugin)

App config file: e.g. `flutterdemo/lib/sdk/sdk_config.dart`.

```dart
static const String _defaultLicenseJwt  = '<jwt-token>';                 // ENAuth OFFLINE
static const String _defaultServerUrl   = '<url-softserver>';            // SoftServer
static const String _defaultLicenseCode = '<licenseCode-base64>';        // SoftServer
static const String _defaultUserId      = 'enmobapp';
```

Init (Dart):

```dart
// Offline (jwt only)
await ENMobileSDK.initializeOffline(licenseJwt: '<jwt>');

// Online (activation via serverUrl + licenseCode)
await ENMobileSDK.initializeOnline(
  serverUrl: '<url-softserver>',   // SoftServer, NOT enauth
  licenseCode: '<licenseCode>',
  // licenseJwt: '<jwt>',          // optional: pre-issued token, skips activation
);
```

### ⚠️ How the Flutter plugin wires the license

The plugin bridge (`ENMobileSDKPlugin.kt` / `ENMobileSDKPlugin.swift`):

1. **Offline** (`initializeOffline`): `ENAuthConfig` receives only `licenseJwt`, which is required.
2. **Online** (`initializeOnline`): the same `serverUrl` + `licenseCode` are passed **both** to `ENAuthConfig`
   (license activation) **and** to the SoftServer config. An optional pre-issued `licenseJwt` skips activation.
3. There is **no license bypass**: without a valid license/JWT every module returns `licenseNotValid`.

Because ENAuth and SoftServer share the same URL/code in online mode, a separate ENAuth endpoint
(e.g. `services.euronovate.com` + license UUID) is not supported yet. To use one, the bridge (Kotlin + Swift)
must accept a separate `enauthUrl` + `licenseKey` from Dart and pass them to `ENAuthConfig`.

---

## Summary: where to put YOUR values

In the native demos all values live in a single source file: `MainActivity.kt` (Android) /
`DocumentListViewController.swift` (iOS).

| Value | Native Android (`MainActivity.kt`) | Native iOS (`DocumentListViewController.swift`) | Flutter |
|---|---|---|---|
| ENAuth `serverUrl` (services.euronovate.com) | `ENAuthConfig.serverUrl` | `ENAuthConfig.baseUrl` | ❌ not wired |
| ENAuth `licenseKey` (UUID) | `ENAuthConfig.licenseKey` | `ENAuthConfig.license` | ❌ not wired |
| ENAuth `jwt` (offline) | `licenseJwt` (`ENAuthConfig.jwt`) | `licenseJwt` (`ENAuthConfig.jwt`) | `licenseJwt` (Dart) |
| SoftServer `serverUrl` | not wired (add `ENSoftServerConfig`) | not wired (add `ENSoftServerConfig`) | `serverUrl` (Dart) |
| SoftServer `licenseCode` | not wired (add `ENSoftServerConfig`) | not wired (add `ENSoftServerConfig`) | `licenseCode` (Dart) |
