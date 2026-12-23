# Development

```sh
git config core.hooksPath .githooks                         # once per clone: format staged files on commit
swiftlint lint --strict                                     # lint (.swiftlint.yml)
scripts/swift-format.sh lint                                # format check (.swift-format)
scripts/swift-format.sh format                              # apply formatting
swift test --enable-code-coverage                           # unit tests (Swift Testing)
swift test -c release --filter RestoreKitPerformanceTests   # performance (XCTest, release)
xcodebuild build -scheme RestoreKit -destination 'generic/platform=iOS'
```

## CI

`.github/workflows/ci.yml` runs on every pull request to `main` and every push to it:

| Job | Steps |
|---|---|
| Lint & Format | SwiftLint (strict, inline annotations), swift-format check |
| Build & Test (macOS) | build with warnings as errors, tests with coverage (summary in the job), performance suite in release |
| Build (iOS) | `xcodebuild` for a generic iOS device |
| Build & Test (Linux, Swift 6.0 / 6.2) | build with warnings as errors, tests |
| Build & Test (Android) | cross-compiles with the Swift SDK for Android, tests on an emulator |

`.github/workflows/docs.yml` builds the DocC catalog (documentation warnings fail it) on every pull
request and deploys it to GitHub Pages from `main`.

`main` is protected: changes go through a pull request, *Lint & Format*, *Build & Test (macOS)* and
*Build (iOS)* must pass, and the branch must be up to date.

Everything on GitHub — issues, pull requests, reviews, commit messages, release notes, this wiki —
is written in English.

## Compiler settings

`Package.swift` uses Swift 6 language mode — complete strict-concurrency checking — and enables
`ExistentialAny` and `InternalImportsByDefault` on every target. Default `MainActor` isolation is
deliberately off: the store, the stacks and the value types must stay usable off the main actor.
Cross-module optimization isn't set in the manifest (it would need `unsafeFlags`, which SwiftPM
refuses for dependencies); the hot paths are `@inlinable` instead.

## Style

- swift-format owns brace placement and import order; SwiftLint's `opening_brace` is disabled for
  that reason.
- Line length 120 (error at 160); long `os_log` interpolations are exempt — an `OSLogMessage` can't
  be split.
- Unit tests: Swift Testing (`@Test`, `#expect`). Performance tests: XCTest `measure`, public API
  only.

## Releasing

Semantic versioning through git tags (`1.2.0`, …). A breaking change to the public API or to the
on-disk format is a new major version. The Swift Package Index picks up new tags on its own.

## Agents

Rules for coding agents are in [`AGENTS.md`](https://github.com/CodebyCR/RestoreKit/blob/main/AGENTS.md);
`.claude/skills/` holds `adopting-restorekit` and `restorekit-performance`.

## Contributing

See [`CONTRIBUTING.md`](https://github.com/CodebyCR/RestoreKit/blob/main/CONTRIBUTING.md).
