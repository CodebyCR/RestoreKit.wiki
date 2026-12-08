# Restore Strategies

`AtomicJSONFileStore.load()` returns a `LoadResult` instead of throwing:

| Result | Meaning |
|---|---|
| `.loaded(history)` | The file was read and decoded. |
| `.missing` | No file — a first launch, or it was deleted. |
| `.undecodable(error)` | The file was read but does not decode (e.g. written by an incompatible version). Nothing left to lose. |
| `.unreadable(error)` | The file could not be **read** — most likely intact, only inaccessible right now (device locked, file protection, permissions). |

A `RestoreStrategy` turns that into a `RestoreDecision`:

| Decision | What the app does |
|---|---|
| `.restore(history)` | Restore it. |
| `.startFresh` | Start with the initial state; saving goes on as normal. |
| `.startFreshWithoutSaving(error)` | Start with the initial state **and do not save** for the rest of this run. |

## Set and forget

`.setAndForget` is the built-in strategy: restore what loads, start fresh on `.missing` and
`.undecodable`, and start fresh **without saving** on `.unreadable`. Wire it up once at launch, act
on the decision, and never think about the file again.

The last case is the one apps get wrong on their own: treating "could not read" like "nothing
there" makes the next save overwrite a perfectly good file.

```swift
switch await store.load(using: .setAndForget) {
case .restore(let history): editor.restore(from: history)
case .startFresh: break
case .startFreshWithoutSaving: isSavingSuspended = true
}
```

## Your own strategy

A strategy is a value, so an app that needs a different answer for one case makes its own and keeps
the rest. For example, never overwrite a file that does not decode, so a later version can migrate
it:

```swift
extension RestoreStrategy where State == PersistedHistory<NoteState> {
    static var keepUndecodableFiles: Self {
        Self { result in
            if case .undecodable(let error) = result {
                return .startFreshWithoutSaving(error)
            }
            return RestoreStrategy.setAndForget.decide(result)
        }
    }
}
```

Pass it to the controller with `strategy:` — see [[Restorable Controller]].
