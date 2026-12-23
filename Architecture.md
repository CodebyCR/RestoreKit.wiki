# Architecture

```
 user action ──► RestorableStateMachine ──► PersistedHistory ──► AtomicJSONFileStore ──► disk
                 (current + undo/redo)      (unit on disk)       (atomic JSON)
                          ▲                                              │
                          │                                     LoadResult
                     Restorable  ◄── RestorableController ◄── RestoreStrategy
                     (your type)     (scene phase)            (decision)
```

| Type | Role |
|---|---|
| `UndoRedoStack<State>` | Bounded LIFO stack. Pushing beyond `capacity` drops the oldest entry, so memory stays bounded however long a session runs. |
| `HistoryCapacity` | Start value and upper bound for the stacks — see [[History Capacity]]. |
| `RestorableStateMachine<State>` | Current state plus an undo and a redo stack. Memento pattern: `apply(_:)` snapshots the whole new state instead of an invertible command, so there is no inconsistent in-between state. |
| `PersistedHistory<State>` | Current state + both stacks — the unit written to disk, so undo/redo survives a restart, not only the current state. |
| `AtomicJSONFileStore<State>` | Actor. Writes JSON with `.atomic`, so a process killed mid-write never leaves a half-written file. `load()` returns `.missing`, `.undecodable` or `.unreadable` instead of throwing. |
| `RestoreStrategy<State>` | Turns a `LoadResult` into a `RestoreDecision` — see [[Restore Strategies]]. |
| `Restorable` | `@MainActor` protocol your view model implements: hand out a `PersistedHistory`, accept one back. Usually two lines forwarding to a `RestorableStateMachine`. |
| `StateMachineRestorable` | A `Restorable` whose persistence is exactly its `stateMachine` property — both requirements come as `@inlinable` defaults. |
| `RestorableController<Target>` | Connects a `Restorable` — a single history or slots — to scene-phase changes — see [[Restorable Controller]]. |
| `StateSlots<State>` / `PersistedSlots<State>` | Several live states (A/B, save games, one per window), each with its own history; a slot gets its machine on first use — see [[Checkpoints and Slots]]. |
| `RestorePhase` | Mirrors `ScenePhase` without importing SwiftUI, so the core builds and tests without it. `ScenePhase.asRestorePhase` bridges when SwiftUI is available. |

## Design rules

- **App-agnostic.** RestoreKit knows nothing about your domain; `State` is any `Codable & Sendable`.
- **Swift 6, strict concurrency**, no unchecked escape hatches.
- **Nothing fails silently** — see [[Logging]].
- **The on-disk format is API.** `PersistedHistory` lives in users' files; changes keep decoding
  files from earlier versions.
