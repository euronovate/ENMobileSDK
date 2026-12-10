> Online copy of `android/docs/ENDigitalSignage.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENDigitalSignage

## What it is

ENDigitalSignage is the highest-level module of the SDK. It handles playback of multimedia content (video, images, PDF) in "digital signage" mode on an Android device, with the ability to present Call-To-Action (CTA) prompts that start the document signing flow. It is the typical entry point for signing kiosks and totems.

## Dependencies

ENDigitalSignage depends on all the other modules:

```
ENDigitalSignage
  ├── core
  ├── pdfMiddleware
  ├── bio
  ├── signaturebox
  ├── softserver
  ├── viewer
  ├── presenter
  └── pubsub
```

Main external dependencies: ExoPlayer (video), Glide (images), OkHttp, XmlToJson.

## Initialization

```kotlin
val digitalSignage = ENDigitalSignage.Builder()
    .with(
        ENDigitalSignageConfig(
            serverUrl = "https://your-server",
            // UI, media, CTA configuration
        )
    )
    .build()
ENDigitalSignage.with(digitalSignage)
```

Inside `with()` the following are initialized:
- `ENDigitalSignagePreferences` — local preferences (SharedPreferences)
- `ENDigitalSignageRestManager` — REST client for fetching playlists and content

## Starting digital signage

```kotlin
ENDigitalSignage.getInstance().start()
```

This launches `ENDigitalSignageActivity`, which handles playlist playback.

## Data model

### Playlists and content

```kotlin
// Playlist of content to play
ENDigitalSignagePlaylist(
    items = listOf(ENDigitalSignageContent(...))
)

// Single content item
ENDigitalSignageContent(
    type = ENDigitalSignageContentType.VIDEO,  // VIDEO, IMAGE, PDF
    url = "https://...",
    duration = 10000  // ms
)
```

### CTA (Call To Action)

```kotlin
ENDigitalSignageConfig(
    ctaConfig = ENCTAConfig(
        ctaType = ENCTAType.SIGN_DOCUMENT,
        presentationType = ENCTAPresentationType.BUTTON,
        // ...
    )
)
```

Supported CTA types (`ENCTAType`): start document signing, navigation, custom actions.

Presentation types (`ENCTAPresentationType`): button, overlay, automatic.

### Playlist filters

```kotlin
// Filter the playlist by specific criteria
ENDigitalSignageFilters.BY_DEVICE
ENDigitalSignageFilters.BY_LOCATION
// ...
```

## Typical flow

1. `ENDigitalSignage.start()` opens `ENDigitalSignageActivity`
2. The activity fetches the playlist from the server via `ENDigitalSignageRestManager`
3. Content is played in sequence (ExoPlayer for video, Glide for images)
4. When a signing CTA appears, the user interacts with it
5. The `signDocument` event is emitted on the core
6. ENViewer intercepts the event and opens the document for signing
7. When signing ends, ENViewer emits `closedDocument` or `abortedDocument`
8. ENDigitalSignage resumes playlist playback

## Integration with ENPubSub

ENDigitalSignage uses ENPubSub to receive real-time notifications from the server (e.g. a new document to sign, a playlist update). The WebSocket connection is managed automatically based on the app lifecycle (foreground/background).

## Media configuration

```kotlin
ENDigitalSignageMediaConfig(
    autoPlay = true,
    loop = true,
    muteVideo = false
)
```

## Build

```bash
./gradlew :digitalsignage:bundleReleaseAar -PparamEnv=prod
```

Output AAR: `libs/ENDigitalSignage-2.0.0-b200000.aar`

## Known bugs / issues

No explicit TODO/FIXME found in this module's source code. However, since this module aggregates all the others, bugs in the other modules (ENViewer and ENSoftServer in particular) also surface here.
