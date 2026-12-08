# Restorable Controller

`RestorableController<Target>` connects a `Restorable` to scene-phase changes:

- **saves** on `.background` and `.inactive`,
- **restores** on `.active` through a `RestoreStrategy` (default `.setAndForget`),
- after `.startFreshWithoutSaving`, `save()` does nothing for the rest of the process
  (`isSavingSuspended`),
- keeps the last error in `lastError` — a file that did not decode still starts fresh, but its error
  stays visible, so the app can tell a first launch from lost state.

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
