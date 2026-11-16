# Chest access

Existing Chests now open through the actual right-click, inventory, container
and screen paths. Single Chests expose 27 cells; double Chests expose an ordered
54-cell inventory. Clicks and Shift transfers share the inherited container
input path. Closing, saving, returning to title and reopening the saved World
preserve the tested inventory contents.

Five authored Windows scenarios pass on physical monitor 2: single, double,
dense, blocked and shutdown. The dense screen draws all 90 occupied Chest and
Player cells and exercises cursor and tooltip branches separately. Blocked
access consumes activation without opening a screen. Open-screen shutdown uses
an authored SDL close request to the live Frame and preserves source aliases,
Stack fields, World time,
ticks and saved bytes across native preparation. Every process checks that its
Frame and Canvas are gone after cleanup. OpenAL uses its null driver.

Twelve selected Windows MSVC Release tests pass. Five core inventory,
activation and terminal ownership tests pass on GCC Debug with ASan, UBSan and
leak detection. A separate original component packet records 111 calls in two
fresh VM modes. Its controlled inventory receivers qualify declared container
and screen-construction behavior, without qualifying concrete original Worlds
or drawing. The native texture control passes 3,034 checks and retains first
query failures, callback effects and Java integer overflow.

The complete Windows MSVC Release build and all 1,323 configured tests pass in
481.22 seconds at `1cfcd9fe`, without failures, skips or unrun cases. Hosted
checks apply separately to their exact tested commit.

Chest placement and neighbor-placement rules, unrestricted generated Worlds,
original-created save round trips, Linux visible input, sustained play, original
pixels and FPS remain unfinished. The later special-renderer TileEntity list
continuation also remains open.

[Implementation, verification and reproduction](https://github.com/frankischilling/minecraft-c/blob/1cfcd9fea0d66e0020efe1fd69dcfad10b33789b/docs/client/chests.md)

[Original component packet](https://github.com/frankischilling/minecraft-c/tree/1cfcd9fea0d66e0020efe1fd69dcfad10b33789b/tests/reference/inventory/chest_container)
