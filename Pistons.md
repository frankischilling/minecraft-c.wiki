# Pistons

Saved stable Pistons now connect ordinary Lever input, synchronous block events,
moving Tile construction, real ticks and the MovingPiston renderer. The visible
empty-front scene completes extension, retraction and native save/reselection.
Pushing a Stone now publishes both moving Tiles through the native identity
Sets and returns through drawing, settled movement and ordinary save/reselection
on monitor 2. The final scene passes 964 checks. The earlier failure remains in
its historical capture. Full Piston gameplay and unrestricted play remain
incomplete. See [native identity](Native-object-identity) for startup and order scope.

## Gameplay and rendering

Right-clicking the existing Lever changes its metadata and enters its real
neighbor notifications. The Piston checks power, scans the push chain and applies
the original twelve-block limit and virtual pushability rules. Its World block
event is synchronous, rather than an entry in the scheduled-tick queue.

Movement proceeds from the far end toward the base. It installs actual moving
Blocks and `UK` TileEntities through `UT`, then creates the moving head. Normal
retraction leaves the pushed Block in place; sticky retraction can create a
returning carried Block as well as the retracting base. `FD.g` advances real
Tile progress by one half per tick, then finalizes on the following tick. No
renderer or fixture sets progress to obtain a transient frame.

The real `LL` dispatcher reaches `HY`, which uses the shared `CV` Block renderer
and `NW` Tessellator. The early head, retracting head/base pair and other carried
Blocks keep their distinct branches. Terrain texture lookup, bounds, Direction
reads, translations, texture overrides and the lighting tail preserve the
reached Source order. The inspection mesher does not supply these draws.

The client passes the defining code namespace explicitly through Lever
notifications, Chunk hooks, recursive setters and Piston settlement. The World
argument is separate. Missing context is refused when the reached descendant
needs it; no later World or global association supplies a replacement.

Failures retain completed metadata, installed Blocks/Tiles, suppression flags
and graphics changes. Checked native cleanup releases ownership without
finishing the interrupted event, restoring Source fields or replaying work.

## Controls and reproduction

In the saved SDK scene, right-click the Lever to extend or retract. Escape opens
Pause; Save and Quit returns to the title, and selecting the same save loads it
through fresh World/Player owners. The scene starts with a stable saved base and
Lever. It does not qualify placing or orienting a new Piston Item.

The portable controls include `world.piston_gameplay`, `world.piston_reference`,
`world.piston_mobility`, `client.piston_blocks` and `client.piston_draw_gates`, plus
normal and optimized packet/reader controls. They can be selected with:

```sh
ctest --test-dir build --output-on-failure -R piston
```

Graphical captures require locally imported original resources. Run them one
at a time on physical monitor2:

```text
python -B tests/tools/client/test_piston_geometry.py --executable PATH_TO_mc_test_piston_draw_geometry --assets IMPORTED_ASSETS --artifacts NEW_DIRECTORY
python -B tests/client/test_piston_sdk.py --profile empty-front --executable PATH_TO_mc_test_piston_sdk --assets IMPORTED_ASSETS --artifacts NEW_DIRECTORY
```

The `pushed-stone` SDK profile retains the actual two-Tile DK failure. It remains
a failed profile, rather than an expected-failure substitute for playable push
rendering. Source/product/asset continuity, raw streams and failed attempts stay
with their own capture records.

## Current finite evidence

| Evidence | Latest completed scope |
| --- | --- |
| Native gameplay controls | Nine cases, 273 checks: normal/sticky movement, twelve/thirteen limits, Obsidian, Bedrock, missing context, sound failure and class allocation failure |
| Original/native activation replay | Six scenarios, 48 phases, 94 ordered callbacks and 315 independently hashed Chunk array planes |
| Virtual movement rules | Original direct methods on all 96 registered Blocks; native controls on both Registry sides |
| Direct Windows geometry comparison | 27 original profiles, 24 active batches, 2,054 native checks, including a separate authored native fault control |
| Ordinary Windows SDK, empty front | 951 checks; five returned transient World/HUD draws, settled extension/retraction, save/reselection, six fresh images and successful window cleanup |
| Separate Windows regressions | Furnace 9,241 checks; dense Chest 975 checks |

