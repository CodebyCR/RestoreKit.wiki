# Restorable Controller

`RestorableController<Target>` connects a `Restorable` to scene-phase changes:

- **saves** on `.background` and `.inactive`,
- **restores** on `.active` through a `RestoreStrategy` (default `.setAndForget`),
- after `.startFreshWithoutSaving`, `save()` does nothing for the rest of the process
  (`isSavingSuspended`),
- keeps the last error in `lastError` — a file that did not decode still starts fresh, but its error
  stays visible, so the app can tell a first launch from lost state.

## One controller for a history and for slots

`Restorable` names what is written as an associated type, `Persisted`, inferred from the two methods
and `PersistedHistory<State>` unless the target writes slots. Existing conformers name nothing.

| Target | Writes |
|---|---|
| `StateMachineRestorable`, your own `Restorable` | `PersistedHistory<State>` |
| `StateSlots<State>`, or your own `Restorable` around it | `PersistedSlots<State>` |

Both share one file format, so switching between them keeps the file. See [[Checkpoints and Slots]].

## Options

```swift
let controller = RestorableController(
    target: game,
    fileURL: url,
    strategy: .keepUndecodableFiles,     // your own strategy
    phasesThatTriggerRestore: [],        // restore once, at launch
    waitsForRestoreBeforeSaving: true    // no save before that restore
)
```

| Parameter | Effect |
|---|---|
| `strategy:` | The `RestoreStrategy` applied on restore (default `.setAndForget`). See [[Restore Strategies]]. |
| `phasesThatTriggerSave:` | Which phases save (default `[.background, .inactive]`). |
| `phasesThatTriggerRestore:` | Which phases restore (default `[.active]`). `[]` restores only through the explicit `restoreIfAvailable()` at launch — for state that lives on in memory while the app is in the background (a running game). |
| `waitsForRestoreBeforeSaving:` | Closes the launch race: a save landing before the first `restoreIfAvailable()` finished would write the still-empty state over the file. `hasRestored` tells when that restore is done. Off by default. |
| `sync:` | `.deviceOnly` (default): the file stays at `fileURL`. `.iCloud(containerIdentifier:)`: the file lives in the app's iCloud container, with a copy at `fileURL`; needs the iCloud capability with iCloud Documents. Without iCloud it works as `.deviceOnly` and logs it. |

## Several processes, several devices

Every save merges with the file slot by slot (since 1.7.0): when another process (the same Mac app
opened twice) or another device wrote it in between, each slot keeps its later change. A slot's
`changedAt` moves only when its content changed, so saving a slot unchanged never wins over a real
change elsewhere. Two edits of the *same* slot are not combined — the later one wins whole.

A change made on another device arrives with the next restore, not while the app stays open; with
`phasesThatTriggerRestore: []` that is the next launch. Details:
[Several processes, several devices](https://codebycr.github.io/RestoreKit/documentation/restorekit/syncandmerging).

## Tasks

Name the tasks that drive the controller and run them `.userInitiated` — see [[Logging]] for why.

```swift
.task(name: "Restore saved state", priority: .userInitiated) {
    await controller.restoreIfAvailable()
}
.onChange(of: scenePhase) { _, newPhase in
    Task(name: "Handle scene phase", priority: .userInitiated) {
        await controller.handle(newPhase.asRestorePhase)
    }
}
```
