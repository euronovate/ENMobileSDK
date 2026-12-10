> Online copy of `ios/docs/ENUtils.md` from the ENMobileSDK 2.0.1 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileSDK/releases/latest).

# ENUtils

## What it is

ENUtils is the utility module shared by all the other iOS modules. It contains extensions on Swift/UIKit types, and helpers for files, Base64, UUIDs, dates, colors and SwiftUI.

## Dependencies

```
ENUtils
  (no dependencies on other SDK modules)
```

CocoaPods dependencies: `SwiftKeychainWrapper`, `ZIPFoundation`.

## Main contents

### Utilities

| File | Contents |
|---|---|
| `ENBase64Utils.swift` | Base64 encode/decode |
| `ENFileUtils.swift` | File and directory operations |
| `ENDocumentUtils.swift` | PDF document utilities |
| `ENDateUtils.swift` | Date formatting |
| `ENUUIDUtils.swift` | UUID generation |
| `BundleUtils.swift` | Access to bundle resources |

### UIKit/SwiftUI extensions

| File | Contents |
|---|---|
| `UIImage+Extensions.swift` | Resize, conversion, MD5 |
| `UIView+Extensions.swift` | Constraint helpers, animations |
| `UIViewController+Extensions.swift` | Loader, alert helpers |
| `UIColorUtils.swift` | Hex color conversion |
| `String+Extensions.swift` | String utilities |
| `SwiftUI+Extensions.swift` | SwiftUI helpers |
| `ENHostingController.swift` | Custom UIHostingController |
| `DispatchQueue+Extensions.swift` | Threading helpers |
| `Thread+Extensions.swift` | XCTest detection |

## Build

```bash
bundle exec pod repo push euronovate PodSpecs/ENUtils.podspec --allow-warnings
```

## Known bugs / issues

No TODO/FIXME found in the ENUtils source code.
