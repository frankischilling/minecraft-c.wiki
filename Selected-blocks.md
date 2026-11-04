# Selected blocks and saved World reselection

## Loaded Crop continuation

[Bone meal Block use and Dye icons](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/dye-use.md)
have a separate Windows saved-Crop qualification: 3,136 checks in 7.96 seconds.
One actual right-click changes stage 0 to 7, consumes one bone meal and returns
World/HUD/held drawing with icon 191. Both 48-record position/UV projections
match executed-original geometry; colors retain the separate source-lighting
check. Original whole-frame pixels are unqualified.

Ordinary Save and Quit/reselection and independent Region/Player NBT decoding
preserve Farmland, Crop stage 7, health 5 and Dye 351/count 1/damage 15 in slot
0. Distinct World and Player owners reload and cleanup leaves no windows.
The first compound SDK assertion failure remains unresolved. Broader growth,
Linux loaded gameplay and unrestricted reselection retain their own open scope.
The final Linux public suite passes 670/670, including the Dye icon replay.
Both Windows cohorts retain 679/681 results; all four Dye packet/native tests
pass, while focus and final reload-decoder failures remain open. [Build and tests](Build-and-tests#dye-checkpoint)
records the metadata-only rotation without assigning its unresolved writer.

## Earlier selection checkpoint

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
