# Open Questions

Settled since 1.6.0 / 1.7.0, for reference:

- **Several windows of one process** share one `StateSlots`; each window shows its own slot (a live
  slot) through `machine(at:)`, and one controller saves them all ([[Checkpoints and Slots]]).
- **Several processes or devices on one file** (the same Mac app opened twice, iCloud with
  `SyncMode.iCloud`) merge slot by slot when saving: each slot keeps its later change
  ([#27](https://github.com/CodebyCR/RestoreKit/issues/27)).

## Merging inside one slot

When two processes or devices changed the *same* slot, the later change wins whole; the other one's
edits to that slot are gone. Merging two edits of one state would need the app's help (a merge
function on `State`) and is not planned.

## Live updates from another device

A change made elsewhere arrives with the next restore (by default on every return to `.active`),
not while the app stays open. Picking it up live would need an `NSFilePresenter` /
`NSMetadataQuery` on the file, and a decision on what happens to the open slot's undo history when
its state is replaced underneath.

## iCloud on real devices

The merge between the device copy and the iCloud copy is tested with a plain folder standing in for
the container. Real ubiquity (downloading, coordinated writes by iCloud) and conflict versions
(`NSFileVersion`) are not covered by CI and still need a check with two devices on one account.

## Dropping states under memory pressure

[[History Capacity]] lets an app resize the stacks at runtime. A built-in reaction to memory
warnings — dropping the oldest states automatically when memory runs low — would build on that.
