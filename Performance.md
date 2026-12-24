# Performance

## Specialization across the module boundary

The hot paths of `HistoryRing`, `RestorableStateMachine` and `PersistedHistory.init` are
`@inlinable`: your app's module specializes them for its own `State` instead of calling a generic
implementation, where every copy, move and destroy of a `State` is a runtime call through its type
metadata. Their storage is `@usableFromInline internal` for that — still not public API.

`AtomicJSONFileStore` and `RestorableController` stay non-inlinable: the store's time is JSON and the
file system, the controller runs a few times per session.

## Ownership

`RestorableStateMachine.apply(_:)`, `restore(from:)`, `setCurrentWithoutHistory(_:)` and the ring's
`apply(_:)` and `init(current:undo:redo:capacity:)` take their argument `consuming`, and arrays are
moved out of a consumed history with `swap` — no copy, no destroy. (Until 1.4.0 the same held for
the two `UndoRedoStack`s the ring replaced.)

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
| 1.5.0 | ≈31 M | ≈710 M | — | n/a | n/a | n/a | — |
| 1.6.0 | ≈31 M | ≈710 M | — | n/a | n/a | n/a | — |
| 1.7.0 | ≈31 M | ≈713 M | ≈713 M | n/a | n/a | n/a | ≈1.83 G |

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

Since 1.5.0 the history is a ring buffer (`HistoryRing`) instead of two stacks. `apply` on a full
history is O(1) at any capacity, so the stack tests were replaced by tests on the ring. The history
round trip got more expensive: `persistedHistory()` now copies the ring into two arrays instead of
handing the stacks on, about 35 k instructions per round trip of 200 states. That is microseconds per
save, small next to JSON (store save + load), and the price of the O(1) `apply`. Copying contiguous
ranges and reserving capacity were tried and gain nothing: the cost is the retain/release of every
state, about 0.04 % of a save + load. It stays as it is ([#30](https://github.com/CodebyCR/RestoreKit/issues/30), not planned).

Tests since 1.5.0 / 1.7.0 (1.7.0 numbers):

| Test | Measures | Instructions |
|---|---|---|
| `testApplyBeyondCapacity` / `testApplyBeyondLargeCapacity` | apply on a full ring, capacity 10 / 10 000 | ≈109 M / ≈109 M |
| `testRestoreWithinCapacity` | `restore(from:)` of a history that fits | ≈436 M |
| `testLaunchEager` / `testLaunchOnDemand` | launch with 50 checkpoints, decoded / left encoded | ≈1.76 G / ≈563 M |
| `testControllerSave` | 10 controller saves of 4 live slots (change stamps, merge, write) | ≈909 M (≈4.4 ms per save) |

Through `Restorable` (`StateMachineRestorablePerformanceTests`, same workload as the round trip):

| Implementation | Instructions |
|---|---|
| `StateMachineRestorable` default | ≈17.7 M |
| hand-written, `consuming` parameter | ≈17.7 M |
| hand-written, borrowed parameter | ≈25 M (+41 %) |

Ownership alone took the restore path to ≈73 M; specialization did the rest, and nearly all of the
apply/undo/redo gain.

Agents: the `restorekit-performance` skill in `.claude/skills/` has the full procedure.
