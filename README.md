<p align="center">
  <img src="assets/logo-128.png" width="128" alt="ENMobileSDK logo">
</p>

<h1 align="center">ENMobileSDK</h1>

<p align="center">
  Native Android and iOS SDK to view and sign PDF documents with graphometric (biometric) signatures.<br>
  <a href="https://github.com/euronovate/ENMobileSDK/releases/latest"><b>Download the latest release</b></a> ·
  <a href="https://github.com/euronovate/ENMobileSDK/wiki">Documentation</a> ·
  <a href="docs/README.md">Reference guides</a> ·
  <a href="https://github.com/euronovate/ENMobileSDK/wiki/Video-Tutorials">Video tutorials</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

## What it does

ENMobileSDK lets your Android and iOS apps open a PDF, show its signature fields and collect a **handwritten
signature with biometric data** (stroke, pressure, speed) from a finger or a stylus. The signed PDF is sealed with
PAdES and the biometric data is encrypted with your certificate.

- **Simple and advanced electronic signature** (FES / FEA graphometric), local or server-driven documents.
- **Ready-made UI**: document viewer, signature pad, system-style dialogs, themes, Italian/English/... localizations.
- **Works offline**: local documents and offline license; optional SoftServer back end for remote documents,
  real-time notifications (PubSub) and digital signage.
- **Stylus support**: Apple Pencil, Samsung S Pen and certified signature tablets.

| | Android | iOS |
|---|---|---|
| Language | Kotlin (Java compatible) | Swift (Objective-C compatible) |
| Minimum OS | Android 5.0 (API 21) | iOS 15.0 |
| Tools | Android Studio, JDK 17+ | Xcode 26 or 27 |
| Integration | Local Maven repository in the zip | Swift Package Manager (local package in the zip) |

## No private repositories

Each release is a **complete zip** per platform: all Euronovate libraries (SDK modules and the PDF engine), sample
app and documentation. Unzip it, point your project at the folder and build: no private repositories and no
accounts.

- **Android**: a local Maven repository; the open-source libraries the SDK uses are downloaded as usual by Gradle
  (Google, Maven Central, JitPack).
- **iOS**: a local Swift package of signed XCFrameworks, open-source libraries included (built from their public
  sources, licenses in `THIRD-PARTY-NOTICES.md`). Nothing is downloaded at build time.

## Get started

1. Download the zip for your platform from the
   [latest release](https://github.com/euronovate/ENMobileSDK/releases/latest) and check its SHA-256 against
   `SHA256SUMS.txt`:
   - `ENMobileSDK-<version>-android.zip`
   - `ENMobileSDK-<version>-ios.zip` (works with Xcode 26 and Xcode 27)
2. **Request a license** (see below): the SDK does not start without one.
3. Follow the quick start for your platform:
   - [Android quick start](https://github.com/euronovate/ENMobileSDK/wiki/Android-Quick-Start)
   - [iOS quick start](https://github.com/euronovate/ENMobileSDK/wiki/iOS-Quick-Start)

   For every module and option see the [reference guides](docs/README.md) (also in the zip).
4. Or open the sample app in the zip (`android/sample`, `ios/sample`), paste your license and run it.

### Build your first app with AI

Using an AI coding assistant? Paste the `AI_PROMPT.md` of the zip into it, together with the path of the unzipped
package, and it will create a basic Android or iOS app that signs a PDF.


## Video tutorials

Short videos with captions, from the release zip to a signed PDF: [Android quick start](https://youtu.be/5sOpoG0yrlw) · [iOS quick start](https://youtu.be/26Nd1xWTNfQ). All videos are listed in the wiki page [Video Tutorials](https://github.com/euronovate/ENMobileSDK/wiki/Video-Tutorials).

## License

The SDK is commercial software. Downloading it is free; **using it in an app requires a license** issued by
Euronovate for your application (Android and iOS licenses are separate).
The terms of use are set out in your commercial agreement with Euronovate.
© Euronovate SA. All rights reserved.

## Contacts

| | |
|---|---|
| **Request a license / technical support** | [support@euronovate.com](mailto:support@euronovate.com?subject=ENMobileSDK%20license%20request) — tell us company, app name, package name / bundle id, platforms and expected volume |
| **Sales and pricing** | [info@euronovate.com](mailto:info@euronovate.com?subject=ENMobileSDK) |
| **Security issues** | see [SECURITY.md](SECURITY.md) |
| **Website** | [www.euronovate.com](https://www.euronovate.com) |

Please open a [GitHub issue](https://github.com/euronovate/ENMobileSDK/issues) for integration questions and bugs,
and attach the SDK log as described in
[Sending logs to support](https://github.com/euronovate/ENMobileSDK/wiki/Sending-Logs-to-Support) (never attach your
license or credentials).

## Versions

| Line | Status | Where |
|---|---|---|
| **2.x** | Current, recommended | [Releases](https://github.com/euronovate/ENMobileSDK/releases) |
| 1.x (Android 1.4.38, iOS 1.3.11) | Maintenance only | [ENMobileSDK-Android](https://github.com/euronovate/ENMobileSDK-Android) · [ENMobileSDK-iOS](https://github.com/euronovate/ENMobileSDK-iOS) · [Migrating to 2.x](https://github.com/euronovate/ENMobileSDK/wiki/Migrating-from-1.x) |

© 2026 Euronovate SA. All rights reserved.
