> Online copy of `ios/docs/ENSignatureBox.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENSignatureBox

## What it is

ENSignatureBox provides the user interface for capturing handwritten signatures on iOS. It uses `PencilKit` for drawing, supports Apple Pencil and finger input, captures biometric points through ENBioLibrary, and returns the result (image + encrypted biometric data) via a callback.

## Dependencies

```
ENSignatureBox
  ├── ENMobileSDK (core)
  └── ENBioLibrary
```

## Initialization

```swift
let signatureBox = ENSignatureBox
    .with(signatureBoxConfig: ENSignatureBoxConfig(
        signatureSourceType: .any,                 // .any (finger or Apple Pencil), .finger, .pen
        signatureImageConfig: .signatureAndSignerName(watermarkReservedHeight: 0.2),
        useAlpha: false,
        signatureContentMode: .keepFieldRatio,     // .keepFieldRatio or .ignoreFieldRatio
        enableSignatureOverwrite: false,
        layoutType: .card,                         // default since 2.0.0; also .graphologist
        showInFullScreen: false,
        minBioPackagesToAllowConfirmation: 10
    ))
    .build()
```

## Layout types

| Type | ViewController | Description |
|---|---|---|
| `.card` | `ENSignatureBoxCardViewController` | **Default since 2.0.0.** Rounded card over the dimmed document, with baseline |
| `.layout1` | `ENSignatureBoxViewController` | *Deprecated, removed in 3.0.0.* Standard layout with top and bottom bars |
| `.layout2` | `ENSignatureBoxViewController2` | *Deprecated, removed in 3.0.0.* Alternative layout |
| `.layout3` | `ENSignatureBoxViewController3` | *Deprecated, removed in 3.0.0.* Layout with a cancel button |
| `.graphologist` | `GraphologistSignatureBoxViewController` | Mode for graphological analysis |

## Showing the signature pad

```swift
ENMobileSDK.shared?.signatureBox?.present(
    inViewController: self,
    pdfContainer: pdfContainer,
    fieldSize: CGSize(width: 1200, height: 700),
    andSignerName: "Mario Rossi",
    debugMode: false,
    callback: { response in
        switch response {
        case .success(let bioResponse):
            switch bioResponse {
            case .encodedXmlAndImage(let xml, let image):
                // xml = encrypted biometric data in base64
                // image = signature image
            case .encodedXml(let value):
                // biometric data only
            case .rawData(let points):
                // raw points (debug mode)
            default: break
            }
        case .error(let error):
            // handle the error
        }
    },
    cancelAction: {
        // user cancelled
    }
)
```

## Debug mode

With `debugMode: true`, a label is shown with the X/Y coordinates, pressure and timestamp of every touched point. Useful for checking the quality of the biometric data.

## Signature image configuration

```swift
// Signature only
ENSignatureImageConfig.signatureOnly

// Signature + signer name (with watermark)
ENSignatureImageConfig.signatureAndSignerName(watermarkReservedHeight: 0.2)

// Signature + timestamp
ENSignatureImageConfig.signatureAndTimestamp(watermarkReservedHeight: 0.15)

// Signature + name + timestamp
ENSignatureImageConfig.signatureSignerNameAndTimestamp(watermarkReservedHeight: 0.25)

// Custom watermark
ENSignatureImageConfig.signatureWithCustomWatermark(
    watermarkReservedHeight: 0.2,
    // other parameters
)
```

## Orientation handling

The SignatureBox locks the device orientation when it opens, to prevent the signature from being distorted during rotation.

## Build

```bash
bundle exec pod repo push euronovate PodSpecs/ENSignatureBox.podspec --allow-warnings
```

## Known bugs / issues

No explicit TODO/FIXME found in the main ENSignatureBox source code. The module is well structured, with the ViewModel separated from the View.
