# Dispensers

The client can load an unpowered Dispenser, open its nine-slot inventory,
transfer items through the real container screen, close it and save the World.
A finite Windows monitor-2 scene reselects that save and opens the same stored
Dispenser through distinct World and Player owners.

Revision: `d770aa916b7903b7f514db1cae83adbb5cda326a`.
The [native contract and commands](https://github.com/frankischilling/minecraft-c/blob/d770aa916b7903b7f514db1cae83adbb5cda326a/docs/client/dispensers.md)
describe the source behavior and ownership rules.

## Inventory and screen

The actual `AZ` TileEntity has nine slots. Its inventory name and NBT ID are
`Trap`; the screen displays `Dispenser`. The client activation path performs
the World lookup and canonical Class check, then reaches the real Player
continuation, `GQ` screen and `SH` container. Drawing uses `/gui/trap.png` and
the shared container-screen path.

Slot assignment and nonempty splits dirty the actual TileEntity. Reached
inventory changes survive a failed dirty continuation. Checked native cleanup
retains failed producers and expires borrowed diagnostic names when their
owners end; it does not replay Source close or undo inventory changes.

## Recorded native scenarios

The ordinary monitor-2 cycle passes **1,081 checks over 53 frames**, including
four returned Dispenser GUI frames. It opens twice, moves five diamonds from
Dispenser slot 0 through the cursor into Player slot 9, leaves three gold ingots
in Dispenser slot 8 and closes twice with the configured inventory key. Both the
saved snapshot and later World files retain the typed inventories, block 23
and supplied metadata 3. The process returns naturally and both SDK windows
close. Its captured source inputs and all **413 supplied asset files** remain
unchanged. Four native images are retained; original pixels were not compared.

Two separate hidden monitor-2 processes pass **50 and 44 checks** for both
Screen creation orders. They enter an old Screen with fresh Player state and
verify retained-call cleanup and diagnostic expiry. These are component entries,
separate from ordinary current-screen input selection and rendered frames.

Five selected Windows CPU tests pass. Four core tests also pass on GCC and
Clang with ASan, UBSan and leak detection. The fresh NBT writer has nonempty
and empty Items regressions. The MSVC component comparison matches sixteen
declared cases against two fresh original VMs; two original null-Player Shift
cases remain outside the native comparison. Successful outer Player
Shift-clicks and random slot selection are not qualified by that component.


Full Windows validation: All 1,394 configured tests pass in 516.09 seconds, retaining the preceding 1,387 names plus exactly seven additions without failures, skips or unrun tests. All 703 native products remain unchanged. Final result annotations, input declarations and the optional cross-owner timeout receive separate configuration/admission checks and four passing loading tests in 18.16 seconds; all 1,394 ordinary test definitions and properties remain identical.

Hosted validation: [Run 44100548281](https://github.com/frankischilling/minecraft-c/actions/runs/44100548281), attempt 1, passes all four jobs for this exact head: Windows 1,370/1,370 in 587.69 seconds, GCC 1,429/1,429 in 553.27 seconds, Clang 1,429/1,429 in 563.43 seconds, and formatting of 2,569 files. Every preceding name remains plus exactly seven additions, with no failed, skipped or unrun tests. Raw API/log, complete Start/completion and controller/lifecycle joins pass. All four jobs use checkout `89311bf7` with the published tree `4cc5f474`; complete modes/blobs verify the 99-path change and 37 additions. Successful hosted jobs provide no JUnit XML; local XML remains separate.
[Build and tests](Build-and-tests#loaded-unpowered-dispensers) records the
selected results and the retained earlier full-suite failure separately.

## Remaining work

A later Windows scene covers placement, facing direction and the saved empty inventory.
[Dispenser placement and storage](https://github.com/frankischilling/minecraft-c/blob/31d314ab6112ab5909892997462675a93a9c3881/docs/client/dispensers.md)

Powered firing, random slot selection, removal drops and dedicated-server
behavior remain unfinished. The recorded gameplay scene
starts from authored copied saves and supplies SDK events. It establishes no
ordinary item acquisition, physical input timing, original full-frame equality,
sustained play, FPS improvement or complete Dispenser parity.
