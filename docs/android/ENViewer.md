> Online copy of `android/docs/ENViewer.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENViewer

## What it is

ENViewer is the main module for viewing and signing PDF documents. It acts as an orchestrator: it receives a document (local or remote), opens it in a WebView via ENPresenter (pdf.js), handles user interactions (signature, checkbox, textbox) and coordinates all the other modules (ENSignatureBox, ENPdfMiddleware, ENSoftServer).

## Dependencies

```
ENViewer
  ├── core
  ├── pdfMiddleware
  ├── bio
  ├── signaturebox
  ├── softserver
  └── presenter
```

## Initialization

```kotlin
val viewer = ENViewer.Builder()
    .with(
        ENViewerConfig(
            viewerType = ENViewerType.topBar,   // default since 2.0.0, can be omitted
            idleTimeout = 60000                 // ms of inactivity before emitting viewerIsIdle (optional)
        )
    )
    .build()
ENViewer.with(viewer)
```

Inside `with()`, the viewer:
- initializes ENPresenter
- initializes ENViewerRepository
- subscribes to the core's `viewDocument`, `signDocument`, `viewerDidClose` events

## Opening a document

### From an event (standard flow with ENPubSub / ENDigitalSignage)

The viewer automatically listens for the `signDocument` and `viewDocument` events emitted by the core. There is no need to call anything manually.

### Manually

```kotlin
// Local document (base64)
ENMobileSDK.getInstance().openDocument(
    documentBase64 = base64String,
    certPemBase64 = certString,       // optional
    readOnly = false,
    documentSignatureMode = SignatureMode.GraphometricFea
)

// Remote document (GUID from the server)
ENMobileSDK.getInstance().openRemoteDocument(
    guid = "document-uuid",
    readOnly = false
)
```

### Direct start with PdfContainer

```kotlin
ENViewer.getInstance().start(pdfContainer)
```

## Viewer types

| Type | Activity | Description |
|---|---|---|
| `ENViewerType.topBar` | `ENViewerTopBarActivity` | **Default since 2.0.0.** Top bar and compact bottom bar (Material 3), read-only preview |
| `ENViewerType.simple` | `ENViewerSimpleActivity` | *Deprecated, removed in 3.0.0.* Minimal layout |
| `ENViewerType.theme1` | `ENViewerTheme1Activity` | *Deprecated, removed in 3.0.0.* Layout with navigation bar and signature counter |

## Signing flow

1. The document is rendered in the WebView via pdf.js
2. The user taps a signature field → `onClicked()` via the JavaScript interface
3. The viewer checks: document is editable, SignatureBox not already visible, field not already signed, mandatory acrofields filled in, priority respected
4. If there are textboxes/checkboxes to save before signing, it calls `ENPdfMiddleware.apposeAcrofield()`
5. It opens `ENSignatureBox` to capture the signature
6. On the ENSignatureBox response, it calls `ENPdfMiddleware.signPDF()`
7. It updates the WebView with the applied signature field
8. When all fields are signed, it enables the confirm button
9. On confirmation, it updates the document status on ENSoftServer and closes the viewer

## Supported signature modes

- `SignatureMode.GraphometricFea` — FEA graphometric signature
- `SignatureMode.GraphometricFes` — FES graphometric signature
- `SignatureMode.OtpByDocumentGuid` — OTP signature (remote documents only)

## Closing the viewer

```kotlin
ENViewer.getInstance().close()
// or via event
ENMobileSDK.emitEvent(ENEventType.abortedDocument)
```

## Idle timeout

If `idleTimeout` is configured, the `ENEventType.viewerIsIdle` event is emitted after N milliseconds without touches. The app can use it to close the viewer automatically.

## Build

```bash
./gradlew :viewer:bundleReleaseAar -PparamEnv=prod
```

Output AAR: `libs/ENViewer-2.0.0-b200000.aar`

## Known bugs / issues

| # | Location | Description |
|---|---|---|
| 1 | `ENViewerBaseActivity.kt:113` | `TODO REMOVE 30/08/2022` — access to `pdfDoc.fields.all` left in as a workaround to improve SignatureBox opening times. It has not been removed. |
| 2 | `ENViewerBaseActivity.kt:432` | `TODO` — validation of mandatory fields before signing was implemented as a "temporary change for SAIT". The comment warns that it could cause problems if a customer sets mandatory fields without filling them in. |
| 3 | `ENViewerSimpleActivity.kt:269` | `isTERMSC()` block commented out with `//TODO` — the logic to enable the confirm button when the end of the document is reached (for T&C documents) is not implemented. |
| 4 | `ENViewerTheme1Activity.kt:264` | Same problem as item 3, for the Theme1 theme. |
| 5 | `ENViewer.kt` | Use of `GlobalScope.launch` to open the document — deprecated; it should be replaced with a lifecycle-bound scope. |
