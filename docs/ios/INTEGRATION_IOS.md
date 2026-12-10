> Online copy of `ios/INTEGRATION_IOS.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENMobileSDK iOS (native) — Integration Guide

Modular Swift/Obj-C SDK for digitally signing PDF documents. Delivered as a **local Swift package** of signed binary
XCFrameworks: no CocoaPods, no private repository, no download at build time.

**SDK version**: 2.0.1 · **deployment target** iOS 15.0 · **Xcode** 26 or later (built with
Xcode 26.6: the binaries work with that version and every later one)

---

## 1. Structure

```
ios/
├── ENMobileSDK/          local Swift package
│   ├── Package.swift     one product, ENMobileSDK, with only binary targets
│   └── XCFrameworks/     EN* modules, ENPDFProcessor, ENLibPdf, OpenSSL and the third-party libraries
├── docs/                 per-module documentation
├── sample/               DemoLocalSign: Xcode project that uses the local package
└── INTEGRATION_IOS.md
```

The third-party libraries the SDK depends on (AnyCodable, Swift-JWT and BlueCryptor/BlueRSA/BlueECC, LoggerAPI,
KituraContracts, swift-log, Reachability, SwiftKeychainWrapper, SwiftSignalRClient, XMLCoder, ZIPFoundation) are
included as XCFrameworks built from their public sources; licenses in `THIRD-PARTY-NOTICES.md`.

> **Do not add the same libraries from another source.** If your app already uses one of them through Swift Package
> Manager or CocoaPods, the two copies clash at build or launch time. Use the copy in this package (`import` works
> the same) or contact support.

---

## 2. Add the package

1. Copy `ios/ENMobileSDK` into your project folder (for example `Vendor/ENMobileSDK`).
2. In Xcode: **File → Add Package Dependencies… → Add Local…**, select the copied `ENMobileSDK` folder.
3. Add the **ENMobileSDK** product to your app target (*Frameworks, Libraries, and Embedded Content*: Embed & Sign
   is set automatically).
4. Set the app deployment target to **iOS 15.0** or later.

With XcodeGen:

```yaml
packages:
  ENMobileSDK:
    path: Vendor/ENMobileSDK
targets:
  YourApp:
    dependencies:
      - package: ENMobileSDK
        product: ENMobileSDK
```

Every module (`import ENMobileSDK`, `ENViewer`, `ENSignatureBox`, …) is available after adding the single product.

The XCFrameworks are signed by **Euronovate SA** (Apple Developer ID, team R4V4NUQ9JG): Xcode shows the signer in
the framework inspector and warns if a file was altered.

---

## 3. Info.plist

```xml
<key>NSCameraUsageDescription</key>
<string>Required to capture documents to sign</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>Required to select documents to sign</string>
```

---

## 4. Initialization (builder)

All modules are registered in a single builder chain on `ENMobileSDK`.

```swift
import ENMobileSDK
import ENViewer
import ENSoftServer
import ENPDFMiddleware
import ENBioLibrary
import ENSignatureBox
import ENPubSub
import ENDigitalSignage

ENMobileSDK
    .with(
        enAuthConfig: ENAuthConfig(baseUrl: enauthUrl, license: licenseKey, jwt: jwt),
        enMobileSDKConfig: ENMobileSDKConfig(
            enabledLanguages: [.en, .it],
            networkConfig: ENNetworkConfig(skipSSL: false, oAuth2: nil,   // true only for test servers with a self-signed certificate
                                           customHeaders: [:], customBody: ENCustomBody()),
            keepScreenAlwaysOn: false,
            considerAllSignatureFieldCharacters: true,
            appVersion: appVersion,
            defaultSignatureMode: .graphometricFEA
        )
    )
    .with(customTheme: DefaultTheme())
    .with(certificateOwnerInfo: certificateOwnerInfo)
    .with(logLevel: .debug, logServerSource: .none)
    .with { initCallback in print(initCallback) }
    .with(responseCallback: { response in print(response) })
    .with(authenticable: ENPDFMiddleware.with(config: pdfMiddlewareConfig).build())
    .with(authenticable: ENSoftServer.with(softServerConfig: softServerConfig).build())
    .with(authenticable: ENBioLibrary.with(bioLibraryConfig: ENBioLibraryConfig(publicKey: publicKey)).build())
    .with(authenticable: ENDigitalSignage.with(digitalSignageConfig: digitalSignageConfig).build())
    .with(authenticable: ENPubSub.with(pubsubConfig: pubSubConfig).build())
    .with(authenticable: ENSignatureBox.with(signatureBoxConfig:
        ENSignatureBoxConfig(signatureSourceType: .any,
                             signatureImageConfig: .signatureSignerNameAndTimestamp(watermarkReservedHeight: 0.3),
                             useAlpha: false, signatureContentMode: .ignoreFieldRatio,
                             enableSignatureOverwrite: true)).build())
    .with(authenticableToEndBuilder:
        ENViewer.with(config: ENViewerConfig(signFieldPlaceholder: .defaultPlaceholder,
                                             idleTimeout: 4, viewDocumentAfterClose: false)).build())
    .build { mobileSDK in
        // SDK ready
    }
