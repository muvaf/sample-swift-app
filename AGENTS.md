# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a minimal native iOS/iPadOS SwiftUI app (`sample-native-app`). It targets iOS 26.0+ and was created with Xcode 26.2. The app displays a globe icon and "Hello, world!" text. There are no external dependencies (no SPM, CocoaPods, or Carthage).

### Platform limitation (Linux Cloud Agent VM)

This is a native iOS app that **cannot be fully built or run on Linux**. Building and running requires **macOS + Xcode 26.2+ + iOS Simulator**. The Cloud Agent VM runs Ubuntu 24.04 (Linux), so full compilation and app execution are not possible.

### What works on Linux

- **SwiftLint** (`swiftlint lint`): Lints all `.swift` files for style/convention violations. Works without Apple frameworks.
- **Swift syntax check** (`swiftc -parse <file>.swift`): Validates Swift syntax without resolving imports. Useful for catching syntax errors.
- **Swift type check will fail**: `swiftc -typecheck` fails because `SwiftUI` module is not available on Linux. This is expected and not a code issue.

### How to lint

```sh
cd /workspace && swiftlint lint
```

The existing codebase has one pre-existing SwiftLint violation: the Xcode-generated type name `sample_native_appApp` triggers the `type_name` rule. This is from the Xcode template and is not a real issue.

### How to build and run (macOS only)

Open `sample-native-app.xcodeproj` in Xcode and run on an iOS Simulator (iPhone or iPad). No additional setup or dependencies are required.

### Installed tools (on Cloud Agent VM)

- **Swift 6.3.2**: installed at `/opt/swift/usr/bin/swift`. Add `/opt/swift/usr/bin` to `PATH` or use the symlinks at `/usr/local/bin/swift`.
- **SwiftLint 0.63.2**: installed at `/usr/local/bin/swiftlint`.
