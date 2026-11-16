# Furnaces

Furnace placement, input/fuel transfer, smelting, output callbacks and the shared
container screen now use actual C17 World and TileEntity owners. The same saved
Furnace survives lit/unlit Block replacement and World reselection. Full parity
and unrestricted play remain incomplete.

## Retained lookup checkpoint

At `82a0a89df053c15e9c5c21f524a05dbe2a114e0f`, lazy client lookup completes the actual inherited factory,
World installation and Furnace orientation through one retained owner. Arrow
and Ray preserve failed child scopes and exception identity through checked
native cleanup. Defining World code, lookup Registry and factory classes remain
explicit independent inputs. The server prefix still creates/installs its
empty Furnace before its explicitly unfinished private orientation.

The full Windows Release build passes **1,341/1,341** tests in **618.75 seconds**.
GCC passes **27/27** selected sanitizer tests in 694.88 seconds and Clang passes
**28/28** in 681.40 seconds, including the server prefix and shared lookup,
Arrow and Ray regressions. Independent log audits verify complete unique
ordinals, IDs, names and Start/completion joins, with no skips or unrun cases.
All 1,335 preceding Furnace names remain, with exactly six additions.

The final serial monitor-2 cycles pass **9,113 Furnace**, **1,723 Chest-placement**
and **2,052 Workbench** checks. All 2,344 selected inputs and imported assets
remain unchanged during each process, and the source windows close. Four
Furnace images were inspected. This process's saved Furnace has Burn1396/Cook5
and Player Iron in slot8. OpenAL uses its null driver.

Additional current-head monitor-2 runs pass every Chest profile and both
Inventory variants. Complete native check counts:

| Scenario | Checks |
| --- | ---: |
| Furnace | 9,113 |
| Chest placement | 1,723 |
| Chest single | 1,100 |
| Chest double | 1,135 |
| Chest dense | 995 |
| Chest blocked | 768 |
| Chest open-screen shutdown | 1,158 |
| Workbench | 2,052 |
| Inventory | 756 |
| Inventory helmet | 836 |
| Ordinary save/title | 1,178 |

All Chest profiles preserve their 2,344 selected pins/assets. Inventory preserves
its 1,663 selected pins/assets. The additional ordinary save/title cycle preserves
2,346 source/helper/product pins and assets; its current-build focus gate passes.
This does not identify or fix the intermittent native Canvas/SDL focus mismatch.
Each process ends with its source windows absent.

A separate finite packet loads copies of the earlier native Burn1397/Cook4 save
through the untouched original client in two fresh ordinary VMs. Both recover
Block62/metadata2, ore15x1, coal263x1, recomputed fuel duration1600 and serialized
Player Iron in slot8. The saved SK already exists before lookup and retains
its identity. All 13 original source files remain unchanged; each owned copy
differs only in its session lock. This is C-to-original load/read qualification,
without original ticks/saves, concrete Player construction, runtime Code tracing
or a bidirectional roundtrip. All 36 packet corruption controls pass normally
and optimized on Windows and WSL.

[Hosted checks](https://github.com/frankischilling/minecraft-c/actions/runs/43845544579) pass all four jobs for `82a0a89d`: Windows **1,317/1,317** in 832.63 seconds, GCC **1,376/1,376** in 603.69 seconds, Clang **1,376/1,376** in 565.24 seconds, and formatting. Raw-log audits verify complete unique ordinals, IDs and names, every Start/completion join, no skipped or unrun cases, all preceding names and exactly six additions. All four checkouts name merge `4f264d7e31a9de3c6359ae44e62f509dca64a6e6`, whose tree `0775a6116bd8b0cce7af565a814fcea7d30f850e` equals the published head.

See the [retained owner record](Furnace-lazy-lookup) and
[original readback packet](https://github.com/frankischilling/minecraft-c/tree/82a0a89df053c15e9c5c21f524a05dbe2a114e0f/tests/reference/world/furnace_save_readback).

## Preceding component checkpoint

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

Nonempty EC listeners, selected-loader failure during lazy orientation,
a complete Arrow tick at this lazy boundary, original dynamic Block races,
original save round trips, sustained play, original pixel/audio equality,
multiplayer synchronization and FPS qualification remain open. OpenAL's null
driver and an authored SDL Frame close request qualify their stated native
controls only.

The [runtime record](https://github.com/frankischilling/minecraft-c/blob/82a0a89df053c15e9c5c21f524a05dbe2a114e0f/docs/client/furnaces.md)
retains exact behavior, ownership and qualification scope. The
[parity matrix](https://github.com/frankischilling/minecraft-c/blob/82a0a89df053c15e9c5c21f524a05dbe2a114e0f/docs/parity.md)
keeps the full client objective open.