```

See `sample/DemoLocalSign/DocumentListViewController.swift` for the complete, real-world initialization (offline init with the JWT license).

---

## 5. Events and signing

The SDK communicates via socket events. Subscribing and publishing:

```swift
// sign a local document, FES/FEA (as in the demo)
let docum = ENDocum(name: name, url: fileURL.absoluteString)
ENMobileSDK.publish(
    model: docum,
    toListenerToEvent: .signLocalDocument(document: docum, forcedSignatureMode: .graphometricFES)
)

// sign a remote document
ENMobileSDK.publish(model: guid, toListenerToEvent: .signDocument(guid: guid))

// outcomes
ENMobileSDK.subscribe(toSocketEvent: .closedDocument()) { _ in /* signed/closed */ }
ENMobileSDK.subscribe(toSocketEvent: .abortedDocument)  { _ in /* cancelled */ }
```

> ⚠️ **Subscribe after `build()`.** `ENMobileSDK.with(enAuthConfig:enMobileSDKConfig:)` clears every
> existing subscription, so callbacks registered before initialization never fire (no error is reported).
> Register your `subscribe(...)` calls once the builder has completed, e.g. right after `build()`.

The viewer and the signature pad are presented natively (UIViewController).

### 5.1 Encrypting biometric data with a per-document certificate (multiple end customers)

If your app is distributed to multiple end customers and each of them must encrypt the signature's biometric data (stroke path, pressure, timing) with **its own certificate** instead of a single fixed one, pass the X.509 certificate (PEM, base64-encoded) when opening the **local** document:

```swift
// Event-based flow (as in the demo)
let docum = ENDocum(name: name, url: fileURL.absoluteString, publicKey: "<end-customer-pem-certificate-base64>")
ENMobileSDK.publish(
    model: docum,
    toListenerToEvent: .signLocalDocument(document: docum, forcedSignatureMode: .graphometricFES)
)

// or a direct call to ENPDFMiddleware
ENMobileSDK.shared?.pdfMiddleware?.openDocument(
    fromLocalSourceType: .unWritableUrl(url: fileURL),
    fileName: name,
    publicKey: "<end-customer-pem-certificate-base64>"
) { response in /* ... */ }
```

- `publicKey` is **optional and per-document**: each document opening can use a different certificate; there is no need to configure it at SDK initialization.
- The certificate is used **only** to encrypt the biometric data block. It is not the PDF signing certificate (that one is configured at init, §4, `ENCertificateOwnerInfo`/signature config).
- If `publicKey` is not passed, the SDK falls back to the `ENBioLibraryConfig(publicKey:)` set at init (§4) — behavior is unchanged for integrators who do not use this option.
- For **remote** documents (`openDocument(fromGuid:)`) the certificate is already delivered by the SoftServer backend together with the document — it must not be passed manually.

See also [ENBioLibrary.md](ENBioLibrary.md).

---

## 6. Per-module documentation

Detailed reference in [`docs/`](./):

| Module | Doc |
|---|---|
| Core | [ENMobileSDK_Core.md](ENMobileSDK_Core.md) |
| Utils | [ENUtils.md](ENUtils.md) |
| BioLibrary | [ENBioLibrary.md](ENBioLibrary.md) |
| PDFMiddleware | [ENPDFMiddleware.md](ENPDFMiddleware.md) |
| Presenter | [ENPresenter.md](ENPresenter.md) |
| SignatureBox | [ENSignatureBox.md](ENSignatureBox.md) |
| SoftServer | [ENSoftServer.md](ENSoftServer.md) |
| PubSub | [ENPubSub.md](ENPubSub.md) |
| Viewer | [ENViewer.md](ENViewer.md) |
| DigitalSignage | [ENDigitalSignage.md](ENDigitalSignage.md) |

---

## 7. Sample demo — Local FES/FEA signing (standalone buildable)

The demo in `sample/` is **minimal**, built with UIKit: it signs a PDF **locally** in **FES** or **FEA**
mode, picking the document from the included sample list **or from a file on the device** (`UIDocumentPicker`).
**Offline** license, no server required: paste your JWT in
`sample/DemoLocalSign/DocumentListViewController.swift`
(the published sample contains no license).

The Xcode project is included and uses the package in `../ENMobileSDK`:

```bash
open sample/DemoLocalSign.xcodeproj
```

Set your **Team** (target `DemoLocalSign` → Signing & Capabilities) to run on a device; the simulator needs no
signing. From the command line:

```bash
cd sample
xcodebuild -project DemoLocalSign.xcodeproj -scheme DemoLocalSign \
  -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

`sample/project.yml` is the [XcodeGen](https://github.com/yonaskolb/XcodeGen) spec the project was generated from:
you only need it if you want to regenerate the project. See [LICENSING.md](../LICENSING.md) for the other licensing modes.