The activation comparison retains both raw Chunk Map orders while comparing
keyed coordinates and complete Tile identities. All observed orders agree, but
general Map iteration parity is excluded. Unsaved World Random state and Piston
sound pitch remain separate original/native observations; no entropy is injected
and no Random draw count is inferred.

The native lighting-buffer NULL control is separate from the 27 original
geometry cases. It reaches completed drawing before the later lighting
NullPointerException, then verifies checked retirement without Source repair.
It does not establish original fault-policy equivalence.

All six final SDK PNGs were visually reviewed. PNG framing/CRC/freshness checks and
that visual review are separate evidence; neither establishes original pixel
equality. Native save/reselection also does not establish compatibility with an
original save/roundtrip. Sustained play and FPS have not been measured here.

The ordinary notification failure control also loads a real saved Item from a
second Chunk. Its actual Entity-added producer creates the retained failure
receipt. Two real GETs, receipt identity, BUSY refusal, release and terminal
cleanup are checked. A selective preceding notification object fails the
unchanged new diagnostic assertion with the same test object/library tail.

The complete Windows Release build and all **1,369 tests pass in 462.59 seconds**.
All 1,352 previous names remain plus seventeen additions, with no skips or
unrun tests. Complete inventory/log/JUnit and Start/completion joins agree;
all 6,528 public files and 682 executable/DLL products stay unchanged.
Selected GCC/Clang Debug sanitizer suites pass **19/19 and 22/22** in
**85.07 / 90.77 seconds**, including ASan, UBSan and leak detection. Formatting
checks 2,503 files. Validation annotations and admission fingerprints were
updated afterward; runtime/native harness bytes stayed unchanged.

## Source and records

- [Activation and ownership contract](https://github.com/frankischilling/minecraft-c/blob/1be733fe26744259f4a2cb9fd87a9141d3bb99e7/docs/world/pistons.md)
- [Moving renderer contract](https://github.com/frankischilling/minecraft-c/blob/1be733fe26744259f4a2cb9fd87a9141d3bb99e7/docs/client/piston-rendering.md)
- [Original activation packet](https://github.com/frankischilling/minecraft-c/blob/1be733fe26744259f4a2cb9fd87a9141d3bb99e7/tests/reference/world/piston_activation/README.md)
- [Original direct-draw packet](https://github.com/frankischilling/minecraft-c/blob/1be733fe26744259f4a2cb9fd87a9141d3bb99e7/tests/reference/client/piston_draw/README.md)
- [Original movement-rule packet](https://github.com/frankischilling/minecraft-c/blob/1be733fe26744259f4a2cb9fd87a9141d3bb99e7/tests/reference/block/piston_mobility/README.md)

Implementation revision: [`1be733fe`](https://github.com/frankischilling/minecraft-c/blob/1be733fe26744259f4a2cb9fd87a9141d3bb99e7/docs/world/pistons.md).

The [sanitized Windows capture record](https://github.com/frankischilling/minecraft-c/blob/1be733fe26744259f4a2cb9fd87a9141d3bb99e7/tests/benchmarks/piston_windows.json) retains the finite observations and failures.

Fresh post-push monitor-2 regressions on this head pass **968 Piston, 10,169
Furnace and 951 dense-Chest checks**, with ordinary save/reselection, closed
windows and all 2,374 selected inputs plus imported assets unchanged. These
captures retain their own revisions and do not rewrite the published finite record.

[Hosted run 43942922020](https://github.com/frankischilling/minecraft-c/actions/runs/43942922020),
attempt 1, passes all four jobs for `1be733fe26744259f4a2cb9fd87a9141d3bb99e7`:
**Windows 1,345/1,345 in 587.98 seconds**, **GCC 1,404/1,404 in 580.59 seconds**,
**Clang 1,404/1,404 in 537.98 seconds**, and formatting of **2,503 files**.
Every preceding name remains plus exactly seventeen additions per platform,
with complete unique ordinals/IDs/names and Start/completion joins, and no
failed, skipped or unrun tests. Source bindings, controller mirrors and
lifecycle checks pass. All four raw checkouts identify merge
`709958c866ce5a1cfc1b295c0793c61996e04966`; its tree
`b008b9f2408f840cf369c9cc955a1c8c45dcb5d1` equals the published head.
Ordered merge parents, the head's `c1edfca2` parent and both tree identities
are independently joined through commit API records. These results establish
no gameplay speedup or whole-game parity.
