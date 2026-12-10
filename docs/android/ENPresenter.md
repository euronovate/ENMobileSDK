> Online copy of `android/docs/ENPresenter.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENPresenter

## What it is

ENPresenter handles rendering of PDF documents in the WebView via pdf.js. It copies the required assets (the `pdfJs/` folder with `enviewermobile.html` and the JS files) to the device's external storage and provides the correct path to the viewer's WebView.

## Dependencies

```
ENPresenter
  └── core
```

## Initialization

ENPresenter is initialized automatically by ENViewer. In most cases there is no need to initialize it manually.

```kotlin
// Manual initialization (if needed)
val presenter = ENPresenter.Builder().build()
ENPresenter.with(presenter)
```

## Usage

```kotlin
// Get the path of the pdf.js HTML file (copied to external files)
val htmlPath: String = ENPresenter.getInstance().pathPdfJs!!
// Example: "/sdcard/Android/data/com.yourapp/files/pdfJs/enviewermobile.html"

// Used by the viewer's WebView:
webView.loadUrl("file:///$htmlPath")
```

The path is computed the first time it is accessed (lazily): it copies the `pdfJs` folder from the app assets to the external directory and returns the full path to the HTML.

## Constants

```kotlin
ENPresenter.PRODUCT_NAME_EN_AUTH  // "MAPAND:VIEWER" — used for license validation
ENPresenter.INDEX_PDFJS           // "enviewermobile.html"
```

## Build

```bash
./gradlew :presenter:bundleReleaseAar -PparamEnv=prod
```

Output AAR: `libs/ENPresenter-2.0.0-b200000.aar`

## Known bugs / issues

No explicit TODO/FIXME found. The module is very simple (a single public class). Note that the assets are copied every time `pathPdfJs` is `null` (e.g. after a singleton reset), which may cause unnecessary I/O on slow devices.
