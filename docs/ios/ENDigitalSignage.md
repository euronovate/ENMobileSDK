> Online copy of `ios/docs/ENDigitalSignage.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENDigitalSignage

## What it is

ENDigitalSignage is the highest-level module of the iOS SDK. It handles playback of multimedia content (videos, images) in "digital signage" mode on an iOS device, with the ability to present Calls-To-Action (CTAs) that start the signing flow for a document. It is the typical entry point for signing kiosks and totems.

## Dependencies

ENDigitalSignage depends on all the other modules through the core:

```
ENDigitalSignage
  ├── ENMobileSDK (core)
  └── ENUtils
```

CocoaPods dependencies: `XMLCoder`.

## Initialization

```swift
// With a remote server
let digitalSignage = ENDigitalSignage
    .with(digitalSignageConfig: ENDigitalSignageConfig(
        baseURL: "https://your-signage-server",
        licenseCode: "your-license-code",
        ctaConfig: ENCTAConfig(
            component: ENCTAUIComponent(...),
            presentationType: ENCTAType(...)
        )
    ))
    .build()

// With local media
let digitalSignage = ENDigitalSignage
    .with(digitalSignageConfig: ENDigitalSignageConfig(
        mediaConfig: ENMediaConfig(...),
        ctaConfig: ENCTAConfig(...)
    ))
    .build()
```

## Starting digital signage

```swift
ENMobileSDK.shared?.digitalSignage?.present(in: viewController)
```

This presents `Infinite` (the content player) in the provided `viewController`.

## Playlist management

ENDigitalSignage downloads and caches the playlist content:

```swift
// Internally, fetchPlaylistContents handles:
// 1. Comparison with the locally saved playlist
// 2. Download of missing files (with MD5 check)
// 3. Saving into per-schedule subdirectories
// 4. Sequential download queue (one file at a time)
```

Files are saved in the app's `Documents` directory, organized by schedule name.

## Data model

```swift
ENDigitalSignageConfig(
    baseURL: "https://...",
    licenseCode: "...",
    ctaConfig: ENCTAConfig(
        component: ENCTAUIComponent,    // UI component for the CTA
        presentationType: ENCTAType     // presentation type
    )
)

// CTA types
ENCTAType                // action type (sign, navigation, etc.)
ENCTAPresentationType    // how the CTA is presented (button, overlay, etc.)
ENCTAEventType           // event that triggers the CTA
```

## Integration with ENPubSub

ENDigitalSignage uses ENPubSub to receive real-time notifications from the server (e.g. a new document to sign). When a message with `action: "startSign"` arrives, ENPubSub emits the `.signDocument` event, which ENViewer intercepts automatically.

## Typical flow

1. `present(in:)` starts the `Infinite` player
2. The player fetches the playlist from the server
3. Content is played in sequence
4. When a signing CTA appears, the user interacts with it
5. The `.signDocument` event is emitted on the core
6. ENViewer intercepts the event and opens the document for signing
7. When done, ENViewer emits `.viewerDidClose`
8. ENDigitalSignage resumes playback

## Build

```bash
bundle exec pod repo push euronovate PodSpecs/ENDigitalSignage.podspec --allow-warnings
```

## Known bugs / issues

No explicit TODO/FIXME found in the main ENDigitalSignage source code. Note that `ENDigitalSignageViewController` is practically empty — all the presentation logic is delegated to the `Infinite` class.
