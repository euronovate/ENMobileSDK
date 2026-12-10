> Online copy of `android/docs/ENPdfMiddleware.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENPdfMiddleware

## What it is

ENPdfMiddleware is the abstraction layer for all operations on PDF files. It wraps the native `ENLibPdf` library (Euronovate proprietary AAR) and handles: parsing the document structure, extracting acrofields (signature fields, textboxes, checkboxes), applying signatures and values, and managing temporary files.

## Dependencies

```
ENPdfMiddleware
  ├── core
  └── softserver
```

External dependencies: `ENLibPdf` (native PDF library), Gson.

## Initialization

```kotlin
val pdfMiddleware = ENPdfMiddleware.Builder()
    .with(ENPdfMiddlewareConfig())
    .build()
ENPdfMiddleware.with(pdfMiddleware)
```

On init, it copies the `KlokanTechNotoSans-Regular.ttf` font to the external directory and registers it in PdfCommon.

## Main API

### Extract the structure of a local document

```kotlin
val pdfBytes: ByteArray = /* read the PDF file */

val pdfContainer = ENPdfMiddleware.getInstance().extractPdfStructureModel(
    pdfContainer = PdfContainer(pdfPermissionType = PdfPermissionType.readWrite),
    document = pdfBytes
)

// pdfContainer.structModel now contains all the acrofields
val signatures = pdfContainer.structModel!!.getAllSignatures()
val textBoxes = pdfContainer.structModel!!.getAllAcrofields<TextBoxModel>()
```

### Extract the structure of a remote document

```kotlin
val pdfContainer = ENPdfMiddleware.getInstance().extractPdfStructureModel(
    pdfContainer = PdfContainer(),
    document = pdfBytes,
    remoteDocument = documentFromServer  // Document object from ENSoftServer
)
// Automatically sets guid, hash, owner, status, and signature field priority
```

### Sign a document

```kotlin
// Suspend function — call from a coroutine
val updatedContainer = ENPdfMiddleware.getInstance().signPDF(
    pdfContainer = pdfContainer,
    sFieldName = "Signature_1",
    signatureImage = base64ImageString,
    bioblock = base64BiometricData,   // null for FES
    signerName = "Mario Rossi"
)
```

Behavior varies depending on the document type:
- **Remote**: calls `ENSoftServer.documentRepository.acquireSign()` and updates hash and contentWidth
- **Local**: signs the PDF directly via `ENPdfController.signPDF()`
- **Offline**: `//TODO` — not yet implemented

### Apply acrofields (textboxes and checkboxes)

```kotlin
val updatedContainer = ENPdfMiddleware.getInstance().apposeAcrofield(
    pdfContainer = pdfContainer,
    pTextBoxCollection = hashMapOf("FieldName" to "Value"),
    pCheckBoxCollection = hashMapOf("CheckBox1" to "Yes")
)
```

Here too, behavior depends on the type:
- **Remote**: calls `ENSoftServer.documentRepository.acquireAcrofieldValue()`
- **Local**: writes directly into the PDF
- **Offline**: `//TODO` — not yet implemented

## Data model

### PdfContainer

The main container that travels throughout the SDK:

```kotlin
PdfContainer(
    guid = "uuid",                          // remote documents only
    path = "/path/to/temp.pdf",             // local temporary file
    pdfDoc = PdfDoc,                        // handle to the open document
    structModel = PdfStructureModel,        // extracted acrofields
    hashHex = "sha256hex",                  // document hash
    contentWidth = 12345L,                  // size in bytes
    pdfSourceType = PdfSourceType.Remote,   // Local / Remote / Offline
    pdfPermissionType = PdfPermissionType.readWrite,
    documentStatus = ENDocumentStatus.OPEN,
    documentSignatureMode = SignatureMode.GraphometricFea
)
```

`forcedSignatureMode` is an alias of `documentSignatureMode` with the name used on iOS (`PDFContainer.forcedSignatureMode`).

### Acrofield

```kotlin
// Signature
SignatureModel(
    name = "Signature_1",
    isSigned = false,
    priority = 1,
    signerName = "Mario Rossi",
    mandatory = true
)

// Textbox
TextBoxModel(name = "Name", value = "Mario", mandatory = true)

// Checkbox
CheckBoxModel(name = "Accept", value = CheckBoxValue.Checked, exportValue = "Yes")
```

## Build

```bash
./gradlew :pdfMiddleware:bundleReleaseAar -PparamEnv=prod
```

Output AAR: `libs/ENPdfMiddleware-2.0.0-b200000.aar`

## Known bugs / issues

| # | Location | Description |
|---|---|---|
| 1 | `ENPdfMiddleware.kt` (`signPDF` method) | The `isOffline()` branch contains only `//TODO` and returns `pdfContainer` unchanged — offline signing is not implemented. |
| 2 | `ENPdfMiddleware.kt` (`apposeAcrofield` method) | Same problem: the offline branch is a `//TODO` that returns the container unchanged. |
| 3 | `ENPdfMiddleware.kt` (August 2023 comment) | The backend does not insert the ENBookmark bookmark into server-side-created signature fields, making it impossible to handle priority and mandatory status from the PDF alone. The fix is applied manually in code by reading the data from `remoteDocument`. Awaiting a server-side fix. |
