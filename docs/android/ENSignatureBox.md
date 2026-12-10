> Online copy of `android/docs/ENSignatureBox.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENSignatureBox

## What it is

ENSignatureBox is the module that provides the user interface for capturing a freehand signature. It shows a signature pad on which the user draws with a finger or stylus, collects the biometric points (pressure, speed, coordinates) via ENBio, and returns the result through a callback.

## Dependencies

```
ENSignatureBox
  ├── core
  ├── pdfMiddleware
  └── bio
```

## Initialization

```kotlin
val signatureBox = ENSignatureBox.Builder()
    .with(
        ENSignatureBoxConfig(
            signatureBoxType = ENSignatureBoxType.card  // default since 2.0.0, see types below
        )
    )
    .build()
ENSignatureBox.with(signatureBox)
```

## SignatureBox types

| Type | Activity | Description |
|---|---|---|
| `ENSignatureBoxType.card` | `SignatureBoxSimpleActivity` | **Default since 2.0.0.** Rounded card over the dimmed document, with baseline (Material 3) |
| `ENSignatureBoxType.simple` | `SignatureBoxSimpleActivity` | *Deprecated, removed in 3.0.0.* Basic layout, confirm button on the left |
| `ENSignatureBoxType.simpleRightConfirm` | `SignatureBoxSimpleActivity` | *Deprecated, removed in 3.0.0.* Like simple, confirm button on the right |
| `ENSignatureBoxType.theme1` | `SignatureBoxTheme1Activity` | *Deprecated, removed in 3.0.0.* Layout with advanced graphic theme |
| `ENSignatureBoxType.graphologist` | `SignatureBoxGraphologistActivity` | Mode for graphological analysis |

## Showing the signature pad

```kotlin
ENSignatureBox.getInstance().show(
    activity = this,
    pdfContainer = pdfContainer,           // current document
    signatureFieldName = "Signature_1",    // name of the signature field in the PDF
    debugMode = false,                     // shows an overlay with biometric data
    callback = { response ->
        when (response) {
            is ENSignatureBoxResponse.Succes -> {
                val signatureData: ENSignatureDataResult = response.value
                // signatureData.signatureImage — signature image in base64
                // signatureData.bioBlock — encrypted biometric data
            }
            is ENSignatureBoxResponse.Error -> {
                // handle the error
            }
            is ENSignatureBoxResponse.Processing -> {
                // signature being processed
            }
            is ENSignatureBoxResponse.DebugMode -> {
                // debug-mode response
            }
        }
    }
)
```

## Debug mode

When `debugMode = true` is passed, the pad shows an overlay with the X/Y coordinates, pressure and timestamp of every touched point. Useful for verifying the quality of the collected biometric data.

## Checking whether it is already visible

```kotlin
val visible: Boolean = ENSignatureBox.getInstance().isAlreadyVisible()
```

Useful to avoid opening multiple instances at the same time (the viewer uses it before each opening).

## Internal flow

1. `show()` launches the Activity matching the configured type
2. The Activity initializes the `SignaturePad` (custom drawing view)
3. Each touch event is passed to ENBio via `addSignatureTouchedPoint()`
4. On tapping "Confirm", the biometric data is extracted with `getBioContent()` and the signature image is generated
5. The result is returned via `callbackSign`
6. On tapping "Retry", the pad is cleared and the biometric data reset

## Signature field priority

Before opening the SignatureBox, the viewer checks that there are no unsigned signature fields with a higher priority. The priority is read from the `SignatureModel` in the `PdfStructureModel`.

## Build

```bash
./gradlew :signaturebox:bundleReleaseAar -PparamEnv=prod
```

Output AAR: `libs/ENSignatureBox-2.0.0-b200000.aar`

## Known bugs / issues

| # | Location | Description |
|---|---|---|
| 1 | `SignatureBoxBaseActivity.kt:431` | `val extraResignCheck = true //TODO parameter eventualmente` — the parameter controlling the signature's "out of bounds" behavior is hardcoded to `true` instead of being configurable via `ENSignatureBoxConfig`. |
| 2 | `SignatureBoxBaseActivity.kt:94` | `model.debugMode = bundle?.getBoolean("debugMode") == true` is duplicated twice on the same line — redundant code. |
| 3 | General | The ENSignatureBox CHANGELOG is empty — no versions documented. |
