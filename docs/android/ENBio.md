> Online copy of `android/docs/ENBio.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENBio

## What it is

ENBio is the module responsible for collecting and managing biometric data during signing. It captures the points of the signature stroke (X/Y coordinates, pressure, timestamp) and serializes them into an encrypted block (`SignatureBioBlock`) that is then attached to the signature in the PDF.

## Dependencies

```
ENBio
  └── core
```

External dependencies: BouncyCastle (encryption), androidx.security.crypto.

## Initialization

```kotlin
val bio = ENBio.Builder().build()
ENBio.with(bio)
```

No additional configuration is required. On init, `currentBioBlock` is reset.

## Usage (via extension functions)

ENBio does not expose methods directly on the instance; it works through extension functions:

```kotlin
// Add a point touched during signing
ENBio.getInstance().addSignatureTouchedPoint(
    ENSignaturePoint(
        x = event.x,
        y = event.y,
        pressure = event.pressure,
        timestamp = System.currentTimeMillis(),
        sourceType = ENSignatureSourceType.FINGER
    )
)

// Clear the biometric data (e.g. when the user taps "Retry")
ENBio.getInstance().clearBioPackets()

// Get the encrypted biometric block (call this when the signature is confirmed)
val bioResponse: ENBioResponse = ENBio.getInstance().getBioContent(
    documentSize = pdfContainer.contentWidth,
    isFea = true,
    debugMode = false
)

when (bioResponse) {
    is ENBioResponse.encodedXml -> {
        val bioBase64: String = bioResponse.value
        // pass to ENPdfMiddleware.signPDF(bioblock = bioBase64)
    }
    is ENBioResponse.error -> { /* handle error */ }
}
```

## Signature source types

```kotlin
ENSignatureSourceType.FINGER   // finger
ENSignatureSourceType.STYLUS   // stylus
ENSignatureSourceType.MOUSE    // mouse (emulator)
```

## Biometric block structure

`SignatureBioBlock` contains the list of `ENSignaturePoint`s collected during signing. When `getBioContent()` is called, the points are serialized to XML and encrypted with BouncyCastle before being returned as a base64 string.

## Build

```bash
./gradlew :bio:bundleReleaseAar -PparamEnv=prod
```

Output AAR: `libs/ENBio-2.0.0-b200000.aar`

## Known bugs / issues

No explicit TODO/FIXME found in this module's source code. The module is simple and stable.
