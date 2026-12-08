# Open Questions

## Multiple scenes

Several simultaneous scenes (e.g. two windows on iPadOS) writing through the same
`RestorableController` / file pair aren't handled yet. It needs either one file per scene, keyed by
scene ID, or a merge format of its own.

## Dropping states under memory pressure

[[History Capacity]] lets an app resize the stacks at runtime. A built-in reaction to memory
warnings — dropping the oldest states automatically when memory runs low — would build on that.
