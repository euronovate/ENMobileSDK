> Online copy of `ios/docs/ENSoftServer.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENSoftServer

## What it is

ENSoftServer is the module that handles all communication with the Euronovate REST backend (SoftServer). It exposes repositories and use cases for operations on dossiers, documents, OTPs and users.

## Dependencies

```
ENSoftServer
  └── ENMobileSDK (core)
```

CocoaPods dependencies: `AnyCodable-FlightSchool`.

## Initialization

```swift
let softServer = ENSoftServer
    .with(softServerConfig: ENSoftServerConfig(
        baseURL: "https://your-softserver-url",
        licenseCode: "your-license-code",
        userID: "username"
    ))
    .build()
```

## Public API

### Dossiers

```swift
let ss = ENMobileSDK.shared?.softServer

// Find a dossier by GUID
let dossierInfo: DossierInfo? = try await ss?.findDossier(dossierGuid: "uuid")

// Find the documents in a dossier
let documents: [DossierDocumentInfo]? = try await ss?.findDocumentsInDossier(dossierGuid: "uuid")
```

### Documents (through DocumentRepository)

```swift
let docRepo = ENMobileSDK.shared?.softServer?.documentRepository

// Download a document
let response = try await docRepo?.getDocuments(withDocumentGuid: "uuid")

// Download as multipart
let response = try await docRepo?.getDocumentMultipart(withDocumentGuid: "uuid")

// Acquire a signature
try await docRepo?.acquireSign(withBiometricBlock: bioBlock, signatureType: .graphometricFEA)

// Update the document status
try await docRepo?.updateDocumentStatus(withGuid: "uuid", owner: "owner", andStatus: .close)

// Acquire AcroField values
try await docRepo?.acquireAcrofields(
    toDocumentGuid: "uuid",
    owner: "owner",
    textboxCollection: ["FieldName": "Value"],
    andCheckBoxCollection: ["CheckBox1": "Yes"]
)
```

## API routes

HTTP calls are defined as enums conforming to `ENRoutable`:

| Route | Endpoint | Description |
|---|---|---|
| `findDocument` | `POST /business/document/find` | Find document |
| `downloadDocument` | `POST /business/document/download` | Download document |
| `acquireSign` | `POST /business/document/sign/acquire` | Acquire signature |
| `updateDocumentStatus` | `POST /business/document/updateStatus` | Update status |
| `acquireAcrofieldValue` | `POST /business/document/acquireAcrofieldValue` | Save AcroFields |
| `uploadDocument` | `POST /business/document/acquireOneShotFromStream` | Upload document |
| `downloadDocumentMultipart` | `POST /business/document/downloadMP` | Multipart download |
| `find` (dossier) | `POST /business/dossier/find` | Find dossier |
| `findDocuments` (dossier) | `POST /business/dossier/findDocuments` | Dossier documents |

## Data models

```swift
DossierInfo(guid: String, name: String, description: String)
DossierDocumentInfo(guid: String, dossierGuid: String, name: String)
```

## Build

```bash
bundle exec pod repo push euronovate PodSpecs/ENSoftServer.podspec --allow-warnings
```

## Known bugs / issues

| # | File | Type | Description |
|---|---|---|---|
| S-1 | `DocumentRoutes.swift` | FIXME | `// FIXME: multipart upload to be completed` — multipart upload is not implemented. The request body is partially built but the logic is incomplete. |
| S-2 | `DocumentService.swift` | FIXME | `// FIXME: "get document" means nothing` — the name `getDocument` is misleading relative to the actual operation (download + processing). |
| S-3 | `DocumentRepository.swift` | FIXME | `// FIXME: Make it private` — `getDocuments` is public but should be accessible only through a use case. |
| S-4 | `APIDocumentService.swift` | FIXME | `// FIXME: set the correct owner` — in the multipart upload, the `owner` field is hardcoded to `"dunno"`. |
