> Online copy of `android/docs/ENSoftServer.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENSoftServer

## What it is

ENSoftServer is the module that handles all communication with the Euronovate REST backend (SoftServer). It exposes use cases and repositories for operations on dossiers, documents, OTP and timestamps. It uses Room as the local cache database and Hilt for dependency injection (being phased out).

## Dependencies

```
ENSoftServer
  ├── core
  ├── bio
  └── presenter
```

Main external dependencies: OkHttp, BouncyCastle, Room, Hilt.

## Initialization

```kotlin
val softServer = ENSoftServer.Builder()
    .with(
        ENSoftServerConfig(
            serverUrl = "https://your-softserver-url",
            // other configuration options
        )
    )
    .build()
ENSoftServer.with(softServer)
```

Inside `with()`, the following are initialized:
- `ENSoftServerApiRestManager` — handles the HTTP calls
- The Room database (`ensoftserverdb`)

## Public API

### Dossier

```kotlin
val ss = ENSoftServer.getInstance()

// Find a dossier
val dossier = ss.dossierFindUseCase.execute(params)

// Find the documents of a dossier
val documents = ss.dossierFindDocumentsUseCase.execute(params)

// Update the status of a dossier
ss.dossierStatusUpdateUseCase.execute(params)
```

### Documents

```kotlin
// Update the status of a document
ss.documentRepository.updateStatus(
    DocumentUpdateStatusPayload(
        documentsGuid = arrayListOf("document-guid"),
        documentStatus = ENDocumentStatus.CLOSE,
        forceCloseStatus = false,
        owner = "owner"
    )
)

// Acquire a signature on a remote document
ss.documentRepository.acquireSign(acquireSignPayload)

// Acquire the acrofield values
ss.documentRepository.acquireAcrofieldValue(payload)
```

### OTP

```kotlin
val result: OtpResult = ss.otpUseCase.execute(documentGuid = "guid")
```

### Timestamp from the server

```kotlin
val timestamp = ss.timestampFromServerUseCase.execute()
```

### Repository custom

```kotlin
// For custom calls not covered by the standard repositories
ss.customRepository.makeRequest(...)
```

## Main data model

- `Dossier` — document container
- `Document` — document with signature fields, hash, GUID, status
- `DocumentFields` — document acrofields (signature, textbox, checkbox)
- `Sign` — data of an applied signature
- `ENSoftServerConfig` — URL, credentials, timeout configuration

## Build

```bash
./gradlew :softserver:bundleReleaseAar -PparamEnv=prod
```

Output AAR: `libs/ENSoftServer-2.0.0-b200000.aar`

## Known bugs / issues

| # | Location | Description |
|---|---|---|
| 1 | `ENSoftServer.kt:30` | `FIXME: andrà tolto hilt` ("Hilt will have to be removed") — the comment indicates that Hilt is planned for removal, with repositories/use cases exposed directly. The migration is not yet complete: the DI modules (`DocumentModule`, `DossierModule`, etc.) are still present. |
| 2 | `SoftServerTest.kt` | The integration tests have commented-out assertions (e.g. `assertEquals(document.documentFields!!.size, 4)`) — the test suite is incomplete and some checks are disabled. |
