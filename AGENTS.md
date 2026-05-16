# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a minimal iOS/SwiftUI sample app (`sample-native-app`) that serves as a demo for the [Limrun](https://limrun.com) preview service. The app displays a "Hello, world!" screen using SwiftUI. CI is handled by `.github/workflows/build.yaml` using `limrun-inc/preview-action`.

### Key constraints on Linux Cloud Agent VMs

- **This is a pure iOS Xcode project.** It cannot be fully built or run on Linux — there is no iOS SDK, Xcode, or iOS Simulator available.
- Swift is installed via [Swiftly](https://swift.org/install) (see `~/.local/share/swiftly/`). Source `$HOME/.local/share/swiftly/env.sh` or ensure `$HOME/.local/share/swiftly/bin` is on PATH for `swift`, `swiftc`, `swift-format`, and `swift-frontend` to be available.
- On Linux you can **validate Swift syntax** using `swift-frontend -parse <file>.swift`. This checks syntax without requiring the iOS SDK or SwiftUI module.
- The Xcode project file can be validated with `plutil -lint sample-native-app.xcodeproj/project.pbxproj`.

### Source files

| File | Purpose |
|---|---|
| `sample-native-app/sample_native_appApp.swift` | App entry point (`@main`) |
| `sample-native-app/ContentView.swift` | Main view (Hello, world!) |
| `sample-native-app.xcodeproj/` | Xcode project configuration |

### What you can do on Linux

- Parse/lint Swift files: `swift-frontend -parse sample-native-app/*.swift`
- Validate project file: `plutil -lint sample-native-app.xcodeproj/project.pbxproj`
- Run standalone Swift code: `echo 'print("hello")' | swift -`

### What requires macOS

- Full compilation (`xcodebuild`)
- Running in iOS Simulator
- Code signing and deployment
- SwiftUI previews

### No external dependencies

This project has zero external package dependencies (no CocoaPods, SPM, or Carthage). There are no tests configured in the Xcode project.
