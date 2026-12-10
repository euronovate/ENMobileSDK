> Online copy of `ios/docs/ENPresenter.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENPresenter

## What it is

ENPresenter is the module that renders PDF documents in the WebView through pdf.js. On iOS it is a very lightweight module: it contains the HTML/JS assets in the `ENPresenterHTMLCode/PresentationLayer/` folder and implements `ENAuthenticableProtocol` for license validation.

## Dependencies

```
ENPresenter
  └── ENMobileSDK (core)
```

## Initialization

ENPresenter is initialized automatically by ENViewer through the builder. It requires no configuration.

```swift
// Manual initialization (if needed)
let presenter = ENPresenter()
// Register it in the core as an authenticable
```

## Usage

ENPresenter does not expose any direct public methods. Its role is to:
1. Provide the HTML/JS assets (pdf.js) included in the framework bundle
2. Be registered as a licensed module in the core

The WebView in `ENViewerViewController` loads the assets directly from the ENPresenter bundle:

```swift
// Internally in ENViewerViewController
let presenterBundle = Bundle(for: ENPresenter.self)
// loads enviewermobile.html from the bundle
```

## Build

```bash
bundle exec pod repo push euronovate PodSpecs/ENPresenter.podspec --allow-warnings
```

## Known bugs / issues

No TODO/FIXME found. The module is minimalist by design.
