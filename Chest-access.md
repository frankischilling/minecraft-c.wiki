# Chest gameplay

Existing Chests now open through the actual right-click, inventory, container
and screen paths. Single Chests expose 27 cells; double Chests expose an ordered
54-cell inventory. Clicks and Shift transfers share the inherited container
input path. Closing, saving, returning to title and reopening the saved World
preserve the tested inventory contents.

Six authored Windows scenarios pass on physical monitor 2: single, double,
dense, blocked, shutdown and placement. The dense screen draws all 90 occupied Chest and
Player cells and exercises cursor and tooltip branches separately. Blocked
access consumes activation without opening a screen. Open-screen shutdown uses
an authored SDL close request to the live Frame and preserves source aliases,
Stack fields, World time, ticks and saved bytes across native preparation.
Every process checks that its
Frame and Canvas are gone after cleanup. OpenAL uses its null driver.

Twelve selected Windows MSVC Release tests pass. Five core inventory,
activation and terminal ownership tests pass on GCC Debug with ASan, UBSan and
leak detection. A separate original component packet records 111 calls in two
fresh VM modes. Its controlled inventory receivers qualify declared container
and screen-construction behavior, without qualifying concrete original Worlds
or drawing. The native texture control passes 3,034 checks and retains first
query failures, callback effects and Java integer overflow.

Actual held-Item placement now creates a single Chest, a legal double and
rejects a third without consumption. The final placement scene passes 1,846
checks, transfers five Diamonds, uses real strafe input and independently reads
both Chest and Player state after ordinary save/reselection. Its strict reader
requires all six taps, three strafe groups and complete save/reload receipts,
tied to actual retained files. All six profiles keep identical fingerprints for
2,320 selected inputs, with assets unchanged during each run.

The separate original placement packet records 64 calls in four fresh VMs.
Two passive debugger journals agree on 482 actual World getter calls and three
live Code pins. Native replay matches all 55 public outcomes and their exact
query arguments, returns and caller PCs on Windows, GCC and Clang. Owned
creation controls preserve factory-before-null ordering and failure priority.
Fifteen selected Clang sanitizer tests pass; ten packet and 24 reader controls
pass normally and optimized on both hosts. These results apply to `549471ea`.

The complete Windows MSVC Release build and all 1,326 configured tests pass in
491.75 seconds, without failures, skips or unrun cases. Hosted Windows passes
1,302/1,302, GCC and Clang each pass 1,361/1,361, and formatting passes.
The complete logs retain every preceding test name. Their actual merge tree
equals published head `549471ea`.

Unrestricted generated Worlds and neighbor mutations,
original-created save round trips, Linux visible input, sustained play, original
pixels and FPS remain unfinished. The later special-renderer TileEntity list
continuation also remains open.

[Access implementation and reproduction](https://github.com/frankischilling/minecraft-c/blob/549471eae574ed731cbd648d4b557c253aed15c0/docs/client/chests.md)

[Placement, ownership and verification](https://github.com/frankischilling/minecraft-c/blob/549471eae574ed731cbd648d4b557c253aed15c0/docs/world/chest-placement.md)

[Original placement packet](https://github.com/frankischilling/minecraft-c/tree/549471eae574ed731cbd648d4b557c253aed15c0/tests/reference/world/chest_placement)

[Original component packet](https://github.com/frankischilling/minecraft-c/tree/1cfcd9fea0d66e0020efe1fd69dcfad10b33789b/tests/reference/inventory/chest_container)
