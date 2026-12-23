# RestoreKit

A small, app-agnostic Swift package for Memento-style undo/redo with crash-safe persistence across
a SwiftUI scene's background/foreground cycle. Any `Codable & Sendable` state works.

## Pages

| Page | What it covers |
|---|---|
| [[Getting Started]] | Installation, writing a `Restorable`, wiring the controller |
| [[Architecture]] | The types and how they fit together |
| [[History Capacity]] | Start value, upper bound and resizing the undo/redo history at runtime |
| [[Checkpoints and Slots]] | Checkpoints, snapshots, A/B slots, save games, windows |
| [[Restore Strategies]] | `.setAndForget`, the three decisions, "could not read" vs. "nothing there" |
| [[Restorable Controller]] | Scene phases, restore phases, the launch race, device or iCloud |
| [[Performance]] | `@inlinable` hot paths, ownership, the performance suite |
| [[Logging]] | Unified log categories, privacy, task names and priorities |
| [[Development]] | Lint, format, tests, CI, releasing |
| [[Open Questions]] | Known gaps |

The [README](https://github.com/CodebyCR/RestoreKit#readme) has the short version. API reference and
articles (DocC), starting with *Common use cases*:
[codebycr.github.io/RestoreKit](https://codebycr.github.io/RestoreKit/documentation/restorekit/), also on
the [Swift Package Index](https://swiftpackageindex.com/CodebyCR/RestoreKit/documentation/restorekit).
