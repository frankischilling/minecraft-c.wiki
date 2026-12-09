# World simulation

## First-person fire and inside-block overlays

The loaded Lava test puts the Player's feet in Lava. A regular World tick
sets the burn counter, both fire quads draw, and the World and HUD return.
The inside-block overlay preserves the original double draw for a solid
center and the last solid selection among eight corner checks.
Four prepared cases match the original client's packed first vertex in
the final batch. [Overlay behavior and test scope](https://github.com/frankischilling/minecraft-c/blob/0627dc29d9916762de1b4cdc04858b388636b67b/docs/client/first-person-hand.md#source-order)

## Underwater rendering

Entering water now draws the first-person water texture and shows remaining
air above the hearts. A Windows generated-world run continued for 15 seconds
of forward input and closed through the normal client shutdown path. The
authored HUD test checks full and popping bubble pixels at six air levels.
[Water overlay and generated-world run](https://github.com/frankischilling/minecraft-c/blob/dad7ccc26f945fbc38f646ea35a9c0b16a276931/docs/client/first-person-hand.md#source-order) · [Air meter](https://github.com/frankischilling/minecraft-c/blob/dad7ccc26f945fbc38f646ea35a9c0b16a276931/docs/client/gui-ingame.md#source-drawing)

## Section compilation during terrain generation

In the latest Far-distance traces, one slow draw spent 16.16 ms acquiring
Chunks and another spent 11.15 ms building Block render passes for resident
Chunks. A small shading change preserved the fixed mesh output. Across four
Far-view pairs, median p99 fell from 29.33 to 28.21 ms. Median FPS held near
62, and the median longest frame rose from 35.95 to 41.34 ms.
[Frame measurements](https://github.com/frankischilling/minecraft-c/blob/bc1ac42d52aa40049664f820520e9bb1d28d30bb/docs/performance/far-terrain-frames.md#section-compilation-during-generated-terrain-frames)

## Quiet setter acquisition diagnostics

Quiet setters project a complete acquisition failure from the existing
Chunk GET frame. The successful resident path avoids a full temporary
diagnostic. MSVC Release reserves 168 bytes in the helper's stack prologue,
down from 5,088, excluding saved registers.

In the second set of eight Windows pairs, 8,192 quiet setters on 256
resident Chunks used 54.70M → 51.43M median thread cycles at provider depth
zero and 52.16M → 47.59M at depth one. Six pairs used fewer cycles at each
depth. The 289-position startup check matched four Chunk snapshots and
801 light drains.

The benchmark compares 23,278 bytes of the current diagnostic and excludes
1,650 verified padding bytes. The native smoke test checks that mask.
[Quiet setter measurements](https://github.com/frankischilling/minecraft-c/blob/7b08c112e07a98ed5172dc6c74b147f786217bb1/docs/performance/quiet-setter-diagnostics.md#acquisition-diagnostics-on-quiet-setters)

## Population diagnostics on successful placements

Overworld population reuses its active child record when constructing clay
features or placing ore and clay. Public calls still report complete
failures and canonical success diagnostics.

Four fixed Windows Release comparisons ran 36 population calls and
matched the four Chunk snapshots, population return order and constructor
clock prefix. Median cycles fell by 2.1% for whole population calls and
48.5% for clay placement. The clay samples include early material-check
returns. Median elapsed population time rose from 1.866 to 2.024 seconds.
The full 289-position startup check matched 801 light drains, four Chunk
snapshots and all 3,395 controls.

Four generated-terrain Far-view pairs at 854×480 had a median p99 of
87.03 → 80.35 ms and median FPS of 37.35 → 36.16. World ticks and generated
Chunk counts varied across runs. [Population and frame measurements](https://github.com/frankischilling/minecraft-c/blob/1c637a13b695eb78319f2026d087d08492aaa2da/docs/performance/far-terrain-frames.md#population-diagnostics-on-successful-placements)

## Deferred section marking and ambient occlusion checks

RenderGlobal now skips clearing its nested diagnostic for successful
WorldAccess callbacks when all affected sections are already dirty. An
append or failure can still populate the full diagnostic. Repeated
ambient-occlusion shading calls use the Registry's inline availability check.

On Windows Release, 200,000 already-dirty cell callbacks took 302.9M → 151.3M
median thread cycles and improved in all eight pairs. The nine-Chunk light
drain matched its callback order, light arrays and 43,465 Chunk reads.
Its median paired cycle change was within 1%. The filled ambient-occlusion
section compiled in 7.726 → 7.099 ms at the median and matched the
vertex bytes, commands and World bindings in every pair.

Four valid Far-view pairs generated terrain at 854×480. Median average FPS
moved from 51.95 to 52.60. Median frame p99 rose from 45.88 to 50.25 ms.
Each candidate interval generated more Chunks. A focus loss invalidated
one baseline window, and a fresh pair replaced it.
Of the four slowest candidate frames, three spent 36.79 to 71.06 ms in
simulation ticks. The other spent 59.29 ms before the HUD and ran no tick.
[Lighting measurements](https://github.com/frankischilling/minecraft-c/blob/12a4e7f594b394785578584b7669b533d7927add/docs/performance/light-callbacks.md#deferred-marking-diagnostics)
[Section compilation measurements](https://github.com/frankischilling/minecraft-c/blob/12a4e7f594b394785578584b7669b533d7927add/docs/performance/chunk-rendering.md#repeated-ambient-occlusion-registry-checks)

## Compact terrain uploads and lighting diagnostics

Cached unlit draws with a current normal decode directly into the
packed VBO layout. The first six-pair Windows Release cohort reduced median
frame time from 5.37 to 4.56 ms with 450 visible sections per pass and from
15.04 to 13.87 ms with 882. These fixtures changed the current color every
frame to force uploads. The framebuffer, section order and submitted work
matched. [Vertex conversion](https://github.com/frankischilling/minecraft-c/blob/c18953b09f3c75c15bcdf87a8a962d427ce163f0/docs/client/world-renderer.md#direct-compact-vertex-conversion)

An eight-pair repeat measured 2.58 to 2.50 ms on the smaller workload
and 8.41 to 7.75 ms on the denser one. The candidate was faster in five
and seven pairs respectively. The smaller workload's median longest
frame rose from 4.00 to 4.38 ms.

A Tessellator lookup can reuse an empty graphics diagnostic left by the
preceding scene operation. Median time went from 18.96 to 10.24 ns per
lookup in six alternating pairs. Light submission requests only the
failure fields it uses. A changed-light drain went from 7.41 to 6.19 ms,
with identical light planes, 43,465 GETs and 1,536 callbacks. The generated
startup grid matched all four snapshots and emptied its queue in 801
drains. [Tessellator lookup](https://github.com/frankischilling/minecraft-c/blob/c18953b09f3c75c15bcdf87a8a962d427ce163f0/docs/performance/chunk-rendering.md#tessellator-lookup-during-section-compilation) · [Light diagnostics](https://github.com/frankischilling/minecraft-c/blob/c18953b09f3c75c15bcdf87a8a962d427ce163f0/docs/performance/provider-cache-scopes.md#height-and-light-diagnostics-in-chunk-mutations)

All eight combined Far-view captures at 854×480 returned 200 or 201
World ticks after a two-second warmup. Median FPS rose from
67.39 to 70.04 across four pairs. Median frame p95
went from 17.44 to 17.19 ms and median p99
rose from 20.00 to 20.68 ms. FPS improved
in 3 pairs. Frame p99 fell in 1 pair.
The number of Chunk updates varied across runs.

## Random block diagnostics and frustum culling

Inactive random block samples record their diagnostics at callbacks, failures
or loop exit. Across six Windows Release pairs, median scheduler time went
from 5.53 to 3.94 ms on air and from 5.23 to 4.17 ms on stone. Every call
sampled 28,880 positions, and all 75 control observation hashes matched.
[Random block timing and controls](https://github.com/frankischilling/minecraft-c/blob/eaa0841f59d6d343c6764b0f4639bfc4ed412c44/docs/performance/world-queries.md#random-block-sample-diagnostics)

Frustum culling reuses arithmetic in corner order. The regression checks
visibility and floating-point flags, including an unreached signaling NaN
and a late corner that would raise precision. Median paired cull times
fell by 7.4% with a steady camera and 4.7% with a sweeping camera.
[Frustum checks and culling timing](https://github.com/frankischilling/minecraft-c/blob/eaa0841f59d6d343c6764b0f4639bfc4ed412c44/docs/performance/chunk-rendering.md#frustum-corner-order)

All six focused Far-view runs advanced 200 or 201 World ticks after a
25-second warmup at 854×480. Two of three pairs improved. Median FPS
went from 55.92 to 54.15, and median frame p99 rose from 27.88 to
32.25 ms. In the slower candidate pair, aggregate host CPU usage reached
99.99%. Section rebuild rates varied across runs. The first measurement
cohort was rejected because a test formatting edit changed a source hash
during the final capture.

## Complete frames with authored assets

The native benchmark runs gameplay ticks, draws the World and HUD, and
swaps buffers using a generated save and procedural textures. Across
eight alternating Windows pairs, median FPS rose from 114.8 to 129.0
and frame p95 fell from 17.16 to 15.96 ms. Frame p99 fell across all
eight pairs and rose slightly in the four-pair repeat cohort.
[Fixture and frame measurements](https://github.com/frankischilling/minecraft-c/blob/97cf38a93a76fedffcf314acef1602db91921573/docs/performance/client-frame-baseline.md#complete-frames-with-authored-assets)

## Section compiles at Far distance

On the authored Far-distance save, section compiles accounted for
8.69–8.80 ms of the median frame in three profiles. The renderer now
uses the Block description already read for pass selection. Across
eight paired runs, median FPS rose from 67.93 to 69.21. Frame p99
fell from 17.56 to 17.10 ms, and the median longest frame rose
from 19.48 to 21.09 ms. Fixed section checks matched vertex counts
and batch hashes.
[Far benchmark and section controls](https://github.com/frankischilling/minecraft-c/blob/aa15f3906b6f300fe3f26dedce9868c25a7de434/docs/performance/client-frame-baseline.md#complete-frames-at-far-distance)

## Far frame peaks and renderer call frames

The Block renderer inlines its program counter and call-frame updates.
On the mixed solid-and-Ice section, median compile time fell from 8.47
to 8.18 ms with matching vertex batches. Across eight paired Far runs,
median FPS rose from 68.67 to 69.44 and the median longest frame fell
from 20.11 to 19.50 ms. The repeat cohort's p99 rose to 17.53 ms.
[Section and frame comparison](https://github.com/frankischilling/minecraft-c/blob/3a9f04bbbed951b8e1e5449f3ba8624260bd41f4/docs/performance/client-frame-baseline.md#renderer-source-frame-updates)

A separate 24.67 ms frame included an 8.92 ms tick batch and a 14.40 ms
World draw. Random block work and spawning took 4.14 and 3.17 ms of that
tick. Previous-frame draw retirement stayed below 0.070 ms in the
four-pair profiles.
[Longest-frame measurements](https://github.com/frankischilling/minecraft-c/blob/3a9f04bbbed951b8e1e5449f3ba8624260bd41f4/docs/performance/client-frame-baseline.md#longest-frames-while-sections-compile)

## Spawn candidate lookup trial

Reusing the random Chunk tick's index reduced median resident spawning from
0.785 to 0.753 ms. Across eight Far pairs, median FPS went from 68.18 to
67.94 and frame p99 rose from 17.12 to 17.43 ms. Four pairs with the same
baseline binary also showed variation in the longest frames. The native tests
now cover overlapping Player areas, distant candidates, and collisions in the
packed coordinate hash.
[Spawning and Far measurements](https://github.com/frankischilling/minecraft-c/blob/b1f14255ca07dd27645553dc416c503007f07400/docs/performance/client-frame-baseline.md#spawn-candidate-indexing-trial)

## Far frames after the section queue drains

The longest frame in four Far profiles took 22.16 ms, including 14.78 ms
of section compilation. In two longer runs, the last compile started about
21 seconds into timing. Median frame time then settled near 2.12 ms, and
the slowest 1% of settled frames all ran a World tick.

The frame benchmark accepts `--warmup-seconds 25` for a later capture in
this scene. It checks the actual warmup duration and then measures ten
seconds of ordinary gameplay with the fixed camera.
[Far phase measurements and benchmark command](https://github.com/frankischilling/minecraft-c/blob/a8dfa3c6f88008c1d85da90e527ce8f7c151352c/docs/performance/client-frame-baseline.md#far-draw-display-swap-and-pacing)

## Random block tick cost at Far distance

Random block samples read the live tick flag directly when the Block
registry is ready and idle. Registry initialization and failed reads use
the checked path. Median random tick time fell from 2.20 to 1.61 ms for
authored air and from 2.34 to 1.59 ms for stone. Fifteen World controls
matched the native transcripts and all 75 observation hashes.

On the settled Far scene, four pairs went from 407.88 to 415.59 FPS at
the median and from 7.94 to 6.78 ms at frame p99. Three production pairs
also lowered p99. Median frame time rose slightly in both cohorts.
[Far frame and tick measurements](https://github.com/frankischilling/minecraft-c/blob/585897da6aa6aad873556fd15fbb6426753abe19/docs/performance/client-frame-baseline.md#random-block-ticks-after-far-settles)

## Solid-support checks during mob spawning

The spawning caller reads the Block array captured before acquisition and
receives a diagnostic record on failure. Resident spawning took 0.800 ms
before and 0.767 ms after at the median. A native callback test covered
replacement of the live Block array during acquisition.

In two normal Release pairs, settled Far FPS rose from 385.87 to 391.73,
and frame p99 fell from 7.59 to 7.24 ms. The initial four frame pairs gave
mixed results. Three pairs with both paths in the same executable lowered
p99 in every pair.
[Spawning profile and frame measurements](https://github.com/frankischilling/minecraft-c/blob/e4fc8b884f54e1bff270fef5a2e25d99c1840bd6/docs/performance/client-frame-baseline.md#mob-spawning-position-reads)

## Single-point Biome lookups

A one-point octave fill samples directly and still clears the whole reused
climate buffer. With 256-element buffers, 867 chunk Biome lookups took
0.411 ms before and 0.372 ms after at the median. The climate values and
Biome kinds matched in every fixed workload.

Four settled Far pairs reduced median frame p99 from 7.65 to 7.24 ms.
Two repeats with normal CMake libraries reduced it from 7.62 to 7.52 ms.
FPS was nearly level in the first cohort and slightly lower in the repeats.
[Biome and Far frame measurements](https://github.com/frankischilling/minecraft-c/blob/9530fac58d5a316df1661426f1d7bca90110eb2a/docs/performance/client-frame-baseline.md#single-point-biome-sampling)

## Saved light during propagation

Once Chunk acquisition returns, the saved-light query checks the Store
and reads the Chunk during the callback-free portion of the call.
The authored 31,936-cell drain fell from 18.36 to 16.38 ms at the median
and from 22.18 to 17.66 ms at p95. The light planes, acquisition counts
and failure receipts matched. [Drain and scalar measurements](https://github.com/frankischilling/minecraft-c/blob/198e7a0fe89216761feb8bf4478e2ca09981350d/docs/performance/world-queries.md#saved-light-reads-after-acquisition)

Interior Block-light drains reuse the center Chunk's packed light plane.
The six-neighbor reduction reads the four horizontal samples with a shared
shift. The fixed 3,992-voxel drain fell from 0.524 to 0.395 ms in Windows
MSVC Release and from 0.476 to 0.339 ms in WSL GCC Release. The
corresponding Sky-light medians were 0.373 to 0.374 ms and 0.311 to
0.317 ms. The authored replay matched the light planes, queue, Random
state, GET counts, and failure diagnostics.
[Workload and paired measurements](https://github.com/frankischilling/minecraft-c/blob/cd69aa02a7f8fba2ba099f0c59fb896f2f8ad75e/docs/performance/far-terrain-frames.md#packed-neighbor-reads-during-block-light-drains)

## Loaded-area checks

The area scan validates a stable ChunkProvider index once and reads Chunk
membership in the original order. In the fixed 25-Chunk hit workload, the
median paired time fell 62.5% on Windows MSVC and 55.3% on WSL GCC. The
scalar provider checks kept their original lookup. Tests matched membership,
provider state and failure diagnostics.
[Paired timings and benchmark instructions](https://github.com/frankischilling/minecraft-c/blob/99bd0b2d68627afb2bb1ae54ae4319915a163dde/docs/performance/world-queries.md#loaded-area-checks)

## Nearby entities during collision queries

Collision queries validate the gathered list's backing arrays once.
Each candidate is checked when its occurrence is read. In eight
Windows Release pairs, median time with 64 overlapping occurrences
fell from 8.60 to 6.65 µs. The eight-occurrence case fell from 5.13
to 4.80 µs. [Collision measurements](https://github.com/frankischilling/minecraft-c/blob/2a24005aef9ffbe1ddb0f6bded69de27fdeb5afe/docs/performance/mob-tick-diagnostics.md#nearby-list-reads-during-collision-queries)

## Air scans during section rebuilds

The renderer looks up the block array once per chunk along an X run.
It stops at the first non-air block or unreadable cell. On an authored
15×16×15 section, the Windows Release median fell from 24.0 to 11.1 µs
when empty and from 253.7 to 239.4 µs with 64 blocks. The filled fixture
took 2.443 ms, down from 2.467 ms. The first vertex batch matched in both
populated fixtures. [Section compilation measurements](https://github.com/frankischilling/minecraft-c/blob/90acf9be0ae7c6f5bbf0ed74d53e229c5582f4a0/docs/client/world-renderer.md#dirty-chunk-compilation-at-far-distance)

## Texture and light state during replay

Each replay samples the active texture unit and the first binding it
needs. A nested Display call restores native queries for later draws.
On the stationary textured terrain fixture, median time fell from
0.568 to 0.517 ms and p99 fell from 1.049 to 0.896 ms. The untextured
profile's p95 rose from 0.665 to 0.744 ms in that cohort and fell from
0.665 to 0.630 ms in the follow-up.
[Texture query measurements](https://github.com/frankischilling/minecraft-c/blob/ea715a003ac1b7c1bae647078230081076290734/docs/client/world-renderer.md#texture-queries-during-replay)

Later lit draws reuse 20 unchanged uniforms. Normal transforms and
material values still upload per draw. The authored 256-draw replay
took 3.615 ms at the median, down from 3.789 ms, with matching pixels.
[Lit replay measurements](https://github.com/frankischilling/minecraft-c/blob/6386aab2a209db6448b6ddd07784ba93ac4ab5a5/docs/client/world-renderer.md#repeated-light-settings)

## Camera movement and the dirty queue

Sorting uses a larger distance cache and hardware truncation for
in-range comparisons. Recentering reuses Z positions within a grid.
In the 1,024-frame terrain runs, horizontal movement fell from
1.354 to 1.234 ms at the median and from 2.149 to 1.956 ms at p99.
The smaller grid's p99 moved from 0.470 to 0.480 ms.

The dirty-queue scan reuses distances during classification.
The 4,096-entry authored case took 40.19 µs, down from 80.34 µs.
[Terrain and queue measurements](https://github.com/frankischilling/minecraft-c/blob/e6b8c42d2d7588554eebb82c7aac8fd5ee743cca/docs/client/world-renderer.md#camera-movement-and-the-dirty-queue)

## Shared tile lists during rebuilds

The renderer indexes shared tile occurrences in groups of 256 while
rebuilding a section. It checks ownership for every row before removing
any entries. A failed membership check keeps the failing row and the
rest of the list in order, even across a group boundary.

In 12 paired Windows Release runs, the median list update and retirement
took 3.52 µs at 64 authored rows, down from 6.23 µs, and 0.125 ms at
4,096 rows, down from 11.19 ms. Cases through eight rows varied by
less than 1%. [Renderer measurements](https://github.com/frankischilling/minecraft-c/blob/6c99c82c1c4512871111b8ce715ce66bb70bb5d4/docs/client/world-renderer.md#dirty-chunk-compilation-at-far-distance)

Reservation now finds reusable rows in one pass and keeps their order.
Adding 128 authored tiles to a 4,096-row list took 217 µs, down from
899 µs. Adding one tile to an empty list went from 3.50 to 3.56 µs.
[Reservation measurements](https://github.com/frankischilling/minecraft-c/blob/120587bbebac0520e9aa16fee81d56a8b6bc0d8e/docs/client/world-renderer.md#dirty-chunk-compilation-at-far-distance)

## Vertex cache age tracking

A touch marks a clean group for rescan when its current victim
changes age or a timestamp moves backward. The eviction control
checks a non-victim becoming oldest at timestamp wrap.

In the mixed CPU workload, victim selection every 16 touches
fell from 119.42 to 15.00 ns per step. Warm touches went from
2.55 to 2.66 ns per step. Victim order and final timestamps matched.
[Pressure measurements](https://github.com/frankischilling/minecraft-c/blob/955e0dfe306f9e1255ea020345e4b3af1795150c/docs/client/world-renderer.md#age-updates-under-eviction-pressure)

## Cache slot retirement

A successful vertex upload records its slot on the draw command.
Retirement checks the payload in that slot before clearing it.
The real device control checks publication on the first upload,
and the CPU controls cover a stale index and retry after failure.

The retire-and-rebuild CPU model took 24.48 ns per lookup, down from
26.53 ns. Collision churn took 31.63 ns, up from 30.75 ns. On the
authored RTX 3060 scenes, the largest rebuilt profile's p95 fell
from 3.38 to 3.13 ms. Frame medians moved by at most 1.4%.
[Paired results](https://github.com/frankischilling/minecraft-c/blob/a96215d19b5439bc3b36513e00f18f4486e14183/docs/client/world-renderer.md#cache-slot-publication-and-retirement)

## Display-list recording and cache lookup

Recording copies vertex bytes into their allocated storage after
initializing the command header. A recorded draw can remember a
confirmed cache slot inside the existing 56-byte command.

In the CPU benchmark, resident lookup took 13.20 ns, down from 18.87 ns.
Collision churn took 27.25 ns, up from 26.80 ns. On an authored RTX 3060
scene, warm median frame time fell from 0.549 to 0.541 ms. Rebuilt
profiles had lower p95 and little change in median frame time.
Framebuffer hashes and submission order matched in every pair.
[Paired measurements](https://github.com/frankischilling/minecraft-c/blob/e2a9059cf23c7d3a680615d115890ef815dbc4e2/docs/client/world-renderer.md#display-list-recording-and-cache-lookup)

## Texture-coordinate conversion

The Tessellator converts both UV coordinates together on its
in-bounds path. The median textured CPU write fell from 5.45 to
5.11 ns on WSL2 and from 5.10 to 4.71 ns on native Windows. Textured
frame medians moved by less than 0.4% and framebuffer hashes matched.
[CPU and frame measurements](https://github.com/frankischilling/minecraft-c/blob/343fe232ec7b267a7438dcd83b1969d12e4b7b2e/docs/client/world-renderer.md#texture-coordinate-conversion)

## Lit display-list uniforms

Later draws in the same lit replay skip 12 texture, alpha and fog
uniform uploads when the sampled texture clamps match. Each lit draw
still uploads its lighting state and normal matrix. A real OpenGL test
checks dispatch counts, distinct normal matrices and framebuffer output.

In the authored RTX 3060 replay with 900 lit draws per frame, median
frame time fell from 9.21 to 9.11 ms and from 19.65 to 19.37 ms across
two profiles. The 95th percentile rose in both profiles. Framebuffer
hashes and list order matched in every pair.
[Benchmark and device checks](https://github.com/frankischilling/minecraft-c/blob/3e6dfb073496aac4948afb863d2ea40b9e140442/docs/client/world-renderer.md#lit-display-list-uniforms)

## Sparse vertex cache groups

The eviction index reads occupied slots directly when a group is at
most half full. Denser groups keep sequential reads. Occupancy adds
576 bytes of CPU storage per cache.

In twelve paired WSL2 runs with stubbed GL, regular pressure fell from
37.10 to 18.63 ms and mixed pressure from 32.25 to 18.69 ms. A densely
filled workload and 4.2 million cache hits each changed by less than 1%.
Upload counts, deletion order and final cache hashes matched.
[Occupancy measurements and cache policy](https://github.com/frankischilling/minecraft-c/blob/527af4ed72ffd9af8e6f1e917b37886c63c7e249/docs/client/world-renderer.md#vertex-cache-evictions)

## Vertex buffer eviction index

The eviction index updates changed groups and their ancestors in a binary
tree. It adds 512 bytes of CPU storage and preserves eviction priority and
slot order. In twelve WSL2 pairs with stubbed GL, regular cache pressure
fell from 41.20 to 34.11 ms and mixed pressure from 39.61 to 33.66 ms.
Both builds issued the same uploads and ordered deletions and ended with
matching cache hashes. Seven focused tests passed per platform, including
real OpenGL replay on Windows and Clang ASan/UBSan on WSL2.
[Cache policy and pressure measurements](https://github.com/frankischilling/minecraft-c/blob/98ab13b83626dfaa0b8ebe50cc4d39ba30ee7b5f/docs/client/world-renderer.md#vertex-cache-evictions)

## One-quad vertex caching

The cache now holds unlit batches as small as one expanded quad. The
smallest entries use spare space and are reclaimed first when larger
entries need it. The payload budget is 64 MiB.

Ten paired Windows Release runs per authored profile on an RTX 3060
matched framebuffer, section order, and submitted work. Median frame
time fell from 3.637 to 0.522 ms with one and two quads per list, and from
1.966 to 0.539 ms with 16 and one. The already-cached 16/3 control moved
from 0.534 to 0.543 ms. The eviction and draw controls passed on Windows
and Clang ASan/UBSan on WSL2.
[Vertex cache policy and frame measurements](https://github.com/frankischilling/minecraft-c/blob/0cdd6857b5f159abdad6bdeffd4d8486f9130887/docs/client/world-renderer.md#vertex-cache-evictions)

## Unlit display-list replay

Unlit replay snapshots the current color and normal when there are no
pending material changes. On an RTX 3060, ten paired runs of the stationary
terrain benchmark moved from 0.574 to 0.541 ms per frame with 16/3 quads per
list, and from 0.567 to 0.534 ms with 3/3. The heavier profile's p95 moved
from 0.675 to 0.680 ms. Framebuffer and work hashes matched. Seventeen focused
graphics tests passed on Windows and on WSL2 with Clang ASan/UBSan and Mesa.
[Unlit replay measurements](https://github.com/frankischilling/minecraft-c/blob/8656b1493560c6258753a7f8683abcf0f5033524/docs/client/world-renderer.md#draw-material-snapshots)

## Terrain selection

Terrain submission inlines the per-section array, owner and diagnostic
checks. In eight paired Windows Release runs, the mixed 5,408-section
selection fell from 11.05 to 7.66 ns per section. The selected order,
counters and reached failure matched.

Six further Windows Release pairs on an RTX 3060 measured the authored
terrain benchmark through GPU completion. Median frame time fell from
0.642 to 0.571 ms at a stationary camera and from 1.046 to 0.922 ms while
alternating camera height. Both profiles matched the framebuffer, section
order and submitted work. Seven focused tests passed on each of Windows
and WSL2 with Clang ASan/UBSan on WSL2.
[Terrain selection measurements](https://github.com/frankischilling/minecraft-c/blob/2dbb8fcd31e56de8fe148498de4da15a558eff4f/docs/client/world-renderer.md#terrain-selection)

## Tessellator context cleanup

The tessellator releases a binding when its last resource user is gone.
Vertex calls with no binding or with a live user skip the release work.
A device test exercises both states and confirms that a source failure
keeps its diagnostic when cleanup releases the last binding.

Eight alternating Windows MSVC Release pairs on an Intel Core i9-10900F
processed authored batches of 256 quads with no Display binding. The
textured profile with color and normals fell from 74.8 to 56.0 ns per
input vertex. Packed vertex hashes and counts matched.

Eight further pairs rebuilt a 512-block section with a live scene lease.
The median fell from 0.939 to 0.872 ms with flat shading and from 1.979
to 1.909 ms with ambient occlusion. Display list counts and vertex bytes
matched. The scene kept its context across rebuilds and released it on
retirement. The benchmark measures rebuild CPU time on a hidden context.
Eight focused tests passed on Windows and nine passed on WSL2 with
Clang sanitizers.
[Tessellator context cleanup changes](https://github.com/frankischilling/minecraft-c/commit/1cb98ae37f4403ee0dc1d15c8b1aa2355ee25d77)

## Tessellator quad conversion

When both duplicate vertices fit in the buffer, the tessellator copies
their position words and any enabled texture or color words together.
Duplicate normal and padding words keep their existing contents. The
per-word path still reports the first failed access and retains the
writes that reached the buffer before it.

Eight alternating Windows MSVC Release pairs on an Intel Core i9-10900F
processed batches of 256 authored quads. Median CPU time per input
vertex fell from 79.2 to 74.2 ns for converted position-only quads and
from 86.1 to 75.5 ns for converted quads with texture, color and normal
state enabled. The no-conversion control stayed within 72–74 ns.

Eight further alternating pairs compiled a 512-block section into
display lists. Flat shading fell from 0.997 to 0.944 ms at the median.
Ambient occlusion fell from 2.088 to 1.987 ms. Display list counts and
vertex byte hashes matched. The timings cover CPU work through
compile-call retirement on a hidden context. Nine focused tests passed
on Windows and nine passed on WSL2 with Clang sanitizers.
[Quad conversion changes](https://github.com/frankischilling/minecraft-c/commit/949e953df0f03beaf826985e7b846f4802d178e9)

## Renderer setup in dense sections

Ready application namespaces read the current ambient-occlusion setting
under one mutex acquisition. The ordinary path handles class initialization
and reports retain failures. EntityRenderer prepares its active-use
diagnostic only when the caller supplies output storage.

Eight alternating Windows MSVC Release pairs on an Intel Core i9-10900F
measured 96 compiles per process after 24 warmup compiles. Display list
counts and vertex hashes matched for each authored 16×16×16 section.

| Section | Before median (ms) | After median (ms) |
| --- | ---: | ---: |
| 64 blocks, flat | 0.238 | 0.225 |
| 512 blocks, flat | 1.106 | 1.010 |
| 64 blocks, ambient occlusion | 0.455 | 0.442 |
| 512 blocks, ambient occlusion | 2.167 | 2.047 |

The isolated read of the published ambient-occlusion setting fell from
about 134 to 34 ns. EntityRenderer active use with no diagnostic output
fell from about 58 to 1.7 ns. The section timings include compile-call
retirement and cover rebuild work on a hidden context. Seven focused
tests passed on Windows and seven passed on WSL2 with Clang sanitizers.
[Renderer setup changes](https://github.com/frankischilling/minecraft-c/commit/8574dee518c31047191c6ca04397ada1dda83030)

## Air runs in section compilation

The compiler scans each run of air cells through one ChunkCache call.
Reads still follow Y, Z, X order. The scan stops at the first non-air
block or failed read. A control crosses a Chunk boundary and verifies
the failed coordinate, last successful Block ID, and child diagnostic.

Eight alternating Windows MSVC Release pairs on an Intel Core i9-10900F
compiled an authored 16×16×16 section. Each worker warmed up for 24
compiles and timed 96 more. The timings include retirement of each
compile call. Display list counts and vertex byte hashes matched.

| Non-air blocks | Before p50 / p95 (µs) | After p50 / p95 (µs) |
| ---: | ---: | ---: |
| 0 | 49.7 / 51.4 | 26.5 / 27.6 |
| 16 | 106.5 / 111.3 | 83.3 / 84.5 |
| 64 | 262.0 / 270.8 | 239.2 / 244.0 |
| 512 | 1102.7 / 1191.8 | 1080.8 / 1152.9 |

The benchmark measures section compilation into display lists on a
hidden context. It excludes frame submission and rendering. Nine
focused tests passed on Windows and nine passed on WSL2 with Clang
sanitizers. Failed terrain and lighting tests now retain full receipts
and native captures in the CI failure artifact.
[Section scan and failure capture changes](https://github.com/frankischilling/minecraft-c/commit/a40c28b1bc31d989cde5aadb8403ecdd8b8b2d7f)

## Brightness during section rebuilds

Brightness queries acquire the Dimension hold and capture the current
light table in one call. Packed light reads record a child diagnostic
when a read fails. Signed-limit tests cover wrapped subtraction and the
first large result that a 16-entry brightness table rejects.

Eight alternating MSVC Release pairs on an Intel Core i9-10900F ran
56 samples per build. Each sample read 65,536 points across nine authored,
leased Chunks. Outputs, ownership receipts, and skylight side effects
matched.

| Query | Before median (ns) | After median (ns) |
| --- | ---: | ---: |
| Brightness | 59.45 | 53.04 |
| Minimum brightness | 59.70 | 53.17 |

The benchmark times the getter loop. Six focused tests passed on Windows
and six passed on WSL2 with Clang sanitizers.
[Brightness query changes](https://github.com/frankischilling/minecraft-c/commit/7d2ded15416c1ccd1ed552abc7db0ed86bb23b2f)

## Unload queue validation and render material queries

Pending queues above 16 keys now check for duplicates in batches of
512 using a 2 KiB stack table. The validator checks duplicates across
batches and confirms each ordered key still belongs to its history.

Eight alternating Clang 18 `-O3` pairs on WSL2 compared the native
maintenance function with generated chunks and no disk I/O. Each pass
unloaded up to 100 chunks. Callback counts, unload order hashes and
remaining queue and cache counts matched. The median for validating a
512-key ordered queue alone fell from 41.44 to 3.23 microseconds.

| Pending keys at start | Before median (ms) | After median (ms) |
| --- | ---: | ---: |
| 64 | 0.470 | 0.271 |
| 256 | 9.810 | 1.689 |
| 512 | 40.615 | 4.626 |

Section compilation now reads non-air materials directly when the Block
registry is ready and idle. In six alternating Windows MSVC Release
pairs on an Intel Core i9-10900F, the median fell from 39.19 to 17.96 ns
per call. Each build ran 42 samples of 65,536 queries on nine leased
chunks. Query results and ownership receipts matched. The benchmark
timed the getter loop.

Ten focused tests passed on Windows and ten passed on WSL2 with Clang
sanitizers. They cover unload order, large pending queues, World ticks,
material failure cases and section compilation.
[Unload queue validation and material query changes](https://github.com/frankischilling/minecraft-c/commit/87dfd22cb075f2f48c0a68b7b2cef8c4d0bea871)

## Terrain draw cache collisions

Each hash set now holds four vertex batches. A cache miss reuses the
least recently used eligible slot in that set. A smaller draw can use a
different slot when a live larger draw has the same hash. The cache
uses 4,096 slots and has a 64 MiB storage budget.

Eight runs per configuration compared one, two and four entries per
set in rotating order. The Windows MSVC Release benchmark ran on an
Intel Core i9-10900F and a GeForce RTX 3060 with NVIDIA driver 581.42.
Each run warmed up for 40 frames and timed 160 frames through GPU
completion. Framebuffer, section-order and submitted-work hashes
matched for every configuration. The scene uses generated geometry.

| 33×33×8 grid | One slot p50 / p95 (ms) | Two slots p50 / p95 (ms) | Four slots p50 / p95 (ms) |
| --- | ---: | ---: | ---: |
| Fixed, 98 sections, 3 quads per draw | 0.368 / 0.438 | 0.335 / 0.410 | 0.335 / 0.416 |
| Fixed, 98 sections, 16 quads per draw | 0.395 / 0.501 | 0.343 / 0.425 | 0.344 / 0.428 |
| Fixed, 450 sections, 3 quads per draw | 1.179 / 1.440 | 0.802 / 0.954 | 0.647 / 0.761 |
| Fixed, 450 sections, 16 then 3 quads per draw | 1.158 / 1.329 | 0.762 / 0.879 | 0.649 / 0.762 |
| Moving, 450 sections, 16 then 3 quads per draw | 1.504 / 1.708 | 1.138 / 1.381 | 1.022 / 1.170 |

Build `mc_benchmark_terrain_frames` with `MC_BUILD_BENCHMARKS=ON`.
`mc_benchmark_terrain_frames 33 0 7 16 3` runs the 450-section fixed
mixed workload. Change the second argument to `1` for the moving case.

## Idle chunk maintenance

Chunk maintenance stops looking for unload work after the pending set
reports empty. An idle call reads the queue once instead of 100 times.
Loader and provider maintenance still run afterward, in order. A call
that finds work can still unload up to 100 chunks.

Ten alternating Clang 18 `-O3` pairs on WSL2 each ran one million
idle maintenance calls. The median fell from 494 to 31 nanoseconds per
call. Loader and provider callback counts, returned values, and final
cache state matched. The measurement covers the maintenance function.

Eleven focused Windows tests and twelve WSL2 Clang sanitizer tests
passed, including the World tick, unload ordering, cache collisions,
real OpenGL readback and terrain submission controls.
[Vertex cache and chunk maintenance changes](https://github.com/frankischilling/minecraft-c/commit/2fcf7c9d8ec5da18391a8692723af7f8d36108b3)

## Small recorded vertex batches

This earlier unlit vertex cache admitted recorded batches with at least
18 vertices. Smaller batches used spare storage within the 64 MiB budget.
A live batch with at least 96 vertices took priority on a hash collision.

Eight alternating MSVC Release pairs rendered each fixed-camera workload
on the Intel Core i9-10900F and GeForce RTX 3060. Each process warmed up
for 40 frames and measured 160 frames through OpenGL completion. The
450-section workloads expand the benchmark's visible radius from three
to seven. The mixed workload uses 96 vertices per draw in the first
pass and 18 in the second. Framebuffer, section-order, and work hashes
matched.

| Grid and visible workload | Before p50 (ms) | After p50 (ms) | Before p95 (ms) | After p95 (ms) |
| --- | ---: | ---: | ---: | ---: |
| 17×17×8, 98 sections with 18 vertices per draw | 1.053 | 0.226 | 1.439 | 0.300 |
| 33×33×8, 98 sections with 18 vertices per draw | 1.180 | 0.368 | 1.568 | 0.455 |
| 33×33×8, 450 sections with 18 vertices per draw | 4.607 | 1.186 | 5.506 | 1.447 |
| 33×33×8, 450 sections with mixed sizes | 2.836 | 1.158 | 3.439 | 1.448 |
| 33×33×8, 98 sections with 96 vertices per draw | 0.396 | 0.403 | 0.481 | 0.486 |

The timed workloads cover synthetic terrain rendering. In the 96-vertex
control, both policies admitted the geometry and the candidate median
was 0.007 ms higher.

Twelve focused tests passed on Windows and thirteen on WSL2 with Clang
sanitizers. The checks cover collisions with a live large slot, fallback
under byte pressure, real OpenGL readback, and a failed cache-hit bind.
[Small vertex batch code and cache controls](https://github.com/frankischilling/minecraft-c/commit/b675330241a8e74fcb94f7af9808467954e490ab)

## Display list replay state

Each replay uploads its projection and modelview on the first draw, then
refreshes only the matrix affected by a reached transform or pop. The
provoking-vertex convention is also set on the first draw of each replay.
Range lookup can reuse the containing range for consecutive names within
that replay. Name validation and command execution keep their original
order.

Eight paired Windows MSVC Release runs measured the fixed-camera terrain
fixture on a GeForce RTX 3060. Each frame still issued 196 draws and
produced matching framebuffer and section-order hashes. Matrix uploads
fell from 392 to 16 per frame. Provoking-vertex calls fell from 196 to 8.
Median submission time on the 33×33×8 grid fell from 0.389 to 0.380 ms.
GPU completion accounted for about 0.80 ms, and differences in total
frame time were small across runs.

A separate WSL2 GCC `-O2` benchmark used empty defined lists to isolate
range lookup. Eight paired samples compared the same 5,408 names per
replay. The differential harness matched the executed prefix and error
details in 60,000 synthetic cases.

| Names and registered ranges | Before (ns per name) | After (ns per name) |
| --- | ---: | ---: |
| All in the oldest of 8 ranges | 7.64 | 1.17 |
| All in the oldest of 128 ranges | 119.21 | 1.18 |
| Groups of eight across 128 ranges | 62.36 | 9.43 |
| Alternating oldest and newest | 61.42 | 62.82 |
| Round robin across 128 ranges | 71.64 | 74.58 |
| Single name in the newest range | 3.07 | 3.94 |

Eleven focused tests passed on Windows and WSL2 with Clang sanitizers.
The device fixture checks both matrix stacks, caller state changes
between replay calls, and the reached draw prefix for undefined,
retired, and negative names.
[Display list replay code and checks](https://github.com/frankischilling/minecraft-c/commit/a78a3d496daac50cef0592318a6d6c42111f0bbf)

## Synthetic terrain frame timing

The asset-free Windows benchmark renders both terrain passes in a hidden
384×384 OpenGL window, then waits for GPU completion with `glFinish`.
Each pass submits the same 98 visible sections. The moving-camera mode
alternates the vertical camera position by five blocks, triggering
recentering and sorting while section origins stay fixed. Simulation,
presentation, and framebuffer readback are outside the timer.

The comparison used an Intel Core i9-10900F with the render thread pinned
to one logical CPU and a GeForce RTX 3060 running OpenGL 3.3 on NVIDIA
driver 581.42. Five renderer translation units and their shared private
header came from each measured revision, `18cb498a` and `55008820`. Both
variants used the same fixture and remaining MSVC Release libraries.

Each cell reports the median across eight paired runs for that workload.
Each process discarded 40 warmup frames and timed 160 frames. Terminal
RGBA hashes, pixel coverage, final section order, queue counts, and
per-pass dirty-poll cursor hashes matched.

| Grid | Camera | Before p50 (ms) | After p50 (ms) | Before p95 (ms) | After p95 (ms) |
| --- | --- | ---: | ---: | ---: | ---: |
| 17×17×8 | Fixed | 1.072 | 1.049 | 1.449 | 1.445 |
| 17×17×8 | Moving | 1.210 | 1.148 | 1.590 | 1.535 |
| 33×33×8 | Fixed | 1.187 | 1.229 | 1.595 | 1.616 |
| 33×33×8 | Moving | 1.793 | 1.542 | 2.255 | 1.931 |

The moving-camera results improved at both grid sizes. Fixed-camera
results varied across workloads and between repeat cohorts.
[Benchmark build and usage](https://github.com/frankischilling/minecraft-c/blob/a0c9e8b251f99c4dd8840f86896c3a97f2545a6f/tests/benchmarks/client_frames.md#synthetic-terrain-frames)

## Camera recentering and section sorting

Recentering computes wrapped grid indices with unsigned arithmetic and
handles unchanged section positions inline. The distance sort reuses
squared distances within a single call in a 256-entry, 4 KiB cache. Each
hit verifies the section pointer, and each comparison still subtracts
and rounds the distances in the same way. Sorts under 64 entries use the
direct comparator.

Twelve paired Windows MSVC Release runs used synthetic grids on one
logical CPU of an Intel Core i9-10900F. In the recenter workload, section
positions stayed fixed. Bounds, diagnostics, and section state matched,
including the case with a missing final section.

| Recentering workload | Before (ns per section) | After (ns per section) |
| --- | ---: | ---: |
| 200 sections | 10.66 | 3.62 |
| 2,312 sections | 13.82 | 7.48 |
| 8,712 sections | 14.63 | 8.13 |
| 8,712 sections, missing final section | 14.53 | 7.94 |

The separate sorting benchmark timed resetting the input array and
sorting it. The final section order matched in every case.

| Sort workload | Before (µs) | After (µs) |
| --- | ---: | ---: |
| 200 sections in spatial order | 31.78 | 12.68 |
| 200 sections already sorted | 4.13 | 2.37 |
| 2,312 sections after a grid shift | 456.40 | 274.62 |
| 8,712 sections in spatial order | 2,021.28 | 1,096.96 |
| 8,712 sections after a grid shift | 1,916.55 | 1,178.39 |
| 8,712 sections already sorted | 190.26 | 108.54 |

Eight focused tests passed on Windows and WSL2 with Clang sanitizers,
including moving sections and retaining the completed prefix after a
device-path failure. The CPU fixture checks colliding cache entries,
stable ties, camera and section changes between sorts, and invalid
floating-point settings.
[Recentering and sort code and regression checks](https://github.com/frankischilling/minecraft-c/commit/55008820304b677c54549e846922c1f97d3d4a9d)

## Dirty section marking and polling

Terrain submission checks the renderer array length once before its ten
dirty polls. The ordinary cursor advances without division. Queue searches
check four entries per iteration and preserve the append order.

Twelve paired Windows MSVC Release runs timed ten polls over synthetic
queues on one logical CPU of an Intel Core i9-10900F. Cursor values, queue
counts, and appended entries matched.

| Starting queue and workload | Before (ns per ten polls) | After (ns per ten polls) |
| --- | ---: | ---: |
| Empty, clean sections | 85.53 | 56.16 |
| Empty, ten appends | 166.78 | 100.23 |
| 10 entries, all matched | 116.75 | 67.41 |
| 128 entries, matches at the end | 519.77 | 268.61 |
| 4,096 entries, matches at the start | 120.71 | 69.59 |
| 4,096 entries, matches at the end | 9,183.90 | 6,940.49 |
| 4,096 entries, ten appends | 9,335.41 | 6,882.50 |

Range marking uses unsigned 32-bit arithmetic for the wrapped section
index. In a separate GCC `-O2` microbenchmark under WSL2, marking an
already-dirty 17×8×17 grid dropped from 10.10 to 5.02 ns per visit. The
timed range made 8,712 visits per call without adding queue entries.
10,917 bounded differential cases matched the queue and failure results.

Six focused tests passed on Windows and WSL2 with Clang sanitizers. The
CPU fixture covers duplicate suppression, cursor overflow, wrapped range
order, and the queued prefix after a missing section. Windows exercised
all 35 terrain submission rows. WSL2 software OpenGL exercised 30 rows.
[Dirty section code and regression checks](https://github.com/frankischilling/minecraft-c/commit/b025aed4b70d8caa779d491594080e2394f4e2c5)

## Font character lookup

Drawing and measuring text search up to eight UTF-16 code units per
comparison. The search returns the first matching index, including when
the mapping repeats a code unit. It checks the final partial group
without reading past the mapping.

Twelve paired Windows MSVC Release runs measured text width with synthetic
mappings and an authored atlas on one logical CPU of an Intel Core
i9-10900F. Width checksums matched.

| Workload | Before (ns per code unit) | After (ns per code unit) |
| --- | ---: | ---: |
| ASCII hits, 8 mapped units | 3.32 | 2.98 |
| ASCII hits, 224 mapped units | 23.81 | 7.36 |
| Mixed hits and misses, 224 mapped units | 43.36 | 14.23 |
| All hits in the first slot, 224 mapped units | 1.33 | 1.74 |

Three focused font tests passed on Windows and WSL2 with Clang ASan and
UBSan, including the authored OpenGL fixture. The CPU regression test
covers empty mappings, short tails, duplicate entries and surrogate units.
[Font lookup code and regression checks](https://github.com/frankischilling/minecraft-c/commit/18cb498abfa09ed34520445c3e5434b50175665f)

## Texture color conversion

Texture upload reads the anaglyph flag once per image. Dynamic upload reads
the flag once per effect occurrence, before that occurrence updates. The
transfer buffer and subsequent graphics calls retain their existing order.

Twelve paired Windows MSVC Release runs on one logical CPU of an Intel
Core i9-10900F timed the pixel copy and color conversion for synthetic
images. Output bytes matched in every case.

| Pixels | Settings | Before (ns per pixel) | After (ns per pixel) |
| ---: | --- | ---: | ---: |
| 4 | Anaglyph off | 6.23 | 3.19 |
| 65,536 | Absent | 1.38 | 1.37 |
| 65,536 | Anaglyph off | 4.94 | 1.39 |
| 65,536 | Anaglyph on | 5.45 | 2.61 |
| 1,048,576 | Anaglyph off | 5.21 | 1.33 |
| 1,048,576 | Anaglyph on | 5.79 | 2.82 |

Seven focused tests passed on Windows and WSL2 with Clang ASan and UBSan.
They cover settings, dynamic uploads, failure prefixes, and OpenGL texture
readback.
[Texture conversion code](https://github.com/frankischilling/minecraft-c/commit/a94176feef2f943370ee2ae4198aee38aafb4b51)

## Terrain batch selection

Terrain submission validates the selected list once per entry and compares
batch coordinates after checking the receivers. It still examines every
used batch in order. Batching and occlusion scheduling read coordinates
directly from the retained camera entity.

Twelve paired Windows MSVC Release runs used synthetic sections on one
logical CPU of an Intel Core i9-10900F. The submission timer covered
selection and batching up to a controlled stop at the first graphics
call. Selected section order and batch list IDs matched. The distance
timer used changing camera coordinates and verified matching result bits.

| Workload | Before (ns per section) | After (ns per section) |
| --- | ---: | ---: |
| One section, one batch | 344.12 | 321.44 |
| 128 sections, one batch | 47.55 | 41.65 |
| 128 sections, four batches | 73.49 | 51.25 |
| 1,024 sections, four batches | 69.67 | 47.66 |
| Occlusion distance calculation | 19.56 | 6.46 |

Seven focused checks passed on Windows and WSL2 with Clang ASan and UBSan.
Windows exercised all 35 terrain submission rows. Software OpenGL on WSL2
exercised 30 rows. The CPU fixture checks that distance uses updated camera
coordinates and reports a missing camera at the expected point.
[Terrain submission code and regression checks](https://github.com/frankischilling/minecraft-c/commit/2c46157590b8be5c9dc256c0b7fd40acf1c85960)

## Shared tile occurrence validation

Chunk compilation verifies ownership before compacting the shared tile entity
list. The validation now checks up to 256 list entries per ledger scan,
using the first active occurrence for each index. Lists with fewer than
eight entries still use individual lookups.

Twelve alternating Windows MSVC Release pairs timed the ownership check over
synthetic ledgers.

| Shared entries | Before (µs per validation) | After (µs per validation) |
| ---: | ---: | ---: |
| 1 | 0.00196 | 0.00371 |
| 128 | 11.31 | 0.207 |
| 1,024 | 720.29 | 4.12 |

Four focused tests passed on Windows and WSL2 with Clang ASan and UBSan.
The regression fixture covers duplicate occurrences in both ledger orders
and a missing entry in the second scan.
[Shared tile validation and regression checks](https://github.com/frankischilling/minecraft-c/commit/d790b7ab3e5921404f363b273ecb922217c37f14)

## Live texture slot lookup

The renderer keeps a 32-byte cache of recently resolved texture slots. It
checks the current slot ID on every hit and clears the cache when retirement
moves slot indices. Draws still query the GL binding and read the current
sampler values.

Twelve paired Windows MSVC Release runs timed binding and sampler lookups
with stub GL callbacks. The sampler checksums matched.

| Workload | Registered textures | Before (ns per lookup) | After (ns per lookup) |
| --- | ---: | ---: | ---: |
| First slot | 4 | 7.53 | 7.72 |
| Repeated later slot | 32 | 17.34 | 7.98 |
| Eight alternating texture IDs | 128 | 49.32 | 9.15 |
| Untracked texture ID | 128 | 67.78 | 66.67 |

Eight focused checks passed on Windows and WSL2 with Clang ASan and UBSan,
including real OpenGL draw checks. The cache fixture covers colliding IDs,
texture ID zero, slot compaction, and sampler changes after a cache hit.
[Texture slot lookup and regression checks](https://github.com/frankischilling/minecraft-c/commit/34e5c64523914313516eaf9844a2b3fafc108c11)

## Nearby entity slice reads

Nearby and class-filtered queries validate each Chunk-owned slice once.
Appends use separate destination storage. The queries retain the order and
duplicates of an aliased slice, and a malformed later slice leaves earlier
matches in place.

Twelve alternating Windows MSVC Release pairs timed the nearby gather loop
with eight synthetic slices on one pinned logical CPU. The mixed workload
returned 48 of 768 candidates in every run. Result order, retained holds,
and final diagnostic positions matched. Timing covers the gather loop
without Chunk acquisition or whole-frame work.

| Workload | Before (ns per candidate) | After (ns per candidate) | Reduction |
| --- | ---: | ---: | ---: |
| 8 candidates, none matched | 10.79 | 5.93 | 45.0% |
| 768 candidates, none matched | 6.95 | 2.90 | 58.3% |
| 768 candidates, 48 matched | 8.86 | 4.54 | 48.7% |

Eighteen focused checks passed on Windows and under WSL2 Clang sanitizers.
The nearby fixture passed its new alias, malformed-extent, and terminal
index checks against the preceding and current Windows builds.
[Slice validation and regression checks](https://github.com/frankischilling/minecraft-c/commit/cd101e40e90aed1fc6a6582253c7741b5c4bf748)

## Draw attribute snapshots

The draw path snapshots current attributes, lighting, and the current
modelview matrix. Matrix stacks and native resource bookkeeping stay on the
Display. A draw publishes staged attributes after validation. The native
floating-point control verifies that staged attributes remain pending when
the texture query causes validation to fail.

Twelve alternating Windows MSVC Release pairs submitted 1,048,576
three-vertex batches per process after warming up. The harness pinned one
logical CPU and used stub GL callbacks to capture CPU-side output. Counts,
staging flags, and output hashes matched. The timings exclude driver and
GPU work.

| Batch workload | Before (ns per batch) | After (ns per batch) | Reduction | Output hash |
| --- | ---: | ---: | ---: | --- |
| Unlit replay | 160.33 | 132.84 | 17.1% | `13149c6085a0eeab` |
| Direct draw with staged attributes | 228.17 | 193.94 | 15.0% | `26f597c3e57894bb` |

Thirteen focused checks passed on Windows and under WSL2 Clang sanitizers
with Mesa 25.2.8. They include native GL submission, lighting and material
sequences, and framebuffer comparisons.
[Draw snapshot change](https://github.com/frankischilling/minecraft-c/commit/fd7affc562511bf2299df8c077eaac917cad8220)

## Collision diagnostic initialization

Collision and nearby-query initializers clear the bytes around nested
diagnostics. The child initializers still set their own defaults. The
collision test checks those fields after all 256 repeated-byte fill patterns.
It compares named fields because aggregate padding varies with the compiler.

Twelve alternating Windows MSVC Release pairs ran the production initializer
1,048,576 times per process on one pinned logical CPU after warming up.
These timings cover initialization without collision queries or movement.

| Record | Before (ns per call) | After (ns per call) | Reduction |
| --- | ---: | ---: | ---: |
| Collision | 213.28 | 147.66 | 30.8% |
| Nearby query | 168.28 | 144.45 | 14.2% |

Eleven focused checks passed on Windows and WSL2, including collision,
nearby-query execution, movement, and Mob diagnostics.
[Collision initialization change](https://github.com/frankischilling/minecraft-c/commit/e6a24c333b5ce254168a96ca88dbb2d60d9ccc3e)

## Dirty queue compaction

The selector validates the dirty queue before classification and again after
compilation. Compaction preserves the order of survivors and clears the
vacated tail in one pass. The queue records each removal. Clearing the dirty,
selected, or TileEntity list drops its old entries and records one change.

Twelve alternating Windows MSVC Release pairs timed 256 updates of 6,144
synthetic queue entries after 64 warm-up updates. Each process pinned one
logical CPU. Both builds matched remaining counts, queue order, and compile
order. The sparse case removed 96 already-clean entries and used the
compiler's early return. The timings cover queue work without mesh generation
or GPU draws.

| Workload | Before (ns per entry) | After (ns per entry) | Reduction |
| --- | ---: | ---: | ---: |
| All hidden, no removals | 8.42 | 5.98 | 29.0% |
| Sparse, 96 removals | 66.85 | 62.41 | 6.7% |

Nine focused checks passed on Windows MSVC Release and WSL2 Clang with
ASan, UBSan, and Mesa 25.2.8. The rebuild control checks that a completed
dirty-list clear survives a later TileEntity-list failure. Queue tests
check tail references and modification-counter wraparound.
[Dirty queue contract](https://github.com/frankischilling/minecraft-c/blob/63689857f48a1f8cc8f2277b162ce64ba4c91a80/docs/client/chunk-compilation.md#selection-and-source-effects)

## Terrain selection

Terrain submission classifies each section once per pass. The opaque pass
uses that decision for both statistics and selection. The first failing array
or pass check still reports the same diagnostic and preserves earlier counts
and selected sections.

Twelve alternating Windows MSVC Release pairs timed 256 batches of 6,144
synthetic sections per process after 64 warm-up batches. The tests pinned one
logical CPU and compared ordered section hashes, selected counts, and render
counters. All matched. The harness stops before batching or issuing GPU work.
Gameplay FPS remains unmeasured.

| Sections | Pass | Before (ns per section) | After (ns per section) | Reduction | Selected per batch |
| --- | --- | ---: | ---: | ---: | ---: |
| Empty | Opaque | 15.67 | 10.23 | 34.7% | 0 |
| Empty | Translucent | 6.66 | 6.37 | 4.4% | 0 |
| Mixed | Opaque | 31.24 | 17.40 | 44.3% | 1,882 |
| Mixed | Translucent | 18.44 | 13.80 | 25.2% | 1,900 |
| Populated | Opaque | 47.61 | 20.74 | 56.4% | 6,144 |
| Populated | Translucent | 29.96 | 16.68 | 44.3% | 6,144 |

Windows matched all 35 terrain device rows. The WSL2 sanitizer run matched
the 30 ordinary rows on Mesa 25.2.8. Its context lacked the extension for the
five remaining occlusion rows. The separate CPU occlusion and World-frame
checks passed on both hosts.
[Terrain submission and diagnostic contract](https://github.com/frankischilling/minecraft-c/blob/60f00d6ebea26695e6c813918661d0a1f23f9b77/docs/client/terrain-submission.md#subsets-and-tg-buffers)

## Tessellator vertex writes

The tessellator validates the destination span and floating-point environment
once for a complete vertex. The checked path preserves the first failing
access and any attribute words written before that failure. Native controls
cover a seven-word buffer, a short buffer, and rejected floating-point state.

Twelve alternating Windows MSVC Release pairs called the public vertex APIs
on one pinned logical CPU. Each timed run submitted 1,048,576 vertices in
2,048-vertex batches after warming up. Both workloads emitted 3,072 vertices
per batch. Vertex buffer hashes matched in every pair. These timings cover
CPU submission without GPU draws. Gameplay FPS remains unmeasured.

| Vertex attributes | Before (ns per vertex) | After (ns per vertex) | Reduction | Buffer hash |
| --- | ---: | ---: | ---: | --- |
| Position, UV, color, normal | 108.82 | 93.46 | 14.1% | `d797ee197e3ee325` |
| Position only | 89.94 | 85.21 | 5.3% | `a991a6c6a437a325` |

The pairs below are in run order. Within each pair, values show before and
after in nanoseconds per submitted vertex.

| Pair | All attributes | Position only |
| ---: | --- | --- |
| 1 | 107.7292 / 93.1886 | 88.1031 / 84.6679 |
| 2 | 111.9787 / 93.7008 | 90.2047 / 85.7198 |
| 3 | 108.3891 / 93.1807 | 89.8535 / 85.2996 |
| 4 | 109.0014 / 92.7405 | 89.0636 / 87.7904 |
| 5 | 111.2546 / 91.5698 | 92.1049 / 85.9017 |
| 6 | 108.0620 / 93.5353 | 89.4267 / 85.1303 |
| 7 | 109.8019 / 93.8875 | 90.0254 / 84.6648 |
| 8 | 109.1478 / 93.3924 | 91.6159 / 86.1202 |
| 9 | 107.9350 / 94.0662 | 90.5093 / 83.7524 |
| 10 | 108.6307 / 100.6920 | 89.8579 / 84.4010 |
| 11 | 109.3847 / 91.4949 | 89.4084 / 83.4998 |
| 12 | 108.0421 / 95.4498 | 90.4277 / 86.8402 |

Seven focused checks passed on Windows MSVC Release and seven passed on
WSL2 Clang with ASan and UBSan using Mesa 25.2.8. WSL2's system Mesa
26.0.8 failed the OpenGL floating-point test, whose executable links only
the Display and its dependencies.
[Tessellator change and regression checks](https://github.com/frankischilling/minecraft-c/commit/f679cd86a5e1d8b49d992493d3960b3634c3e723)

## Frustum diagnostics during rendering

Chunk and Entity drawing request frustum diagnostics only on failure.
Entity drawing also reads the bounds directly from the retained actor.
In 12 paired Windows CPU runs, the steady camera went from 66.06 to
43.64 ms, and the sweeping camera from 239.05 to 76.14 ms. WSL2 pairs
reduced the medians by 33.1% and 64.6%. Visibility checksums and traversal
counts matched on both hosts.

Four focused Windows tests passed. Frustum, culling, and RenderGlobal
access also passed under WSL2 sanitizers. The WSL2 World-frame test
reproduced the baseline color-material failure. The CPU measurements
cover Chunk culling only.
[Raw pairs and validation scope](https://github.com/frankischilling/minecraft-c/blob/a06abd38a04aaeb2fb41e0f62598360c01eb3ea9/docs/client/renderer-frames.md#frustum-diagnostics-during-rendering)

## Vertex cache eviction under pressure

The Display caches the oldest occupied vertex slot in each group of 64.
Across 12 paired WSL2 CPU runs, the eviction-heavy workload fell from
177.65 to 10.95 ms, and the mixed workload fell from 186.37 to 38.82 ms.
Eviction order and final cache checksums matched. The hit-only workload
cost about 0.39 ns more per hit.

Six Windows renderer CTests passed, including actual OpenGL draw and
readback. The separate eviction controls passed under GCC address and
undefined-behavior sanitizers on WSL2. Gameplay FPS remains unmeasured for
this change.
[Paired samples and test scope](https://github.com/frankischilling/minecraft-c/blob/fc7a5245d6b7956c0fd3fe1567956bccc8ad7a62/docs/client/world-renderer.md#vertex-cache-evictions)

## Integer-set CPU cost

Insertion checks for duplicates and finds the end of a list bucket in one
pass. Empty-set first and clear calls skip the bucket table. In 12 matched
Linux pairs, median CPU time fell 2.67% for dispersed operations, 1.63% for
collision trees, and 0.96% for sparse order copies. Every operation count and
checksum matched. These timings cover fixed set workloads. Gameplay FPS
remains unmeasured for this change.
[Paired timings and native checks](https://github.com/frankischilling/minecraft-c/blob/2124f34e4228dd0841f965df810ecb19f8699020/docs/performance/integer-sets.md#insertion-and-empty-tables)

## Lighting replay and diagnostic costs

Two DISPLAY2 runs started with skylight 6 at the same Tall Grass cell. A
queued update reached skylight 13 before the plant tick in one run and
after it in the other. The paused control confirmed that lighting drains
during frames with zero World ticks.
[Light-state evidence](https://github.com/frankischilling/minecraft-c/blob/3a3602020b39abe3c1f1eb28406b4ced37ebb95d/docs/world/light-propagation.md#light-state-during-the-retained-single-player-replay)

Fixed post-spring lighting fell from 12.93 to 12.57 ms. Two matched
retained-save pairs reduced sampled Gravel addition from 30.20 to
22.61 ms, with matching World ticks and live Chunk digests.
[Scheduling measurements](https://github.com/frankischilling/minecraft-c/blob/3a3602020b39abe3c1f1eb28406b4ced37ebb95d/docs/world/scheduling.md#world-insertion)

Repeated Chunk Store reads now check the last successful index slot against
its live key. The changed-light fixture used fewer thread cycles in all ten
pairs. Three fixed startup pairs also spent less time inside light drains
and matched every Chunk snapshot. Whole-probe wall time and live Far frame
tails varied.
[Measurements and test results](https://github.com/frankischilling/minecraft-c/blob/43ae834a26262967f69f06aeb3f72e5e6a7a29b0/docs/performance/far-terrain-frames.md#recent-chunk-store-lookups)

## Scheduled diagnostics in Falling Block and fluid hooks

Falling Block and fluid calls give the World scheduler their existing
diagnostic storage. In two matched DISPLAY2 pairs, median sampled Gravel
addition fell from 55.41 to 28.91 ms, and the longest matched random-block
tick fell from 163.15 to 151.96 ms. Each pair matched 160 World ticks and
all 42 or 44 live Chunk digests.
[Scheduling and measurements](https://github.com/frankischilling/minecraft-c/blob/ac1f036d3390fc91229af7e74053dc1aac2b9b56/docs/performance/provider-cache-scopes.md#falling-block-and-fluid-schedule-diagnostics)

## Chunk generation and ore placement

Terrain generation reads the live Registry slots directly when the Registry
is ready. Two DISPLAY2 pairs reduced total generation time from 209.58 to
132.35 ms across 42 Chunks with matching live Block, metadata, light and
height bytes. [Generation evidence](https://github.com/frankischilling/minecraft-c/blob/a51af0e059f45a60ec279060b712c1b2a856aab2/docs/world/chunk-provider-generation.md#generation-cost-on-the-retained-save)

Ore and clay reuse their placement diagnostic. In the paired combined
traces, the longest matched random-block tick fell from 191.02 to
161.43 ms. The first 38 World ticks matched across all four runs.
[Population evidence](https://github.com/frankischilling/minecraft-c/blob/a51af0e059f45a60ec279060b712c1b2a856aab2/docs/performance/provider-cache-scopes.md#ore-and-clay-setter-storage)

## Held vectors in fluid scans and sight rays

Fluid scans and sight rays release attached pooled vectors directly when
the caller already holds them. Two DISPLAY2 pairs on the retained save
raised median FPS from 12.74 to 21.59. The 165 common World ticks
matched Player motion, scheduling and 17,162 Entity dispatches.
[Measurements and ownership](https://github.com/frankischilling/minecraft-c/blob/f3c7883e92669b7661cec32c55213f1a639e5bb5/docs/world/material-movement.md#releasing-held-vectors)

## Watcher reads and retained-save profile

The Watcher Byte getter publishes requested diagnostics directly. Isolated
median read time on Windows fell from 1.581 to 0.947 µs with diagnostics.
[Benchmark and scope](https://github.com/frankischilling/minecraft-c/blob/7746b3d81ebd4c506bb9b2b5736d3c2f5ed3b812/docs/entity/movement.md#movement-diagnostic-cost)

An eight-second DISPLAY2 saved-world trace recorded 17,261 Entity dispatches
over 166 World ticks. Entity ticks took 41.34 ms of the 82.46 ms mean frame
time. A longer run stopped at the then-missing Bubble allocation after 406
ticks. Bubble and Splash now complete the Player's water-entry callback in an
authored pool. The original saved route still needs a graphical rerun.
[Retained-save trace](https://github.com/frankischilling/minecraft-c/blob/7746b3d81ebd4c506bb9b2b5736d3c2f5ed3b812/docs/client/renderer-frames.md#frame-cost-after-loading-the-moving-save)
[Water particle behavior and test scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/particles.md#bubble-and-splash)

An authored Far route now crosses a shallow pool while surrounding terrain
generates. A 25-second run completed 500 World ticks, entered water at
tick 172 and left it at tick 244. An extended attempt crossed the pool and
stopped at the unimplemented Spider attack after 563 World ticks. The
observer records the nested call and releases its forward input.
[Traversal measurements](https://github.com/frankischilling/minecraft-c/blob/1c8aedc4198a626e9a24f9dbd6b81522d4e5cff2/docs/client/renderer-frames.md#forward-water-crossing-with-live-terrain-generation)

## Arrow contact and collection

Nearby Arrow contact now reaches the Arrow's own pickup method. The native
App test completes collection through Inventory, sound and particle
notification. The fixed saved-world replay completed 165 World ticks on
DISPLAY2. [Behavior and coverage](https://github.com/frankischilling/minecraft-c/blob/ac67ce606bfef5e28b785061e6da81b084241e0a/docs/entity/player-action.md#arrow-contact-and-collection)

## Arrow publication and GPU vertex cache

A new Arrow can complete the RenderGlobal notification during World publication.
Windows and Linux controls check its World and Chunk list entries and the life
of its independent World binding. [Arrow publication](https://github.com/frankischilling/minecraft-c/blob/bc1e63e05839d986991205a9595f35a667e01721/docs/entity/skeleton-firing.md#arrow-publication-to-renderglobal)

A 64 MiB GPU vertex cache reduced late-route evictions from 108,095 to 359 in
one profiled pair. Median p99 in the two ordinary DISPLAY2 pairs fell from
47.59 to 44.27 ms. [Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/bc1e63e05839d986991205a9595f35a667e01721/docs/client/renderer-frames.md#gpu-vertex-cache-during-movement)

## Frustum culling and display-list capacity

Median profiled culling time fell from 0.866 to 0.824 ms in two moving
DISPLAY2 pairs. The native test compares 5,824 inputs with the previous
ordered corner walk. [Culling results](https://github.com/frankischilling/minecraft-c/blob/df880b3bb78ce1cc6efb800f7897593381575a20/docs/client/renderer-frames.md#frustum-corner-evaluation)

The expanded display-list budget let the 30-second route complete 600 World
ticks and save. Independent readback verified 36 Chunks generated during play.
Longer runs reached failures in the Player environment tick and Skeleton
Arrow publication. [Moving and save results](https://github.com/frankischilling/minecraft-c/blob/df880b3bb78ce1cc6efb800f7897593381575a20/docs/client/renderer-frames.md#display-list-capacity-during-movement)

## Registry reads and wrapped render neighbors

The renderer reuses its Registry success record during ambient occlusion.
Portal and Grass lookups wrap neighbor coordinates at Java integer limits.
Matched mesh compile time fell 1.6%, and moving p99 fell from 21.81 to
20.59 ms in the uninstrumented comparison. [Measurements and coverage](https://github.com/frankischilling/minecraft-c/blob/aea40ec0fae942513d9f868b662f860e4a0322e6/docs/performance/chunk-rendering.md#registry-reads-and-wrapped-render-neighbors)

## Ambient-occlusion setting reads

The renderer reads the live ambient-occlusion setting with the original lock
and owner checks. Fixed-work query time fell 14%. Across 1,076 matching meshes,
compile time fell 1.8%. Moving FPS fell slightly in the same-link comparison.
[Measurements and coverage](https://github.com/frankischilling/minecraft-c/blob/19b3c82bc463af826d0c08117d29d81e2b6465db/docs/performance/chunk-rendering.md#ambient-occlusion-setting-reads)

## Wrapped Block render coordinates

Lighting and face checks reuse wrapped Block coordinates inside each render.
The same 1,026 meshes compiled 4.8% faster on DISPLAY2. In the separate
uninstrumented runs, the dirty queue fell further while moving FPS went
from 67.12 to 65.98. [Measurements and replay coverage](https://github.com/frankischilling/minecraft-c/blob/a413910e101d9b75876f04488183a360c5d343ee/docs/performance/chunk-rendering.md#wrapped-block-render-coordinates)

## Bounds retirement during renderer moves

Moved chunk renderers release their old Bounds through a direct ownership
link. In the moving DISPLAY2 scene, median grid-shift frames fell from 30.66
to 19.86 ms. [Measurements and ownership checks](https://github.com/frankischilling/minecraft-c/blob/4017962f6e68d77c97b490e76436d370085cb577/docs/entity/bounds.md#bounds-retirement-during-renderer-moves)

## Loaded-area and dry-weather checks

Material scanning and burning share one loaded-area check. Ordinary material
scans and dry-weather checks do less diagnostic work. Heavy-cave
FPS measured 55.51 → 55.34 on DISPLAY2. [Measurements and controls](https://github.com/frankischilling/minecraft-c/blob/2ef7d2f80a96ae9d55a3e5e9a10f781407cc8a76/docs/world/material-movement.md#loaded-area-and-dry-weather-checks)

## Environment diagnostics

The active Entity tick reuses its diagnostic storage for liquid scans, stored
water, and relative movement. Heavy-cave median FPS changed from
52.35 to 54.96 on DISPLAY2. [Measurements and failure coverage](https://github.com/frankischilling/minecraft-c/blob/3052e08eddcc19daeedac357030fb94a7e67a025/docs/entity/environment.md#reusing-diagnostic-storage-in-the-active-tick)

## Movement diagnostics

Living travel reuses its private diagnostic frame for movement. Heavy-cave
movement time fell from 5.25–5.36 to 2.28 ms per World tick, and median FPS
rose from 44.27 to 52.98. [Measurements and failure coverage](https://github.com/frankischilling/minecraft-c/blob/6883dd735f0bd6ac5594553b38192f76530e3bc0/docs/entity/movement.md#movement-diagnostic-cost)

## Material scan diagnostics

Ordinary material scans reuse private diagnostics while keeping the original
Block reads and scan order. Heavy-cave lava-query time fell from 6.60
to 2.55 ms per World tick. [Measurements and failure coverage](https://github.com/frankischilling/minecraft-c/blob/87d1331e6bc2dcc4c0530b5cdd2684a0ff14e181/docs/world/material-movement.md#scan-diagnostics-and-tick-cost)

## List replay and stored-water queries

Display reuses unchanged GPU state within one list invocation. Stored-water
queries build the requested diagnostic once. The combined Windows builds
measured 32.73 → 35.38 median FPS in the heavy cave and 59.15 → 59.41 in the lighter cave.
[Frame measurements](https://github.com/frankischilling/minecraft-c/blob/0fa8a0d9485f5a5ab68441a61e76e11c9050cd81/docs/client/world-renderer.md#display-list-draw-cost) · [World tick measurements](https://github.com/frankischilling/minecraft-c/blob/0fa8a0d9485f5a5ab68441a61e76e11c9050cd81/docs/entity/environment.md#stored-water-queries-during-a-world-tick)

## Recorded vertex cache

Display retains converted vertices for eligible unlit recorded draws in a
32 MiB buffer cache. Paired DISPLAY2 Far runs measured median FPS of
26.78 → 32.48 in the heavy cave and 57.49 → 55.26 in the lighter cave.
[Measurements and coverage](https://github.com/frankischilling/minecraft-c/blob/d2d0483fe4edf86f52fb648c6bfdb66ed1c2f7f0/docs/client/world-renderer.md#display-list-draw-cost)

## Display-list draw cost

The native Display now converts packed colors four channels at a time and
skips lighting payloads that the shader never reads during unlit draws.
On DISPLAY2, median Far FPS rose from 26.73 to 27.57 in the heavy cave and
54.27 to 56.06 in the lighter cave, with matching actor and World work over
shared ticks. [Measurements](https://github.com/frankischilling/minecraft-c/blob/283b4dc5d33c6ca2b09993bc87576793a4b7e689/docs/client/world-renderer.md#display-list-draw-cost)

## Dirty Chunk compilation

Mesh compilation accounted for about 6.8 ms of dirty updates on heavy Far
frames with zero World ticks. The ChunkCache now reads from the captured
Block array and attaches a Registry diagnostic only when its light child
fails. Of 411 mesh groups matched by position and query counts, 373 compiled
faster. Whole-frame results varied by scene. [Measurements](https://github.com/frankischilling/minecraft-c/blob/f5c100d3983b97b2f8dbcbc5032d6938ae700a13/docs/client/world-renderer.md#dirty-chunk-compilation-at-far-distance)

## Living action diagnostic cost

Living action and travel reuse their initialized diagnostics. In the pinned
64-Zombie workload, median World entity tick time fell from 23.48 to 20.85 ms.
On DISPLAY2 the heavy Far cave rose from 24.28 to 26.91 median FPS, with
16,342 matching dispatches over the shared timed ticks. [Measurements](https://github.com/frankischilling/minecraft-c/blob/139f17b340dec9704cfd87c0398620acf9e4b070/docs/performance/mob-tick-diagnostics.md#living-action-diagnostics-after-bounds-indexing)

## Bounds ownership in collision and clipping

An address index tracks live Bounds owners, including detached held Bounds.
In the heavy Far cave, median collision-query time fell from 77.12 to
0.41 ms per World tick, and the separate whole-frame runs went from 2.78 to
22.60 median FPS. The lighter cave went from 11.64 to 57.34 median FPS.
Actor and observed World state matched over shared timed ticks.
[Measurements](https://github.com/frankischilling/minecraft-c/blob/7b1c021b0c5880217ea2b9667c4229bc780f2b2a/docs/performance/mob-tick-diagnostics.md#bounds-ownership-during-collision-and-clipping)

## Collision scan diagnostics

The collision scan reuses its private diagnostic across Block reads and
contributions. In the matched 64-Zombie workload, the median World entity
tick fell from 24.51 to 24.08 ms, with all 14 pairs faster. The heavy and
lighter live cave runs gave mixed frame results. [Measurements](https://github.com/frankischilling/minecraft-c/blob/0597b7a335a5000988e42d384924cca33f283687/docs/performance/mob-tick-diagnostics.md#reusing-collision-scan-diagnostics)

## Far render distance Chunk capacity

The graphical client's Provider and SaveHandler now allow 1,024 loaded or
reserved Chunks. In a stationary Far scene on DISPLAY2, three older runs
stopped at 512 entries. All four patched runs completed 200 timed World
ticks and held 517–518 entries. [Far measurements](https://github.com/frankischilling/minecraft-c/blob/3a0c5af02114e647e77c9597679e828f275266a7/docs/client/world-renderer.md#loaded-chunks-at-far-distance)

## Collision reads during Mob travel

The collision-box scan reuses its private diagnostic frame for Block reads.
Median World entity tick time fell from 3.399 to 3.213 ms with eight fixed
Zombies and from 26.232 to 24.567 ms with 64. The Far dusk scene had large
differences in naturally spawned Mob work, and its measured median FPS fell
from 25.58 to 17.86 in six runs. [Measurements](https://github.com/frankischilling/minecraft-c/blob/3aa26718bbc53e30d5f5bb893ba003124e36bc45/docs/performance/mob-tick-diagnostics.md#collision-reads-during-mob-travel)

## Sky-change dirty marking

The sky-change callback checks the fixed Chunk renderer owner directly.
In four Far dusk traces, the same sky change took 122.54–131.66 ms before
and 0.095–0.133 ms after. The native controls check dirty-list order and
the retained prefix at a foreign renderer. [Measurements](https://github.com/frankischilling/minecraft-c/blob/edd355cdca486df065fb363577bdcc557c674908/docs/performance/chunk-rendering.md#sky-change-dirty-marking)

## Chunk renderer ownership and Block lookup

Culling and dirty-list reads use the Chunk renderer's fixed native owner.
In the authored Far scene at 854×480, median FPS rose from 1.36 to 29.47
across six DISPLAY2 runs. The fixed 5,408-renderer culling workload
fell from 114.15 to 0.0285 ms at the median. The same change reduces
ready Registry lookups during Chunk compilation. [Measurements](https://github.com/frankischilling/minecraft-c/blob/a12cdaf3b69e857f6465ca481023001e4b7ec5db/docs/performance/chunk-rendering.md#chunk-renderer-ownership-and-block-lookup)

## Missing World receiver after a height callback

A range callback can clear the Chunk's World binding during height repair.
The later light call now reports the missing receiver. The completed
Block, metadata and height writes survive, and that failed call leaves
skylight and the light queue intact. [Mutation order](https://github.com/frankischilling/minecraft-c/blob/cc8438fa7b92741fbd154f48ae9be4414a0164f1/docs/world/mutations.md#source-order)

## Quiet World setter and Chunk hook reads

The quiet World setter captures the Chunk's World binding directly.
Chunk hooks read adjacent Block table elements from a ready Registry.
Fixed ore placement fell from 27.88 to 27.21 ms at the client median,
with matching Chunk receipts. The link-order-matched DISPLAY2 repeat
had a lower median p99 and slightly lower FPS. [Measurements](https://github.com/frankischilling/minecraft-c/blob/204f3cfce5064a3b8952d0a827593bcb3edffe0b/docs/performance/provider-cache-scopes.md#quiet-world-setter-and-chunk-hook-reads)

## Named Block reads during population and lighting

Ore, clay and World light queries read the reached slot directly once
the Registry is ready. All eight fixed Grass pairs improved, from
1,001.20 to 901.16 ns per call at the median. The live ore gains were
smaller. In six DISPLAY2 runs, median FPS rose from 52.30 to 54.59 and
median p99 frame time fell from 52.18 to 41.23 ms. [Measurements](https://github.com/frankischilling/minecraft-c/blob/79fa3979421ddf53c94051998087e80bac60fc14/docs/performance/provider-cache-scopes.md#named-block-reads-during-population-and-lighting)

## Opacity reads during Chunk finishing

Chunk finishing captures Block opacity before reading the Block byte.
The sparse fixed Chunk median fell from 4.09 to 0.85 ms with matching
state checks. All 19 count-matched live finishes were faster. In the
six DISPLAY2 runs, median FPS rose from 53.46 to 54.18 and p99 frame
time fell from 51.75 to 46.36 ms. The longest frame increased.
[Measurements](https://github.com/frankischilling/minecraft-c/blob/1817359f21731f8da3804d5cc3e8e1ac1d381c79/docs/performance/provider-cache-scopes.md#opacity-reads-during-chunk-finishing)

## Chunk-cache diagnostics and setter field reads

Chunk-cache getters use smaller working diagnostics. All six fixed
queries were faster across eight paired runs, with matching checked
state. The largest count-matched Chunk compile group fell from 7.59
to 7.17 ms. [Renderer measurements](https://github.com/frankischilling/minecraft-c/blob/89e9f7ccaac73ab8ef961358dae5403d5631bf97/docs/performance/chunk-rendering.md#working-diagnostics-in-chunk-cache-getters)

Chunk setters read live fields at the original use points. Eight of nine
matched trees were faster, and the largest tree made 7,477 full Chunk
view reads, down from 17,467. The combined DISPLAY2 runs had lower
median FPS and lower median p99 frame time. [Setter measurements](https://github.com/frankischilling/minecraft-c/blob/89e9f7ccaac73ab8ef961358dae5403d5631bf97/docs/performance/provider-cache-scopes.md#live-field-reads-in-chunk-setters)

## Heightmap reads during Block updates

Block updates read the Chunk fields they need and scan the checked
heightmap when recomputing the minimum. The fixed client oak median fell
from 1.54 to 1.17 ms with matching placement receipts. All 14
count-matched DISPLAY2 trees were faster, including the 1,159-write
tree at 6.33 to 3.46 ms. With both tree changes, median FPS fell from
53.21 to 50.40 and median p99 frame time fell from 55.52 to 54.18 ms.
[Measurements](https://github.com/frankischilling/minecraft-c/blob/027266191db3ce694f514bb5d0556ea3af8b737d/docs/performance/provider-cache-scopes.md#heightmap-reads-during-block-updates)

## Tree placement diagnostics

Tree placements keep full quiet setter diagnostics for failed writes.
The fixed client oak fell from 1.77 to 1.53 ms with matching checked
state. All 11 count-matched trees in the DISPLAY2 traces were faster.
Median FPS fell in both uninstrumented groups. [Measurements](https://github.com/frankischilling/minecraft-c/blob/1344500a697662f5b1e9aa709dcde7cd4a20bef2/docs/performance/provider-cache-scopes.md#tree-placement-diagnostics)

## Registry reads in the Block renderer

The renderer checks the ready Registry and reads live Block statics.
All eight fixed-work pairs matched the checked output, and the largest
count-matched Chunk compile fell from 10.25 to 8.79 ms. The two DISPLAY2
frame comparisons moved in opposite directions. [Measurements](https://github.com/frankischilling/minecraft-c/blob/598cb2d0f43198fd890b6144fd2681e72caa965c/docs/performance/chunk-rendering.md#registry-reads-in-the-block-renderer)

## Live opacity and emission reads

Lighting and Chunk setters read live Block arrays when the Registry is
ready and idle. The fixed 499-region drain median fell from 2.57 to
2.46 ms, with matching checked state and failure reports. Median FPS
rose in both DISPLAY2 comparisons, and p99 frame time also rose.
[Measurements](https://github.com/frankischilling/minecraft-c/blob/78815f42a4970ff6a444c2000c364dd1d05b712e/docs/performance/world-queries.md#live-opacity-and-emission-reads)

## Acquisition diagnostics in saved-light queries

World queries reserve only the acquisition fields they can report.
The fixed 499-region drain fell from 4.50 to 3.97 ms at the median.
The largest count-matched DISPLAY2 drain fell from 21.61 to 18.74 ms.
[Measurements](https://github.com/frankischilling/minecraft-c/blob/b8eb38f5bd6367316d5355a05fb31c4237671cc9/docs/performance/world-queries.md#acquisition-diagnostics-in-saved-light-queries)

## Material diagnostics during fluid ticks

Ordinary fluid Material lookups fill the caller's diagnostic on failure.
The fixed source-owned spring fell from 90.19 to 55.41 ms at the median.
All 14 matched springs in DISPLAY2 traces ran faster. Whole-scene FPS
fell in the separate uninstrumented comparisons. [Measurements](https://github.com/frankischilling/minecraft-c/blob/a5ca8211c76013b20e3fc5943fd343db889c4bd6/docs/performance/provider-cache-scopes.md#material-diagnostics-during-fluid-ticks)

## Scalar Block acquisition diagnostics

Ordinary Block and metadata reads keep only the storage cause on their
stack. Callback and detailed paths still use the full acquisition record.
Indexed Block reads fell from 49.01 to 39.56 ns at the median. [Measurements](https://github.com/frankischilling/minecraft-c/blob/fad8e79695e68f6d9e72411ce16b94d4d1037cbb/docs/performance/world-queries.md#scalar-block-acquisition-diagnostics)

## Live Block fields in spring flow searches

The spring's flow search checks five live named Block fields in order.
In the pinned source-owned fixture, median spring time fell from 55.17 to
45.16 ms. Both DISPLAY2 sets showed higher median FPS. The first set had
higher p99, and the repeat had lower p99. [Measurements](https://github.com/frankischilling/minecraft-c/blob/520a788886357c190a5d793521cd811b7c0d62fd/docs/performance/provider-cache-scopes.md#live-block-fields-in-spring-flow-searches)

## Random tick coordinates and packed Chunk keys

Fixed random ticks took 5.23 to 4.78 ms on air and 4.86 to 4.42 ms on stone
at the median, with matching native state controls. The two DISPLAY2 groups
had mixed FPS and frame-time results. A Grass update spent 94.58 ms in two
population calls. In the candidate trace, the slowest accepted spring spent
50.80 ms in its immediate fluid tick. [Measurements](https://github.com/frankischilling/minecraft-c/blob/35911947ce8db896d06771003f15494759d80959/docs/performance/world-queries.md#random-tick-coordinates-and-packed-chunk-keys)

## Live Block reads during Chunk compilation

Brightness reads the four live named Block slots in order when the Registry
is ready. It keeps the same active-use path for other states. Fixed-work
minimum-brightness reads fell from 288 to 183 ns, and the largest count-matched
Chunk compile fell from 24.01 to 19.03 ms. Both DISPLAY2 groups had higher
median FPS and lower p99. The longest candidate frame took 328 ms.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/5cf01416574da846012fd75f622d4b753571aee3/docs/performance/chunk-rendering.md#live-block-fields-during-chunk-compilation)

## Saved light and Store leases

World queries use one Store lookup to resolve and lease a Chunk. Saved-light
reads also reuse their Chunk coordinates and packed cell index. The fixed
499-region drain fell from 9.30 to 8.28 ms at the median, with matching light,
queue and failure records. Instrumented DISPLAY2 runs measured less time per
saved-light read. Median FPS fell in the uninstrumented comparison.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/a975332af2b27689247ce1f374aa2fe4b0e3cb4c/docs/performance/world-queries.md#saved-light-and-store-leases)

## Generic resident Chunk lookups

A provider that exposes its live cache still validates every cache and pending
entry on GET. A resident hit now returns without setting up a callback frame.
At 64 resident Chunks, 65,536 lookups fell from 46 to 25 ms. The fixed client
spring fell from 227 to 102 ms, and the next lighting drain fell from 88 to
37 ms with matching light data and queue order. The ordinary DISPLAY2 scene
retained its owned index in two diagnostic runs and never took the shortcut.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/591a017949b151461f14d59bfd853107b2908abb/docs/performance/provider-cache-scopes.md#generic-resident-chunk-lookups)

## Registry lookups in spring route searches

Fluid predicates keep reading the live Block cells in order. Their Registry
lookups leave success diagnostics alone, and ready registries can capture the
Block array without repeating initialization admission. The fixed client
spring fell from 159 to 137 ms. Six of seven matched natural springs with at
least 500 material reads were faster. Whole-frame results varied across
the two DISPLAY2 groups.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/8dea258b109473ed5a87031d4f0cd7b4d1a4dc0b/docs/performance/provider-cache-scopes.md#registry-lookups-in-spring-route-searches)

## Height and light diagnostics in Chunk mutations

Chunk mutations now write diagnostics only on failure for neighboring height
reads and light submissions. Presence and Chunk lookup still run in order.
The fixed height workload fell from 805 to 727 ms and repeated light merges
fell from 973 to 948 ms, each across three million calls. Median FPS rose in
both DISPLAY2 groups, and p99 fell in the first and rose slightly in the repeat.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/a765b6ec15c1cdf69b8403b1c6fbc6bc866f774b/docs/performance/provider-cache-scopes.md#height-and-light-diagnostics-in-chunk-mutations)

## Light queue merges during ore placement

The World validates the light list before a newest-first scan of up to five
entries. Bounds merges preserve signed wraparound with fewer arithmetic
calls. The fixed bounds workload fell from 249 to 105 ms across 12 million
calls, and the fixed client ore phase fell from 87.4 to 84.5 ms across four
Chunks. Both DISPLAY2 groups had higher median FPS. The first had nearly
flat p99 frame time, and the repeat fell from 104 to 86 ms.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/e03ff8e3961a29db93b47554397598251b328fdc/docs/performance/provider-cache-scopes.md#light-queue-scans-during-ore-placement)

## Mutation diagnostics during ore placement

The shared mutation initializer copies a canonical record with all nested
sentinels. Across four populated Chunks, median client ore placement fell
from 126.33 to 103.41 ms with byte-identical native reports. Two DISPLAY2
groups had lower median p95 and p99 frame times. Median FPS was nearly flat
in the first group and rose in the repeat.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/a9e9a93b62e0820f3bd0f7bc652054acf8d984cf/docs/performance/provider-cache-scopes.md#mutation-diagnostic-initialization)

## Spring fluid reads

Fluid material queries allocate their diagnostic workspace before the read
and initialize it on failure. The fixed spring workload ran 53% faster.
Matched natural spring ticks with at least 500 material queries took less
time in all 13 cases.

In a separate resident diagnostic, a flat authored World kept 361 Chunks
loaded with zero generation, population or mesh compilation during the
capture. It averaged 295 FPS at 854×480 in that scene.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/6466c544740c39e34f1398346a0cdc3ac28c8fc6/docs/performance/provider-cache-scopes.md#spring-fluid-diagnostics).

## Ore placement and lighting diagnostics

Ordinary height and light submission use Chunk acquisition diagnostics on
failure. Ore and clay retain the quiet ID setter's work and read its
diagnostic only on failure. The changes reduced the fixed client ore phase
by 23% across four population calls.

The longest candidate frame still took about 161 ms. The longest spring
spans in the earlier trace contained no nested generation or population.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/4f592a6d1896fda079637ad370aedcf6991c2ec9/docs/performance/provider-cache-scopes.md#ore-placement-and-lighting-diagnostics).

## Population and random-tick stalls

Windows frame traces show that a sampled Block near the active Chunk boundary
can trigger neighboring Chunk population. Two population calls took about
201 ms in one 230 ms frame. Ore placement took about 21 ms per populated Chunk
at the median. Spring updates occasionally took much longer.

During population, the owned cache can check presence using an ordinal hint
if the current key still matches. Stale hints and misses use the live map.
The eight-entry cases retain linear lookup. [Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/6a6259419be4a009bdcf172a17cbfb83879371a4/docs/performance/provider-cache-scopes.md#chunk-presence-during-population).

## Sapling and Tall Grass wake neighbors

[Retained plant neighbors](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/plants.md#owned-sapling-and-tall-grass-neighbors-during-player-wake)
share the Flower survival body while keeping actual virtual drops. Saplings
preserve metadata; Tall Grass selects Seeds or removes itself without an Item.
The no-Item branch needs no Math owner. Publication and removal exceptions
preserve their committed prefixes through checked native cleanup.

Two unchanged-original VMs agree on eight prepared cases. Windows and sanitized
Linux each match 379 selected values. Fifteen direct native modes cover both
plant families, support and failure branches. Seven actual Arrow cases also
preserve completed effects and all three Random streams through native cleanup.
Growth, unrestricted plant
graphs, graphical sleeping-Player damage, original pixels/audio and measured
FPS retain separate scopes. See the [test record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#sapling-and-tall-grass-during-player-wake)
for full validation.

## Ladder support and removal

The client Ladder neighbor body reads its full metadata and checks only the
matching wall for orientations two through five. Every other metadata value
is unsupported. Support loss performs the inherited drop before the notifying
air setter; an ordinary false setter result is discarded as in the original.
Completed effects survive later failure.

Twenty fresh unchanged-original cached-World observations match each native
host for all metadata values and each missing matching wall. Both original
captures use Windows JDK17; native fixtures pass 434 checks each. Their remote-World flag excludes Item drops;
ordinary publication and failure ordering have separate native controls.
The [Ladder contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/ladder.md)
keeps those finite scopes separate from complete recursive mutation ownership.

## Arrow frame initialization measurement

A 24-process Windows comparison tested a private `malloc` plus partial-clear
strategy against the existing `calloc` frame allocation. All 36 semantic and
cleanup controls passed 7,092 checks before timing. The complete timing cohort
passed 874,368 checks, but the candidate was slower in three of four pairs for
both one and eight Arrows. Adoption was rejected; production keeps `calloc`.
The [full process table and method](https://github.com/frankischilling/minecraft-c/blob/df9538d0bc0d32126b1ccec1699b3a4bbe0ada0e/docs/performance/arrow-world-tick-baseline.md#rejected-frame-initialization-experiment)
retains all samples and empty-control variation. This establishes no isolated
allocation cost or application FPS improvement. Six useful early-failure cases
are now local Windows/Linux regressions. At that checkpoint victim damage was
still unentered; the later join has its separate combat qualification.

## Redstone Torch lifecycle

[Client Torches 75/76](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/redstone-torch.md) now run addition, removal, neighbor scheduling, directional power and burnout through the actual World services. The defining class owns one shared, reclaimable burnout List across Worlds. Windows and sanitized Linux match all 203 finite cases against two original repeats, including age100/101, wrapped time, callback failures and shared history.

Separate accounting reconciles four unpublished Item constructions while retaining their unobserved fields and constructor clock operands. The native ownership controls pass 1,946 checks per host. A fresh texture packet covers 160 calls in each of two original VMs and passes native scalar replay.

A Windows SDK run consumed one held Item76, observed its lit76 placement and future deadline, then its natural switch to off75. Normal Save and Quit and distinct-owner reselection preserved off75 metadata 4 and the remaining Inventory count. Independent NBT readback and 1,193 native checks passed with unchanged frozen inputs. The saved pressed Plate is a declared transient input. General circuits, server behavior, original pixels/audio and FPS retain separate scopes.

The separately built public fixture passes the same scene with 1,232 checks and unchanged inputs. Both native products and their independent save/readback receipts remain retained.

## Redstone Item331 placement

[Item331 use and support](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/redstone-use.md) now execute through actual Stack, Player, Registry and World owners. The 42-wrapper and 12-support replay preserves count-before-setter, ignored ordinary false results, callback prefixes, live-ID statistics and persistent queue/Set history. Windows and sanitized Linux pass the complete finite comparison.

A separate unpowered Windows SDK scene places Block55/metadata0, draws its actual floor geometry, saves and reloads the same Inventory and Block. Its placement compile has passive paired operands; the reload initial compile is unpaired and reported separately. Powered devices, arbitrary circuits, default equal-hash identity ordering and full original World-state acceptance remain unfinished.

## Redstone World renderer

[Redstone World rendering](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/redstone-world.md) completes the type 5 CPU geometry path. Five separate original cohorts cover every floor connection mask at three power levels, vertical routes, repeater directions, signed float boundaries and six null failures. Native Windows and sanitized Linux match all 100 calls and the original packed-key owner aliases. This scope does not qualify Item Redstone placement or adjacent device lifecycles.

## Ordinary Torch placement and support

[Torch 50](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/torch-placement.md)
now executes live wall/floor support, onAdded orientation, clicked-face
metadata, support-loss drops and its metadata-zero tick. The existing setter
keeps addition before the clicked-face override, with both notifications.
Retained support, query and mutation children preserve callback ownership.

Windows and sanitized Linux match all 193 original calls, including nine
NULL-World exceptions, and independently audit 34 drops per process. Final
Windows placement/removal scenes pass 3,242/5,724 checks through normal queued
lighting, drawing, Save and Quit and distinct-owner reselection. The saved
fixture now covers all 361 active random-tick Chunks and their probe halo;
earlier lighting and native focus failures remain recorded. Redstone Torch
lifecycle, general focus reliability, original pixels/audio and FPS remain
separate.

## Plant placement

[The retained placement path](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/plant-placement.md)
now runs the original flower-family predicate for eight registered Blocks.
It preserves the base target query, wrapped below-Y read and actual live
substrate dispatch, with three distinct retained query diagnostics.

Windows and sanitized Linux match all 864 original calls and pass ten focused
tests each. Separate Windows Sapling/Flower scenes pass 1,617/1,627 checks
through ordinary placement, drawing, Save and Quit and reselection, preserving
unrelated bytes and independently checking Region/Player NBT. These are finite
scenarios, with no new original-pixel or FPS result.

## Item appearance

[Sapling and Leaves Item drawing](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/appearance.md)
now completes its icon/color methods, including actual Foliage Colorizer
initialization. Windows and sanitized Linux match the complete registered
Item appearance transcript and return sixteen genuine native GUI calls each.
That GUI fixture creates no World. Ordinary Sapling placement now has the
separate save-cycle evidence above; other Block hooks retain their dependencies.

## BlockItem placement metadata

[The placement metadata rules](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/placement-metadata.md)
now return signed damage for Wool/Slab/Log/Sapling, damage OR 8 for Leaves,
and 7 for either Piston. The Stack damage read precedes even constant bodies.
Windows and sanitized Linux match all 4,040 original scalar calls. Five real
placement controls separately check complete returned values and stored
nibbles, hooks, sound and count effects. Other Block dependencies remain.

## EW metadata work

The [internal metadata accessor](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/chunk_cache_metadata.md)
keeps the same Source read, admission, outputs and leases. Success leaves caller
diagnostics untouched; failure supplies the complete canonical public record.
The public accessor keeps its full success record, and only CV's EW metadata
branch switches. The finite CPU result is separate from World/frame timing.

The new eight-attempt EW frame cohort is FAIL, with five admitted intervals and
three foreground/paused refusals. Their World-time/random/display counts are
0, 60 and 129 against 195, 192 and 194 coordinator returns. No aggregate or
passing-subset FPS gain or retry is claimed. The cause is not established.

Four captured Workbench shutdown profiles separately pass 7,446 checks in
29.83 CTest seconds with 1,979 inputs and 413 assets unchanged. The fixture's
bounded BUSY-only native join supplies no Source frame, input, clock, getter
or World progress. Controlled refusals and stopped-disk/window assertions
remain intact. All four joins take one call with zero BUSY returns; the
earlier startup-resource-cleanup BUSY failure remains retained with an
undistinguished child. A natural BUSY-to-OK transition is unobserved.

Current public suites pass 674/674 Linux Clang 18 Debug ASan/UBSan tests in
147.72 CTest seconds and 684/685 Windows tests in 247.42 seconds. Windows fails
only the Pig focus check, recording Source focus 0/paused 1/display-active 0;
the historical frustum failure remains separate. Each cohort preserves
4,767 source inputs, 638 products and 413 assets without drift or observer
errors. Both metadata CPU executables pass 6,342 controls each on both hosts,
with no new timing samples or frame-performance claim.

## Frame work evidence

Timed frame boundaries now include completed main ticks, World coordinator
returns/draws, live Info.Time, paused state and random/display counters.
Comparison admission requires coherent baselines and positive unpaused time
and random/display advancement. Individual zero-tick frames remain valid
parts of an interval; coordinator returns alone do not prove World work.
The [eight-profile cohort](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/client_frame_work_qualification_windows.json)
is FAIL: round 1 current ends paused with invalid native foreground. All
eight attempts remain visible, without aggregate or passing-subset gain estimates.
Natural work counts may differ, and original-game parity remains separate.

## Source Chunk saving and reload

The source World saves supported live Chunks through its actual loader and
shared region cache. Fresh semantic NBT passes through DataOutputStream and
zlib into the region's Chunk buffer. Explicit close commits the record; late
growth accounting then updates live Info. Metadata retains its earlier place
in the full-save sequence.

Concrete Source progress uses a private GAME-only owner/stage callback over
the same full lifecycle. It retains the actual LoadingScreen and nullable
argument behavior without exporting an unused mutable cache context. Public
and options callbacks, and actual raw borrows inside private callbacks, still
discard the owned index permanently. Six frozen native profiles pass 378
checks. The public projection separately passes Windows and the current Linux
sanitizer focused cohort; bounded Windows client save cycles also pass. Actual
seed777 World creation, initial save, leave and distinct-epoch reload separately
pass 2,616 checks with zero guard/monitor changes. Full broad qualification
remains pending. The [save contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/saving.md#source-progress-ownership)
records reentry, diagnostics and retained failure ownership.

Native controls save empty and Item/Chest Worlds twice, retire their owners,
flush the shared region cache and load the same files through newly constructed
source Worlds. Independent decoding checks Block arrays, typed records,
timestamps and metadata growth ordering. Failure controls retain unclosed
streams without an invented serializer finally. Four lower-region profiles
pass on both hosts and have separate finite original comparisons.

The client source factory now imports all eleven Overworld Mob kinds and saves
their actual Living and species fields. Each host passes 83 native snapshots
and 972 checks, plus 43 separate Wolf String ownership checks. The rebuilt
Windows and Linux fixtures each match 61 common original NBT cases. Constructor
entropy and the declared input-Z difference retain their explicit treatment;
the original caller is a prepared NULLWorld probe, not a whole World session.

Windows MSVC Debug and Linux Clang18 ASan/UBSan each pass 33 selected headless
CTests after building 34 targets, including the ordinary client. The source
World-save test now includes eight profiles. Its session-terminal regression
first reproduces the old rejection, then verifies passive admission of the
known inactive `fm.b42` input, external FIS/Handler BUSY refusals and native
cleanup. It does not invent a thrown exception or source finally-close.

Nonempty SavedData, exception printing, remaining Entity subtypes and natural
gameplay restart retain separate requirements. Earlier loaded-World focus
failures keep their own source and environment scope.

[Chunk saving](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/saving.md),
[region output](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/region-output.md)
and [test scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#source-chunk-output-and-world-reload)
record the evidence and limits.

## Player attacks

The ordinary Entity-target left click now reaches the inherited controller and
Player attack body. Empty-hand animal hurt/death, fresh held-Stack reads,
owned-Wolf alerts and damage-dealt/kill statistics use real owners.
Windows and Linux ASan/UBSan each pass 747 native checks and five selected
original rows; six packet tests pass. The original rows preserve independent
constructor/Math entropy. Eleven canonical Mob picking controls and Wool
inventory hooks/icons retain separate native/original scopes. A Windows SDK
Sheep encounter has an earlier 507-check pass in 10.37 seconds through actual picking,
fatal click, score/statistics, visible Wool, three World/HUD frames and checked
cleanup. Its 1,393 selected inputs and 413 resources remain unchanged, with
other Python helpers, toolchain and desktop outside the inventory. A read-only
negative-Y operand sample derives damage 2 without Player-field repairs. The
earlier damage-1 fixture failure remains recorded. This gives no original
graphics, pickup, save/reload or extended-combat qualification. The current
strengthened Windows SDK run passes 1,230 checks in 13.90 seconds through twenty
distinct GY particles, real removal at age 21 and source period-40 autosave.
Independent NBT/region/disk verification checks old time 39 before the next-time-40
store, 24 eligible Chunks and Player Score 14. Declared inputs/resources remain
unchanged. Its passive observer compiles only into the test target. The paired
autosave corruption test also passes; both finish in 14.85 seconds. Windows GY
components match seven original ticks and six exact 48-word draws, with eight
packet tests passing. Earlier missing-GY and immutable-disk/autosave failures
retain their historical scopes.

The historical Windows full run passed 593/602 in 215.03 seconds, with 3,293
selected inputs and 823 resources unchanged. Slime/Cow failures record actual
Remote Desktop foreground activation. The seven stale source-binding gates
now have refreshed declarations and a separate seven-test pass in 13.29 seconds,
with comparisons and guards unchanged. The historical 593/602 run remains
failed; the focused rerun did not itself establish a full pass. A preceding 26-test selection passes 24 in 188.02
seconds, including attack in 12.65 seconds, and has instrumented Slime/Wolf
`msrdc.exe` focus failures. Whole Windows focus stability remains unqualified;
older uninstrumented owners remain unknown, with no byte/focus-behavior change.

The historical broad Linux full build and 597 public tests pass in 166.82 seconds with
Xvfb/software GL, display tests and Clang ASan/UBSan, leak detection and
halt-on-error. Later 747-check controls have separate scope; the Linux SDK
encounter remains unqualified. The
[qualification record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#current-targeted-and-public-qualification)
retains older failed and passing snapshots, including the isolated focus cohort
and instrumented repeat. Hosted evidence keeps its exact tested-commit scope.
[Particle frontier](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/explosion-particle.md)
records the source scope.
The [held Item component](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/combat.md)
now covers all 38 actual Item Classes with separate Item-array/Stack reloads,
DQ/QD durability, SA Saddle behavior and source Inventory clearing. Its original
inventory records 202 IDs. The Windows eight-test component selection passes
in 17.75 seconds with 425 genuine attacks and 37,416 checks. The 422 fixed rows
and three lethal Cow rows retain their separate entropy audits. Direct original
Sword/Bow geometry supplies 36 NW buffers and 19,008 exact words; ten attack-
packet and eight geometry-packet corruption tests pass.

The same frozen runtime passes the Windows SDK Dirt profile in 14.20 seconds
with 1,446 checks and the Iron Sword break profile in 16.74 seconds with 3,631
checks. The isolated unarmed profile passes in 13.22 seconds with 2,106 checks.
Each observes three hand frames before and after the actual click, twenty GY
particles, removal at death age 21, a real post-death autosave and cleanup.
Independent decoding matches all 40 live Inventory slots to the NBT at every
actual save entry and in the final disk image. These latest three runs publish
Wool without picking it up. A separate earlier 13.38-second Sword pass proves
actual Wool pickup and its slot-0 clone; that result is not combined with the
latest run's counts.

The frozen runtime passes 611 Windows public tests in 280.15 seconds and 606
sanitized Linux public tests in 145.58 seconds. Sixteen public Inventory
corruption controls run in CI. Earlier GUI-color, Dirt-hand,
maximum-durability, focus/Pause and unconsumed-click failures remain historical.
A failed all-World conservation assertion counted an unrelated distant Seed
Item, ID 295; the observer now follows only the actual active `GS.d` Sheep
producer. Other target overrides, Monster kill achievements, Player
death/respawn and unrestricted encounters remain unfinished or unqualified.
These results establish no global focus stability, original whole-frame or FPS
qualification. Hosted checks apply to their exact tested commit.
The damaged-Item bar now passes its nine-profile, 24-rectangle comparison over
576 active XYZ/color words. The original completes 24 draws while the native
CPU prefixes complete zero. Each process checks its own inactive backing;
raw stale Font UV/normal words are retained. Eight packet controls and the
three-test Windows selection pass in 0.76 seconds. The
[overlay reference](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/item-registry.md#damaged-item-overlay-reference)
lists the eight actually entered original Code pins and exact limits.
[Player attack contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-attack.md)
records the source order and evidence limits.

## Repeated World selection

The loader allocates each source load record as needed. Terminal ownership
checks follow reciprocal Load links in screen-node order and use direct
controller-owner slots. They avoid repeated history scans without changing
World publication or the frame loop. Old World graphs remain allocated until
shutdown; their reclamation during play remains unfinished.

A hash-bracketed Windows Release Tiny snapshot passes 6,417 reload checks
across ten loads and normal saves, followed by a preserved eleventh conversion
failure before storage acquisition. Independent decoding checks every save
and the reopened Player. External-owner refusals leave the graphs intact for
retry, and checked cleanup writes no further save bytes. Nine selected tests
pass in 62.66 seconds; 1,539 selected execution inputs and 410 selected resource
files remain unchanged. This inventory excludes other test support files,
imported icons and desktop/driver state. Later runtime changes need fresh
qualification. The earlier retained 7,037-check pass lacked execution-time
input hashes. A separate initial Canvas-focus failure remains recorded. These finite results
do not qualify unrestricted focus/reselection, Linux ten-load graphics,
original whole-session equality or default-Far performance.

[Selection contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/block-selection.md)
and [native evidence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/world_reload/native-validation.json)
record the exact scope.

## Visible Save and quit

The Windows Tiny scenario selects an authored saved World through the ordinary
Frame/Canvas menu, loads `viewDistance:3` through GameSettings, and uses real SDK
Escape and Pause ID1. All seven selected graphical CTests pass in 106.43 seconds;
the save/title test includes both normal leave and session-failure cleanup.

The controller snapshots files immediately before the actual leave-entering
frame. It decodes prior Pause writes separately from the explicit save, checks
metadata before late Chunk growth, exact backups, Player data and region records,
then verifies a fresh title and checked retirement. The session case stops at
the native `fm.b42` exception-allocation frontier with only App.i cleared. It
preserves World/Player, refuses replay and restores its authored lock fault only
after native cleanup closes the retained handle. No source exception or title
return is credited for that failed call.

This save/title scope uses a declared saved openInventory statistic.
Default-Far playability, Linux visible save/title, ordinary World reselection
and complete original/native caller comparison remain unqualified.

The separate Windows Release fresh-player tutorial leaves openInventory absent
and passes 61 returned frames, 49 real Book340/icon59 notice draws, 31 reminder
refreshes and checked cleanup. It uses actual SDK selection, Player ticks and
clocks, with no awarded statistic or injected actor. The same corrected Debug
fixture fails its visibility requirement. Isolated Linux components and rounded
pass with a private filesystem and unchanged-host-tree audit; normal Far and
Linux fresh-player tutorial remain unqualified. The original component comparison
covers wrapped Font heights and selected operands, not original active-notice pixels.
[Notice scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/achievement-notice.md)
records the evidence and retained failures.

[Client saving](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/world-saving.md)
and the [native record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/save_title/native-qualification.json)
identify the executed products, source inputs and finite checks.

## Source metadata output

Completed Info records now write through the real source SaveHandler, File/FOS
and streaming NBT/GZIP owners. The handler preserves the original ignored
rename/delete results and backup sequence. Native failure cleanup keeps the
reached receipt without source finish, close or rotation.

Windows and sanitized Linux each pass 23 profiles and 1,294 checks; seven
prepared metadata transport scenarios match unchanged original calls on each
host. Separate ordinary/read-only JDI observations, primitive payload checks
and authored stream faults keep their declared scopes. The World metadata
callback is connected. The Chunk route has its separate native scope above;
nonempty SavedData output, exception diagnostics, ordinary World reselection and a
playable save session remain unfinished.

[SaveHandler contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/save-handler.md#metadata-output)
and [test scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#source-metadata-output)
record the evidence and limits.

## Standalone client hosting

The ordinary client now owns a native Frame and distinct embedded Canvas.
Display attaches to the child after the startup Graphics calls. Component
resize, native Frame close and nonnull MouseHelper release are connected.
Separate menu profiles exercise hidden/visible hosting, real focus recovery,
physical cursor positioning after resize and terminal cleanup after native
faults. The six current Windows Canvas checks pass. A separate private
Xvfb/Openbox run passes the same six checks in 10.60 seconds with llvmpipe/Mesa
software GL, a 4.5 core context and sanitizers. Its 64 real activation cycles
exercise native Canvas focus, SDK input, grab and warp behavior. Owned native
processes and private authority files are cleaned up.

WSLg warp and auxiliary-window focus failures remain unresolved. Loaded-World
native close, high-DPI/fullscreen behavior and extended play remain unqualified.

The broad Windows selection retains two failed NULL-Canvas loaded tests after
another desktop application takes focus. These results do not qualify a
reliable loaded-World session; the detailed test record preserves their scope.

[Frame and Canvas scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/frame-canvas.md)
records the owners, native backend corrections and remaining limits.

## Burning billboards

The Entity post body now renders actual fire layers from the terrain atlas,
with real tessellator batches and checked failure prefixes. Windows and Linux
each pass seven finite profiles and eight fresh-process controls. The matching
Mesa comparison pairs exact geometry, stream, texture and entry identities
while preserving the existing matrix bound.

Fourteen prepared Windows images match the original byte for byte on the same
GPU/driver. Linux matches all seven baselines but retains drawn-image
differences. A later registered loaded-Zombie run returns after the fire body;
the later Canvas menu profiles retain their own scope. Loaded-World transitions
and extended play remain unfinished.

[Fire behavior and evidence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/burning-billboards.md)
records the finite scope and the retained earlier failures.

## LivingEntity overlays and framebuffer

Hurt/death tinting and Creeper packed-color redraws now execute the actual
primary and secondary model calls, repeated predicates and GL restores. Seven
prepared original/native profiles match their selected model, state and stream
checks on Windows and Linux. The SDK framebuffer request now matches the
original alpha0/depth8/stencil0 defaults.

Five Windows drawn images match exactly. Both Spider images retain one RGB
pixel difference. Linux retains differences in six draws. Both hosts match all
seven baseline images; complete image parity remains unqualified.
[Overlay behavior and evidence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/living-overlays.md)
records that checkpoint's finite scope. General focus and further gameplay
work remain.

## Zombie environment damage

Zombie damage with a NULL attacker now runs the actual health, hurt-resistance,
random and World sound body. Windows and Linux each pass twelve focused
profiles, including a real periodic-fire Mob tick. Fatal death/drop and damage
with a nonnull attacker remain unfinished. A fresh loaded Windows profile
passes four World/HUD frames, model reuse and checked cleanup. The reached hurt
overlay now runs. The final registered run with the original SDK framebuffer
request gets past that overlay and stops at the then-missing fire billboard
body. The later fire implementation returns from that child.
General Canvas/focus transitions remain unfinished; earlier successes and
failures stay recorded separately.

[Damage behavior and verification](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/living-damage.md)
records the finite comparisons and remaining gameplay work. Single-player
remains pre-playable.

The client constructs all eleven default Overworld Mob kinds and runs their spawn
predicates and actual active-tick chains through genuine Living fields.
Shared environment, action, movement and travel use real World queries; sight
uses the World ray tracer. The loaded continuation completes 361 Chunk
coordinates/28,880 samples, then 1,000 random-display samples/6,000 World draws.

The client draws all eleven default Overworld Mob kinds, including Wolf, Zombie and
Skeleton with its genuine Bow. [Mob drawing](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/mob-drawing.md) uses the actual TH/GV, concrete
renderer/model, PS and NW owners. Four independent loaded Windows sessions
for Spider/Slime/Squid/Creeper each return four World/HUD frames: delay,
unticked undrawn traversal, first draw and reuse, then checked cleanup.
The new families draw 22/5/9/6 parts and 18/2/18/8 shadow quads across their
two drawn frames. Existing-player statistics are declared inputs; these
controls do not qualify fresh-player tutorials or serialized Mob loading.

The creature comparison passes 3,722 native checks and 366,155 selected
original checks per host: 341 queries, 42 lists, 252 faces and twelve rejected
corruptions. Linux ordinary/read-only JDI and the audited matching-device
NVIDIA ordinary supplement keep separate scopes. Native global invocation
order, dynamic Block classes, original/native pixels and whole-frame equality
remain unpaired. Prepared matrices alone allow four float ULP or opposite-zero
numeric equality, with raw differences retained.

[PB particles](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/particles.md) now follow the actual Slime landing through N, eight distinct PBs,
DN tick, real World movement and layer 2 sprite drawing. Both hosts pass 1,863
native checks across five fresh processes and 67,444 selected original checks
over seventeen operations, including four actual null failures, 180 identity
pairs, 45 stream-progress relations and complete 48/48/384-word batches.
Four manifest and eight targeted comparator corruptions are rejected.
Eleven direct native constructor receipts have 77 separate scalar checks;
twenty original constructor intervals retain their own proofs. Constructor
entropy and raw landing x/z remain independent. Post-array current color,
concrete JDK buffer/List layout, boxed-Byte and flattened String identity,
full texture-state graphs and original/native pixels retain explicit limits.

[Mob ticks](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/mob-active-tick.md) include the actual Creeper attack/unseen bodies. Each host passes 615
native checks and 864 selected original comparisons: nine returns, the actual
null-World failure and two explosion-entry prefixes. The real FD/QX explosion
remains unfinished; later death/attacking stores receive no completion credit.
The sound fixture's empty WorldAccess List gives no audio-device coverage.

Single-player remains pre-playable. The later source Mob persistence,
Frame/Canvas, save/title and active-notice checkpoints have finite native
coverage. They do not complete extended play, populated item/HUD interactions,
mining/placement, combat, further Block overrides or TileEntities. Skeleton's
held-Bow path and remaining descendants still require work. Server work follows
single-player. Account authentication is the sole approved gameplay exclusion.

[Build and tests](Build-and-tests#current-local-qualification) records current validation.

The full local selection is recorded at `c88e648` in [Build and tests](Build-and-tests#current-local-qualification). A subsequent
test-only GCC repair makes the existing cosine-count assertion's `&&` grouping
explicit within `||`, preserving C precedence and every expected count. GCC13
with the actual target flags rejects the original and accepts the correction.
Rebuilt Windows and Clang18 creature comparisons each retain 3,722 native checks,
366,155 selected original checks and twelve rejected comparator corruptions.
Production and build configuration are unchanged; hosted results retain their
recorded source scope.

The preceding path checkpoint retains its own results below.

Focused Windows MSVC Debug and Linux Clang18 ASan/UBSan runs pass the actual
World path wrappers, shared ChunkCache, PathFinder and shared-cursor Path.
Each host passes 16,995 native checks over 64 paired scenarios: 143,871 typed
graph/state checks, six separate failed-Path constructor checks, 12,464 ordered
query attempts and 87,246 query words. Seven corrupted comparisons are rejected.
Eight native ceilings and actual shared-Path/outliving-World controls pass.

Mob following adds four full returns to the previous source-prefix cohort.
Each host passes 113,936 native checks, 19,832 typed field checks, 14,558
identity relations and all 72 events over 62 scenarios. The split is 52 full
returns, two callback failures, four source-null failures and four remaining
drop/hurt prefixes. All thirteen native controls and six reference negatives
pass. Constructor entropy remains independent.

At `f510367`, all 90 selected targets build on Windows MSVC Debug and Linux Clang18 ASan/UBSan.
All 117 Windows tests pass in 220.67 seconds and all 112 Linux tests in
264.30 seconds, without failures, skips or sanitizer findings. The same 2,508
C, helper, build and reference inputs remain unchanged through both builds and tests.
All eight original-comparison suites pass on each host. Formatting checks 1,722
files; source bindings cover 8,107 entries across 3,450 current files.

Detailed source order,
ownership and limits are in [client pathfinding](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/pathfinding.md) and
[Mob active ticks](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/mob-active-tick.md). These scoped results do not
establish a playable client.

## Integration qualification

At `a303b86`, all 92 selected targets build on Windows MSVC Debug and Linux Clang18 ASan/UBSan.
All 119 Windows tests pass in 227.09 seconds and all 114 Linux tests in
321.27 seconds, without failures, skips or sanitizer findings. The same 2,543
C, helper, build and reference inputs remain unchanged through both builds and tests.
All nine original-comparison suites pass on each host. Formatting checks 1,742
files; six source-binding tables preserve their historical metadata. These scoped
results do not establish playability or whole-frame original/native equality.

The subsequent clamp-registration test repair changes no production code.
It replaces an obsolete GL_CLAMP failure expectation with actual successful
upload, logical/physical sampler, image ownership and cleanup checks. The
other five failure cases and four original trace rows remain unchanged.
The direct test and both Python controller modes reproduce the old failure,
then pass on Windows and Linux with unchanged inputs. At `dbd1a83`, [all four hosted jobs pass](https://github.com/frankischilling/minecraft-c/actions/runs/41196374086) for the repaired
commit. The failed parent run remains preserved. That result predates the
four-animal increment.


## Preceding random Chunk checkpoint

All 76 selected targets build on Windows MSVC Debug and Linux Clang18 ASan/UBSan.
All 89 Windows tests pass in 130.56 seconds and all 85 Linux tests in
172.59 seconds, without failures, skips or sanitizer findings. All 2,422 C,
helper, build and reference inputs remain unchanged through both builds and tests.
Formatting checks 1,679 files; source bindings cover 7,862 entries and 3,361 files.

This local cohort was run at source `5be0dea`. Hosted Linux Debug builds now
use `-g1` to retain sanitizer file/line traces while reducing repeated type
data in test executables. Local Debug defaults and Windows symbols remain
unchanged. Warning flags, sanitizers and the full test inventory stay enabled.

The selection includes World queries and the spring's returned client Grass
tick. Its bright prepared cavity checks the exact three supplied Random draws,
cleared immediate flag, complete arrays and unchanged World Random/profile.
The server Grass dependency and genuine failed-tick prefixes remain separate.

Each host passes 89,842 direct World random-tick checks. All 14 original frame
rows, 14 rows of five array/identity hashes and 59 callbacks match exactly.
The 18 direct Block profiles add 69,740 mandatory checks and 368 probe checks,
with 54 array hashes, 18 persistent scratch results and five complete dropped
Item records, including exact positions. Lightning adds 440 checks over five
constructors, 594 deterministic field comparisons (including 66 JDI-only
failed-object fields) and 35 separate scalar checks. Independent constructor
entropy remains separate from deterministic source Random inputs.

The audited original World/Block package checks 19 live method bodies, 801
detailed samples and 77 Random returns, with 205 class pins and the same 204
initialized classes in each VM. Native class-failure controls distinguish the
first source initializer exception from cached erroneous-class use, while
allocation limits and missing native dependencies stay native failures.

At that checkpoint, Windows controls preserved saves, resources and all 72
original focus histories. The focused profile completed 361 random Chunk
coordinates and 28,880 samples before reaching the display-call dependency
at `Minecraft.k:1311`. That call is now connected; further Block simulation
overrides, Mob ticking/storage/drawing, concrete display particles and gameplay
remain unfinished.
The null-byte-array control retires its retained call unrepaired; complete
Store shutdown with that malformed source field remains unsupported.

## Earlier foundation checkpoints

The [Entity render traversal](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/render-global-entities.md) reads actual ordinary/weather Lists and
uses the same Entity's distance, frustum, camera/sleeping and Chunk-presence
predicates. Native World leases protect retained List storage. Current Sheep,
Pig, Cow and Chicken draws return; the seven remaining default families and
nonempty RenderGlobal TileEntity rows retain explicit dependencies.

The [normal terminal coordinator](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/terminal-retirement.md)
now connects menu-run shutdown to actual prefix ending, checked LL/TH retirement,
complete retained-load classification and fresh selected-World admission. Early
bootstrap close keeps the same graph retryable while getters stay closed.
Retained screens and newly retained controllers still block their checked
cleanup after World consumption. All 40 targets build on both hosts; 49 Windows
tests pass in 68.21 seconds and 46 sanitized Linux tests pass in 98.26 seconds.
Seven Windows selection profiles preserve saves/assets and both successful
loaded modes retain all 72 focus histories. Authored partial Player NBT refuses
the coordinator with its acquired World intact. Complete Format/App/service
admission, partial-load shutdown, deferred old Worlds and complete frame drawing
remain unfinished. There is no original shutdown equivalence claim.

The same Display now handles [lit source geometry](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/lighting-raster.md), including actual NW
normal packing and compiled-list inheritance. Its finite raster qualification
is separate from World simulation and the complete frame. The four current
animal draws use it; remaining families and TileEntity drawing are unfinished. The
earlier delayed N return continued through
[particles](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/particle-rendering.md)
and translucent terrain to the weather child at932.

The [ordered client scheduler](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/ticking.md)
now connects weather, spawning prefixes, provider maintenance, sky callbacks,
time/autosave and scheduled drain in reached source order. Eleven original
observations match native MSVC/GCC/Clang replays. Empty Player/candidate branches
can return. The loaded Player path gathers 289 spawn candidates, selects the
real weighted Biome entry and completes trial/support/distance gates before
all eleven constructors, yaw, pose, predicates, publication and postspawn work.
The focused loaded profile completes the random Chunk body and reaches client
ambience at `Minecraft.k:1311`. Grass, Leaves, Ice and Snow Block execute their
actual client ticks; weather can construct a genuine Lightning Entity. Mob
ticking/NBT/drawing, further Block overrides and gameplay remain unfinished.

The [World color services](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/colors.md)
now supply actual raw temperature, virtual Biome sky, Dimension fog and cloud
colors to the source renderer. Exact public replays compare 386 leaf and 432
World-color observations across all three Dimensions. Further
[sky leaves](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/sky.md)
add 366 exact celestial/rain/star/horizon/sunrise rows, including actual provider
array identity. These prepared-receiver scopes remain separate from complete
World construction, frames and gameplay.

The [WorldAccess interface](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/world-access.md)
uses live-list iteration and retained receiver ownership. The concrete
RenderGlobal sky-change receiver now executes the whole `n.e()V`: it rereads
the live DK array, tests A and !u, appends that same DK to the dirty List, then
marks it dirty. Eight prepared original profiles compare the flags, duplicate
identities, queue order and source failure prefixes. Native allocation failures
retain the append-before-dirty boundary and typed callback receipts.

The [client compiler](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/chunk-compilation.md)
now reads those actual dirty identities, acquires the padded EW cache and
compiles standard Block geometry into the real DK list/NW. Empty and
standard Block sections complete. Current frame source invokes real
[terrain submission](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/terrain-submission.md)
at `px.a(FJ)V:486`; standard lighting496 and camera eye positioning504 now return
before Entity/TileEntity rendering510. Three lighting tests pass in 2.05 seconds,
zero failures/skips. The loaded profile passes in 18.59 seconds, preserves all 72 focus
histories/resources/saves and shows authored grass terrain with Sky, without
HUD, at frontier 510. Hosted source 0c0cc5a passes all four jobs and 1,520 tests;
the [build record](Build-and-tests) describes the device scopes. The full-N observations
do not qualify issued-query N execution, including a 17-entry case.
Specialized Block shapes and TileEntity rendering remain unfinished.
Source queue mutations and completed cache/list
effects survive a later failed child. Shared U class active use also
precedes the source lighting disables.

At the previous [standard Block geometry checkpoint](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/render-blocks.md),
six focused MSVC tests passed, including 1,680 face/color rows, 25 flat rows,
48 AO rows, 25 Block colors and seven actual static AO queries. The loaded UI
passed 702 checks and preserved resources, saves and all 72 focus histories
before submission was connected at PX486. Hosted [source checkpoint 6ccdc82](https://github.com/frankischilling/minecraft-c/actions/runs/40947497797)
passed all four jobs and 1,490 tests (Windows 478/GCC 506/Clang 506), zero failures
or skips. Every preceding hosted name remained, with five additions per
platform. That record's runtime/test sources were those of 6ccdc82; its later
record edits changed documentation and file bindings. Remaining suite totals describe earlier
checkpoints.

Selected Windows checks pass 950 original cache rows, 42 whole selector profiles,
the complete empty DK call, eight sky-change profiles, three lighting rows and
108 JDK17 sort histories. The loaded graph preserves all 72 focus histories. The final Windows
Debug ALL build and all 512 selected CTests pass after the lease-publication fix
in 215.93 seconds. All 506 prior test names remain, with six additions; seven
separate JDK/Sky device cases also pass.

Qualified source checkpoint
[`91da6e2`](https://github.com/frankischilling/minecraft-c/actions/runs/40937788071)
passes all four hosted jobs and 1,475 tests (Windows 473/GCC 501/Clang 501),
with zero failures or skips and every preceding hosted name retained. Hosted
Windows executes five additions because its device-only `client.chunk_compile`
case is disabled; local Windows and both Linux software-GL profiles execute all
six. These hosted Linux runtime passes are separate from the local Clang/GCC
builds: no local Linux runtime tests ran after host-disk exhaustion. Exact times
and profile details are in [Build and tests](Build-and-tests).
The preceding fog/Sky/culling
checkpoint retains 506 Windows and 489 public cases per Linux compiler;
published [`e65860c`](https://github.com/frankischilling/minecraft-c/actions/runs/40920088558) passes four hosted jobs and 1,458 tests
(Windows 468/GCC 495/Clang 495), before this increment.

The earlier WorldAccess controls pass 295 checks on MSVC and sanitized GCC/Clang,
including redstone reentry across Worlds sharing the defining Registry. The redstone
probe's declared constructor-input route passes 52 native controls per compiler.
Original nonempty WorldAccess traces, concrete presentation/tracking receivers and
original redstone constructor-input admission remain unfinished.

At `ef1434015420678559cfa3d3b2f21018c5b733ce`, the local public/JDK suites passed
all 619 tests across MSVC and sanitized GCC/Clang, with 587-file formatting and
controller checks passing. Its [hosted run](https://github.com/frankischilling/minecraft-c/actions/runs/40052114598)
passed all four jobs with the same test and formatting counts. This precedes the canonical naming migration and
covers that checkpoint's native contracts and finite replays.

The [canonical naming build](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/minecraft-names.md)
also passes all 619 local tests and 587-file formatting, including the schema-2
redstone producer's native controls. Controller mirrors and interval checks pass
on both platforms. Historical fixtures retain their original source pins and
recorder identity; these checks add no original nonempty WorldAccess observation.

The [synchronous redstone hooks](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/redstone.md)
now run real World mutations, recursive strength updates and shared notification
snapshots. Native contracts cover both sides, a 25-cell path, vertical connections,
loops, drops and partial failures. A second 350-check case covers negative and
cross-chunk paths across four Worlds, dedicated loading gates and a snapshot
retained while another World uses the shared Registry. It passes on MSVC and
sanitized GCC/Clang. Code checkpoint `2150299` passes all 613 hosted public/JDK
tests. A bounded existing-World probe matches 600 complete arrays per
compiler against original observations while retaining absolute World/cave
Random differences. Linux Debug traces match 2,087 ordered engine calls per side,
including arguments, returns, flags and Set structure. Local snapshot comparison
now includes 605 observations of 151 retained copies per side, with explicit
storage and final-counter adaptations. Twelve file-only Windows controls reject
the intended corruptions. A separate GCC Debug step comparison matches both
vertical query directions and all 600 retained arrays, with absolute Random
differences kept. Full World-level
qualification, original callback-driven reentry comparison,
wider persistence/failure schedules and default identity generation
remain required.

The [redstone position Set](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/redstone-position-set.md)
has full coordinate equality, ordered bucket/tree operations and reclaimable
Registry storage. Shallow snapshots survive clear/refill and nested use. Local
MSVC/GCC/Clang comparisons match sixteen original collection histories under
measured identity inputs. The reference record retains development-source and
test limits. The committed collection checkpoint separately passes 607 hosted
public/JDK tests and predates lifecycle integration. Default identity generation
and broader original World notification-order acceptance remain unfinished.

[Dedicated construction](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/dedicated-world-construction.md)
now has actual Server and World owners, separate subclass fields and a
duplicate-preserving Entity index. Its public original-only fixture and
production native replay preserve the measured constructor inputs and complete
finite state. The fresh reference workflow captures and audits the supplied
original before comparing a new native run. The
[clean checkpoint](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/dedicated-world-construction.md#committed-checkpoint)
at `9c87827` passes 622 local tests on MSVC/GCC/Clang and 601 hosted public/JDK
tests. Fresh schema-2 audits and comparisons pass for seed 23, seventeen calls,
eighteen boundaries and fifteen interned original states, including population,
full saves, protected and distant drops, maintenance and reload. All eighteen
actual Store-token boundaries match on each side. The fixture retains its
inherited dirty source and null tested commit. The finite profile has empty
Entity, TileEntity, named-data and index collections. Server startup, networking,
general scheduling, nonempty behavior and unrestricted unload/restart remain
unfinished.

The [fresh World population comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/natural-population.md)
matches seed 23 origin and ring profiles on client/base-server sides. The
ten-call ring includes negative coordinates, nine normal Chunks, four populated
Chunks and 6,968 final ordered light regions. Both profiles check complete
retained arrays, cache/light ordering, provider numerical state, array aliases
and Random continuations. Public ring replay has a full original numerical
and cache golden oracle; origin public replay keeps its cache-only oracle.
Both native replays use separately declared minimal resources. Other seeds,
arbitrary recursive schedules and full persistence retain separate acceptance
requirements.

The [populated Chunk save/readback comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/population-persistence.md)
extends the origin prefix with two forced cache saves and four direct region
loads. It checks complete typed NBT, normalized arrays, held Info and cache state,
and all disk bytes in the same World. The
[full-save profile](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/population-full-save.md)
adds metadata and empty named collections. The separate
[named MapData profile](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/population-named-data.md)
puts one default dirty value through two full saves and a fresh manager load.
Both original/native sides and public replay match on all three local compilers.
Its twenty-four complete boundaries retain the same World and actual manager,
value, String and colors owners. Nonempty Players, map terrain updates,
trackers/packets, broader subtypes, source file-failure semantics, unrestricted
ordering, dedicated runtime, unload and restart remain separate requirements.

The native World modules use actual Registry owners, Chunk storage, acquiring
readers and owning Lists. They preserve source order and completed effects when
a later operation fails. Their contracts describe which bodies are implemented,
which scenarios have been compared with the original programs, and which
dependencies remain unfinished.

Plant lifecycle callbacks, farmland and World block-light queries are
implemented. At that checkpoint, complete local MSVC/GCC/Clang suites pass. On each compiler, all 59
prepared original cases per side match block/metadata maps, both Random streams
and ordered deterministic drops. Those dependency fixtures do not establish
original World/Chunk construction, general notification or natural population.
The [plant evidence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/plant-lifecycle.md)
records the comparison scope and native full-height removal regression.

| System | Contracts and reference evidence |
| --- | --- |
| Plants and light queries | [Plant behavior](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/plants.md), [World queries](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/queries.md) |
| Minecarts | [Construction and detection](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/minecart.md), [inventory, NBT and storage](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/minecart-inventory.md) |
| Rails and power | [Rail topology and lifecycle](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/rails.md), [power queries and outputs](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/power.md), [pressure plates](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/pressure-plates.md) |
| Pistons | [TileEntity, finalization, collision and pushing](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/tile-entities/piston.md), [source map and finite comparisons](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/piston.md) |
| Entity movement | [Item and FallingSand movement](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/movement.md), [source map and observations](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/entity-movement.md) |
| Population and saves | [Overworld controller](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/population/overworld.md), [live save path](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/saving.md), [native storage](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/storage.md) |
| SavedData | [Manager/MapData ownership and type binding](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/saved-data.md), [held-World named comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/population-named-data.md) |

The [Minecart constructor comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/minecart-construction.md#constructor-observations-and-qualification)
and [inventory/semantic NBT comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/minecart-inventory-nbt.md#finite-inventory-and-semantic-nbt-comparison)
retain separate finite original/Windows MSVC results. Their null-World inputs
do not establish publication, movement, Player interaction or rail travel.
Inventory comparison on GCC and Clang remains pending. The
[power comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/power.md#validation-boundary)
has its own declared snapshot and completion projection; an original-runtime
rail comparison remains unverified.

Complete redstone propagation, active Minecart ticks and rail physics, full
population and persistence acceptance, multiplayer interoperability and playable
client/server integration remain unfinished.

Use the [current status](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md),
[testing guide](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md)
and [parity matrix](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/parity.md)
for current validation. Detailed past counts and source checkpoints are retained
in the [population and runtime history](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/history/population.md).
The [architecture](Architecture), [build](Build-and-tests) and
[storage/reference](Storage-and-reference) wiki pages provide further navigation.

Dead Bush, Crops and both Mushrooms also enter retained Player wake execution.
Finite original comparisons cover real Chunk planes, seeded Random streams,
Item motion and callback order. The [combat page](Combat-and-projectiles#dead-bush-crops-and-mushrooms-during-wake)
records this scope and its remaining gameplay limits.

Cactus and Reeds neighbors now retain their Material queries, recursive column
removal and reached Sand/Water effects during Player wake. The defining
scheduled-class sequence advances even when the radius is absent and both
World sets remain empty. A Water range exception preserves the converted cell,
first scheduled request and `World.o=true`. The
[combat page](Combat-and-projectiles#cactus-and-reeds-during-wake) records the
21-profile original/Windows comparison; the
[scheduling contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/scheduling.md#retained-scheduling-during-player-wake)
separates this retained path from general scheduling, Lava and tick execution.

## Retained Lava mixing

[Lava neighbors during Player wake](Combat-and-projectiles#lava-mixing-during-wake)
use the same actual mixing/fizz bodies and World material queries as ordinary
calls. Notifying replacement and quiet conversion retain Chunk metadata,
height/light observers, nested Block addition and scheduled requests. Each
sound/particle owns its evaluated World before later String/Random arguments.
Callback exceptions and open child scopes preserve the reached effects rather
than retrying the game operation during cleanup. Queued ticks, light
propagation and unrestricted play remain separate qualification work.

## Ordinary Fire source bodies

Ordinary client Fire placement, survival, age, rain, burning and spread execute
their actual source bodies. The cached old age, quiet metadata write, six burn
draws and X/Z/Y spread traversal retain their original order. Reached Portal
creation/collapse, wrapped Stairs hooks and genuine PrimedTNT construction,
publication and Entity sound also execute.

Two fresh unchanged-original VMs agree on 71 prepared profiles. The actual
Player-centered random case visits 361 Chunks and completes 28,880 samples,
reaching one Fire tick. Native comparison includes complete Chunk planes,
Random streams, light/scheduled queues, callback order and TNT constructor
fields. Three native World-tick controls retain failed callback receipts until
the caller retires.

The scheduled membership owner now appends linked-bin insertions and preserves
relative order when growing. Independent JDK17 collection histories and actual
Fire queues exercise that correction. Player-chunk Set traversal already
matched its observations and required no runtime change. Collision-tree
identity order remains unqualified.

Retained owned Fire, server counterparts, delayed TNT fuse/explosion/NBT/render
work, Portal travel, Flint and Steel, unrestricted encounters, original
audiovisual equality and FPS remain separate work. See the
[runtime contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/fire.md) and
[test record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#fire-source-bodies).

## Redstone Ore activation and decay

Client Ore shares its actual particle-first activation across left click,
walking and right click. Right activation returns false, allowing the real
OB caller to continue into held Cobblestone placement, sound, stack consumption
and the selected use statistic. OS mining preserves its cached old ID while
reloading the live Block array after activation changes the cell. Native
hardness and actual mutable-array replacement controls distinguish both reads.

The decay tick reads the live lit and unlit statics in source order, does not
read its Random argument and discards the notifying setter Boolean. Activation
does not enqueue a 30-tick deadline. Existing scheduled and Player-centered
random World calls reach the tick, including a complete 361-Chunk random-work
case. The particle helper retains float arithmetic, three draws before each
opacity query and the original Y-versus-zero bounds quirk.

Placement owns the reached Step diagnostic and retains actual failed callback
producers until checked retirement. Positive nullable-read and null-list
witnesses survive the enclosing caller; failure does not undo completed
writes. Direct walking/display and general mining destruction retain their
separate borrowed-error limits. See the
[runtime contract](https://github.com/frankischilling/minecraft-c/blob/0991f664c68d9b053ebc31eb00d29afdbf6d9e36/docs/world/redstone-ore.md) and
[test record](https://github.com/frankischilling/minecraft-c/blob/0991f664c68d9b053ebc31eb00d29afdbf6d9e36/docs/testing.md#redstone-ore-activation-and-decay).

## Flint and Steel use

Ordinary client Flint and Steel runs the actual YE body through both the Stack
wrapper and the real OB right-use caller. It preserves six wrapped face
offsets, double sound centers, one shared Item Random float, sound before the
live Fire static, and the discarded notifying-setter Boolean. Occupied targets
still wear the Stack and return true. Later durability and used-statistic reads
use the actual live fields.

Real sound callbacks test field changes and a nested Stone setter after the
captured air result. Fire addition and both Portal orientations execute their
reached bodies. Callback failures preserve completed writes and ordered
effects. Typed provider-null, WorldAccess, Fire and lower Registry witnesses
remain inspectable through checked caller retirement.

Two fresh original VMs agree on 104 profiles. Windows and sanitized Linux each
match 34,159 selected original values and seven receipt-lifetime controls.
Direct YE, IZ and OB retain separate nullable-read and statistic prefixes.
Native construction/persistence, Throwable text/stacks and the single null-IZ
invocation-boundary PC keep explicit limits in the
[contract](https://github.com/frankischilling/minecraft-c/blob/ff81d0eaa9508e8f7e4c83253622794d86db9c0c/docs/item/flint-and-steel.md) and
[test record](https://github.com/frankischilling/minecraft-c/blob/ff81d0eaa9508e8f7e4c83253622794d86db9c0c/docs/testing.md#flint-and-steel-use). Delayed TNT/explosions,
Portal travel and unrestricted encounters remain separate work.

## Provider cache reads during callbacks

The owned provider now uses its index as positive hints while a mutation scope
is open. A hint must match the current live map ordinal and packed key, and
the selected Chunk still needs a valid payload. At most sixteen table words
are probed. An empty or stale hint falls back to the existing live linear
lookup. Completed writes retain unique packed keys; the outermost scope still
fully validates and rebuilds the canonical index before it can prove absence.
Acquisition, pending edits, callbacks and committed failure effects retain
their existing order.

Native acquisition and lifecycle scopes capture the actual owner of their
construction-bound descriptor and close that same owner after callbacks.
Mutable exports invalidate that owner as well as the current Source `World.v`
receiver when it differs. Export remains irreversible. GAME ownership checks
do not reinterpret arbitrary composition callback owners or replace actual
Source provider dispatch, generation, population or presence checks. The
[contract and measurements](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/docs/performance/provider-cache-scopes.md)
describe these separate lookup and ownership changes.

Sixteen native modes cover live-map publication, compaction, replacement,
packed aliases, capacity failure, nested scopes, raw exports and a nonselected
invalid payload surviving until the outer validator rejects it. One final
compiled test object runs against both versions: thirteen retained positive
modes have byte-identical stdout, three preceding owner modes fail their
expected checked guards, and all sixteen candidate modes pass. These are
native ownership controls, with no new original-game comparison of arbitrary
replaceable-provider graphs.

The same compiled workload object supports sixty fresh fixed-work processes,
including forty-eight balanced processes with 336 samples. The 64- and
256-resident scenes have lower elapsed time; eight-resident results are mixed.
These warmed GET measurements include coordinate selection and checksum work.
A separate four-interval monitor-2 ABBA cohort has native FPS medians of
36.85 and 38.00. Its frame, tick and acquisition work differs between versions;
the finite observation does not isolate this lookup change's contribution or
establish sustained play, statistical significance or original-game FPS parity.
See the [fixed-work record](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/tests/benchmarks/provider_cache_scope_windows.json)
and [native frame record](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/tests/benchmarks/provider_cache_scope_frames_windows.json).

## World scheduler timing in settled play

A Windows Release profile collected 200 World ticks in the authored Far scene.
The World scheduler's median was 3.18 ms, including 1.56 ms for spawning and
1.54 ms for random block ticks. Spawn candidate collection accounted for
0.046 ms of spawning at the median. The timers include their own overhead.

A trial reused one Chunk capture across visits within a random-tick call. It
improved the fixed Stone workload median by 9%, while both fixed workloads
had higher p95. Frame p99 rose in two of three qualified Far pairs. The fourth
pair contained a paused baseline and the full cohort failed qualification.
The runtime trial was dropped. The phase timings, fixed-work figures and
individual frame comparisons are in the
[performance record](https://github.com/frankischilling/minecraft-c/blob/2a90460042112993ecb641bda5ddbf6ed825fb7e/docs/performance/client-frame-baseline.md#world-scheduler-costs-in-the-settled-far-scene).

### Spawn candidate grid trial

Direct indexing of the first Player's grid saved 1.5% of thread cycles
in the rejection cases. Publication took slightly longer and the four
settled Far pairs split on FPS. The scheduler kept its ledger scan. The
fixture now covers packed-coordinate wrap and second-Player candidates,
and its Block sample generator starts at a fixed state.
[Measurements and test results](https://github.com/frankischilling/minecraft-c/blob/98477652f592633c48c8b30db5de0813ae79092b/docs/performance/client-frame-baseline.md#direct-indexing-of-the-first-spawn-grid)

### Random-tick benchmark audits

The audit now reads new timing reports and checks every row against the
same Random, generator and work states. Median audit time over 512 rows
fell from 1,548.8 to 100.6 ms. A separate runtime trial moved the Block
sample generator into local storage and slowed both fixed-work medians,
so the production scheduler kept its existing writes. The callback test
now checks that sampling uses a replacement generator state.
[Measurements and validation](https://github.com/frankischilling/minecraft-c/blob/c4a9673b94f0cf1a710cdf1a66006f6fc0e95165/docs/performance/far-terrain-frames.md#random-generator-state-storage-trial)

### Constant-bound random draws

World spawning uses the same bounded generator as the public function with
its constant bounds visible to the compiler. A fixed-work comparison measured
2.748 to 1.389 ns per draw, with matching output sums, final state and Gaussian
cache. An instrumented Far comparison measured 49.58 to 43.53 ns for a group
of six draws and coordinate updates.

Two ordinary settled Far pairs improved FPS and frame interval p99. The
median p99 went from 5.833 to 5.754 ms, while the longest-frame and tick-batch
medians rose slightly. Windows Release and Linux ASan/UBSan checks passed.
[Performance record](https://github.com/frankischilling/minecraft-c/blob/ea689b7d470344cde4435ad8f9801cecae4d7e9c/docs/performance/client-frame-baseline.md#constant-bound-random-draws)

### World save validation and compression

World saves reuse cache validation until the next callback, and the save
compressors let zlib initialize its workspace. Eight paired Windows Release
runs reduced the clean 784-Chunk save from 30.30 to 14.46 µs without disk
I/O. Short resident region rewrites fell from 46.04 to 26.27 µs. The region
outputs matched outside the wall-clock timestamp table.

Two instrumented Far pairs measured 15 autosaves per run. Median save time
fell from 2.161 to 2.141 ms. The longest save-bearing frame grew in both
pairs. Ten Windows Release and nine Linux ASan/UBSan checks passed.
[Performance record](https://github.com/frankischilling/minecraft-c/blob/8075358f4f884d9a82af72819d914bcc8d2ba2dc/docs/performance/client-frame-baseline.md#world-save-validation-and-compression)

## Landing with a passenger

A mounted Spider landing on a solid Block could stop the World tick when
movement reached its Skeleton passenger. The fall now calls the passenger's
handler before completing the mount's own fall. The World and client
fixtures complete both Entity ticks, reset the Spider's fall distance and
verify that the pair stays mounted. The controls also cover a three-Entity
chain, a refused passenger hold, a cycle and a base mount reporting damage
to its passenger. [Movement and validation notes](https://github.com/frankischilling/minecraft-c/blob/43464a6daadefaddc0a4de31c139561fa290e626/docs/entity/mounting.md#landing-with-a-passenger)

## Fire in terrain sections

Fire now draws during terrain section compilation. Solid or combustible
support below produces eight quads. Combustible blocks can also attach
Fire to a side or hang it beneath them. Fourteen original Beta 1.7.3 cases
match the native packed vertices word for word. A Windows saved World
with Fire on Netherrack now opens, runs and saves cleanly.
[Original geometry and saved World](https://github.com/frankischilling/minecraft-c/blob/3bf6dfdf239003b6f688b03f66382f91077da7c9/tests/reference/client/fire_world/README.md)
