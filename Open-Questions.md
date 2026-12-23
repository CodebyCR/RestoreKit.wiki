# Open Questions

## Multiple scenes

Several simultaneous scenes (e.g. two windows on iPadOS) writing through the same
`RestorableController` / file pair aren't handled yet. It needs either one file per scene, keyed by
scene ID, or a merge format of its own.

## Dropping states under memory pressure

[[History Capacity]] lets an app resize the stacks at runtime. A built-in reaction to memory
warnings — dropping the oldest states automatically when memory runs low — would build on that.

- **Two processes or devices on one file.** Several windows of one process share one `StateSlots`
  and are covered. Two processes, or two devices through iCloud, writing the same file are not: the
  last save of the whole file wins. Planned: merge per slot, the later state of each slot wins.
