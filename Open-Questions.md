# Open Questions

## Multiple scenes

Several simultaneous scenes (e.g. two windows on iPadOS) writing through the same
`RestorableController` / file pair aren't handled yet. It needs either one file per scene, keyed by
scene ID, or a merge format of its own.

## Dropping states under memory pressure

[[History Capacity]] lets an app resize the stacks at runtime. A built-in reaction to memory
warnings — dropping the oldest states automatically when memory runs low — would build on that.

- **Merging inside one slot.** Since 1.7.0 two processes or devices writing one file merge slot by
  slot, the later change winning ([#27](https://github.com/CodebyCR/RestoreKit/issues/27)). When
  both changed the *same* slot, the later one wins whole; merging the two edits is not planned.
- **Live updates from another device.** A change made elsewhere arrives with the next restore, not
  while the app is open (no `NSFilePresenter` / `NSMetadataQuery` yet).
