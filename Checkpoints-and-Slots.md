# Checkpoints, Snapshots and Slots

The undo history is a sliding window: after `capacity` steps the oldest state is gone. Three
things live beside it.

| | Holds | Own history | Bounded | Created by |
|---|---|---|---|---|
| **Checkpoint** | a state + name + date | no | `checkpointLimit`, refuses beyond it | the user |
| **Snapshot** | a state + date | no | `SnapshotStrategy.limit`, drops the oldest | a `SnapshotStrategy` or `takeSnapshot()` |
| **Slot** | a live state | yes | fixed count | the app (`StateSlots`) |

## Checkpoints

```swift
let machine = RestorableStateMachine(initial: note, capacity: 50, checkpointLimit: 5)

let original = try machine.makeCheckpoint(named: "Original")
// … many edits, the history drops old steps …
machine.returnTo(checkpoint: original.id)   // a new, undoable step
```

- **One checkpoint by default.** The app sets `checkpointLimit` at creation or later.
- **Never dropped to make room.** At the limit, `makeCheckpoint` throws
  `CheckpointError.limitReached(limit:)`. A user who named a state expects it to stay. Lowering the
  limit, or restoring a file with more, keeps every checkpoint there is.
- **Returning is a step, not a jump.** Undo goes back to where the user was; the history stays
  linear. (An undo tree was considered and rejected.)
- `renameCheckpoint(_:to:)`, `removeCheckpoint(_:)`.

### Equal states

For `State: Equatable`:

```swift
// Returns the checkpoint already holding the current state instead of adding a second one —
// no error at the limit. Its name stays; compare it to tell the user "already saved as …".
let checkpoint = try machine.makeCheckpoint(named: "Draft", reusingEqual: true)

machine.checkpoint(equalTo: machine.current)   // "you are at *Original*"
```

## Snapshots

Automatic, unnamed, bounded: the oldest is dropped, like the undo history. A `SnapshotStrategy`
decides when:

```swift
machine.snapshotStrategy = .never                        // default
machine.snapshotStrategy = .manual(keep: 3)               // only takeSnapshot()
machine.snapshotStrategy = .every(steps: 20, keep: 10)
machine.snapshotStrategy = .every(interval: 300, keep: 10) // at the first step after 5 min
machine.snapshotStrategy = .every(steps: 20, keep: 10, persisted: false) // session only
```

The strategy is asked after every **new** undo step — not after `undo`, `redo` or a merged
coalescing step. There is no timer: an idle document takes no snapshots. `returnTo(snapshot:)`,
`removeSnapshot(_:)`, `takeSnapshot(at:)`.

Set the strategy when creating the machine, or at least **before** restoring. A strategy with a
lower `limit` drops the oldest snapshots, and the default `.never` keeps none.

### Your own strategy

```swift
struct BeforeSharing: SnapshotStrategy {
    var limit: Int { 5 }
    func shouldTakeSnapshot(_ context: SnapshotContext) -> Bool {
        context.stepsSinceLastSnapshot >= 10
            || Date().timeIntervalSince(context.periodStart) >= 600
    }
}
```

`SnapshotContext` carries `stepsSinceLastSnapshot` and `periodStart` (the last snapshot, or when
the machine was created, restored or given the strategy). `shouldTakeSnapshot` sits on the `apply`
path: keep it cheap. Default `persistsSnapshots` is `true`; return `false` from
`takesAutomaticSnapshots` for a strategy that never triggers on its own, and `apply` skips the call.

## Loading: what a launch decodes

`LoadingStrategy` decides how kept states and slots are **written**, and so what the next launch
decodes right away.

- **`.onDemand`** (default) — checkpoints and snapshots, and every inactive slot, are an encoded part
  of the same file. A launch decodes the current state and its undo/redo steps; the rest on first
  use (`checkpoints`, `makeCheckpoint`, `activate(_:)`, …). A save before that writes the same bytes
  back without decoding them.
- **`.eager`** — everything plain JSON, decoded at launch; easy to read in an editor.

Measured (Apple Silicon, release, 20-step history + 50 checkpoints, decode + restore ×100):
`.eager` ≈1.76 G instructions / 72 ms, `.onDemand` ≈0.56 G / 22 ms.

Everything stays in **one file**, written atomically, so the parts can't be out of step after a
crash. Reading understands both shapes and the 1.4 shape, so switching strategy between versions
loses nothing. With nothing kept, the file has exactly the 1.4 shape.

The strategy is a closed set on purpose, unlike `SnapshotStrategy`: the on-disk format is API, and
every shape written must stay readable by every later version.

