> Online copy of `ios/docs/ENPDFMiddleware.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENPDFMiddleware

## What it is

ENPDFMiddleware is the Swift layer that abstracts all PDF operations. It wraps `ENPDFProcessor` (ObjC) and takes care of: opening local and remote documents, parsing the structure (AcroFields), signing, filling textbox/checkbox values, and updating the document status on ENSoftServer.

## Dependencies

```
ENPDFMiddleware
  ├── ENMobileSDK (core)
  ├── ENPDFProcessor
  ├── ENSoftServer
  ├── ENSignatureBox
  └── ENUtils
```

CocoaPods dependencies: `AnyCodable-FlightSchool`, `KituraContracts`.

## Initialization

```swift
let middleware = ENPDFMiddleware
    .with(config: ENPDFMiddlewareConfig(
        closeDocumentStatusOnConfirm: true,   // set status to CLOSE on confirm
        abortDocumentStatusOnCancel: true,    // set status to ABORT on cancel
        disableBackButtonWhenSignaturesCompleted: false
    ))
    .build()
```

## Main API

### Opening a remote document (by GUID)

```swift
// async/await version
let container = try await ENMobileSDK.shared?.pdfMiddleware?.openDocumentAsync(
    fromGuid: "document-uuid",
    isReadOnly: false
)

// Completion handler version
ENMobileSDK.shared?.pdfMiddleware?.openDocument(fromGuid: "document-uuid") { response in
    switch response {
    case .success(let container):
        // container.structureModel.json contains the JSON for the WebView
    case .error(let error):
        // handle the error
    }
}

// Multipart version (for large documents)
ENMobileSDK.shared?.pdfMiddleware?.openDocumentMultipart(fromGuid: "uuid") { response in ... }
```

### Opening a local document

```swift
ENMobileSDK.shared?.pdfMiddleware?.openDocument(
    fromLocalSourceType: .unWritableUrl(url: pdfURL),
    fileName: "contract",
    isReadOnly: false
) { response in
    switch response {
    case .success(let tuple):
        let container = tuple.container
        let newName = tuple.newName
    case .error(let error): break
    }
}
```

### Signing a document

Signing is handled internally by the viewer. For direct use:

```swift
try await ENMobileSDK.shared?.pdfMiddleware?.signPDF(
    pdfContainer: container,
    signatureFieldName: "Firma_1",
    signatureImage: base64ImageString,
    biometricBlock: base64BioData,
    signerName: "Mario Rossi"
)
```

### Updating the document status

```swift
try await ENMobileSDK.shared?.pdfMiddleware?.updateDocument(withStatus: .close)
try await ENMobileSDK.shared?.pdfMiddleware?.updateDocument(withStatus: .abort)
```

### Checking the signature status

```swift
// Enable/disable the confirm button based on mandatory signatures
ENMobileSDK.shared?.pdfMiddleware?.checkSignaturesStatus()

// Check whether at least one signature has been applied
let hasSigned = ENMobileSDK.shared?.pdfMiddleware?.containsAtLeastSignatureSigned() ?? false
```

## Data model

### PDFContainer

```swift
PDFContainer(
    structureModel: ENPDFStructureModel,  // extracted AcroFields
    guid: "uuid",                          // remote documents only
    path: "/path/to/temp.pdf",             // local temporary file
    pdfSourceType: .server,                // .local or .server
    hashHex: "sha256hex",
    pdfFileLenght: 12345,
    publicKey: "...",
    contentWidth: 12345,
    owner: "owner",
    documentStatus: .open,
    documentTypeMnemonic: .signature       // .signature, .termsCondition, .presaVision
)
```

### ENSigner

The middleware handles the concept of "signer" (`ENSigner`): each signer has its own signatures, checkboxes, textboxes and radio buttons. `ENSignersManagerController` aggregates this data from the PDF pages.

## ENPDFProcessor (ObjC)

The underlying ObjC module exposes `ENPDFProcessorManager` with the methods:
- `readDocument(fromPath:andElaborateSignField:...)` — reads and saves the PDF
- `readDocumentWithoutSave(fromPath:...)` — reads without saving (read-only)
- `readDocument(fromBase64:...)` — reads from a base64 string

## Build

```bash
bundle exec pod repo push euronovate PodSpecs/ENPDFMiddleware.podspec --allow-warnings
```

## Known bugs / issues

| # | File | Type | Description |
|---|---|---|---|
| P-1 | `ENPDFMiddleware.swift` | FIXME | `// FIXME: code copied three times` — the methods `openDocument(fromGuid:)`, `openDocumentAsync(fromGuid:)` and `openDocumentMultipart(fromGuid:)` contain almost identical logic. It should be refactored into a common private method. |
| P-2 | `ENPDFMiddleware.swift` | FIXME | `// FIXME: same value as ENPDFProcessorManager` — the constant `signatureFieldIdentifier = "ENSGN"` is duplicated between Swift and ObjC. It should be centralized. |
| P-3 | `ENPDFMiddleware.swift` | Workaround | Same issue as the Android version (August 2023): the backend does not insert the ENBookmark bookmark into signature fields, so the priority is read manually from `remoteDocument`. Awaiting a server-side fix. |
| P-4 | `DocumentRoutes.swift` | FIXME | `// FIXME: multipart upload to be completed` — multipart document upload is not fully implemented. Also present in `DocumentService.swift` and `DocumentRepository.swift`. |
| P-5 | `DocumentService.swift` | FIXME | `// FIXME: "get document" means nothing` — the function name `getDocument` is misleading and should be renamed to `downloadDocument`. |
| P-6 | `DocumentRepository.swift` | FIXME | `// FIXME: Make it private` — `getDocuments` should be private and accessible only through a use case, but it is still public. |
