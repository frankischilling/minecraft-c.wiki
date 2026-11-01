# Selected blocks and saved World reselection

The client now draws selected dirt and snow outlines through real picking and
state-dependent block bounds. The same title/World selection path can load a
World, save and quit, select it again, then select another World.

At `d6b38ff01c8e52218250b79ae902d61428b41a93`, all 524 local Windows regression
tests pass. Four separate SDK aiming profiles and the three-load reselection
profile pass after a fresh client build. Linux Clang sanitizer builds and the
three public cache/getter/index controls pass. These results use authored native
scenarios; they do not establish original pixel equality or complete gameplay.

The loader retains old World graphs until shutdown and currently admits eight
loads per application session. At that checkpoint, ordinary click/mining/placement, unrestricted
reselection and extended play remain unfinished. [Dirt mining and pickup](Dirt-mining)
have a later, separately qualified continuation. Server work follows the client.

The repository's [selection contract](https://github.com/frankischilling/minecraft-c/blob/d6b38ff01c8e52218250b79ae902d61428b41a93/docs/client/block-selection.md)
contains the source ownership, private Chunk lookup behavior, verification and
remaining limits. [Current status](https://github.com/frankischilling/minecraft-c/blob/d6b38ff01c8e52218250b79ae902d61428b41a93/docs/status.md)
keeps this checkpoint separate from earlier original comparisons.
