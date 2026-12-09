# Systems and subsystems

## Client frame timing

The Windows observer reports time between completed frames alongside the
time inside each frame callback. The completed-frame intervals include gaps
between callbacks and cover the same elapsed time used to compute FPS. The
report counts intervals over the 60 Hz and 30 Hz frame budgets.
[Frame measurement scope](https://github.com/frankischilling/minecraft-c/blob/a39eaab23256e2c10a025ab3adb796dc0b0ba9e1/docs/performance/client-frame-baseline.md#complete-frames-with-authored-assets)

The frame report parser reuses the split capture and sorts each sample once.
Replaying eight captures fell from 391 to 304 ms at the median across fourteen
pairs. Every report matched. The separate World-frame storage trial was
dropped after p99 increased in all four matched Far-distance pairs.
[Parsing measurements](https://github.com/frankischilling/minecraft-c/blob/a07c5aee0917900fecb545b7c15634dc82d0bb2e/docs/performance/client-frame-baseline.md#frame-report-parsing)

## Registry checks during section compilation

The first non-air Block records the Registry result. Later Blocks use the
same ready, idle and allocation checks inline and read the current TileEntity
flags. Four Windows pairs on the same authored Far route rose from 73.94 to
75.05 median FPS. Median frame p99 fell from 15.95 to 15.58 ms. Each interval
advanced 200 World ticks and matched saved Player position and World time.
[Measurements and regression checks](https://github.com/frankischilling/minecraft-c/blob/291ca90f6b64c357652f6ca4c033ba97f712a8b4/docs/performance/chunk-rendering.md#registry-checks-during-section-compilation)

## Scheduled drain during World tick

World Tick reuses its scheduled-drain diagnostic record. The drain reads
Block entries directly when the Registry is ready and idle. Eight paired
Windows runs reduced empty-queue tick time from 8.78 to 7.49 µs and time for
ticks releasing 192 pressure plates from 1.647 to 1.614 ms. Callback order,
released metadata, and World time matched. [Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/a225b83fc58ea281d73344f503e727a09ff7eec0/docs/world/scheduling.md#scheduled-drain-during-world-tick).

## Tessellator colors and terrain selection

Block-face colors reuse the scene's Tessellator hold. Terrain selection
reuses the admitted list while capacity remains. Fixed Windows tests measured
2–3% faster ambient-occlusion compiles and 13–19% faster CPU selection. In
four Far-distance movement pairs, median FPS was nearly level and frame p99
fell in three pairs. All eight runs matched saved Player position and World
time. [Measurements](https://github.com/frankischilling/minecraft-c/blob/429e7ca0aabce4f590563aad20dbdfc71cb174dc/docs/performance/chunk-rendering.md#tessellator-colors-and-terrain-selection).

## World storage during single-player reload

The next reload checks whether the older World can be freed after the renderer
releases it. Each load can also retry one deferred World. A held Player keeps
its graph live until the hold ends. Two ten-load Windows runs finished with
eight graphs reclaimed and two live, with independent save readback. In the
second run, load five reclaimed the first World after its Player was released.
[Ownership and test details](https://github.com/frankischilling/minecraft-c/blob/80bb43c1c7b0a3a879d5d4b344f49ea9149ce2a0/docs/client/terminal-retirement.md#superseded-world-storage-during-play).

## World Entity diagnostics and Windows audio output

The World reuses the cleared action portion of its Mob diagnostic across
successful dispatches. Chunk acquisition and another Entity child end the
reuse. In four Windows Release pairs, the fixed 64-Pig loop fell from 6.174
to 5.949 ms per tick and the 64-Zombie loop fell from 6.986 to 6.860 ms.
The actor, Random, Chunk and ownership records matched. [Measurements](https://github.com/frankischilling/minecraft-c/blob/ec8522a5fd90d28cec8b0639781e05ba954e1689/docs/world/entities.md#world-entity-tick-diagnostics).

On Windows, OpenAL now writes its DLL directly beside the executables. A
parallel client and test build that previously failed in the post-link copy
passed, and the normal client opened its source menu. [Build setup](https://github.com/frankischilling/minecraft-c/blob/ec8522a5fd90d28cec8b0639781e05ba954e1689/docs/building.md).

## Tessellator lookup during section compilation

The ready Tessellator lookup clears the caller’s error record directly. On
Windows MSVC Release, lookup time fell from 29.64 to 12.05 ns. Flat section
compiles took 5–6% less time in both fixed workloads. Ambient-occlusion
compile results and the two Far movement pairs varied. All four moving runs
completed with the same save position and World time. [Measurements](https://github.com/frankischilling/minecraft-c/blob/6d1c2657827c82ebf162f156f7481e59fd8f0cb1/docs/performance/chunk-rendering.md#tessellator-lookup-during-section-compilation).

The Far moving trace spent 7.689 ms at the median inside section compilation
after a two-second warmup. The rest of the dirty-queue update took 0.155 ms at
the median. [Frame trace](https://github.com/frankischilling/minecraft-c/blob/6d1c2657827c82ebf162f156f7481e59fd8f0cb1/docs/performance/client-frame-baseline.md#compile-and-dirty-queue-timing-during-movement).

## ChunkCache diagnostics and terrain vertices

ChunkCache keeps the first successful acquisition diagnostic and initializes
retained construction and cleanup records directly. Median time to create
and retire a 3 × 3 cache fell from 3.477 to 1.707 µs. Terrain vertices reuse
the scene hold where the canonical buffer has room. In fixed work, median
time moved from 40.04 to 26.84 ns per vertex. [Measurements](https://github.com/frankischilling/minecraft-c/blob/de712fdae7a96ecc38a8734352f8db6db1fb6e0a/docs/performance/chunk-rendering.md#chunkcache-construction-and-retirement-diagnostics).

The native Far routes completed movement, saves and reload. The short
pairs showed similar frame rates, with median p99 rising from 16.69 to
16.89 ms. One longer pair returned 201.02 and 198.79 FPS, with p99 of
17.86 and 17.84 ms. [Native frame checks](https://github.com/frankischilling/minecraft-c/blob/de712fdae7a96ecc38a8734352f8db6db1fb6e0a/docs/performance/chunk-rendering.md#native-far-frame-checks).

## Resident Chunks during Far travel

A straight route on the authored floor exhausted the 1,024-entry provider
map while the renderer requested another Chunk. The client now uses
a shared 4,096-Chunk ceiling for the provider and Store. The same route
completed 75 seconds, 1,500 World ticks and 323.53 blocks, then saved.
A new process loaded that save, ran another 200 timed ticks and saved
again. [Capacity and save evidence](https://github.com/frankischilling/minecraft-c/blob/bb76aeb72e01761e8e8af6b2006e35f508bee9a0/docs/client/renderer-frames.md#resident-chunk-capacity-during-far-travel).

## Terrain selection and sustained movement

The first selection loop checks the sorted terrain bounds once. CPU time
per section fell 8.3–10.5% across two grids and both terrain passes. The
fixed-work GPU replay fell 1.8–5.6% with matching pixels, section order and
work counts. [Terrain selection measurements](https://github.com/frankischilling/minecraft-c/blob/37c9f85787d0efda3a3e323260ecc281769fcd2d/docs/performance/chunk-rendering.md#sorted-terrain-array-admission).

The authored movement route completed 75 seconds and 1,499 World ticks,
saved through the menu, reloaded and saved again 199 timed ticks later.
A straight route into generated terrain stopped at a missing Bubble
particle allocation after 1,338 timed ticks. [Movement and save results](https://github.com/frankischilling/minecraft-c/blob/37c9f85787d0efda3a3e323260ecc281769fcd2d/docs/client/renderer-frames.md#authored-forward-movement-and-reload).

## Tessellator error initialization and replay bindings

Vertex admission clears the caller's error record in place. On MSVC,
scene-held UV submission took 22.94 ns for triangles and 24.05 ns for
quads, down from 40.88 and 41.58 ns. Settled Far median FPS rose from
435.15 to 480.93, and p99 fell from 6.85 to 6.72 ms.

After a native callback reenters the context, the next list draw restores
the program, vertex bindings and uniforms. Tests verify the streamed and
cached paths with real GL objects. [Performance measurements](https://github.com/frankischilling/minecraft-c/blob/1fe7af675104d6ed5b019220fd4d8ffe79f45c75/docs/performance/chunk-rendering.md#tessellator-error-initialization) · [Replay checks](https://github.com/frankischilling/minecraft-c/blob/1fe7af675104d6ed5b019220fd4d8ffe79f45c75/docs/client/renderer-frames.md#native-replay-after-context-reentry).

## Scene graphics diagnostics

Scene color and vertex calls reuse an empty graphics error after a no-draw
success. Six Windows pairs matched the complete vertex buffers. Median cost
fell from 63.54 to 39.27 ns per triangle vertex and from 64.56 to 37.98 ns per
quad vertex. Four Far pairs had mixed FPS results and a lower median p99.
[Vertex and frame measurements](https://github.com/frankischilling/minecraft-c/blob/9039ac02d158d4beb10e87dfaa63dbf003a258e4/docs/performance/chunk-rendering.md#reusing-the-scene-graphics-error)

## Display guards and normal arrays

Context acquisition reads the active flags from the Display's SDK input
and update owners. Direct and uncached draws use SSE2 to convert three
normal bytes together. The guard took 16.93 to 3.21 ns in a ready Display,
and packed conversion took 39–62% less CPU time in the four timed modes.

In the authored Far scene, both changes took early median p99 from 16.39
to 15.77 ms. Settled median FPS rose from 420.88 to 430.94 and p99 fell
from 7.03 to 6.98 ms. [Display measurements](https://github.com/frankischilling/minecraft-c/blob/3339393c67b86b05ec0c54b12bd9855a24461e88/docs/client/display-sdk.md#display-operation-guard) · [Normal conversion checks](https://github.com/frankischilling/minecraft-c/blob/3339393c67b86b05ec0c54b12bd9855a24461e88/docs/client/lighting-raster.md#packed-normal-array-conversion).

## Cloud Tessellator admission

Cloud vertices use RenderGlobal's retained class hold when the canonical
buffer has room to append without flushing. The automatic draw path takes
a temporary hold, verified from a real GL callback.

Median CPU time per vertex fell 24–25% in the authored triangle and quad
fixtures. Early Far p99 fell from 15.62 to 15.24 ms at about 76 FPS.
Settled median FPS rose from 448.73 to 450.86 and p99 went from 6.13 to
6.21 ms. [Measurements and test coverage](https://github.com/frankischilling/minecraft-c/blob/baf2129c28ae623a9c337645b57bd5dcf746fc3d/docs/performance/chunk-rendering.md#tessellator-vertices-under-a-scene-hold).

## Unlit draw snapshots

Unlit immediate cloud and HUD draws copy current color and normal when
there are no staged attribute changes. Across four settled Far pairs,
median FPS rose from 686.03 to 690.54 and frame p99 fell from 3.977 to
3.922 ms. Median longest interval rose from 6.379 to 6.642 ms. The
fixed draw framebuffer and floating-point flags matched. Eleven Windows
graphics checks and five WSL sanitizer checks passed.
[Frame and draw measurements](https://github.com/frankischilling/minecraft-c/blob/085ae9b9cdf078b23bd2a1d45e8971f7d72333f3/docs/performance/client-frame-baseline.md#unlit-immediate-draw-snapshots)

## Mesa 26 llvmpipe attribute support

Display admits the measured Mesa 26.0.8-1ubuntu0.3 llvmpipe context with
LLVM 21.1.8 and 256-bit vectors. The authored GLX probe matched direct
and list conversions, retained normals, and five material sequences.
On WSL the lighting controls and all 72 direct raster modes passed.
[Device verification](https://github.com/frankischilling/minecraft-c/blob/b321b9e0580a8926091cb5ba8ec63dc8c0b0a7b3/docs/client/lighting-raster.md#local-mesa-26-device-support).

The Mesa 26.2.4 update on Ubuntu 26.04 WSL also passes the authored GLX
probe. The client recognizes its llvmpipe context and passes eight
sanitizer checks covering startup, World-frame code, Fire section
compilation, first-person overlays, and display lists.
[Startup diagnosis and test coverage](https://github.com/frankischilling/minecraft-c/blob/893217943d12b435ee43b1e1fa750312ba53d166/docs/client/lighting-raster.md#mesa-2624-on-ubuntu-2604-wsl).

## Block-read diagnostics during section builds

The shared Chunk byte reader reports its result before callers build a
diagnostic frame. Cached Block reads went from 7.33 to 6.02 ns in the
ten-pair confirmation. Median early Far FPS rose from 73.92 to 75.99
and p99 fell from 15.72 to 15.60 ms. The settled cohort measured
458.43 to 457.07 FPS and 6.14 to 6.02 ms p99.
[Frame and Block-read measurements](https://github.com/frankischilling/minecraft-c/blob/7e5c1ffea1b5341907aa23529903090ba6b3325c/docs/performance/chunk-rendering.md#block-read-diagnostic-setup).

## Cached lighting and warmup frames

The cached light query branches on registry readiness before walking the
live shape slots. Ambient occlusion writes its bookkeeping inline, and the
Tessellator advances its vertex counters with fixed-width arithmetic. In
four Far pairs with sections still compiling, median FPS rose from 74.51
to 75.83 and p99 fell from 15.69 to 15.27 ms. Three settled pairs measured
457.66 to 455.67 FPS and 5.94 to 5.96 ms p99.
[Warmup and settled measurements](https://github.com/frankischilling/minecraft-c/blob/8abc9bf7e4df250da1552693950eeb51f9d91903/docs/performance/chunk-rendering.md#cached-lighting-and-tessellator-counters).

## Lighting admission and Chunk byte reads

Lit batches reuse two successful normal proofs for bit-identical inputs.
Chunk byte reads build the same signed index with fixed-width shifts. In
four settled Far pairs, FPS rose from 431.56 to 450.15 and p99 fell from
6.20 to 6.03 ms. During section compilation, the three shorter-warmup
pairs yielded 74.65 to 74.30 FPS and 15.49 to 15.97 ms p99.
[Frame and lighting measurements](https://github.com/frankischilling/minecraft-c/blob/3b4c095e1e847e3445d96be5bbb4576b97e79759/docs/performance/chunk-rendering.md#lighting-admission-for-repeated-normals) · [Chunk byte measurements](https://github.com/frankischilling/minecraft-c/blob/3b4c095e1e847e3445d96be5bbb4576b97e79759/docs/performance/world-queries.md#fixed-width-chunk-byte-indices).

## Settled Far culling and random display

The culling loop reuses each validated section through the bounds test.
The random-display sampler clears its diagnostic detail when a child
or failure needs it. In four stationary Far pairs after the section queue
drained, median FPS rose from 424.65 to 439.47 and p99 fell from 6.35 to
6.11 ms. All eight runs completed 200 World ticks. [Frame and culling measurements](https://github.com/frankischilling/minecraft-c/blob/561571f5865c4375e90bc0e7e1afbe9d4968a02f/docs/performance/chunk-rendering.md#settled-far-culling-and-terrain-selection) · [Random-display measurements](https://github.com/frankischilling/minecraft-c/blob/561571f5865c4375e90bc0e7e1afbe9d4968a02f/docs/performance/random-display.md#detail-storage-on-block-dispatch).

## Cached Block reads

The cache reports the reached success site to public callers. Internal
render calls write that diagnostic only when a read fails. Direct reads
fell from 9.46 to 7.48 ns in six matched Windows pairs. During section builds,
the Far scene moved from 72.83 to 73.43 median FPS across four pairs. After
settling, median FPS was 431.67 before and 431.35 after. [Timing details](https://github.com/frankischilling/minecraft-c/blob/d08ef54c8b9580980f5fe38b009c039df2f40bee/docs/performance/chunk-rendering.md#direct-block-reads-during-section-compilation).

## Terrain display-list storage

The Display reserves consecutive names and allocates list descriptors in
64-name pages as definitions arrive. The 786,432-name terrain range used
0.47 MiB of list metadata in an authored Far run, down from the previous
24 MiB array. Creation and retirement of an empty range took 0.023 ms at
the median in the fixed Windows Release workload, down from 22.218 ms.
Rendered terrain matched the framebuffer and draw-order checks. The long
gameplay pairs did not qualify for an FPS comparison.
[Measurements and reproduction](https://github.com/frankischilling/minecraft-c/blob/c628792dfdafb2fef4013a8337c6802eedb51d03/docs/performance/far-terrain-frames.md#display-list-descriptor-pages)

## Renderer grid retirement

Repeated Tiny/Far changes exhausted the 8 MiB renderer arena on the sixth
change. The renderer now releases older grids once the renderer arrays and
the selected and dirty lists no longer reference them. The authored Windows
test completed 12 changes and peaked at 4,207,616 bytes with a grid still
selected. Median FPS in four matched Far pairs was 72.21 before and 72.23
after. The camera stayed fixed while section updates continued. [Ownership details and benchmark](https://github.com/frankischilling/minecraft-c/blob/911d56beb4b04f387a3cfb223bed2939bf190186/docs/performance/chunk-rendering.md#render-distance-rebuilds).

The [Piston path](Pistons) shares the actual World mutation, TileEntity and
renderer owners. Lever metadata can synchronously enter a Piston event before
the Lever's click sound. Far-to-near movement constructs real `UK` Tiles;
ordinary `FD.g` ticks advance and settle them. The `LL`/`HY` draw then uses the
shared `CV`/`NW` renderer, including the distinct head and retracting-base
branches.

Defining code classes travel explicitly through notifications, recursive
setters and settlement, independently of the evaluated World. Interrupted
events and draws retain completed Source effects and typed ownership; native
retirement does not resume them or restore fields. The remaining multi-Tile
DK publication-order dependency stays explicit and still blocks the ordinary
pushed-Stone SDK profile.

Ordinary neighbor GET failures now forward the actual acquisition producer
and Source/Tile/Entity diagnostics. A failure-only helper releases its large
native diagnostic frame before a Block hook can recurse; it performs no
second getter or successful diagnostic reset.

EW metadata now has an internal failure-only diagnostic contract over the same
Source read. Successful calls preserve the caller's error bytes; failures
materialize the complete canonical record without replaying the read. The
public accessor still returns full diagnostics. Only CV's EW metadata consumer
switches, preserving direct World access, Source order, active state and leases.
The [contract and CPU evidence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/chunk_cache_metadata.md)
retain the separate failed frame cohort and make no DRAM-traffic or FPS claim.

The Workbench fixture now drives the bootstrap's documented retained-slot
completion protocol: retry only BUSY with the same nonnull owner, the normal
35,000-attempt bound and 1 ms delay. Controlled menu/ownership refusals remain
one-shot; stopped-disk and window-absence checks remain intact. No Source frame,
input, clock, getter or World progress is supplied. All four current profiles
pass, each needing one close call and zero BUSY returns; a natural BUSY-to-OK
transition remains unobserved.

At the earlier metadata checkpoint, public testing passed 674/674 Linux Clang 18 Debug ASan/UBSan
tests and 684/685 Windows tests. Windows' sole Pig focus refusal is distinct
from the historical frustum failure; no cause or full Windows pass is claimed.
Both metadata CPU executables pass 6,342 fresh controls each on both hosts,
with zero timing samples. The [validation scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/chunk_cache_metadata.md#current-public-validation)
keeps these checks separate from the retained CPU timing and failed frame cohorts.

The frame observer reads completed counters and live World time outside its
timed window. Its parser distinguishes an enclosing World return from actual
simulation advancement, checks counter baselines, and requires unpaused time
and random/display work. It records finite endpoint pose and complete graphics
identity; these do not prove every intermediate position or all GL state.
Every profile must qualify and match before a cohort can pass. The
[frame contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/client_frames.md)
retains zero-tick frames, failures and legacy data without pooling them.

The active Block static loader and passive inspector share one bounded
96-name decoder. They keep their distinct class-use and diagnostic contracts
and read the current nullable named cell on every successful call. Larger
generic cache maps use local hash batches with a pairwise collision fallback;
caller-owned state and validation results remain authoritative. The
[CPU measurements](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/world-queries.md#block-static-name-selection-and-cache-validation)
retain collision regressions and add no scene-FPS claim.

The private GAME save-progress join passes only owner/stage through a
synchronous stack bridge to the same full lifecycle. The concrete caller
still retains and invokes its actual LoadingScreen. Public/options callbacks
retain mutable-context export, and a real raw borrow inside a stage callback
still discards the owned index permanently. Eligibility-only fixture observers
use the current provider's scalar count; they do not claim captured-provider
equivalence after rebinding. See the [save boundary](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/saving.md#source-progress-ownership).

World type 2 dispatch enters the actual Torch wrapper and shared five-quad
primitive. Metadata, NW capture, brightness and the fresh emission-array read
retain source order; a texture override still reaches the side getter. The
primitive shares the existing batch and leaves bounds and unrelated CV fields
intact. [Torch evidence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/torch-world.md)
separates original traces, exact native outer-row replay and loaded-scene scope.

Smoke and Flame extend the same canonical XW Entity storage and DN Lists as
the four existing particle families. Their actual constructors preserve shared
Math and private Random ordering. Tick calls use real Entity movement and keep
partial failure effects. The terminal collector counts duplicate List
occurrences separately from each distinct particle's World binding. Native
constructor/tick/draw comparisons pass. In the loaded scene, a separately
entered World draw visits both actual callback-created identities once in the
complete DN traversal, with Timer/loop counts/clocks unchanged. Ordinary source
execution then returns five World/HUD frames. The identity proof belongs to
the entered draw. Original component ticks explicitly use no-clip movement.

Final public suites pass 660 Windows and 653 sanitized Linux tests, with all
1,445 runtime files matching across hosts. The source, product and asset
continuity checks remain separate from original component evidence and the
entered-draw/ordinary-frame qualifications.

World type13 dispatch now reaches dedicated Cactus wrapper and geometry bodies.
They append to the enclosing section's NW batch, preserving live bounds, AO
scratch, ordered culling/light/texture reads and additive lateral offsets.
The DK compiler publishes their actual mesh; later frames can reuse it or
recompile it after a real WorldAccess notification. These bodies differ from
the separate per-face Item renderer. See the
[Cactus contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/cactus-world.md).

Specialized inventory shapes share per-face plumbing while retaining their
actual bounds, texture overload, offsets and call order. Cactus uses genuine
additive Tessellator translation; Stairs keeps its second bounds and Fence
resets only on successful fallthrough. Piston texture queries use the existing
lazy Direction owner. Native source-frame bounds stop malformed cyclic Stair
aliases without unbounded C recursion.

World rendering and destruction particles share the original TallGrass color
body through small adapters. The captured World, fresh climate-manager reads,
wrapped coordinate hash and actual IA colorizer remain in source order.
Block inventory colors and bounds use a closed method-family table; specialized
geometry retains its explicit implementation limits.

Propagation and public saved-light queries use one body. Propagation reuses its
canonical successful diagnostic, restores changed PCs after each read and exits
with the complete receipt on failure. Public calls keep their full reset.
Values, Chunk GETs, leases and callback order are unchanged.

Provider presence is packed-key membership, independently of Chunk payload
validity and GET counters. Only an unexported owned cache outside mutation
uses the existing index; other cases retain live linear membership.

Concrete harvesting preserves fresh hand reads after tool breakage and each
Block's distinct publication/statistic order. QM and World rendering share
the original Leaf color control flow. DN retains one reused color child;
its metadata adapter avoids full success-diagnostic resets. The Engine's actual
graphics namespace supplies JH active use without adding a simulation dependency
on the graphics backend. Leaf inventory color and dropped-Item scale remain
separate original methods with their own reads and failure prefixes.

[Scalar World queries](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/world-queries.md)
keep complete failure receipts off successful reads. Nested source-owned cache
hits scan the live bounded map while its index may be stale. Raw export still
disables acceleration permanently. Caller-owned caches retain full validation.
[Held Item mining](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/mining.md)
shares the existing durability primitive with combat and preserves separate
Item, Stack, Inventory and controller ordering.

The [open-Workbench terminal route](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/workbench-open-shutdown.md)
uses the actual bootstrap/menu association and complete retained Load ledger
before moving the same native IT owner from Screen to Player. The sealed
Inventory graph refuses new holds and mutations while preserving passive
Source aliases across later BUSY returns. A fresh exact World audit still
precedes the destructive tail; final Player disposal frees IT, AA and IX
before its World binding ends. This performs no Source close or save.

The [Workbench path](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/workbench.md) uses actual Table activation, LocalPlayer screen construction
and synchronous display replacement. Distinct `UE` and `OO` screens share the
real inherited `ID` layout, drawing and input bodies. `OO` owns its 3x3 `IT`
Container; all 46 Slots use the existing Item, Font, cursor and tooltip owners.
It has no Player-preview override. World ticks continue while it is open.

The [automatic-close adapter](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/workbench-auto-close.md)
enters the whole LocalPlayer close synchronously at the actual Player-tick
virtual call. Simulation uses a client-independent host; the client World tick
calls the existing transition graph and keeps typed failure values through
cleanup. Successful return still performs the fresh default-Container load
at151. Native terminal collection separately follows each complete pickup
particle's actual picked/target owning slots, preserving aliases and duplicate
DN occurrences without changing source fields or advancing particles.

Keyboard close first restores the Player's default Container. `OO.h` then
retains the inherited close and its own direct Container close separately.
Failed constructors keep their actual allocated prefixes. Native publication
records retain every Player that receives the owned `IT`; retirement returns
`BUSY` before mutation while a Player still publishes it. The selected root
can instead use the checked native transfer above. Successful input retirement ends borrowed
diagnostic views while preserving scalar failure sites and exception types.

The Windows SDK scenario returns through crafting, placement, Shift transfers,
close/drop, equipped-Pickaxe drawing and exact saved-state checks. Reached
Pressure Plate inventory bounds mutate the real shared Block, and Log/Slab
icons delegate to their live Block receivers. The
[Creeper environmental-damage extension](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/creeper-damage.md) uses the inherited Monster/Living body;
nonnull attackers and fatal death/drop remain explicit dependencies.

The client remains pre-playable. Native cold-preview exception printing and
continuation and unrestricted crafting need further
work. Original pixels, Linux SDK gameplay and FPS remain unqualified. The
component and suite records below describe earlier checkpoints.

The client now draws eight default Mob kinds: Sheep, Pig, Cow, Chicken,
Spider, Slime, Squid and Creeper. [Mob drawing](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/mob-drawing.md) uses the actual TH/GV, concrete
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

Retained calls own each reached actor, namespace, World, Engine and App
occurrence independently. Failed calls keep their genuine child resources
until checked cleanup; retirement replays no Source work or failed fields.
PB terminal admission counts actual DN List slots, duplicates and distinct
World backedges, and refuses unexplained external owners before mutation.

At `c88e648`, all 98 selected targets build on Windows MSVC Debug and Linux
Clang18 ASan/UBSan. All 129 Windows and 122 Linux tests pass without
failures, skips or sanitizer findings. CTest takes 457.67/460.55 seconds;
complete test phases including following input audits take 458.08/501.85 seconds.
The same 2,610 compiled/helper/build/reference inputs remain unchanged
through both builds and tests and match the committed Git blobs.
All 26 fresh original-comparison wrappers pass, thirteen per host. A separate
current audit verifies 4,614 resolved paths, merging Windows separators
and `/mnt/c` aliases of the same file. Formatting checks 1,757 C files.
Six current binding tables pass with historical metadata preserved. Hosted
results keep their exact published-commit scope in
[hosted validation](https://github.com/frankischilling/minecraft-c/actions).

The full local selection above was recorded at `c88e648`. A subsequent
test-only GCC repair makes the existing cosine-count assertion's `&&` grouping
explicit within `||`, preserving C precedence and every expected count. GCC13
with the actual target flags rejects the original and accepts the correction.
Rebuilt Windows and Clang18 creature comparisons each retain 3,722 native checks,
366,155 selected original checks and twelve rejected comparator corruptions.
Production and build configuration are unchanged; hosted results keep their
separate commit scope in [hosted validation](https://github.com/frankischilling/minecraft-c/actions).

The [random display call](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/random-display.md)
owns its actual World and one distinct default Random through inspection and
retirement. Each Block getter ends its own Chunk use before the selected
display callback. All eleven display bodies use actual World queries and
presentation receivers; retained callback failures independently hold their
producer. Native completion counters preserve finished calls across the next
tick's fresh diagnostics and never control gameplay.

The [RenderGlobal Entity call](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/render-global-entities.md) holds each reached dispatcher receiver,
current Entity and actual World List lease until checked retirement. N owns
separate LL/TH consumer records across ordinary World changes; terminal cleanup
ends only those records. The traversal preserves live Lists, fresh fields and
source predicate order. Eight supported Mob families return; Wolf, Zombie and
Skeleton with its actual held Bow, plus nonempty TileEntity rows, retain explicit
dependencies.

The [normal terminal coordinator](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/terminal-retirement.md)
now connects menu-run shutdown to actual prefix ending, checked LL/TH retirement,
complete retained-load classification and fresh selected-World admission. Early
bootstrap close keeps the same graph retryable while getters stay closed.
Retained screens and newly retained controllers still block their checked
cleanup after World consumption. At the earlier coordinator checkpoint, all 40
targets built on both hosts; 49 Windows tests passed in 68.21 seconds and 46
sanitized Linux tests passed in 98.26 seconds. Seven Windows selection profiles
preserved saves/assets and both successful loaded modes retained all 72 focus
histories. Authored partial Player NBT refuses
the coordinator with its acquired World intact. Complete Format/App/service
admission, partial-load shutdown, deferred old Worlds and complete frame drawing
remain unfinished. There is no original shutdown equivalence claim.

The [terminal preparation prefix](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/terminal-retirement.md)
ends one RenderGlobal owner's local rights while preserving shared TH fields
and the full World graph. Its policy survives checked cleanup retries. The
Load/Screen/menu prefix remains separate from destructive World retirement;
the normal coordinator now composes the selected storage admission and
checked dispatcher retirement. Full service admission and deferred old Worlds
still limit deferred old-World ownership.

The [RenderManager CPU frame](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/render-manager-frame.md)
preserves five ordered reference stores, the real Living sleeping query, reached
Math/World/Bed calls and ordered camera interpolation. It retains actual World,
Living, Engine, Font and Settings owners and releases captures with checked
terminal retries. Ordinary menu World clearing leaves source-reachable captures
alive. Normal shutdown now uses the bounded coordinator; deferred World
ownership remains unfinished; current N integration now ends exact consumers.

The [TileEntityRenderer CPU owner](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/tile-entity-renderer.md)
now constructs the real Sign, MobSpawner and Piston renderers. It shares
canonical TileEntity Class identities and model geometry, preserves nullable
lookup caching, and creates a fresh RenderBlocks object for each reached Piston
World callback. Frame binding retains the actual owners and preserves ordered
interpolation and failure prefixes. The [Spawner preview](Spawner-rendering)
adds actual Chunk publication, typed traversal, LL drawing and AG's cached Pig.
The [Piston path](Pistons) adds full head/base/rod drawing with finite
original/native comparisons. [Loaded Signs](Loaded-Signs) add held UTF-16 text,
the existing board/pole cache, actual texture/Font calls and client support/removal
hooks. Larger new-identity Sets and whole-frame original equality remain
unqualified; Sign placement and the editor remain unfinished.

The canonical Display program now supplies [source vertex lighting](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/lighting-raster.md).
It uses the existing matrix/light ledger, front/back materials and ColorMaterial
state. Compiled lists retain their actual attribute effects. This closes the
backend dependency used by the four qualified animal model/Entity draws. The
remaining families and whole-frame original equality remain unfinished.

The [LocalPlayer NBT path](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-nbt.md)
dispatches through actual Entity, Living, Inventory and Player owners. Metadata
saving holds the first selected Player; saved Info.Player attachment clears its
tag only after complete load success. Complete selected child diagnostics share
a tagged late-hook union. This reduces Windows stack use without truncating
causes or changing the default 1 MiB executable reserve. Full wake and normal
gameplay adoption remain unfinished.

The [ordered Timer](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/timer.md)
keeps render partials separate from its accumulator and samples real clocks in
source order. The [Minecraft class/worker owner](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/application-owner.md)
holds the static arrays and actual atomic J/o, with native cancellation/join
separate from source stores. The standalone constructor and retained resource
owners have separate [native coverage](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md).
The [normal startup owner](Startup) now connects Display, the game directory,
Settings, selected Pack, RenderEngine, Font, color maps, EntityRenderer and
RenderManager on the same App. It continues through statistics, input, texture
effects, RenderGlobal, particles and resource-thread startup. The default
no-connection path now constructs GuiIngame and the main menu, publishes the
screen, saves statistics and completes scaled screen initialization. That
source startup method returns. The bounded probe stops at `Minecraft.run`32;
the default [menu runtime](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/menu-runtime.md)
continues with canonical Timer/input owners, no-World ticks and a drawing bridge
that reads actual source menu fields and checks resource/Font identities. Quit
clears the App run flag. Singleplayer now constructs the genuine
[World-selection graph](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/world-selection.md):
real SaveFormat metadata and stable sorting, scrolling rows, selection during
drawing and same-parent Cancel. Synchronous publication keeps the original
input receiver alive through its trailing input. Retained old RQ occurrences
keep App dependencies live through BUSY teardown. Select constructs the actual
controller and invokes the actual retained World-load call. Existing-save
loading constructs the canonical source World, completes all 289 terrain
samples, attaches its renderer and particles, inserts the real Player and
publishes the view entity. Healthy null-screen/focus handling returns; the
native selection tick executes gameplay input through 1073 and the admitted
World/frame segment. Direct same-graph checks execute renderer/entity updates
through weather and weighted Biome selection, then actual default Mob construction/yaw/pose,
predicates, publication and all 361 random Chunk coordinates. Client ambience
then completes all 1,000 display samples and 6,000 World Random draws. The
actual Mob Living/Creature work returns before `Minecraft.k:1328`. The retained
random call owns its actual Chunk, Player, Lightning and callback receipts across
failure. Source focused mouse
look and pause entry are connected.
World-frame rendering completes colors, fog state, canonical camera, actual
Sky programs and W/SR/DK culling. The dirty-chunk selector now constructs the
real EW cache and compiles standard Block geometry through the same CV, DK
list and NW. Current frame source invokes real
[terrain submission](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/terrain-submission.md)
at `px.a(FJ)V:486`, using the same N/Ge/TG and ARB owners. Standard lighting496
and camera eye positioning504 return before Entity/TileEntity rendering510.
Windows lighting replay matches 86 original state rows. The earlier loaded
profile passed in 18.59 seconds and showed authored grass terrain and Sky
without HUD.
Hosted source 0c0cc5a passes all four jobs and 1,520 tests. See
[Build and tests](Build-and-tests) for native and device scopes.
The Display owns its ordered matrix ledger; RenderModels owns the checked
static-frustum lifetime.
Complete presentation remains unfinished.

The [particle continuation](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/particle-rendering.md)
uses the same captured EffectRenderer and four live Lists. Completed child
calls retire before later same-owner entries; scalar receipts survive while
borrowed views end. At that earlier checkpoint, the initial frame computed
particle origins, submitted and replayed actual translucent terrain, then
reached weather932. A selected Hit
would instead reach the actual damage/placement overlay before the outline.

The [compilation owners](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/chunk-compilation.md)
retain the exact N, camera, World and Store Chunk occurrences. Near selection
clears the original dirty List slots before compilation; a failed child keeps
that prefix. The lease-publication fix keeps a normal cache cell NULL until its
exact Store lease succeeds, so a failed getter, binding or lease preserves a
valid partial cache. DK.u clears only after the same compiler returns. Empty sections
and standard Block sections complete, while specialized geometry and
TileEntity rendering remain explicit children. Checked cleanup releases native occurrences without replaying source
calls or compacting a failed queue. The whole sky-change callback rereads the
live DK array, appends the same DK when A is true and u is false, then marks it dirty.
Sky and the later frame lighting call share the actual U class buffer and its
terminal initialization failure in the canonical Ge namespace.
The canonical HitResult and pooled geometry now connect Living eye/look,
source World block traversal and Entity queries to the real PX picking body.
Owned target occurrences detach before their World; foreign holds retain the
actual graph for cleanup retry. See the
[picking contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/picking.md).
Version-zero conversion stops at 52. Empty, populated, scrolling and double-click native Windows profiles
pass. The preceding renderer-attachment checkpoint passes all 482 selected
Windows CTests and formatting for 1,405 files.
Thirty selected Linux sanitizer cases and 86 strict compiler checks also pass;
the private CPU-wrapper scope is recorded in [Build and tests](Build-and-tests).
Full source run/PX rendering, shutdown
and gameplay adoption remain unqualified.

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

The selected Windows cache/compiler/callback/lighting/sort checks and all 72
focus histories on the loaded graph pass. After the lease fix, Windows Debug
ALL and all 512 selected CTests pass in 215.93 seconds, with all 506 prior names
retained and six additions. Seven separate JDK/Sky device cases pass. Qualified
source checkpoint [`91da6e2`](https://github.com/frankischilling/minecraft-c/actions/runs/40937788071)
passes all four hosted jobs and 1,475 tests (Windows 473/GCC 501/Clang 501),
without failures, skips or dropped preceding hosted names. Hosted Linux runtime
passes are separate from local Clang/GCC build evidence: no local Linux runtime
tests ran after host-disk exhaustion. [Build and tests](Build-and-tests) records
the timings and why the hosted Windows profile adds five cases while local
Windows and both Linux software-GL profiles execute all six.
The previous fog/Sky/culling checkpoint retains its 506 Windows and
489 public cases per Linux compiler. Published [`e65860c`](https://github.com/frankischilling/minecraft-c/actions/runs/40920088558) passes four hosted jobs
and 1,458 tests (Windows 468/GCC 495/Clang 495), before the new increment.

The save manager uses the same shared MathHelper class owner as the App. Its
DateFormat captures the actual default profile, including for an empty List.
The supported English/en_US, UTC/US Eastern and UTC years 1967..2099 profile
matches 2,926 JDK17 vectors on Windows and Linux; other profiles fail explicitly.
[Build and tests](Build-and-tests) separates these focused results from the
preceding complete hosted scopes.

Linux graphical CI uses one owned Xvfb server for its four CTest workers.
A private pinned-SDL reproduction fails during init/window/quit repetition
with default last-client resets, while three `-noreset` runs complete all
2,400 window cycles. CI now disables that automatic reset without changing
the default screen or test selection. SDL refusal diagnostics remain real
failures. [Build and tests](Build-and-tests) records the matched controls,
the distinct hosted refusals and the following exact `9d83665` green checkpoint:
all 1,362 selected Windows/GCC/Clang tests pass without skips, with unchanged
test names and matching trees. That checkpoint predates source World loading.

The runtime uses C17 libraries with explicit ownership. The [architecture](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/architecture.md)
describes the module boundaries; [parity](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/parity.md) records the qualified
scenarios and remaining behavior.

The [active Player entry](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-active-tick.md) composes the Player
and Living wrappers, local action, Inventory/Input updates, travel, nearby
contact, animation and statistic dispatch on the same LocalPlayer. The
[application](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/player-statistics.md) owns its Session, statistics
writer and achievement notice. The outer Timer services the writer separately.
[Movement](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-movement.md), [travel](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/living-travel.md)
and [environment](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/environment.md) retain their own interfaces and
failure diagnostics.

[Item pickup](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/item-pickup.md) runs Inventory insertion, achievements,
sound, the concrete Player notification and the later Item death check.
[Pickup particles](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/particles.md) own em construction/ticking and the
four dn effect Lists. The application captures its manager before constructing
the effect and checks a null manager afterward. The selected manager startup
body is implemented and adopted by the reached normal startup prefix;
particle drawing remains unfinished. [Item ticking](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/item-tick.md) supplies the actual
Item environment, push-out, movement, friction and aging body. The
[client World Entity pass](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/entity-update.md)
now invokes genuine Player/Item updates through live lists, removals, Chunk
membership and retained riding actors. The enclosing World scheduler and normal
application ticking remain unfinished.

[Spawn/reset](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-spawn-reset.md)
performs the real Player size/collision search before health/death stores. The
[weather descendant](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/weather.md)
updates live Info timers, toggles and rain/thunder values in source order.
Neither completes application World entry.

The [singleplayer controller](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/singleplayer-controller.md)
constructs genuine LocalPlayers from the live Session and World provider,
preserves failed candidates and applies yaw preparation. Its World and final
Player hooks use the actual empty bodies. Selected existing-save loading now
publishes the actual App Player, movement input and view. Controller ticks and
the admitted input body run; mining, item use and playable World interaction
remain unfinished.

The water owner has its CPU animation body on the existing arrays and shared
Math profile. Its [comparison guide](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/water_animation/README.md)
records the finite raw-array/RGBA scope. The reached normal startup now registers
all nine effects and the menu invokes their real atlas-update path. The isolated
comparison does not establish GPU correspondence. [Notice/model ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/achievement-notice.md) is also
separate from notice and Item drawing.

[World rendering](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/world-renderer.md) remains a fixed inspection of a
constructed GAME World with leased CPU meshes and owned GL buffers. It does not
run the Player/World gameplay loop. The separate
[first-person camera](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/first-person.md)
reads genuine Player state and late App Settings/World fields; finite geometry
can consume those matrices. Normal App h/i publication and the admitted source
frame path now run; complete frames remain unfinished. [Lighting](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/light-propagation.md),
[Player publication](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/player-publication.md), [World queries](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/queries.md),
[storage](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/storage.md) and [saving](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/saving.md) have their own
source-order and lifetime contracts. [Input attachment](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/player-input.md)
retains the real MovementInput owner and live Settings bindings.

[Crafting](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/inventory/crafting.md) owns the concrete inventory, grid/result
and Slot graphs. [Registry](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/block/registry.md) and [Item](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/registry.md)
classes retain shared identities and initialization prefixes. [SavedData](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/saved-data.md)
keeps named MapData, ID counters and mutable color handles separate from Store
and WorldInfo lifetimes.

The [RenderEngine](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/render-engine.md) separates CPU constructor/font state from actual Display resources.
[Biped construction](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/biped-construction.md) shares concrete model geometry without aliasing Notice's owner.
Both retain their scoped native/original comparisons. At checkpoint `37dc83f`,
the hosted Windows/GCC/Clang matrix also compiles the resource lookup probes and
passes four pure observer checks per compiler. The separate earlier native
producer and retained seven-row Windows CPU original result keep their own
source/admission scope. Supplied-original profiles and later startup source
proposals are outside that hosted result. The newer normal startup now adopts
the real App resources; its scope is recorded separately above.

The [OpenAL backend](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/audio-backend.md) owns real devices, caches and
workers; [sound resources](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/sound.md) retain streams and decoder state.
Normal source startup binds the real SoundManager and scans local resources.
Original device correspondence and complete gameplay audio remain unfinished.
The shared simulation and server graph initializes no graphics or audio device.
See [dependencies](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/dependencies.md) for source pins and notices.

Complete World time/block scheduling, Map tracking and terrain updates,
remaining wake/hurt/GUI operations and dynamic World drawing still prevent a
playable client. Dedicated-server startup and ticking remain separate work.
[Test scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md) distinguishes the current full integration
from earlier full matrices and isolated module comparisons.

<a id="save-unload-and-retirement"></a>
<a id="normal-generator"></a>

The [former architecture page](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/history/wiki-architecture.md) retains earlier
technical checkpoints, including [save, unload and retirement](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/history/wiki-architecture.md#save-unload-and-retirement)
and the [Overworld generator](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/history/wiki-architecture.md#normal-generator).


## MobSpawner tick continuation

The [Spawner tick](Spawner-ticks) obtains its defining Entity/Registry context
from the actual Tile classes independently of mutable World fields. It creates
fresh named candidates, uses the candidate's actual Class for the pooled-bounds
population query, then enters existing pose, eligibility and publication methods.
Normal false insertion still reaches effects; later failure retains earlier
publication. Four attempts can publish, and each performs a new population query.

The separate Living `ls.V()` method uses own Gaussian/float draws and the
velocity-times-ten offsets. It does not substitute death particles or natural
postspawn. A failed Spawner child owns its temporary candidate, evaluated World
and exact reached callback receipt until retirement. Client cleanup retires
Spawner and Furnace children before their World graphs. Value counters are
consumed once before another Timer tick replaces the diagnostic record.
Original direct-tick observations, authored native controls and SDK gameplay
retain their separate scopes.
