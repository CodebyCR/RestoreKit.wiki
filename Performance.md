# Performance

## Specialization across the module boundary

The hot paths of `UndoRedoStack`, `RestorableStateMachine` and `PersistedHistory.init` are
`@inlinable`: your app's module specializes them for its own `State` instead of calling a generic
implementation, where every copy, move and destroy of a `State` is a runtime call through its type
metadata. Their storage is `@usableFromInline internal` for that — still not public API.

`AtomicJSONFileStore` and `RestorableController` stay non-inlinable: the store's time is JSON and the
file system, the controller runs a few times per session.

## Ownership

`UndoRedoStack.push(_:)`, `RestorableStateMachine.apply(_:)`, `restore(from:)`,
`setCurrentWithoutHistory(_:)` and `UndoRedoStack.init(capacity:elements:)` take their argument
`consuming`, and the state machine moves states between `current` and the stacks with `swap` — no
copy, no destroy.

`Restorable.restore(from:)` takes its history `consuming` too (since 1.4.0). The
`StateMachineRestorable` default passes it on as its last use, so a restore moves the history from
the store all the way into the stacks. A hand-written implementation gets the same by writing
`consuming` on its parameter; without it, it still conforms but copies the history once.

Pass a value as its last use (a fresh value, a local you don't touch afterwards) and it is moved in
for free; a caller that keeps using its value gets exactly the one copy it needs.

## Measuring

`Tests/RestoreKitPerformanceTests` uses the public API only, so it runs optimized:

```sh
swift test -c release --filter RestoreKitPerformanceTests
```

Compare **instructions retired** first — far more stable than wall time. Treat changes below 2 % as
noise.

Instructions retired per test (release build, Apple Silicon, Swift 6.4). One row per release — add
a row for each new version:

| Version | apply / undo / redo | history round trip | round trip via `StateMachineRestorable` | stack push (capacity 10) | stack push (capacity 1 000) | stack init | store save + load |
|---|---|---|---|---|---|---|---|
| 1.1.0 | ≈346 M | ≈183 M | n/a | — | — | — | — |
| 1.2.0 | ≈39 M | ≈18 M | n/a | ≈79 M | ≈123 M | ≈9 M | ≈1.77 G |
| 1.3.0 | ≈39 M | ≈18 M | ≈25 M | ≈79 M | ≈123 M | ≈9 M | ≈1.77 G |
| 1.4.0 | ≈39 M | ≈18 M | ≈18 M | ≈79 M | ≈123 M | ≈9 M | ≈1.78 G |

— not measured · n/a not in that version

| Column | Test |
|---|---|
| apply / undo / redo | `testApplyUndoRedo` |
| history round trip | `testPersistedHistoryRoundTrip` |
| round trip via `StateMachineRestorable` | `testDefaultRoundTrip` |
| stack push (capacity 10 / 1 000) | `testStackPushBeyondCapacity` / `testStackPushBeyondLargeCapacity` |
| stack init | `testStackInitFromElementsWithinCapacity` |
| store save + load | `testStoreSaveAndLoad` |

1.2.0 cut apply/undo/redo by 89 % and the round trip by 90 %. 1.4.0 moves the history through
`Restorable.restore(from:)` instead of copying it: −29 % for a restore through `Restorable`.

Through `Restorable` (`StateMachineRestorablePerformanceTests`, same workload as the round trip):

| Implementation | Instructions |
|---|---|
| `StateMachineRestorable` default | ≈17.7 M |
| hand-written, `consuming` parameter | ≈17.7 M |
| hand-written, borrowed parameter | ≈25 M (+41 %) |

Ownership alone took the restore path to ≈73 M; specialization did the rest, and nearly all of the
apply/undo/redo gain.

Agents: the `restorekit-performance` skill in `.claude/skills/` has the full procedure.
