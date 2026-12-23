# History Capacity

The undo/redo history holds a limited number of steps: undo and redo steps together, plus the
current state. `HistoryCapacity` sets **where it starts** and **how far it may ever go**:

```swift
let machine = RestorableStateMachine(
    initial: state,
    capacity: HistoryCapacity(initial: 20, maximum: 200)
)
machine.capacity    // 20
machine.slotCount   // 21: the most states held at once
```

| API | Meaning |
|---|---|
| `HistoryCapacity(initial:maximum:)` | Start at `initial`, never above `maximum`. Precondition: `0 < initial <= maximum`. |
| `HistoryCapacity.fixed(n)` | Start and upper bound both `n` — cannot change at runtime. |
| `RestorableStateMachine(initial:capacity:)` with an `Int` | Shorthand for `capacity: .fixed(n)` (default 10). |
| `machine.setCapacity(n)` | Resizes the history, clamped to `1...maximum`; returns the capacity applied. |

`stackCapacity`, `setStackCapacity(_:)` and `init(initial:stackCapacity:)` are deprecated names for
the same.

## Sizing from what your state costs

RestoreKit does not measure memory — your app knows what a snapshot costs. A typical pattern: give
the history a memory budget and divide by the measured snapshot size.

```swift
let budget = 50 * 1_024 * 1_024                      // 50 MB for the whole history
let snapshotBytes = try JSONEncoder().encode(machine.current).count
machine.setCapacity(budget / max(snapshotBytes, 1))
```

The `maximum` protects against a single anomalous measurement: however small a snapshot looks, the
history never grows past it. Checkpoints and snapshots are not part of the capacity; they have their
own limits (`checkpointLimit`, the `SnapshotStrategy`'s `limit`). With `StateSlots`, every live slot
has a history of this capacity.

## Shrinking

Shrinking drops the **redo steps furthest ahead** first, then the **oldest undo steps**: after a
relaunch or under a smaller memory budget, undo is what users reach for. The current state and the
most recent undo steps stay.

This is also the hook for reacting to memory pressure: lower the capacity and the dropped states
are released immediately.

## Persistence

The capacity is **not** persisted; the on-disk format is unchanged. Decide it at every launch. A
restored history with more steps than the current capacity is trimmed the same way as shrinking.