If a part kept encoded does not decode when it is first needed, it starts empty (a slot: from
`initial`), the error is logged (category `History`) and kept — `keptStatesError` /
`slotDecodingError`, a `DeferredDecodingError` with the bytes, for a migration or a report — and the
next save replaces it. That is what the store does with a whole file that does not decode.

## Slots

```swift
let slots = StateSlots(initial: params, capacity: .fixed(30), checkpointLimit: 2)
slots.active.set(\.cutoff, to: 1_200)   // edits A
slots.toggle()                          // now B — no undo step
slots.active.undo()                     // undoes in B only
slots.copyActive(to: 0)                 // B → A, undoable in A
```

- Each slot is a full `RestorableStateMachine`, with **its own** history, checkpoints and snapshots.
- `StateSlots` is `@Observable`: a view reading `activeIndex` redraws on `toggle()`.
- `machine(at:)` decodes a slot still encoded from a restore; `machines` decodes all of them.
- `persistedSlots()` / `restore(from:)` — e.g. for a plugin's saved state.

### Files with one history and files with slots

Both have one format: a slots file holds the active slot exactly as a single history is written, and
the other slots beside it. So they read each other.

| File written by | Read as slots | Read as a single history |
|---|---|---|
| `RestorableStateMachine`, any version | slot A, active, with undo/redo and checkpoints; the other slots keep their state | as always |
| `StateSlots` | every slot | the active slot, also in RestoreKit 1.4 and earlier |

Moving an app to slots needs no migration: point a `RestorableController` for the slots at the
existing file.

```swift
let controller = RestorableController(target: slots, fileURL: existingFile)
await controller.restoreIfAvailable()   // the old history comes back as slot A
```

The way back loses data only on saving: once a slots file read as a single history is saved again,
the other slots are gone. Reading it logs a notice (category `History`).

Several separate history files can become the slots of one:

```swift
slots.restore(from: PersistedSlots(slots: [historyA, historyB], activeIndex: 0))
```

### Saving slots

`StateSlots` is a `Restorable` itself (it writes `PersistedSlots`), so the same
`RestorableController` saves and restores it — same strategy, phases, `waitsForRestoreBeforeSaving`
and `isSavingSuspended`. See [[Restorable Controller]].

### Live slots: save games and windows

A slot gets its machine the first time it is used (`active`, `machine(at:)`, `copyActive(to:)`) and
keeps it until the process ends. A slot nobody opened holds only what was saved for it — still
encoded with `.onDemand` — and costs no machine and no history ring.

| Situation | Live slots |
|---|---|
| Save games, one played at a time | 1 |
| A/B comparison | 2 |
| Two windows, each on its own slot | 2 |

`activeIndex` is the slot in focus, written at the top of the file. Every slot is reachable through
`machine(at:)`, so each window keeps its own index; two windows on the same slot share its machine.
`reset(_:)` empties a slot (new game): back to `initial`, no history, not an undo step.

Save games map the app's keys to slot indices — the index is part of the file format: never reorder,
add new slots at the end.

```swift
extension Level { var saveSlot: Int { rawValue - 1 } }

let games = StateSlots(initial: Board.empty, count: 4, capacity: .fixed(1))
games.machine(at: level.saveSlot).apply(board)
games.activate(level.saveSlot)
games.reset(level.saveSlot)
```

Two processes or two devices writing the same file merge slot by slot since 1.7.0: each slot keeps
its later change (`changedAt`). Whether the file is shared through iCloud is the app's choice
(`RestorableController(…, sync: .iCloud(containerIdentifier:))`). Details:
[Several processes, several devices](https://codebycr.github.io/RestoreKit/documentation/restorekit/syncandmerging/).

## Memory

Every entry is a whole `State`. Per machine, at most:

```
(capacity + 1)  +  checkpointLimit  +  snapshotStrategy.limit
```

states — more checkpoints only if a restored file brought more. `StateSlots` multiplies that by its
number of live slots, so size a slot's `capacity` for it; a save game often needs a short history.
Multiply by the measured size of a `State` for the budget (see [[History Capacity]]). With
`.onDemand`, kept states and inactive slots from disk take no memory until they are used.

## Observation

`StateSlots.activeIndex` is observable. `RestorableStateMachine` itself is not `@Observable` yet —
the direction is to make it so, but its hot paths are `@inlinable` over `@usableFromInline` storage,
which the macro's private backing storage would break; until then use `mirror(into:…)` for state and
`canUndo`/`canRedo`.
