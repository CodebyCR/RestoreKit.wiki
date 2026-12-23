# Architecture

```
 user action ──► RestorableStateMachine ─┐                    ┌──► AtomicJSONFileStore ──► disk
                 (history in a ring)     │ PersistedHistory   │    (atomic JSON,           (device
                 StateSlots ─────────────┤ PersistedSlots     │     coordinated, merged)    or iCloud)
                 (a machine per slot)    ▼                    │
                     Restorable ◄──► RestorableController ──► PersistenceCore ──► PersistenceFiles
                     (your type)     (scene phase)            (rules, strategy)   (merge per slot)
```

| Type | Role |
|---|---|
| `RestorableStateMachine<State>` | Current state plus a bounded undo/redo history. Memento pattern: `apply(_:)` keeps the whole new state instead of an invertible command, so there is no inconsistent in-between state. The history is an internal ring buffer with a cursor (`HistoryRing`): `apply`, `undo` and `redo` are O(1) at any capacity. |
| `HistoryCapacity` | Start value and upper bound for the history — see [[History Capacity]]. |
| `Checkpoint` / `Snapshot` / `KeptStates` | States kept beside the history: named checkpoints (never dropped silently; `checkpointLimit`) and automatic snapshots (`SnapshotStrategy`, oldest dropped) — see [[Checkpoints and Slots]]. |
| `LoadingStrategy` | `.onDemand` (default) keeps kept states and unopened slots encoded until first use; `.eager` writes plain JSON. |
| `StateSlots<State>` | Several states side by side (A/B, save games, one per window), each with its own machine; a slot gets its machine on first use. A `Restorable` itself. |
| `PersistedHistory<State>` / `PersistedSlots<State>` | What is written to disk: current state, undo and redo steps, kept states, and per slot `changedAt`. One file format — a single history reads as slot 0, a slots file read as a history is its active slot. |
| `AtomicJSONFileStore<State>` | Actor. Writes JSON with `.atomic`, so a process killed mid-write never leaves a half-written file. `load()` returns `.missing`, `.undecodable` or `.unreadable` instead of throwing. |
| `RestoreStrategy<State>` | Turns a `LoadResult` into a `RestoreDecision` — see [[Restore Strategies]]. |
| `Restorable` | `@MainActor` protocol your view model implements: hand out what to persist, accept it back. `Persisted` (`PersistedHistory` or `PersistedSlots`) is inferred from the two methods. |
| `StateMachineRestorable` | A `Restorable` whose persistence is exactly its `stateMachine` property — both requirements come as `@inlinable` defaults. |
| `RestorableController<Target>` | Connects a `Restorable` to scene-phase changes; one controller for a history and for slots — see [[Restorable Controller]]. Internally it delegates to `PersistenceCore` (save/restore rules) and `PersistenceFiles` (reading, merging per slot, writing). |
| `SyncMode` | `.deviceOnly` (default) or `.iCloud(containerIdentifier:)`: where the file lives. Either way a save merges slot by slot with what another process or device wrote. |
| `RestorePhase` | Mirrors `ScenePhase` without importing SwiftUI, so the core builds and tests without it. `ScenePhase.asRestorePhase` bridges when SwiftUI is available. |
| `UndoRedoStack<State>` | **Deprecated**, unused since the ring buffer (1.5.0); removed in 2.0. |

## Design rules

- **App-agnostic.** RestoreKit knows nothing about your domain; `State` is any `Codable & Sendable`.
- **Swift 6, strict concurrency**, no unchecked escape hatches.
- **Nothing fails silently** — see [[Logging]].
- **The on-disk format is API.** `PersistedHistory` and `PersistedSlots` live in users' files;
  changes keep decoding files from earlier versions.
