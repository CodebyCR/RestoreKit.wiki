# Getting Started

## Installation

Swift Package Manager, in `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/CodebyCR/RestoreKit", from: "1.7.0")
],
targets: [
    .target(name: "MyApp", dependencies: ["RestoreKit"])
]
```

In Xcode: **File → Add Package Dependencies…** → `https://github.com/CodebyCR/RestoreKit`.

Requirements: iOS / iPadOS 17, macOS 14, visionOS 1, Linux or Android, Swift 6 tools. No third-party
dependencies.

## 1. Pick the shape of your state

- **With undo/redo** — keep a `RestorableStateMachine<State>` and forward to it. `State` should be
  a small value snapshot (IDs, indices, paths), not the underlying data: every entry in the history
  is a whole `State`.
- **Without undo/redo** (a game, settings, a draft) — the same machine with `capacity: .fixed(1)`;
  read `current`.
- **Several states side by side** (A/B, save games, one per window) — `StateSlots`, see
  [[Checkpoints and Slots]].

## 2. Make it `Restorable`

```swift
import RestoreKit

struct NoteState: Codable, Sendable {
    var title: String
    var paragraphs: [String]
}

@MainActor
final class NoteEditor: StateMachineRestorable {
    let stateMachine = RestorableStateMachine(
        initial: NoteState(title: "", paragraphs: []),
        capacity: HistoryCapacity(initial: 20, maximum: 200)
    )
}
```

`StateMachineRestorable` implements both `Restorable` requirements from the `stateMachine`
property; `State` is inferred from its type. When persistence needs more than the state machine —
extra fields, a migration — conform to `Restorable` directly and write the two methods. Keep
`consuming` on `restore(from:)`: the history is then moved into the state machine instead of copied
(≈30 % fewer instructions per restore, see [[Performance]]):

```swift
@MainActor
final class NoteEditor: Restorable {
    let stateMachine = RestorableStateMachine(initial: NoteState(title: "", paragraphs: []))

    func snapshotForPersistence() -> PersistedHistory<NoteState> {
        stateMachine.persistedHistory()
    }

    func restore(from history: consuming PersistedHistory<NoteState>) {
        stateMachine.restore(from: history)
    }
}
```

Every user action goes through `stateMachine.apply(newState)`; `undo()` / `redo()` return the new
current state.

## 3. Wire it to the scene phase

```swift
struct RootView: View {
    @Environment(\.scenePhase) private var scenePhase
    let controller: RestorableController<NoteEditor>

    var body: some View {
        ContentView()
            .task(name: "Restore saved state", priority: .userInitiated) {
                await controller.restoreIfAvailable()
            }
            .onChange(of: scenePhase) { _, newPhase in
                Task(name: "Handle scene phase", priority: .userInitiated) {
                    await controller.handle(newPhase.asRestorePhase)
                }
            }
    }
}
```

The controller saves on `.background` / `.inactive` and restores on `.active`. Options — including
`sync: .iCloud()` to share the file between the user's devices — are on [[Restorable Controller]].

## Without the controller

An app that drives the store itself makes the same decision in one `switch`:

```swift
let store = AtomicJSONFileStore<PersistedHistory<NoteState>>(fileURL: url)

switch await store.load(using: .setAndForget) {
case .restore(let history): editor.restore(from: history)
case .startFresh: break
case .startFreshWithoutSaving: isSavingSuspended = true  // and skip every save
}
```

Why the third case matters: [[Restore Strategies]].

## What stays in your app

Domain rules — missing source files, batching drag gestures into one undo step, size guards for very
large states — sit on top of RestoreKit, not inside it.
