> Online copy of `ios/docs/ENViewer.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENViewer

## What it is

ENViewer is the main module for viewing and signing PDF documents on iOS. It handles opening the document (local or remote), rendering it in a WebView with pdf.js, and user interactions (signatures, checkboxes, textboxes), and it coordinates ENPDFMiddleware, ENSignatureBox and ENSoftServer.

## Dependencies

```
ENViewer
  ├── ENMobileSDK (core)
  ├── ENPresenter
  ├── ENPDFMiddleware
  ├── ENSignatureBox
  └── ENSoftServer
```

## Initialization

```swift
let viewer = ENViewer
    .with(config: ENViewerConfig(
        signFieldPlaceholder: SignFieldPlaceholder(...),
        idleTimeout: 60.0,              // seconds of inactivity (optional)
        viewDocumentAfterClose: false,  // reopen in read-only mode after signing
        viewerType: .topBar             // default since 2.0.0, can be omitted
    ))
    .build()

// Register it in the core
ENMobileSDK.with(...).with(authenticableToEndBuilder: viewer).build()
```

At init, the viewer automatically subscribes to these events:
- `.signDocument` — opens the remote document for signing
- `.signLocalDocument` — opens a local document for signing
- `.viewDocument` — opens the remote document in read-only mode
- `.viewLocalDocument` — opens a local document in read-only mode
- `.viewerDidClose` — resets the `hasAlreadyRequestedSignDocument` flag
- `.viewerIsIdle` — closes the viewer if `idleTimeout` is configured

## Opening a document manually

```swift
// Remote document (by GUID)
ENMobileSDK.publish(
    model: "document-uuid",
    toListenerToEvent: .signDocument(guid: "document-uuid")
)

// Local document
ENMobileSDK.publish(
    model: ENDocum(name: "contract.pdf", url: fileURL.absoluteString),
    toListenerToEvent: .signLocalDocument(document: docum)
)

// Or directly with an already opened PDFContainer
ENMobileSDK.shared?.viewer?.present(
    pdfContainer: container,
    json: container.structureModel.json!,
    in: viewController
)
```

## Viewer types

| Type | Description |
|---|---|
| `.topBar` | **Default since 2.0.0.** Top bar and compact bottom bar, read-only preview |
| `.layout1` | *Deprecated, removed in 3.0.0.* Side (portrait) or bottom (landscape) navigation bar with SwiftUI |
| `.layout2` | *Deprecated, removed in 3.0.0.* Sidebar + floating buttons with SwiftUI |

## Signing flow

1. The viewer receives the `signDocument` event with the GUID
2. It calls `ENPDFMiddleware.openDocument(fromGuid:)` to download and parse the PDF
3. It opens `ENViewerViewController` with the document structure JSON
4. The document is rendered in the WebView through pdf.js
5. The user taps a signature field → JavaScript callback `onClicked`
6. The viewer checks: document is editable, mandatory AcroFields are filled in, priority is respected
7. It opens `ENSignatureBox` to capture the signature
8. On response, it calls `ENPDFMiddleware.signPDF()` or `acquireSign()` on the server
9. It updates the WebView with the signed field
10. When all mandatory signatures are completed, it enables the confirm button
11. On confirm, it updates the document status on ENSoftServer and closes the viewer

## Idle timeout

```swift
ENViewerConfig(idleTimeout: 30.0)  // closes the viewer after 30 seconds without touches
```

Handled by `ENViewerIdleManager` with a `Timer` that resets on every touch.

## Closing the viewer

```swift
ENMobileSDK.shared?.viewer?.closeViewer()
```

## Build

```bash
bundle exec pod repo push euronovate PodSpecs/ENViewer.podspec --allow-warnings
```

## Known bugs / issues

| # | File | Line | Type | Description |
|---|---|---|---|---|
| V-1 | `ENViewerViewController.swift` | ~436 | TODO | `// TODO: opened a Jira task to enable this feature at a later stage` — the call to `apposeAcrofields` before confirmation is commented out. Textbox/checkbox values are not saved locally before the document is confirmed. |
| V-2 | `ENViewerViewController.swift` | ~867 | TODO | `// TODO: temporary change made for SAIT` — validation of mandatory fields before signing is a temporary patch, same situation as the Android version. |
| V-3 | `ENViewerViewController.swift` | ~1235 | FIXME | `// FIXME: Manage Error for resend...` — error handling when the OTP resend fails is not implemented; the error is only printed to the console. |
