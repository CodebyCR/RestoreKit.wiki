# History Capacity

Each undo/redo stack holds a limited number of states. `HistoryCapacity` sets **where it starts**
and **how far it may ever go**:

```swift
let machine = RestorableStateMachine(
    initial: state,
    capacity: HistoryCapacity(initial: 20, maximum: 200)
)
machine.stackCapacity          // 20
```

| API | Meaning |
|---|---|
| `HistoryCapacity(initial:maximum:)` | Start at `initial`, never above `maximum`. Precondition: `0 < initial <= maximum`. |
| `HistoryCapacity.fixed(n)` | Start and upper bound both `n` — cannot change at runtime. |
| `RestorableStateMachine(initial:stackCapacity:)` | Shorthand for `capacity: .fixed(stackCapacity)` (default 10). |
| `machine.setStackCapacity(n)` | Resizes both stacks, clamped to `1...maximum`; returns the capacity applied. |
| `UndoRedoStack.setCapacity(n)` | The same for a single stack, without an upper bound. |

## Sizing from what your state costs

RestoreKit does not measure memory — your app knows what a snapshot costs. A typical pattern: give
the history a memory budget and divide by the measured snapshot size.

```swift
let budget = 50 * 1_024 * 1_024                      // 50 MB for the whole history
let snapshotBytes = try JSONEncoder().encode(machine.current).count
machine.setStackCapacity(budget / max(snapshotBytes, 1))
```

The `maximum` protects against a single anomalous measurement: however small a snapshot looks, the
stacks never grow past it.

## Shrinking

Shrinking drops the **oldest** entries of each stack first — the undo steps furthest back and the
redo steps furthest ahead — exactly what a `push` onto a full stack would drop. The current state
and the most recent steps stay.

This is also the hook for reacting to memory pressure: lower the capacity and the oldest states
are released immediately.

## Persistence

The capacity is **not** persisted; the on-disk format is unchanged. Decide it at every launch. A
restored history that holds more entries than the current capacity is trimmed to it, keeping the
newest.
