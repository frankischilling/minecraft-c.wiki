# Furnaces

Furnace placement, input/fuel transfer, smelting, output callbacks and the shared
container screen now use actual C17 World and TileEntity owners. The same saved
Furnace survives lit/unlit Block replacement and World reselection. Full parity
and unrestricted play remain incomplete.

## Qualified checkpoint

At `9c2fb78e45465ac6d1eda5f122df994e8ee8ffec`, the complete Windows Release build and all **1,335 tests**
pass in **531.50 seconds**. An independent audit matches every configured name
and ID, complete unique ordinals, no skipped or unrun cases and all 1,326
preceding names. Nine focused Furnace tests pass on MSVC and Clang with
ASan/UBSan/leak detection; eight pass on GCC's client-disabled sanitizer build.
All 22 selected shared Clang regressions pass across the batch and a frozen retry. The first batch passed 21/22; the remaining native lookup completed but its continuity guard rejected a provenance refresh during execution. The unchanged-code frozen retry passes; the rejected run remains retained.

The component packet records 207 original profiles in two ordinary and two
passive-debugger fresh VMs, agreeing on 2,754 entered calls and 74 live Code
pins. Native replay compares 173 core projections and all 27 BM profiles; 34
other core profiles retain their stated separate scope. Real Player output
controls pass 1,374 checks, including independent Iron/Fish awards and failed
callback prefixes.

The separate World packet records seven steps, 196 entry/exit phases and 23
live Code pins. Native replay matches the seven declared before/after states,
including Tile/Stack aliases and valid empty temporary Furnaces retained by the
original active list. This is not a native phase-by-phase equivalence claim.

The final authored Windows monitor-2 Furnace cycle passes 9,242 native checks: held-Item placement, input/fuel clicks, two smelts, Iron transfer, ordinary save/title/reselection during burning and actual Frame shutdown with OV open. All 2,343 selected fingerprints and assets remain unchanged. Independent NBT readback finds Player Iron and Furnace ore/fuel with BurnTime1397/CookTime4 at this process's save. Four images were inspected. All six Chest SDK profiles and separate Inventory (808 checks) and Workbench (2,114 checks) save regressions also pass on monitor 2 with unchanged inputs/assets and window cleanup. OpenAL uses its null driver; original pixels, audible output and FPS remain unqualified.

Both packets' ten controls and the GUI reader's 30 controls pass normally and
optimized on Windows and WSL. All 2,469 selected C files/fragments pass
clang-format18.1.3. Current source bindings pass 15,450 entries over six profiles
and five live bundles; historical receipts retain their original revisions.

[Hosted checks](https://github.com/frankischilling/minecraft-c/actions/runs/43824390534) pass all four jobs for `9c2fb78e`: Windows **1,311/1,311** in 829.21 seconds, GCC **1,370/1,370** in 791.71 seconds, Clang **1,370/1,370** in 758.25 seconds, and formatting. Raw-log audits verify complete unique ordinals, IDs and names, every Start/completion join, no skipped or unrun cases and all preceding names retained. Each native checkout is merge `b6ef2b40a99553f9e55856641d7b270b21b23dc5`, whose tree `5d735c90f947e2aee0230e698df8feff5cd9ea84` equals this published head.

## Remaining work

Owned lazy lookup still stops at TC.c's orientation child after the actual
inherited factory/install prefix. A retained child owner and exact checked
unwind remain required. Nonempty EC listeners, original save round trips,
sustained play, original pixel/audio equality, multiplayer synchronization and
FPS qualification also remain open. OpenAL's null driver and an authored SDL
Frame close request qualify their stated native controls only.

The [runtime record](https://github.com/frankischilling/minecraft-c/blob/9c2fb78e45465ac6d1eda5f122df994e8ee8ffec/docs/client/furnaces.md)
retains exact behavior, ownership and qualification scope. The
[parity matrix](https://github.com/frankischilling/minecraft-c/blob/9c2fb78e45465ac6d1eda5f122df994e8ee8ffec/docs/parity.md)
keeps the full client objective open.
