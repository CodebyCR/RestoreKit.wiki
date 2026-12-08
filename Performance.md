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

| Path | 1.1.0 | 1.2.0 |
|---|---|---|
| apply / undo / redo | ≈346 M | ≈39 M (−89 %) |
| `persistedHistory()` → `restore(from:)` | ≈183 M | ≈18 M (−90 %) |
| stack push, stack init, store save + load | — | within noise |

Through `Restorable` (`StateMachineRestorablePerformanceTests`, same workload as the round trip):

| Implementation | Instructions |
|---|---|
| `StateMachineRestorable` default | ≈17.7 M |
| hand-written, `consuming` parameter | ≈17.7 M |
| hand-written, borrowed parameter | ≈25 M (+41 %) |

Ownership alone took the restore path to ≈73 M; specialization did the rest, and nearly all of the
apply/undo/redo gain.

Agents: the `restorekit-performance` skill in `.claude/skills/` has the full procedure.
