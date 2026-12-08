# RestoreKit

A small, app-agnostic Swift package for Memento-style undo/redo with crash-safe persistence across
a SwiftUI scene's background/foreground cycle. Any `Codable & Sendable` state works.

## Pages

| Page | What it covers |
|---|---|
| [[Getting Started]] | Installation, writing a `Restorable`, wiring the controller |
| [[Architecture]] | The types and how they fit together |
| [[History Capacity]] | Start value, upper bound and resizing the undo/redo stacks at runtime |
| [[Restore Strategies]] | `.setAndForget`, the three decisions, "could not read" vs. "nothing there" |
| [[Restorable Controller]] | Scene phases, restore phases, the launch race |
| [[Performance]] | `@inlinable` hot paths, ownership, the performance suite |
| [[Logging]] | Unified log categories, privacy, task names and priorities |
| [[Development]] | Lint, format, tests, CI, releasing |
| [[Open Questions]] | Known gaps |

The [README](https://github.com/CodebyCR/RestoreKit#readme) has the short version; API reference on the
[Swift Package Index](https://swiftpackageindex.com/CodebyCR/RestoreKit).
