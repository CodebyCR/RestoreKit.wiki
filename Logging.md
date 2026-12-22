# Logging

Nothing fails silently. Every error is thrown, returned as a value (`LoadResult`, `RestoreDecision`)
or kept in `RestorableController.lastError` — and logged to the unified log under subsystem
`RestoreKit`:

| Category | What |
|---|---|
| `Store` | File operations: a failed save or delete, a file that could not be read or decoded |
| `Controller` | Decisions: restored, started fresh and why, saving suspended, a skipped save |
| `History` | Checkpoints, snapshots, slots: a refused checkpoint, a part kept encoded at launch that did not decode when needed |

Error domain and code are `.public`; descriptions and file names are `.private`.

In Console.app: `subsystem:RestoreKit`.

## Task names and priority

Name the tasks that drive the controller (`.task(name:)`, `Task(name:)`): the names show up in
Instruments' Swift Tasks view and in the debugger.

Run them `.userInitiated`: the launch restore decides what the user sees first, and the save on
`.inactive` / `.background` has to finish before the app is suspended — at `.utility` or
`.background` it could still be queued when that happens.
