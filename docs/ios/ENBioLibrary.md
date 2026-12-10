> Online copy of `ios/docs/ENBioLibrary.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENBioLibrary

## What it is

ENBioLibrary is the module responsible for capturing and encrypting biometric data during signing. It captures the points of the signature stroke (X/Y coordinates, pressure, timestamp) through `ENSignaturePoint` and encrypts them into an XML block through the ObjC layer `ENBioLibraryObjC` (which uses OpenSSL). The result is a base64 string that is attached to the signature in the PDF.

## Structure

The module is split into two layers:

- **ENBioLibraryObjC** — native ObjC layer with `BioBlockManager`, `BioBlock`, `BioPacket`. Handles encryption with OpenSSL.
- **ENBioLibrary** — Swift layer that wraps the ObjC one, normalizes pressure and handles the business logic.

## Dependencies

```
ENBioLibrary
  ├── ENMobileSDK (core)
  ├── ENBioLibraryObjC
  └── ENUtils
```

## Initialization

```swift
let bioLibrary = ENBioLibrary
    .with(bioLibraryConfig: ENBioLibraryConfig(
        publicKey: "your-rsa-public-key"  // optional, can be passed per document
    ))
    .build()
```

## Per-document public key (multiple end customers)

`ENBioLibraryConfig(publicKey:)` above sets an **app-wide default**. If you need a different certificate for each document (e.g. an app distributed to multiple end customers, each with its own certificate), pass `publicKey` when opening the document — it takes precedence over the default, which remains as the fallback when not specified:

```swift
// Event-based flow (used by ENViewer/ENDigitalSignage)
let docum = ENDocum(name: "contract", url: fileUrl.absoluteString, publicKey: "<end-customer-pem-base64>")
ENMobileSDK.publish(model: docum, toListenerToEvent: .signLocalDocument(document: docum))

// Direct call to ENPDFMiddleware
ENMobileSDK.shared?.pdfMiddleware?.openDocument(
    fromLocalSourceType: .unWritableUrl(url: fileUrl),
    fileName: "contract",
    publicKey: "<end-customer-pem-base64>"
) { response in /* ... */ }
```

If `publicKey` is not passed (`nil`), the SDK falls back to `ENBioLibraryConfig.publicKey` — behavior is unchanged for integrators who do not use this option. For **remote** documents (`openDocument(fromGuid:)`) the certificate is already delivered by the SoftServer backend; it must not be passed manually.

On Android the equivalent is `ENMobileSDK.openDocument(documentBase64, certPemBase64:, ...)` — same behavior, same purpose.

## Usage

ENBioLibrary is used internally by `ENSignatureBoxViewModel`. For direct use:

```swift
let bioResponse = ENMobileSDK.shared?.bioLibrary?.add(
    points: signaturePoints,           // array of ENSignaturePoint
    maximumX: UInt(viewWidth),
    maximumY: UInt(viewHeight),
    softwareVersion: "1.0",
    pdfHash: container.hashHex ?? "",
    pdfSize: UInt(container.pdfFileLenght ?? 0),
    publicKey: container.publicKey ?? "",
    hasBeenUsedFinger: true,           // false if Apple Pencil
    startDate: startDate,
    isInDebugMode: false,
    signatureType: .graphometricFEA
)

switch bioResponse {
case .encodedXml(let base64String):
    // pass to ENPDFMiddleware.signPDF(biometricBlock: base64String)
case .encodedXmlAndImage(let xml, let image):
    // xml + signature image
case .rawData(let points):
    // raw points (debug mode)
case .justPoint(let point):
    // single point
}
```

## ENSignaturePoint

```swift
ENSignaturePoint(
    id: 0,
    location: CGPoint(x: 100, y: 200),
    timeStamp: Int(Date().timeIntervalSince1970 * 1000),
    force: 0.5,                          // normalized pressure
    source: .finger,                     // .finger or .pen
    maxForceForPoint: 1.0
)
```

## Pressure normalization

- **Finger**: range 0–2 (`fingerTabletPressureRange`)
- **Apple Pencil**: range 0–2048 (`stylusTabletPressureRange`)

Pressure is normalized based on the point's `maxForceForPoint`. If the normalized value is < 1, it is forced to 1 to avoid 0 values in the XML.

## Build

```bash
# ENBioLibraryObjC first, then ENBioLibrary
bundle exec pod repo push euronovate PodSpecs/ENBioLibraryObjC.podspec --allow-warnings
bundle exec pod repo push euronovate PodSpecs/ENBioLibrary.podspec --allow-warnings
```

## Known bugs / issues

No explicit TODO/FIXME found. The module is stable. Note that the commented-out ObjC code in the `add(points:...)` method shows a previous version of the API (`bioBlockManager?.addBioPacket(...)`) that has been replaced by the current batch version.
