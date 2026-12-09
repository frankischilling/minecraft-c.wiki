# Build and tests

## Compiler caches by test shard

Each hosted Linux and Windows test shard now saves its own compiler
archive. The first build can seed that archive from the older shared
cache. Later builds can reuse objects from the shard's own tests as well
as common runtime objects. In the final run, all 15 build jobs restored their
shard-specific archive. The former shard 2 through 5 jobs recorded 12 to 20
misses each, down from 102 to 151 in the earlier shared-cache run.
[Final compiler statistics](https://github.com/frankischilling/minecraft-c/actions/runs/48306100644) [Build and cache rules](https://github.com/frankischilling/minecraft-c/blob/83f09d5a1a68fd49439bd0561f2e6061f1fed293/docs/building.md)

## Build validation

The World-tick fixture writes each assembled Region once. Eight paired
Windows Release runs went from 3.56 s to 0.76 s at the median. All 28
Region files matched across both implementations and on WSL. The Windows
storage test confirms that a refused replacement preserves the file and
cache, then succeeds after the open handle closes.
[World-tick fixture results](https://github.com/frankischilling/minecraft-c/blob/a4462369152a1f2b03ce4ba382f0e14bd78cc5d1/docs/testing.md#world-tick-fixture-region-writes)

GCC 15.2 now builds the default Release target on WSL with compiler warnings
treated as errors. The public suite passed all 1,392 tests with Xvfb and a
private `en_US.UTF-8` locale. The OpenGL source-list test passed 65,707
checks. An authored scene also exercised both Button release paths, two
saves and World reselection with matching circuit cells and Player data.
[Release and locale setup](https://github.com/frankischilling/minecraft-c/blob/c4664e07cd51d04462798019b09d2e7b56aea9ea/docs/building.md)

On GCC Release, the scalar Display matrix fallback could choose different
NaN payloads depending on instruction operand order. It now keeps the
left payload when both operands are NaNs. The rounded operation still
sets the exception flags, and finite matrices use the existing packed
path. [Matrix replay checks](https://github.com/frankischilling/minecraft-c/blob/c4664e07cd51d04462798019b09d2e7b56aea9ea/docs/performance/chunk-rendering.md#packed-matrix-replay)

The optional 289-Chunk lighting check replays 40 recorded constructor clock
inputs. Windows and WSL runs matched all four Chunk snapshots and emptied
the startup-grid light queue in 801 drain calls. [Startup-grid snapshots](https://github.com/frankischilling/minecraft-c/blob/5af1523c62670b418d1eae41a146a810f03d19cf/docs/world/light-propagation.md#repeatable-startup-grid-snapshots)

Linux runners with at least 80 GiB free link sanitizer executables with
uncompressed debug sections. Across eight WSL2 pairs, relinking 16
executables took 5.96 seconds at the median, down from 6.65. Total output
grew from 1,351 to 1,478 MB. Decoded debug data and source file, line and
column lookups matched. [Linux linker measurements](https://github.com/frankischilling/minecraft-c/blob/87e35fa4788fb9bf88139315bb0fa83c2d55d321/docs/performance/ci-storage.md#debug-section-compression)

Reusing verified source paths reduced median validation time from 6.71 to
4.16 seconds across six Windows pairs. The same manifest entries and
file digests passed. [Source binding measurements](https://github.com/frankischilling/minecraft-c/blob/53fd4f9c75d07e7af6f729a2208eb943de88d78e/docs/performance/ci-storage.md#source-binding-checks)

On WSL, validation of three generated terrain saves fell from 519–626 ms
to 94–108 ms. The scans returned identical Chunk coordinates, compressed
payload hashes and non-Air counts. [Saved terrain measurements](https://github.com/frankischilling/minecraft-c/blob/53fd4f9c75d07e7af6f729a2208eb943de88d78e/docs/performance/reference-readers.md#saved-terrain-validation)

## Windows test builds

Each Windows shard builds the native programs used by its tests. The five
plans together cover the complete default build. These jobs each linked
171–195 executables, down from 742 per job. The median hosted Windows build
step went from 3:16 to 2:10 across the two runs. Exact test names and results
matched across all 1,414 tests, with zero skips. All 16 jobs passed on
d6db4260. [Build rules](https://github.com/frankischilling/minecraft-c/blob/d6db42602ae0bd0406f61cf006b3a262e4b2bb15/docs/testing.md#windows-test-build-targets) · [Baseline](https://github.com/frankischilling/minecraft-c/actions/runs/47174905773) · [Sharded builds](https://github.com/frankischilling/minecraft-c/actions/runs/47178893951)

## Linux test builds

Linux jobs now build the executables used by their CTest shard. Ninja's linker
rules identify them, and the five plans together cover the full default build.
Each hosted Linux job linked 178–195 executables, down from 741. The median
GCC build step fell from 231 to 66 seconds and Clang fell from 195 to 47 seconds.
Across the two runs, total workflow time went from 8m 46s to 7m 20s.

All 16 jobs passed on ee71da8a. Each Linux compiler ran the same 1,475 tests
and MSVC ran the same 1,414. Test names and results matched in every shard,
with zero skips. [Build plans](https://github.com/frankischilling/minecraft-c/blob/ee71da8a6a5dc77b03a025c586c3ac7d6fc99c22/docs/performance/ci-storage.md#executables-per-shard) · [Baseline](https://github.com/frankischilling/minecraft-c/actions/runs/47193432391) · [Sharded builds](https://github.com/frankischilling/minecraft-c/actions/runs/47197466746)

## Graphics replays on WSL

The cloud, first-person hand, HUD and chat display fixtures run OpenAL Soft's
null mixer at normal priority. The previous wrappers rejected a scheduling
warning on WSL without RTKit. All four display checks and the CPU chat check
passed with ASan and UBSan while the parent environment requested real-time
priority. Before and after the cloud fix, the same executable produced
identical 72 state rows and 72 vertex batches. The fixture still admits the
expected no-capture warning and rejects unexpected stderr.

All 16 hosted jobs passed. [Fixture configuration](https://github.com/frankischilling/minecraft-c/blob/0fa8c91722cf877997bde33ce95261a4b8b5986e/docs/client/clouds.md) · [Hosted CI](https://github.com/frankischilling/minecraft-c/actions/runs/47208103880)

## Single-player checks and frame timings

During the 289-point source-owned startup replay, median time in light
drains fell from 1.795 to 1.760 seconds. Five of eight pairs were faster.
The four saved snapshots, light queue, 801 drain calls and provider counters
matched. [Lighting measurements](https://github.com/frankischilling/minecraft-c/blob/0e8389e3cdaf47c05d7a345e29b809ae66ba592b/docs/performance/far-terrain-frames.md#light-propagation-neighbor-reads)

Two later Windows Release trials were dropped. Borrowing a Chunk for
read-only lighting increased the fixed-drain median from 5.05 to 5.49 ms.
Reusing positive presence lookups increased median saved-light time across
a Chunk boundary from 141.38 to 146.33 ns. Both trials matched their checked
work and results. [Trial measurements](https://github.com/frankischilling/minecraft-c/blob/8b43214aeb9c0c3a8f016a77009562b53deb9841/docs/performance/far-terrain-frames.md#chunk-owner-access-trials)

Reusing Z coordinates in the 16×1×16 gravel noise grid reduced median time
from 18.65 to 12.17 µs per call in eight Windows pairs. Median unpublished
Overworld generation moved from 1.750 to 1.684 ms. Chunk output hashes and
Random states matched. The exact revision also matched 867 numerical
requests against each supplied original JAR. [Noise measurements](https://github.com/frankischilling/minecraft-c/blob/0e8389e3cdaf47c05d7a345e29b809ae66ba592b/docs/performance/noise-sampling.md#gravel-surface-sampling)

Four Far-view pairs using both changes completed their focused intervals.
Median FPS moved from 53.39 to 54.18 and frame p99 rose from 41.89 to
43.00 ms. Each candidate generated fewer Chunks. The fixed-work tests
give the CPU measurements for the two paths.

Inlining surface Random draws and current-row base terrain cursor steps
reduced thread cycles by 4.2–6.7% for 289 native ChunkProvider generations
in two Windows Release cohorts. The 500-Chunk numerical benchmark used
12.0–14.1% fewer cycles. Chunk arrays, density and Random state matched.
[Terrain generation measurements](https://github.com/frankischilling/minecraft-c/blob/25e7d48866fae112f3929dc44acb44da33c6ff7b/docs/performance/far-terrain-frames.md#surface-draws-and-base-terrain-cursor)

Borrowing the ready Block opacity array and the Chunk's Block bytes
during local heightmap and skylight setup reduced native generation thread
cycles by 19.4% in eight Windows Release pairs of 289 Chunks. Chunk output
matched. The instrumented local pass moved from 177 to 33 ms at the median.
[Chunk finishing measurements](https://github.com/frankischilling/minecraft-c/blob/e50dbd38e80300a8d56b9c5307a45adf0b15be28/docs/performance/far-terrain-frames.md#opacity-reads-during-chunk-finishing)

Four Far-view pairs used the same save and two seconds of warmup.
Median FPS was 40.26 before and 40.31 after.
Median p99 moved from 72.72 to 70.64 ms, with
two pairs improving. Generated Chunk counts varied within each pair.

Selecting signs directly for general Perlin gradients reduced median
paired Windows thread cycles by 46.6% for density grids and 14.8% for
native Chunk generation. All checked outputs matched across the pairs.
WSL Release density time fell by 10.4% with Clang and 54.1% with GCC.
[Density measurements](https://github.com/frankischilling/minecraft-c/blob/37a0e5ca9eff9ca718c9e080c20b1bb989f27975/docs/performance/noise-sampling.md#gradient-signs-in-general-perlin-grids)

Four Far-view pairs completed from the same authored save and camera. Median
FPS moved from 39.47 to 39.57, and median p99 from 77.86 to 73.25 ms. p99
improved in 2 of four pairs. The median longest frame rose from 94.97 to
109.15 ms. The generated Chunk counts per pair were 22 → 25, 21 → 20, 33 →
30, 25 → 34.

Ready Block reads and captured water IDs reduced thread cycles by 19.5%
in eight Windows pairs of 289 native Chunk generations. WSL Clang Release
used 28.3% less thread time for the same generation workload. Chunk arrays,
density and Random state matched.
[Generation measurements](https://github.com/frankischilling/minecraft-c/blob/c90e15447da4b800b94c2dafc5f0294dcbb5ef86/docs/performance/far-terrain-frames.md#ready-block-reads-during-chunk-generation)

Both Far-view cohorts completed all eight runs from the same authored save
and camera. The first moved from 43.15 to 40.92 FPS at the median, with
median p99 moving from 63.67 to 72.11 ms. With matching link order and
reversed starting order, the repeat moved from 47.54 to 48.61 FPS with
median p99 moving from 57.20 to 54.66 ms. Host CPU use ranged from 75–86% in
the first cohort and 50–74% in the repeat. Generated Chunk counts varied
within the pairs.

Two Far-view traces at c90e1544 showed different causes for the longest
frames. One spent 33.84 ms in terrain population. The other combined a
28.92 ms autosave with a 40.76 ms light drain. The lighting arithmetic trial
matched the output checks, and the pinned repeats showed no clear gain. The
fully rebuilt client had lower FPS in three of four pairs, so the trial was
reverted. The benchmark now rejects an invalid executable path before starting
the run. [Timings and work counts](https://github.com/frankischilling/minecraft-c/blob/19865659e689bcf00fbd477cabf66d3f6f820565/docs/performance/far-terrain-frames.md#world-tick-attribution-after-the-generation-changes)

Far terrain generation reached the old 64 MiB vertex cache limit and
reuploaded about 65 MiB in each of two slow frames. With a 128 MiB limit,
the instrumented runs peaked at 99.7 MiB resident and recorded zero evictions.
Across four uninstrumented Windows pairs, median FPS rose from 30.83 to
45.31 and p99 frame time fell from 143.82 to 46.97 ms. The fixed device
check matched framebuffer and draw-work hashes at both limits.
[Far terrain measurements](https://github.com/frankischilling/minecraft-c/blob/a72c2fee8cb880e92591e73070b7b569e42acb32/docs/performance/far-terrain-frames.md#opaque-terrain-vertex-cache)

The vertex cache now allows 160 MiB. In three Windows comparisons on the
25-second Far water crossing, the median longest frame fell from 75.85 to
46.20 ms and median p99 fell from 36.34 to 30.83 ms. Average FPS stayed near
59. The extra 32 MiB is allocated as needed. A fixed replay matched
framebuffer hashes, pixel coverage and draw order at both limits.
[Traversal and fixed replay measurements](https://github.com/frankischilling/minecraft-c/blob/193abd0c93f863c3c01853f2b9c74f187ab682d6/docs/performance/far-terrain-frames.md#vertex-cache-budget-during-traversal)

During the Far water crossing, each autosave wrote 24 Chunks. Median
autosave time was 13.33 ms, including 6.66 ms in deflate calls and 0.32 ms
in Region commits. Batching the final deflate links cut fixed codec time
by 3.2% and Region rewrite time by 0.7%, with matching compressed output.
Live autosave medians stayed near 13.44 ms across the comparison.
[Autosave and codec measurements](https://github.com/frankischilling/minecraft-c/blob/70596ccec5308b1d3f890b6363fd776045d09f1f/docs/performance/far-terrain-frames.md#autosaves-during-far-traversal)

The ambient-occlusion neighborhood trial cut fixed filled and surface
section compile time by 12.5% and 5.7%, respectively. Vertex and draw
proofs matched. All three 60-second baseline runs completed. The three
trial runs stopped after the water crossing at known mob behavior gaps,
so the runtime trial was reverted. The late Block-array failure test
records both preceding flag writes and the reached failure site.
[Section and endurance measurements](https://github.com/frankischilling/minecraft-c/blob/c405346092a8784b1256477aab72b642e68d7a54/docs/performance/chunk-rendering.md#ambient-occlusion-flags-inside-one-chunk-trial)

Interrupted frame runs now retain their reported World tick count, water
crossing and cleanup in `run.json`. Three previously captured route failures
replayed through the driver retained 561, 599 and 619 ticks.
[Frame observer diagnostics](https://github.com/frankischilling/minecraft-c/blob/d1f4792a0d6c322bf31e039933719eaab8ab03b7/tests/benchmarks/client_frames.md#saved-world-client-frames)

HUD rectangles now use the bounded Tessellator quad writer with a
live scene. In the saved-world test, median preparation for 23
rectangles fell from 6.7 to 3.7 microseconds per frame. Whole-frame
timings varied. The authored default HUD and sleep overlay PNGs
matched byte for byte, along with Tessellator and blend checks.
[HUD measurements](https://github.com/frankischilling/minecraft-c/blob/b80589511ac9a86c56eaf812f07b6a6f839a668b/docs/performance/saved-world-frames.md#hud-rectangle-preparation-and-vignette-timing)

On llvmpipe, the saved-world client spent 5.87 ms in Display.update,
including 5.73 ms in swap. A diagnostic finish moved 5.44 ms of waiting
ahead of swap. The event transport now skips native dispatch scans when
it has no listener work. With 2,048 unread records, the fixed-work
retention test went from 7.88 to 0.029 microseconds per empty call.
Frame/Canvas retry, SDK transport and four Iron Door runs passed.
[Display timing and event queue results](https://github.com/frankischilling/minecraft-c/blob/946b05f1592b60ce904d5080180b702fc2bf7082/docs/performance/saved-world-frames.md#where-displayupdate-spends-its-time)

Mesa llvmpipe now uses ordinary terrain replay to avoid the late first
grouped terrain draw, which took 150–158 ms in the saved-world test.
Settled FPS rose from 84.45 to 89.67, and frame interval p99 fell from
14.16 to 13.39 ms in seven qualifying triplets. The unchanged repeat
ran at 86.10 FPS. The Display checks matched framebuffer bytes and
graphics state, and all six Iron Door runs passed the press, scheduled
release, save and reload.
[llvmpipe terrain replay](https://github.com/frankischilling/minecraft-c/blob/74a2ce3048f883634d5dcda98166a8ffcc3a92b5/docs/performance/chunk-rendering.md#terrain-replay-on-llvmpipe)

Two terrain replay cache trials matched the framebuffer and submission
checks, with mixed frame times. Both were reverted. On the restored renderer,
an authored 20-second Far run crossed water and completed all 400 World
ticks at 58.89 FPS. A 60-second attempt stopped at the Spider attack path
after 584 ticks. [Terrain replay measurements](https://github.com/frankischilling/minecraft-c/blob/6874f622bc4e8a937dc84671ee3d20fa89dcdca7/docs/performance/chunk-rendering.md#terrain-replay-cache-trials)

Interior saved-light reads now share a validated Chunk plane. In the
499-region fixed drain, median time fell from 1.440 to 0.826 ms with the
same 37,924 GETs. The changed-light boundary case matched all 1,536
ordered callbacks and was 0.61% slower at the paired median.
[Lighting measurements](https://github.com/frankischilling/minecraft-c/blob/f982d1b4b9297e2404cd1b607fc744fa164263e6/docs/performance/far-terrain-frames.md#interior-saved-light-neighbors)

Reusing NBT validation scratch reduced fixed validation time by 18.2% and
paired Region write time by 0.65%. Region bytes matched outside the timestamp
sectors. Keeping successful Chunk acquisition diagnostics reduced median
random Block tick time from 0.973 to 0.831 ms on air and from 0.918 to
0.837 ms on stone. The two executables passed the same 15 native controls.
[Save validation](https://github.com/frankischilling/minecraft-c/blob/f053f57aeadedd12cc68dcc1b29846f49aa2d010/docs/storage/nbt.md#compound-name-validation) · [Random Block ticks](https://github.com/frankischilling/minecraft-c/blob/f053f57aeadedd12cc68dcc1b29846f49aa2d010/docs/performance/far-terrain-frames.md#chunk-acquisition-diagnostics-during-random-block-ticks)

Windows native path preparation took about half as long in paired one-Chunk
saves using stored UTF-16. Whole-save times varied. Separate measurements put
snapshot assembly at 28–30 µs on first save and 6–9 µs on rewrite.
[Windows save path measurements](https://github.com/frankischilling/minecraft-c/blob/6db82348a98af5b443fbd106a72117fa7495f411/docs/world/save-handler.md#windows-native-path-preparation)

The changed-light drain at x=15/16 ran 7.9% faster at the paired median.
All twelve pairs matched the 43,465 GETs, 1,536 ordered callbacks and light
planes. The short-plane controls retain the original +Z failure on both
sides of the world origin.
[Boundary light measurements](https://github.com/frankischilling/minecraft-c/blob/5d46d1ec066a49449e88782ba7dc27df7ab9b358/docs/performance/far-terrain-frames.md#saved-light-reads-at-x-boundaries)

Propagation now reuses the resolved plane at Z boundaries. The Z-only
changed-light drain was 10.4% faster, and the mixed X/Z drain was 5.9%
faster at the paired median. Both matched all 1,536 ordered callbacks and
the light planes in all twelve pairs. The unchanged drain stayed near its
same-executable repeat.
[Z-boundary and mixed drain measurements](https://github.com/frankischilling/minecraft-c/blob/b1edf39d7140485ab00e7ad6244e9d5312e72bfc/docs/performance/far-terrain-frames.md#saved-light-reads-at-z-boundaries)

Sky exposure now uses one recent Chunk lookup for presence and GET.
The 499-region unchanged drain ran 17.2% faster at the paired median.
The mixed changed-light drain ran 7.6% faster. Both kept the same logical
GET counts and light planes, and the changed-light drain kept callback order.
[Sky-exposure measurements](https://github.com/frankischilling/minecraft-c/blob/28bb04d1942ac81ff03db2045f67248216232d8d/docs/performance/far-terrain-frames.md#sky-exposure-on-a-recent-chunk)

Recent columns now reuse the Chunk for the blank check, and sky-light
rechecks can read the saved nibble from the Chunk used for height. Windows
Release drains ran 6.0% faster for unchanged light and 6.9% faster for
mixed changed light at the paired median. The mixed case kept the same
42,620 logical GETs, 1,536 ordered callbacks, light planes and Random
state.
[Column and recheck measurements](https://github.com/frankischilling/minecraft-c/blob/8d567bb7cfe77a18f864bffddd1f2a0b3eb07ec5/docs/performance/far-terrain-frames.md#column-checks-and-sky-light-rechecks)

Sky propagation now uses the Chunk already found for the center light
read to check height and sample six neighbors inside that Chunk. The
unchanged-light drain fell from 0.620 to 0.372 ms on Windows Release.
Paired elapsed medians fell 3.3–4.7% across the three changed-light
workloads. Logical GET counts, callback order, and light planes matched.
[Center Chunk measurements](https://github.com/frankischilling/minecraft-c/blob/37badfb8a2c5ed7a47fcbd00a7cef2c6dbbe2181/docs/performance/far-terrain-frames.md#center-chunk-reuse-during-sky-propagation)

Recent light writes keep the same Chunk lease through callbacks.
RenderGlobal computes wrapped section coordinates with fewer divisions.
Windows Release changed-light drains ran 3.1–4.5% faster at the paired
median and matched the callback order and light planes.
[Changed-light measurements](https://github.com/frankischilling/minecraft-c/blob/7079291de038a6fc5562a7b83e2083a55b4a20a3/docs/performance/light-callbacks.md#recent-light-writes-and-section-marking)

The connected Leaves workload now skips writing successful Registry
diagnostics while reading the live Block names. Median time fell from
72.877 to 51.606 µs per call. All six Windows Release pairs were faster
with matching Chunk and scratch data, events, and Random state.
[Leaves measurements](https://github.com/frankischilling/minecraft-c/blob/7079291de038a6fc5562a7b83e2083a55b4a20a3/docs/performance/random-block-ticks.md#named-block-reads-during-leaves-ticks)

On MSVC, Perlin corners share the six coordinate operands for the
current masked Y cell. Density sampling took 20.7% less time at the
paired median, and native ChunkProvider generation took 3.7% less.
Chunk planes, density, climate and Random state matched. GCC and
Clang use the per-corner selector. The GCC retest matched the previous
sampler within 0.1% on both density and numerical generation medians.
[Noise measurements](https://github.com/frankischilling/minecraft-c/blob/8111709227616fbc269401a8b16feeb234a69e85/docs/performance/noise-sampling.md#reusing-operands-at-perlin-corners)

Scheduled membership computes the same wrapped hash with unsigned
arithmetic. The two fixed 1,001-record queues drained 5.54% and 5.65%
faster at the paired median, preserving removal order and the saved
identity of the final record.
[Queue measurements](https://github.com/frankischilling/minecraft-c/blob/8111709227616fbc269401a8b16feeb234a69e85/docs/world/scheduling.md#scheduled-key-hashing)

The retained display-list command limit is now 256 MiB. The earlier cap
stopped a Far run with 127.9 MiB of live commands. The rebuilt client passed
a ten-second interval after 65 seconds of warmup, advanced 200 World ticks
and generated 69 Chunks during measurement.
[Command storage checks](https://github.com/frankischilling/minecraft-c/blob/749deaa24d025d69ba571e87d8c9e68f365366f2/docs/performance/far-terrain-frames.md#retained-display-list-commands)

When a native frame observer exits unsuccessfully, the runner keeps both
raw streams and reports the exit status and any recorded frame error. A
Player, Mob, Item or Falling Sand tick failure can now include the Entity
method, error status and failing operation. The runner still rejects the
interval. [Observer checks](https://github.com/frankischilling/minecraft-c/blob/aa299bcda0c222077687310f3c3b030df970de81/tests/benchmarks/client_frames.md)

Render update failures now report the chunk compile site, render pass, block
ID, world coordinates and any retained block-renderer child. The observer also
reports native failures during world entry. In the authored Windows control,
block 51 at (1, 65, -1) stopped world entry and the process cleaned up
normally. The companion scene completed the focused measurement.
An extended Far replay also stopped during warmup on block 51 at
(-126, 64, -28). The saved records before and after the run both contained
Air at that cell.
[Client frame diagnostics](https://github.com/frankischilling/minecraft-c/blob/cfdae6883b4adbb936b7fa040fc3fbf5352ee8ad/tests/benchmarks/client_frames.md#saved-world-client-frames)

The pinned x86-64 zlib build compares 16 bytes at a time with SSE2.
Median paired compression time fell 6.1% on 256 client-generated Chunk
records. In twelve pairs, the first full 512-Chunk save fell from 352.62
to 318.45 ms at the median. The saved region bytes matched outside the
timestamp sectors. [Compression and save measurements](https://github.com/frankischilling/minecraft-c/blob/62e00835b6b0a06e7997c33acf4dec138e8a0921/docs/storage/compression.md#native-match-comparison)

Six Far pairs used one unchanged executable and switched only the match
comparison. Median time on frames that crossed the 40-tick autosave
boundary fell from 47.95 to 40.77 ms. Across all frames, FPS went from
49.62 to 49.21, p95 fell from 36.86 to 36.08 ms, and p99 rose from 50.92
to 53.88 ms. Each path completed 1,200 World ticks.

A later Far trace measured five autosaves after 90 seconds of warmup.
Deflate took 29–43 ms per save and accounted for 56% of total save time.
The revised x86-64 codec reduced median paired compression time by 9.7%
on 423 Chunk records from that run. It matched stock zlib on all 5,127
streams. Full 512-Chunk writes and first rewrites took 6.2% and 8.4% less
time at the paired median. The second rewrite was 2.9% slower, with six
wins and six losses. Region bytes matched outside timestamp sectors.
[Compression checks](https://github.com/frankischilling/minecraft-c/blob/d218e4b33eed40047db928a98c906b6f44be29e3/docs/storage/compression.md#hash-chain-filtering-and-sliding)

Four Windows pairs linked both codec versions in the same position and
replayed copies of the same save. At four matched World times per run,
each autosave wrote 24 Chunks. Median autosave time fell from 38.68 to
33.34 ms and median deflate time fell from 24.94 to 21.43 ms. Median FPS
moved from 38.21 to 39.02 and p99 frame time fell from 65.88 to 58.59 ms.
An earlier three-pair replay with different link layouts also measured
shorter saves, with lower FPS and higher p99.

SSE2 Adler-32 reduced zlib decode time by 23�27% across three sets of
Chunk records. Full 512-Chunk writes and rewrites took 4.4�4.7% less
time at the paired median. Scalar and SSE2 streams matched on each
platform, and saved region bytes matched outside timestamp sectors.
[Checksum and save measurements](https://github.com/frankischilling/minecraft-c/blob/a1d978539dc29790b18e86440f3457485b7eb823/docs/storage/compression.md#adler-32-checksums)

Batched hash links for repeated bytes cut encode cycles by 20.7% on 423
settled Far-view Chunk records. Three full 512-Chunk save passes took
26.9% to 30.3% less time at the paired median. Windows Release and
WSL Clang with sanitizers matched 9,687 streams against stock zlib.

Median Far-view FPS moved from 37.31 to 39.74 and median p99 from 86.82 to
73.80 ms over four pairs. Generated Chunk counts and host CPU use varied.
Profiled autosaves used 4.8% fewer main-thread cycles at the paired median.
One autosave still took 78.29 ms.
[Save and frame measurements](https://github.com/frankischilling/minecraft-c/blob/65d4a8b36c7cae86c5d39fc676b7c66cccd23b12/docs/storage/compression.md#hash-updates-for-repeated-bytes)

Batching constant-byte runs inside other zlib matches reduced encode cycles
by 31.2% on 423 settled Far-view Chunk records. A two-byte check skips
probes on nonconstant matches. Periodic-input cycles were 8.3% below the
pre-batching encoder in the final paired run. The 512-Chunk write and
two rewrites used 15.8% to 21.8% fewer cycles. Windows Release and WSL
Clang with sanitizers each matched 16,287 compressed streams against
stock zlib. [Codec and save measurements](https://github.com/frankischilling/minecraft-c/blob/e1d568ba55b4c40c4058cf14e637dfb9ff953562/docs/storage/compression.md#constant-byte-runs-inside-other-matches)

On the final build, 30 profiled autosaves of 24 Chunks reduced the elapsed
median from 16.37 to 14.79 ms. The longest candidate autosave took
20.88 ms. In four ordinary Far-view pairs, median FPS went from 51.82 to
53.50 and p99 went from 47.71 to 46.93 ms. Frame results varied
between runs as host load and active terrain work changed.

In two Far-view profiles, ore placement used about 60% of terrain
population time. Height and light queries now reuse the provider's validated
recent Chunk. Ore and clay prepare mutation diagnostics on
writes and failures. The 289-Chunk startup replay used 4.1% fewer
thread cycles at the paired median, with all eight pairs faster.
[Timing and replay data](https://github.com/frankischilling/minecraft-c/blob/cef4c6bc91a91af0f6283c9f4d6043af69f025ee/docs/performance/far-terrain-frames.md#height-and-lighting-queries-during-ore-writes)

In four ordinary Far-view pairs, median p99 frame time moved from
41.08 to 38.97 ms, with a lower p99 in three pairs. Median FPS
moved from 53.68 to 53.92. Generated Chunk counts varied.

Quiet block writes can reuse a canonical retained diagnostic when the
reached hooks and height check preserve it. The rebuilt Windows Release
code used 5.0% fewer thread cycles at the paired median and improved in all
six 289-Chunk startup replays. Each replay matched 3,395 checks, 801 light
drains and four Chunk snapshots.

Four live Far-view pairs moved median p99 from 37.88 to 36.08 ms and median
FPS from 54.47 to 54.41. Median p95 fell from 29.60 to 28.61 ms and was lower
in every pair. All 16 hosted jobs passed on the verified draft merge tree.
[Benchmark and test details](https://github.com/frankischilling/minecraft-c/blob/32df909e4f6959741e98dcb3edf083f31bd70a21/docs/performance/far-terrain-frames.md#retained-diagnostics-during-population) [Hosted run](https://github.com/frankischilling/minecraft-c/actions/runs/47315512460)

Block GETs inside an active acquisition can reuse its World hold.
The fixed startup replay used 6.7% fewer cycles at the paired median.
The earlier rebuilt live comparison linked the frozen baseline archive
in both arms. The verified Far-view rerun measured median p99 of
47.90 and 56.90 ms as host load and generated work varied.
[Verified benchmark details](https://github.com/frankischilling/minecraft-c/blob/e0b0cc752834418262527ed20ae185dd80430339/docs/performance/far-terrain-frames.md#recent-chunk-lookups-during-block-reads)

The isolated empty pending Chunk check used 35.6% fewer cycles at the
paired median. The corrected Far-view comparison measured 46.45
and 49.02 median FPS, with p99 of 56.90 and 50.27 ms.
[Verified benchmark details](https://github.com/frankischilling/minecraft-c/blob/e0b0cc752834418262527ed20ae185dd80430339/docs/performance/far-terrain-frames.md#empty-pending-chunk-validation)

Light propagation now reuses the Chunk resolved by saved light for the
immediate Block read. The changed-light drain used 25.7% fewer cycles
with the same light planes and callback order. Both Far-view cohorts
and the 289-Chunk startup replay are recorded in the benchmark.
[Benchmark and test details](https://github.com/frankischilling/minecraft-c/blob/e0b0cc752834418262527ed20ae185dd80430339/docs/performance/far-terrain-frames.md#consecutive-saved-light-and-block-reads) [Hosted run](https://github.com/frankischilling/minecraft-c/actions/runs/47332595885)

Settled Far-view observations require the same resident Chunk keys, stable
map and insertion counts, and zero new misses, load attempts and generation
attempts during sampling. A two-second warmup rejected 177 saved Chunk
loads. The saved view qualified with 784 resident Chunks after 65 seconds,
and the generating view qualified with those keys after 90 seconds. Two
settled saved runs of the same binary measured 340.05 and 261.89 FPS at
30.9% and 47.4% host CPU use.

When native client maintenance has an empty pending set, the tick and
world preparation paths can retain the owned Chunk index after validating
the lifecycle and making both native calls. The Windows Release replay
with 289 resident Chunks used 44.2% fewer thread cycles at the paired
median across six pairs. The same-binary control varied by 0.6%.
A linked Far-view pair with 784 resident Chunks and 200 and 201 World ticks
reduced timed index rebuilds from 205 to 5. [Measurement and link receipts](https://github.com/frankischilling/minecraft-c/blob/384f5d04c99baba5b2df0840e8ceeac4acdf9c2a/tests/benchmarks/settled_frame_maintenance_windows.json)

In a settled 784-Chunk Far-view profile, spawning took 2.14 ms per tick
at the median and random Block ticks took 1.71 ms. World drawing
took 2.64 ms at the median per frame. The client advanced 200 World ticks
with 5,776,000 random Block samples and zero section compiles.

The scheduler now reuses checked arrays across inactive Block samples,
publishes the read count and position before a callback, then reacquires
both bindings. A native regression swaps the arrays during a Block tick.
Six Windows Release pairs on the mixed 361-Chunk snapshot used 28.1%
fewer thread cycles at the paired median. The same-binary control varied
by 9.6%. Air median time moved from 2.32
to 1.64 ms and stone from 2.19
to 1.49 ms. Results describe the scheduler
workloads. [Frame and scheduler measurements](https://github.com/frankischilling/minecraft-c/blob/7a661dd9eb04a4778c80061683274c8eabf23eae/tests/benchmarks/random_sample_batches_windows.json)

Two follow-up pairs used the same 784 resident Chunks and 200 World ticks
in both run orders. Median FPS moved from 340.57 to 343.68,
frame p99 from 8.30 to 7.65 ms, and tick-bearing p99 from
12.82 to 11.38 ms. The initial pair had lower FPS and lower p99.

World material lookup now reads the current ready Block table after the
actual Block lookup. The ordinary call initializes the complete diagnostic
when it returns. In six Windows Release pairs over 289 resident Chunks,
the paired median used 16.5% fewer cycles on air, 25.2% on stone and
18.2% on mixed Blocks. The point-Biome change stayed within
the observed same-binary variation. [Measurements](https://github.com/frankischilling/minecraft-c/blob/1957b306409ca5665b7991189a965398a85f1fc2/tests/benchmarks/world_material_lookup_windows.json)

The first Far-view pair had 240.77 and 193.63 FPS at
57.3% and 74.3% host CPU
use with WSL testing active. Two follow-up pairs ran in opposite orders after the local tests ended. The medians were
295.26 and 293.97 FPS, with frame p99 at 8.61
and 8.66 ms and tick-bearing p99 at 11.63
and 11.43 ms. Host CPU use was 42.8% and 44.5%.
Both pairs held the same 784 Chunks with zero terrain work. The first candidate interval
contained 201 World ticks and the other three contained 200. Frame p99 moved in opposite
directions across the pairs. Tick-bearing p99 decreased by 0.32 ms and 0.09 ms.
These runs leave an overall FPS gain unconfirmed.

The 18 focused sanitizer tests reused the same WSL binaries and passed
in 24.73 seconds after their source inputs were copied to the Linux
filesystem and checked against the worktree's SHA-256 hashes. The
material-success case took 5.36 seconds there and 175.87 seconds when
its source inputs were read from the mounted Windows drive.

World-frame admission clears each selection record at its reached pass,
saving 64,976 bytes of clearing on frames with no selection. The
empty-hand pose drops its 280,376-byte temporary allocation.
Six Windows Release pairs used 37.0% fewer cycles for frame
admission and retirement with a missing Display and 98.1% fewer
for hand pose through model-draw namespace refusal. Both fixed
measurements end before drawing. [Measurements](https://github.com/frankischilling/minecraft-c/blob/c68c6c32b24e28cb23f5c2a3d654feec9b96c386/tests/benchmarks/client_frame_storage_windows.json)

Two settled Far-view pairs ran in opposite orders with the same 784 resident Chunks and zero new terrain work. Each interval ran 200 World ticks and sampled 5,776,000 block positions. Median FPS was 234.91 to 235.83, frame p99 was 11.30 to 11.64 ms, tick-bearing p99 was 15.87 to 16.96 ms, and p99 on frames without a World tick was 7.24 to 6.98 ms. Tick-bearing p99 rose in both pairs and p99 without a World tick fell in both. Host CPU use was 62.1% and 61.3%. The individual FPS changes were -2.67 and +4.51 and the frame p99 changes were +0.871 and -0.193 ms.

The Windows and Linux sanitizer checks cover the genuine frame prefix
and complete hand path. Windows also runs four aimed block profiles
and a loaded frame with no hit.

Flat and fancy clouds share one tessellator admission for each quad
that fits before an automatic flush. The existing draw boundaries and
duplicated backing words are preserved. The Windows Release fixed test
used 64.4% fewer thread cycles across six paired process
groups. Each sample wrote 786,432 quads without drawing. [Measurements](https://github.com/frankischilling/minecraft-c/blob/43e46f9ecdea68ad816534232c786a00ae9b1407/tests/benchmarks/cloud_quad_windows.json)

In the authored offscreen fixture, timing the complete cloud call gave an 11.4% reduction for fancy clouds across all six pairs and a 17.9% paired median reduction for flat clouds, with four of six faster. All 18 runs matched the 72 original state and final-batch records.

Two settled Far-view pairs ran in opposite orders and held the same 784 resident Chunks with zero new terrain work. Each interval ran 200 World ticks. Median FPS went from 310.24 to 314.18, frame p99 from 8.73 to 8.83 ms, and tick-bearing p99 from 11.66 to 14.49 ms. Host CPU use rose from 35.3% to 37.1%. The pairwise FPS changes were -0.34 and +8.21 and frame p99 changes were +0.195 and +0.017 ms.

Five focused tests passed in Windows Release and under Clang
sanitizers in WSL. The cloud comparison matched 72 states and 72
final batches.

First-person draw admission initializes the ordinary 2,064-byte parent
record. Child operations write the remaining 552,544 bytes of diagnostics
as needed. In six paired offscreen Windows Release runs, the full arm and
overlay pass used 20.5% fewer thread cycles and a dry overlay
with the GUI hidden used 60.8% fewer. Both workloads improved
in all six pairs. [Measurements](https://github.com/frankischilling/minecraft-c/blob/9b3faae80a9b8ee90d895eaf32fff2c0690ffebf/tests/benchmarks/first_person_diagnostics_windows.json)

All eight intervals held the same 784 resident Chunks with zero new terrain work. The first two Far-view pairs had unequal host load. CPU use across the host was 48.7 to 75.5%, while the observer used 9.81 to 10.03 process CPU seconds in the baseline and 9.13 to 9.39 in the candidate. Median FPS was 272.26 to 192.81 and frame p99 was 10.39 to 19.24 ms. Each interval ran 200 World ticks.

The repeat ran in opposite execution orders with 200 World ticks per interval. Median FPS was 271.11 to 303.30, frame p99 was 10.39 to 9.79 ms, and tick-bearing p99 was 12.98 to 13.14 ms. Host CPU use was 51.8 to 46.0%. The pairwise FPS changes were +12.74 and +51.63 and frame p99 changes were -0.047 and -1.158 ms. The closest-load pair measured 254.32 to 267.06 FPS at 57.9% and 57.7% host CPU.

Windows and Clang sanitizer tests cover the public detailed outputs
and a retained child failure through refused cleanup and retry.

Warm Biome table lookup used 55.8% fewer CPU cycles for one-element climate
input and 57.7% fewer for input from reused 256-element arrays across six
Windows Release pairs. The complete sample stayed within repeat-run variation.
The lookup checks include exact table cells and the original quiet-NaN
floating-point flags. [Sampling method and timings](https://github.com/frankischilling/minecraft-c/blob/8d95afb5dbe08f07199930f78ff0ecefee14dc47/docs/performance/client-frame-baseline.md#warm-biome-table-lookups)

During the settled Far-view spawning trace, 115,600 of 173,400
point samples reused raw climate (66.7%). The traced sequence took 54.7%
fewer CPU cycles with one-element buffers and 48.4% fewer with reused
256-element buffers across six Windows Release pairs. All runs matched
returned Biomes, climate bits and array suffixes. [Trace and timings](https://github.com/frankischilling/minecraft-c/blob/5a20ade3c7c126e65ae301c1dd1df3c60621dcec/docs/performance/client-frame-baseline.md#cost-within-spawning)

Upper-sky native draws fell from 169 to 2 in the settled Far scene. Total native draws fell from 505 to 338 per frame. The Display submits the first draw normally and packs the remaining independent triangles in source order. The original list commands remain available for inspection and fallback.

Alternating both paths within one Far process, the median upper-sky call went from 0.160 to 0.017 ms. The batched call was faster in 85 of 85 groups. Median host-frame time without a World tick went from 3.017 to 2.862 ms in that diagnostic run. The two uninstrumented FPS pairs moved by −62.51 and +30.26 with different host CPU loads. [Frame timings and draw counts](https://github.com/frankischilling/minecraft-c/blob/1ca25acf5448b603072a16e75a7ec4ae0fa13052/docs/performance/client-frame-baseline.md#upper-sky-draw-submission)

The authored framebuffer matched byte for byte. The full sky call matched all 48 recorded states with authored textures. Six focused tests passed in Windows Release and under WSL Clang sanitizers, and all 16 hosted jobs passed. [Measurements](https://github.com/frankischilling/minecraft-c/blob/1ca25acf5448b603072a16e75a7ec4ae0fa13052/tests/benchmarks/upper_sky_submission_windows.json) [Hosted checks](https://github.com/frankischilling/minecraft-c/actions/runs/47382792407)

Source matrix replay now evaluates finite rows with SSE2 and uses the existing scalar arithmetic for nonfinite operands. The guard preserves NaN payload selection. Matrix stacks and native draw order follow the same paths.

Six Windows Release pairs of authored section transforms used 44.4% fewer thread cycles at a fixed camera and 43.1% fewer with changing camera coordinates. Matrix bytes and floating-point flags matched. The live terrain replay median went from 0.478 to 0.472 ms, with 33 of 71 groups faster. Across the two uninstrumented Far pairs, FPS changed by -7.96 and +31.70, and frame p99 changed by +0.59 and -1.21 ms. [Method and results](https://github.com/frankischilling/minecraft-c/blob/fbbe3e64a50a4fec6e613c17caa0e0fd8ec90588/docs/performance/chunk-rendering.md#packed-matrix-replay)

Seven focused checks passed on Windows and under WSL Clang sanitizers. The authored device tests matched framebuffer bytes and 48 recorded sky states. All 16 hosted jobs passed. [Measurements](https://github.com/frankischilling/minecraft-c/blob/fbbe3e64a50a4fec6e613c17caa0e0fd8ec90588/tests/benchmarks/source_matrix_replay_windows.json) [Hosted checks](https://github.com/frankischilling/minecraft-c/actions/runs/47388481456)

Packing small NBT allocations into blocks cut parser CPU cycles by 15�19%
on saved Chunk records without the inflater and by 4.1% through the
zlib port. Loading 511 saved Chunks through the native World used 2.8%
fewer thread cycles at the paired median. Elapsed times varied.
[Load and parser measurements](https://github.com/frankischilling/minecraft-c/blob/d4e3db4fd75589838a70e9ba54bec2222a0b353a/docs/storage/nbt.md#small-allocation-blocks)

Dense region-cache buckets now complete reads and writes through growth
and resize. The regression exercises repeated lookups and flushes across
56 colliding and ordinary File keys. All 112 native close positions
matched the Java 17 map traversal for the fixture.
[Region cache checks](https://github.com/frankischilling/minecraft-c/blob/d218e4b33eed40047db928a98c906b6f44be29e3/docs/reference/region.md#colliding-file-keys)

Compact Chunk neighborhoods now use one bitmap pass above 512 entries.
Eighteen interleaved Windows Release samples put 4,096-entry validation at
15.14 µs, down from 392.09 µs. Dispersed controls varied by size and
continue to use the bounded hash validator when a key falls outside the
window.
[Cache validation measurements](https://github.com/frankischilling/minecraft-c/blob/b52dd9adf64b07a2d41c1988a8fcd36214d3f659/docs/performance/world-queries.md#compact-neighborhoods-above-512-entries)

Windows stream admission uses the CRT's handle query for regular disk
files and keeps the CRT check for other results. The Far-view trace
counted one session check per save and two per Chunk. All 49 checks still
run when a 24-Chunk save completes. Median classification time in the
fixed-file benchmark fell from 10.40 to 6.97 µs.
[Session input measurements](https://github.com/frankischilling/minecraft-c/blob/b52dd9adf64b07a2d41c1988a8fcd36214d3f659/docs/world/save-handler.md#windows-input-classification)

The Store checks open save handles without walking all retained Chunks.
With one save open in a 512-Chunk Store, checking the last handle fell
from 2.20 µs to 24 ns at the median. Full writes stayed near 0.33 seconds
for 512 Chunks. Region bytes matched outside the timestamp sectors.
Separate measurements attributed about 63% of elapsed time in that fixture
to zlib compression and 2.3% to copying the NBT tree.
[Save-handle measurements](https://github.com/frankischilling/minecraft-c/blob/4e1d85cbf31a5041e58d4fa822b0626bb79a453e/docs/world/saving.md#open-save-handles)

Immediate fluid ticks now use 424 bytes of local stack in Windows Release,
down from 5,464. The 125-cell water column and 1,089-Chunk startup finish
with the standard stack and match the enlarged-stack baseline controls.
The median paired time for the isolated Client cascade fell 15.0% across
twelve pairs. [Fluid regression and measurements](https://github.com/frankischilling/minecraft-c/blob/6c78168b5b64da159ac974d7207fad87242ba7d1/docs/world/fluids.md#reference-mapping-and-validation-limits)

Across six Far terrain-generation pairs, median FPS rose from 47.50 to
50.18, p95 fell from 40.06 to 37.67 ms, and p99 rose from 51.93 to 54.11 ms.
Four reversed-order pairs moved from 47.28 to 48.68 FPS, 41.10 to 40.03 ms
at p95, and 55.66 to 53.20 ms at p99. The builds retained different
numbers of generated Chunks. All three standalone framebuffer and region
header comparisons matched.

The provider validates live Chunk entries while filling its index. In eight
Windows Release pairs, the median paired rebuild took 32.0% less time at
289 entries, 44.5% at 784, and 66.0% at 1,369. Both builds took about 5.40
seconds for the 289-Chunk startup replay and matched all four Chunk
snapshots. [Index rebuild measurements](https://github.com/frankischilling/minecraft-c/blob/653d2c3923e35e1beb38c9bde1efb8643b432830/docs/performance/provider-cache-scopes.md#build-the-index-during-validation)

In six Far terrain-generation pairs, median FPS fell from 48.43 to 46.80 and
p99 fell from 57.39 to 56.25 ms. In four repeat pairs, FPS rose from 48.42
to 48.97, p95 fell from 40.55 to 37.23 ms, and p99 rose from 50.08 to
50.99 ms. The runs retained different numbers of generated Chunks.

Brightness reuses the checked Chunk and block index when the Registry
keeps the light sample at the same coordinates. Median paired brightness
time fell 10.2% and minimum-brightness time fell 8.0% over eight pinned
Windows Release pairs. The 950 ChunkCache reference rows and three
standalone framebuffer and save captures matched.
[ChunkCache measurements](https://github.com/frankischilling/minecraft-c/blob/afbfe79da1f004cade8ff3479cdf3ae4eb5a1e57/docs/performance/world-queries.md#reuse-the-block-location-for-brightness)

In two settled Far pairs, median FPS rose from 175.35 to 179.07, with
200 World ticks and zero Chunk updates in every run. Median p95 fell from
12.32 to 11.97 ms and p99 fell from 16.44 to 16.06 ms. Tail times improved
in one pair. Four terrain-generation pairs stayed near 48.3 FPS. Median p95
fell from 39.50 to 38.69 ms and p99 rose from 54.41 to 54.95 ms. The runs
retained different numbers of generated Chunks.

Culling publishes diagnostic progress when the walk finishes, including on
failure. Across twelve Windows Release pairs over 5,408 sections, median
paired time fell 4.8% with a fixed camera and 6.9% while sweeping. Visibility
and counts matched. Three standalone framebuffer and save captures also
matched. [Culling measurements](https://github.com/frankischilling/minecraft-c/blob/120501c0765a7d6d86fa0ceb3ce2f6f54c069a65/docs/performance/chunk-rendering.md#local-culling-counters)

Two Far pairs after a 68-second warmup completed 200 World ticks per
run with zero Chunk updates. Median FPS rose from 188.30 to 197.30.
Median p95 fell from 11.415 to 11.040 ms, and p99 fell from 15.05
to 14.42 ms. Both pairs improved. [Build and test run](https://github.com/frankischilling/minecraft-c/actions/runs/47107193548)

The 289-Chunk startup grid ran 20,992 ore placements and 12 accepted clay
placements in each timed run. Median placement time fell from 1.478 to
1.414 seconds. Creating and retiring a resident 3×3 ChunkCache fell from
1.843 to 1.804 µs at the median. Both builds produced the same framebuffer
and region headers in all three application captures.
[Population and cache measurements](https://github.com/frankischilling/minecraft-c/blob/2aa65abbccafad7f262d777722197a91150c4a5b/docs/performance/far-terrain-frames.md#population-arithmetic-and-renderer-cache-bindings)

The 289-Chunk startup grid with the source-owned cache active took 5.51
seconds at the Windows Release median, down from 5.78 in eight follow-up
pairs. Seven pairs improved. The four Chunk snapshots and all 801 light
drain calls matched.
[Chunk cache measurements](https://github.com/frankischilling/minecraft-c/blob/421bf416593729522844ad6d81f2e26fe8899369/docs/performance/provider-cache-scopes.md#nearby-chunk-validation-and-repeated-lookups)

A crowded vertex cache set can now use a spare buffer slot elsewhere.
In eight matched warm terrain runs, the median frame fell from 13.07 to
6.23 ms and the median timed run went from 160 MiB of cached vertex uploads
to zero. Framebuffer and submitted work hashes matched. On a second
workload with uploads forced every frame, the median fell from 31.55 to
28.76 ms at the same upload volume. [Terrain cache measurements](https://github.com/frankischilling/minecraft-c/blob/8941b18f4472a0f7a5903e27d83985a5dfeedc09/docs/client/world-renderer.md#spare-slots-and-vertex-copies)

Cached unlit vertex buffers now use 36 bytes per vertex, down from 48.
On an RTX 3060, eight paired textured terrain runs put the larger scene
within the 64 MiB cache budget. Its median frame time dropped from 88.61
to 15.36 ms, and p95 dropped from 122.68 to 23.46 ms. The median run went
from 56,304 budget evictions to zero. Framebuffer and submitted work hashes
matched across the pairs. [Textured terrain measurements](https://github.com/frankischilling/minecraft-c/blob/98c05922ed900e32a0169b56c65defa9e570a1fc/docs/client/world-renderer.md#compact-unlit-buffers)

In an authored terrain scene that exceeded the vertex cache budget, median frame time fell from 77.90 to 74.27 ms and median p95 from 102.23 to 89.13 ms across eight Windows Release pairs. Framebuffer and work hashes matched. Three smaller scenes gave mixed results. [Vertex cache measurements](https://github.com/frankischilling/minecraft-c/blob/7e7f51f8b415219f11176b79768f5ce4ee24eae1/docs/client/world-renderer.md#size-tiers-under-eviction-pressure)

A compact vertex cache index cut CPU time by 26�43% in the runs that
repeatedly rescanned the oldest slot. The touch-only control took 3�7%
longer. RTX 3060 frame times varied by scene, and all framebuffer and
submitted-work checks matched. [Vertex cache measurements](https://github.com/frankischilling/minecraft-c/blob/b8d4e8897c649152205dc960f922806dd48f643b/docs/client/world-renderer.md#timestamp-layout-under-eviction-pressure)

Windows and Linux both placed a Wooden Door, opened and closed it, saved the World and reopened it after loading the save. The two saves held metadata 1/9 and 5/13. An Iron Door occupied both cells after placement. Blocking the upper cell kept the item in the hotbar. [Door behavior and comparisons](https://github.com/frankischilling/minecraft-c/blob/0bcc4cbbfb56de20c4337d37c6395feaeb6a9bf0/docs/world/doors.md)

A Button on Wooden Planks opened an Iron Door. In the Linux Release scene the scheduled update closed it at World time 23. In a separate Windows scene a random tick closed it at time 5, while the same scheduled entry stayed queued until time 22. Both runs saved and reloaded the closed Door. [Button circuit](https://github.com/frankischilling/minecraft-c/blob/0bcc4cbbfb56de20c4337d37c6395feaeb6a9bf0/docs/client/iron-door-pulse.md)

The client now draws Falling Sand through the ordinary Entity renderer. Twelve original draws submitted 3,456 vertex words. Separate movement checks matched 30 calls covering free fall, source removal, landing and Item drops. [Falling Sand drawing](https://github.com/frankischilling/minecraft-c/blob/0bcc4cbbfb56de20c4337d37c6395feaeb6a9bf0/docs/client/renderer-frames.md#falling-sand) · [Tick comparisons](https://github.com/frankischilling/minecraft-c/blob/0bcc4cbbfb56de20c4337d37c6395feaeb6a9bf0/docs/entity/falling-tick.md)

In a 10-second Far-view trace, 24 of 43 Chunk-generation returns occurred while drawing. The longest frame took 101.55 ms and the longest WorldRenderer compile spent 39.76 ms building its Chunk cache. The trace records 45.46 FPS with instrumentation enabled. [Frame timings](https://github.com/frankischilling/minecraft-c/blob/0bcc4cbbfb56de20c4337d37c6395feaeb6a9bf0/docs/performance/far-terrain-frames.md)

An update that changed 1,536 sky-light cells took 8–11% fewer median thread
cycles in two sets of eight Windows pairs. The client advanced different
numbers of ticks in two Far-view gameplay pairs. Average FPS rose from
46.64 to 46.79 and from 46.54 to 47.57. Frame p99 fell in the first pair
and rose in the second. [Light updates and client frames](https://github.com/frankischilling/minecraft-c/blob/7f812a9abba745dacc497b9710b69d680c5a10fc/docs/performance/light-callbacks.md)

The Bow comparison matched 28 calls to the original client, including five
exceptions. Two Windows scenes used a right-click aimed at the sky. A shot
spent one of two Arrows and saved a new Arrow with the pickup flag set.
An empty Bow produced no firing sound or Arrow. Both scenes checked the
saved Player inventory. [Bow reference and graphical checks](https://github.com/frankischilling/minecraft-c/blob/99fb221e68b32fd2923a6acf77d2a9571fc63dd0/docs/item/bow-use.md)

Three Windows runs loaded a saved Slime and checked health in both the HUD
and the next save. A nearby size-two Slime reduced health from 20 to 18.
The nearby size-one Slime and a size-two Slime out of reach left health at 20.
The component comparison covered 32 calls against the original client.
[Slime contact checks](https://github.com/frankischilling/minecraft-c/blob/2a7f64012d03525cbfda1608f325b734f4762625/docs/entity/player-action.md#slime-contact)

Perlin gradient selection took 16.8% fewer median CPU cycles per generated
Chunk across eight matched pairs. In two Far-view pairs generating terrain
during play, one ran faster and one slower. Median FPS went from 31.67 to
31.10, and median frame p99 went from 98.59 to 137.80 ms. All four runs
had 98–99% host CPU load. [Cycle and frame measurements](https://github.com/frankischilling/minecraft-c/blob/2a7f64012d03525cbfda1608f325b734f4762625/docs/performance/noise-sampling.md#perlin-gradient-selection)

Stone Button placement, activation, release and neighbor changes matched
480 cases from the original game. Three consecutive Windows client runs
placed the Button, powered redstone dust and reloaded the released circuit.
[Stone Button checks](https://github.com/frankischilling/minecraft-c/blob/31d314ab6112ab5909892997462675a93a9c3881/docs/world/buttons.md)

At Far view distance, every run continued loading Chunks after the 30-second
warmup. Median FPS across four Windows runs per build rose from 51.45 to 56.89.
In the three pairs with equal tick counts, the median
99th-percentile frame interval rose from 29.20 to 31.73 ms.
[Measurements and individual runs](https://github.com/frankischilling/minecraft-c/blob/363c975dc0d3010401c40b6fe3fae2d956cbbe51/docs/performance/noise-sampling.md#integrated-client-frames)

Four original and native Monster attack cases cover distances close to two
blocks. Rounding each coordinate change to float can change whether the Monster
attacks. Both Java interpreter settings agreed with the ordinary native mob tick.
[Creature attack distance](https://github.com/frankischilling/minecraft-c/blob/363c975dc0d3010401c40b6fe3fae2d956cbbe51/tests/reference/entity/creature_distance/README.md)

Two fully warmed pairs held 784 cached Chunks and exactly 200 World ticks
without loading or compiling another Chunk. Median FPS rose from 122.42 to
133.73. The 99th-percentile frame interval fell from 21.31 to 17.98 ms.
All four intervals ran under high host CPU load.
[Per-process timings and build fingerprints](https://github.com/frankischilling/minecraft-c/blob/3a3d2a4b4c7dd105d7130e6c0919c9e40caafd89/docs/performance/noise-sampling.md#fully-warmed-client-frames)

Linux passed 15 direct checks with Clang 21.1.8 sanitizers and a separate
114,631-check mob tick. Eight additional lighting comparisons passed against
the recorded Mesa 25.2.8 software renderer with LLVM 20.1.2.
[Build and test notes](https://github.com/frankischilling/minecraft-c/blob/3a3d2a4b4c7dd105d7130e6c0919c9e40caafd89/docs/wiki/Build-and-tests.md)

The hosted matrix passed 1,383 Windows MSVC tests and 1,443 each with Linux GCC
and Clang on the same commit. Three consecutive Windows runs passed the four
creature scenes. A separate test spawned a size-one Slime three blocks higher.
One frame searched only air and drew no shadow. The next frame drew a shadow.
The normal executable was unchanged.
[Hosted matrix](https://github.com/frankischilling/minecraft-c/actions/runs/46933322036)
and [shadow checks](https://github.com/frankischilling/minecraft-c/blob/7f459ad30f8efa73def43761e643a2be784467c8/tests/client/startup/test_world_selection_loop.c#L2983)

## Linux test linking

The current client branch uses LLVM lld for Linux CI executable links and
keeps address and undefined-behavior sanitizers with compressed debug data.
A local five-target link batch went from 1.30 to 0.43 seconds at the median
across eight pairs. Hosted job timing also includes compilation and setup.
[Link measurements](https://github.com/frankischilling/minecraft-c/blob/a39eaab23256e2c10a025ab3adb796dc0b0ba9e1/docs/performance/ci-storage.md#linking-sanitizer-executables)

## Player sleep packet checks

The mutation tests now decode a fresh tree from one serialized JSON packet.
Both modes rejected all 668 corruptions. Local Windows elapsed time fell
from 12.29 to 6.31 seconds in ordinary Python and from 12.58 to 6.58 seconds
with `-O`. [Test measurements](https://github.com/frankischilling/minecraft-c/blob/7e5c1ffea1b5341907aa23529903090ba6b3325c/docs/wiki/Build-and-tests.md#player-sleep-packet-checks).

## Replay graph comparison

The no-op boundary check copies the two outer dictionaries and removes the
ordinals before comparing the complete graphs. On the same stored boundary,
the copy-and-compare step fell from 156.03 to 4.55 ms across six Windows pairs.
The full replay passed its eight corruption controls. [Test scope and timing](https://github.com/frankischilling/minecraft-c/blob/d08ef54c8b9580980f5fe38b009c039df2f40bee/docs/testing.md#population-fixture-validation-time).

Repeated class names now use direct string comparisons during named-data
fixture validation. The 28-test Windows suite took 21.57 seconds at the
median, down from 22.77 seconds across two alternating pairs.
[Test scope and timing](https://github.com/frankischilling/minecraft-c/blob/1261ef80ae4b13d57a094b7bc9d4e8cfef26c41b/docs/testing.md#population-fixture-validation-time)

## Callback helper compilation

Each callback validation reads and fingerprints all six helper sources
and runs them in fresh module namespaces. It reuses compiled code when
the source bytes, filename and mode match. In three Windows pairs, the
same 63 population tests took 54.0 seconds at the median, down from 66.1.
[Timings and validation](https://github.com/frankischilling/minecraft-c/blob/c34a7c239f1ccac33ed270613ffe3cf62ab748b1/docs/performance/reference-readers.md#callback-helper-compilation)

## Callback protocol guards

Each guard decodes fresh snapshot and trace documents from verified
fixture data. The complete 24-test suite took 14.02 seconds at the median
in four Windows pairs, down from 20.48 seconds. Both the guards and native
interop passed on Windows and WSL2.
[Paired timings](https://github.com/frankischilling/minecraft-c/blob/c8d346ddb3bc7fb04bb4f73a433c97f9d834c18d/docs/performance/reference-readers.md#callback-protocol-guards)

## Chunk-storage guard mutations

The guards pack temporary mutations with zlib's speed preset and
verify the same raw bytes and hashes. Across four Windows pairs,
the 35 Python guards took 13.61 seconds, down from 15.85.
The native chunk-storage replay passed on Windows and WSL2.
[Paired timings](https://github.com/frankischilling/minecraft-c/blob/093be209f0785f98e9e60ba3c5652024d3607112/docs/performance/reference-readers.md#chunk-storage-fixture-mutations)

## Region header validation

The region writer checker decodes signed header words directly and
validates their exact types and range in bulk. Retained owners use
dictionary equality after their fields pass type validation.

The 39 Python guards took 19.67 seconds on Windows, down from 23.70
across four pairs. All five focused storage CTests passed on native
Windows and WSL2 with Clang ASan/UBSan. The WSL2 guards also passed with
optimized Python.
[Paired timings and coverage](https://github.com/frankischilling/minecraft-c/blob/df313d48c60e635b5e5e6d98e544f9422e177a65/docs/performance/reference-readers.md#header-decoding-and-retained-owners)

## Linux locale for native replays

The held-item attack and plant lifecycle drivers use the built-in C locale
for their authored English fixtures. On WSL2 with Clang ASan/UBSan, the
held-item replay took 9.09 seconds, down from 43.84, and the plant replay
took 12.14 seconds, down from 29.78. The 422 held-item rows, three Cow audits
and both plant packets passed. Separate registry tests passed for C.UTF-8
and invalid-category fallback.
[Locale measurements](https://github.com/frankischilling/minecraft-c/blob/63b78da3f25ea3f7e1107d632b78fa3350df4ddd/docs/performance/reference-readers.md#locale-selection-for-native-replays)

## Plant lifecycle replay

The same 332 corruption and malformed-input guards took 1.93 CPU seconds
after the change, down from 5.99 seconds across four WSL2 pairs. This
measurement covers the Python guards over captured native output. The full
replay passed on Windows and Clang ASan/UBSan on WSL2.
[Plant replay measurements](https://github.com/frankischilling/minecraft-c/blob/bed0cbe3fc8c9100c29a77ed92f943c20556b1fb/docs/performance/reference-readers.md#plant-lifecycle-replay)

## Chunk storage fixture checks

The validator applies its existing 256-byte lookup table with Python's bulk
byte translation. Four alternating Windows pairs ran all 35 Python checks
with the same fixtures. The median fell from 16.517 to 15.833 seconds, a
4.1% reduction. Those timings cover the Python checks.

| Pair | Before (s) | After (s) |
| ---: | ---: | ---: |
| 1 | 16.611 | 15.582 |
| 2 | 16.635 | 15.944 |
| 3 | 16.422 | 16.014 |
| 4 | 16.204 | 15.722 |

The full CTest passed on Windows and WSL2, including all 268 native
comparisons and seven malformed-input guards.
[Chunk storage validator](https://github.com/frankischilling/minecraft-c/commit/7f3cd6c424d60479108b17c4356e0bbd0270cde2)

## Region writer fixture checks

The checker validates numeric types and compares the padding and other bytes
outside each write. Median Windows time for the same 35 tests fell from
28.925 to 22.804 seconds across three pairs. Both Windows region writer CTests
passed after adding two regression controls. All 37 tests also passed with
optimized Python on WSL.
[Paired timings and coverage](https://github.com/frankischilling/minecraft-c/blob/5baa96b03448b098e29d12d1868ba2205b4ee9b1/docs/performance/reference-readers.md#region-writer-fixture-validation)

## Population fixture path checks

Four local fixture suites kept all 76 tests and ran faster in paired Windows
runs. Persistence fell from 37.51 to 29.92 seconds and natural population
from 24.78 to 9.22 seconds. Differential coverage compares 5,484 strings per
reader against the previous path rules. [Suite timings](https://github.com/frankischilling/minecraft-c/blob/df880b3bb78ce1cc6efb800f7897593381575a20/docs/testing.md#population-fixture-path-checks)

## Spring and reader measurements

The fixed spring fell from 296.95 to 140.15 ms on the client. In the
DISPLAY2 trace, a natural spring with 37,441 material queries fell from
119.86 to 36.19 ms. Whole-frame FPS fell in both cohorts and p99 moved in
opposite directions. Nineteen focused tests passed on each platform.
[Spring measurements](https://github.com/frankischilling/minecraft-c/blob/6466c544740c39e34f1398346a0cdc3ac28c8fc6/docs/performance/provider-cache-scopes.md#spring-fluid-diagnostics).

The Flint and Steel reader reused serialized fixtures and cut the Windows
median from 27.27 to 10.58 seconds. All 104 valid streams stayed byte-identical.
All ten test groups passed on Windows and Linux in both Python modes.
[Reader checks](https://github.com/frankischilling/minecraft-c/blob/458c7cf7a995f499cdb64c8729dc7701871c0c8a/docs/testing.md#flint-and-steel-use).

Lake and spring placement reuse the population loop's diagnostic record.
The mutation child is prepared at the first write or when an earlier
failure needs the complete diagnostic. Eight pinned Windows Release pairs
timed 8,192 no-write spring attempts per process. The paired median cycle
reduction was 92.4%, with the same Chunk data and queued work.
[Placement diagnostics measurements](https://github.com/frankischilling/minecraft-c/blob/af49f253ae84e3e0cafdec1db7ec70e31b6d823b/docs/performance/far-terrain-frames.md#lake-and-spring-placement-diagnostics)

## Ore placement timing

In 32 fixed-work Windows processes, both diagnostic changes together cut
median client ore placement from 112.51 to 86.53 ms across four populated
Chunks. Native state observations matched across all variants.

All six DISPLAY2 runs qualified. Median run p95 fell from 52.72 to 49.98 ms,
and p99 fell from 108.68 to 91.84 ms. One pair lost FPS and another had a
higher p99. The full Windows build and 18 focused CTests passed. A targeted
Clang sanitizer build passed 22 tests after the full WSL build filled the disk.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/4f592a6d1896fda079637ad370aedcf6991c2ec9/docs/performance/provider-cache-scopes.md#ore-placement-and-lighting-diagnostics).

## Chunk presence during population

Forty-eight Windows processes measured the same scoped presence workload. At
256 resident entries, a sample of 65,536 checks with a 75% hit rate fell from
5.824 to 2.884 ms at depth one. Ten focused tests passed on each host. Linux
ran with Clang, ASan, UBSan and leak detection.

All six final `DISPLAY2` runs qualified. In this scene, median run p95 fell
from 72.12 to 61.23 ms and median run p99 rose from 129.92 to 139.41 ms.
One pair lost FPS. [Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/6a6259419be4a009bdcf172a17cbfb83879371a4/docs/performance/provider-cache-scopes.md#chunk-presence-during-population).

## Active Chunk random ticks

The candidate index and ready-registry path reduced median random-tick time
from 3.545 to 3.415 ms on air and from 3.581 to 3.404 ms on stone. All 15
World controls matched, including the forced scan fallback. Four focused
Windows tests and six Linux sanitizer tests passed.

Eight matched `DISPLAY2` runs gave mixed frame results. Median FPS increased
from 42.98 to 44.06 while median run p95 rose from 40.06 to 41.80 ms. Two
baseline runs lost foreground in the repeat cohort and invalidated it.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/c4153f33c151e6f377986c9cfb05346830fe0fd7/docs/performance/world-queries.md#active-chunk-indexing-and-registry-reads).

## Chunk lighting query measurements

The fixed-input follow-up passed six native runs on `DISPLAY2`. In the same
Tiny sky scene, median FPS rose from 24.03 to 26.89 and median run p95 fell from
108.40 to 83.61 ms. One baseline run lost foreground during a second cohort,
which invalidated that comparison. All eight cameras in that cohort stayed
fixed. [Frame benchmark and results](https://github.com/frankischilling/minecraft-c/blob/33c505100daf87c7022f05024434df99177a0933/docs/performance/client-frame-baseline.md#fixed-input-observer).

Two fixed-work Windows comparisons measured 42 samples per build and query.
Median brightness query time fell by 42–56% and minimum-brightness query time
fell by 41–43%. Material-query medians rose and several other getters varied
between runs. All 24 benchmark processes passed their state and ownership checks.

Four of six frame runs lost the fixed camera pose, invalidating the FPS
comparison. A separate save/reselection scenario passed 1,775 checks across 49
frames on `DISPLAY2`. The focused Windows and Linux selections passed 11 and
eight tests, respectively. [Measurements and reproduction](https://github.com/frankischilling/minecraft-c/blob/02c285e92284c2e130050e858f4cbf3b4331ab78/docs/performance/chunk-rendering.md#packed-light-and-registry-lookups).

The source-owned provider now uses one validated recent entry for a saved-
light presence check and GET. Pinned Windows Release drains used 25.1%
fewer thread cycles for unchanged lighting and 16.8% fewer with changed
lighting. All 1,536 callbacks per changed sample matched. The existing
generic path handles mutable scopes, raw exports and misses.
[Resident saved-light measurements](https://github.com/frankischilling/minecraft-c/blob/bcdb6bb788a664150faa4c6ab7c9fc86ee11722c/docs/performance/far-terrain-frames.md#saved-light-reads-from-the-resident-chunk)

## Loaded, unpowered Dispensers

Revision: `d770aa916b7903b7f514db1cae83adbb5cda326a`.
[Dispensers](Dispensers) and the
[native contract](https://github.com/frankischilling/minecraft-c/blob/d770aa916b7903b7f514db1cae83adbb5cda326a/docs/client/dispensers.md)
record the nine-slot AZ inventory, SH container, DC/GQ screen, storage and
native lifetime rules. The admitted gameplay scene starts from a copied save;
placement, orientation, random selection and powered firing are unfinished.

| Current Dispenser validation | Result and scope |
| --- | --- |
| Windows CPU | Five selected storage, container, activation and dirty-failure tests pass. |
| GCC and Clang core | Four tests pass on each compiler with ASan, UBSan and leak detection. |
| Windows monitor-2 gameplay | 1,081 checks over 53 frames, including four returned GUI frames. Two opens, two slot clicks, two closes, ordinary menu saving and distinct World/Player reselection return. |
| Saved inventory | Five diamonds move from Dispenser slot 0 into Player slot 9; three gold ingots remain in Dispenser slot 8. The saved snapshot and later files retain those typed values, block 23 and supplied metadata 3. |
| Cross-owner SDK components | Two fresh hidden monitor-2 processes pass 50 and 44 checks across both Screen creation orders. These entries are separate from ordinary current-screen input selection and rendered frames. |
| Original/native component comparison | Sixteen native cases match the declared projection from two original VMs. Two original null-Player Shift failures remain outside the native comparison; successful outer Player Shift-clicks are unqualified. |
| Selected Windows rerun | All 115 tests pass, including the 89 names that previously stopped at source-binding preflight. Source inputs and 703 native products stay unchanged during this selection. |
| Earlier complete Windows run | All 1,394 cases complete: 1,305 pass and 89 fail at preflight. This full-run result remains failed. |
| Current complete Windows result | All 1,394 configured tests pass in 516.09 seconds, retaining the preceding 1,387 names plus exactly seven additions without failures, skips or unrun tests. All 703 native products remain unchanged. Final result annotations, input declarations and the optional cross-owner timeout receive separate configuration/admission checks and four passing loading tests in 18.16 seconds; all 1,394 ordinary test definitions and properties remain identical. |
| Current hosted result | [Run 44100548281](https://github.com/frankischilling/minecraft-c/actions/runs/44100548281), attempt 1, passes all four jobs for this exact head: Windows 1,370/1,370 in 587.69 seconds, GCC 1,429/1,429 in 553.27 seconds, Clang 1,429/1,429 in 563.43 seconds, and formatting of 2,569 files. Every preceding name remains plus exactly seven additions, with no failed, skipped or unrun tests. Raw API/log, complete Start/completion and controller/lifecycle joins pass. All four jobs use checkout `89311bf7` with the published tree `4cc5f474`; complete modes/blobs verify the 99-path change and 37 additions. Successful hosted jobs provide no JUnit XML; local XML remains separate. |
| Formatting | All 2,569 C files and fragments pass. |

The monitor-2 scene supplies authored SDK records, retains four native images
and checks natural process return and closure of both windows. Its captured
source inputs and all 413 supplied assets remain unchanged. It establishes no
physical input timing, original pixels, sustained play, FPS improvement or
complete Dispenser parity. The earlier 115-test selection does not turn the
failed complete run into a full-suite pass. Historical Sign results below
retain their own tested heads and configurations.

Run the five CPU controls after building with:

```text
ctest --test-dir build -C Release --output-on-failure -R "^(world[.]dispenser_(activation|storage|dirty)|inventory[.]dispenser_container|client[.]dispenser_dirty)$"
```

The supplied-asset SDK registrations require physical monitor 2 and
`MC_APPLICATION_STARTUP_IMPORTED_RESOURCES`. Enable
`MC_ENABLE_CLIENT_DISPENSER_GAMEPLAY_TESTS` for the ordinary scene and
`MC_ENABLE_CLIENT_DISPENSER_CROSS_OWNER_TESTS` for the hidden components. The
ordinary gameplay registration also requires `MC_ENABLE_CLIENT_DISPLAY_TESTS`.
Imported assets remain local.

## Sign placement, editor and save

At [`cf8cb269`](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e), ordinary Sign use reaches VC placement, the client DC
screen hook and the real YC editor. The
[editor contract](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e/docs/client/sign-editor.md) and
[loaded-Sign contract](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e/docs/world/signs.md) describe the behavior and
finite evidence. The published increment contains 83 changed files, with 9,212
insertions and 405 deletions.

The full Windows Release build and all **1,387/1,387 tests pass in 654 seconds**.
The test inventory retains exactly the preceding 1,380 names plus seven
additions, with no skipped or unrun tests. All **695 native products** remain
unchanged during the sweep.

| Current local validation | Result and limit |
| --- | --- |
| Windows complete configured suite | 1,387/1,387 pass; 654 seconds. |
| GCC client build and seven selected tests | Build passes; seven tests pass in 3.63 seconds with ASan, UBSan and leak detection. |
| Clang client build and seven selected tests | Build passes; seven tests pass in 3.21 seconds with ASan, UBSan and leak detection. |
| Full local Linux suites | The later GCC execution-view run completes 1,391 tests with 1,311 passes and 80 failures, natural exit 8 and no timeout. The earlier Clang storage control has a 180-second timeout; its isolated 76-guard rerun passes in 173.74 seconds. Neither result is a clean complete local Linux pass. These local configurations exclude 31 hosted-baseline names and add the seven Sign names; they are separate from the 1,422-test hosted configuration. |

The 80 failures in the completed GCC execution-view run have these retained
classifications:

| Cases | Observed failure |
| ---: | --- |
| 61 | Ordinary-executable guards reject relocated symlink aliases. |
| 7 | Explicitly unsupported Source attribute or material profile. |
| 2 | No captured reference profile for the actual Mesa 26 driver. |
| 9 | Graphics assertions without a printed typed cause; these remain uncategorized. |
| 1 | SaveFormat construction assertion. The absent requested locale is a hypothesis, not a printed typed cause. |

The post-run copy audit also refuses 139 generated Python bytecode files; all
6,632 expected source files still match. The completed GCC run remains failed.
It is not pending, and its partial passes do not qualify a full Linux suite.

<!-- CF8_HOSTED_STATUS_BEGIN -->
[Hosted run 44052551098](https://github.com/frankischilling/minecraft-c/actions/runs/44052551098),
attempt 1 for `cf8cb269054eb1f908f6381f4ed5db7679a61f8e`, passes all four jobs:
**Windows 1,363/1,363 in 815.49 seconds**, **GCC 1,422/1,422 in 555.71 seconds**,
**Clang 1,422/1,422 in 544.73 seconds**, and formatting of **2,546 files**.
Each compiler retains every preceding test name and adds exactly seven. Raw
API/log/checker/controller/lifecycle receipts and complete unique
Start/completion joins pass, with no failed, skipped or unrun tests. The actual
hosted checkout `243cf264` has the published tree `f2187f3d`; full parent/head
mode/blob inventories verify exactly 83 changed paths and 30 additions.
Successful hosted jobs supply no JUnit XML. Local XML remains separate.
<!-- CF8_HOSTED_STATUS_END -->

The two ordinary Windows monitor-2 captures retain separate work counts:

| Capture | Native checks | Frames | Returned editor frames | Strafe attempts |
| --- | ---: | ---: | --- | ---: |
| First qualified placement/editor capture | 1,833 | 118 | 31 and 15 | 4 |
| Post-push capture, unchanged native code and current wrapper | 2,013 | 134 | 32 and 13 | 8 |

Each uses two single-tap placements, actual SDK text/navigation and Done calls,
ordinary menu saving and reselection, eight saved UTF-16 rows, five fresh images
and checked window closure. The post-push source/helper/product brackets cover
**2,425 inputs and 413 imported assets**, unchanged through that run. The
**219,994-check independent physical audit belongs to the first capture**. It
counts parser and consistency checks, not gameplay coverage, and is not credited
to the post-push run. These captures do not form a timing or FPS comparison.

Direct preview controls use five fresh native processes: 25 returned draws and
four terminal failures. The original caller evidence uses 18 fresh VMs across
healthy, captured-screen-Font-null and manager-Font-null cohorts, six per
cohort. It retains finite field, method-site, public GL and active Font-buffer
observations. The healthy original caller has 20 draw inputs; the native direct
fixture has 25. Their complete active payloads and pixels are not paired.

The native event control covers two queued Done calls and dependency-ordered
retirement. Editor/dirty components report 663 CPU or 713 SDK checks on Windows;
Linux has three passing core tests, 54 real-World dirty ownership checks and a
711-check SDK run. These component results do not establish ordinary Linux
editor gameplay.

To run the CPU and dirty controls after building:

```sh
ctest --test-dir build -R '^client\.sign_screen_(cpu|dirty)$' --output-on-failure
```

The direct targets are `mc_test_source_sign_drawing`,
`mc_test_source_sign_event_ownership` and `mc_test_sign_gameplay`. Device CTests
require `MC_ENABLE_CLIENT_DISPLAY_TESTS` and
`MC_APPLICATION_STARTUP_IMPORTED_RESOURCES`; ordinary Windows gameplay also
requires `MC_ENABLE_CLIENT_SIGN_GAMEPLAY_TESTS`. The optional
`client.sign_screen_sdk` takes the authored icon tree from
`MC_SIGN_SCREEN_SDK_RESOURCES`. The pinned
[commands and fixture requirements](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e/docs/client/sign-editor.md#running-the-controls)
keep imported resources local.

Mesa 26 full startup stops before the editor at an explicit unmeasured
Source graphics-attribute requirement. Separate observer and capability work
has not admitted the runtime's attribute, material, matrix or raster paths.
Full Linux gameplay, unrestricted play, sustained save drift, networking, FPS
and complete parity remain open.

## Integer copy cursor and Fontconfig ownership

At [`b30453b5`](https://github.com/frankischilling/minecraft-c/blob/b30453b5bf34efc44a8be82a52f5c936f0ac3719), the copy cursor caches capacity, scans bucket pointers
and stops at the known set size. Six balanced Linux pairs measure **-5.95%
dispersed cost / -8.47% sparse copying** versus the preceding implementation,
all six pairs faster for each. Tree cost is **+0.35%**, with mixed results.
Versus pre-refactor code, dispersed cost is **-2.26%**, five of six pairs faster.
These finite CPU workloads establish no gameplay FPS gain or universal speedup.
The rejected nested-loop candidate and its sparse regression remain recorded.
[Workload, raw rows and limits](https://github.com/frankischilling/minecraft-c/blob/b30453b5bf34efc44a8be82a52f5c936f0ac3719/docs/performance/integer-sets.md).

Fontconfig 2.17+ now applies defaults to the owned config used for matching;
older versions retain the existing fallback. This resolves the local **320-byte /
three-allocation** leak without global finalization or leak suppression. The
real Font constructor passes **8,372 checks / 4,096 pixels**. SourceFont passes
**678 checks** on Mesa 26 under ASan, UBSan and leak detection. The earlier failed
process remains historical; its truncated pixel output permits prefix comparison
only. [Ownership and validation](https://github.com/frankischilling/minecraft-c/blob/b30453b5bf34efc44a8be82a52f5c936f0ac3719/docs/client/render-engine.md).

The full Windows Release build and all **1,380 CTests pass in 571.01 seconds**
with four workers and existing desktop resource locks. All **6,602 public files
and 689 native products** stay unchanged during the sweep. Inventory/log/JUnit,
unique IDs/ordinals/names and Start/completion joins agree, with no skips or
unrun tests. Six affected tests pass on MSVC, GCC and Clang; both Linux profiles
use ASan, UBSan and leak detection. Fresh JDK comparisons pass seven cases,
574 operations, 588 C responses and seven negative controls on each compiler.
Contract/allocator programs report **6,895,063 / 15,313,212 checks** each.

[Hosted run 44025423327](https://github.com/frankischilling/minecraft-c/actions/runs/44025423327), attempt 1, passes all four jobs for `b30453b5bf34efc44a8be82a52f5c936f0ac3719`:
**Windows 1,356/1,356 in 697.00 seconds**, **GCC 1,415/1,415 in 748.61 seconds**,
**Clang 1,415/1,415 in 543.55 seconds**, and formatting of **2,528 files**.
Every configured test name matches the qualified parent, with no additions,
removals, skips or unrun tests. Unique raw Start/completion joins, source
bindings, controller mirrors and lifecycle checks pass. Merge checkout
`c13c4b67` has the same tree as the published head. Retained API records verify
the direct parent `26e634d3` and exact twelve-file delta. Successful hosted jobs
publish no JUnit XML; local XML is not credited as hosted evidence.

At that checkpoint, native Sign placement/editor work was isolated and unpublished. Full parity,
unrestricted play, sustained save drift and gameplay FPS remain unqualified.

## Loaded Signs and formatted Unicode

[Loaded Signs](Loaded-Signs) pass **36 direct-draw cases / 4,760 checks** against
the original owner/model/Font/NW state and represented GL core/facade fields.
Both V2 debugger modes add exact argument-length/digest, width and coordinate
joins for **140 Font measurements and 140 draws per VM**. Original active Font
buffers remain separate; native active GL-list payloads and pixels are not
compared. The [shared Unicode projection](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/core/string_lower_hex/README.md)
has a corrected **681-check SourceFont** control, including the final unsafe
SJ178 refusal and retained GL/NIO prefix through native retirement.

All eight final monitor-2 saved-Sign SDK profiles pass **7,895 checks**:
standing 0/4/8/12 gives **1,009 / 1,000 / 967 / 963**, and wall 2/3/4/5 gives
**1,002 / 1,012 / 976 / 966**. They use ordinary Timer/World/HUD draws, menu save,
reselection and checked closure. Independent readback covers **48 draws,
32 PNGs, 40 selected saved Chunk/metadata copies and 2,398 shared input/product
pins**; complete **413-file asset inventories** agree before and after.
Current pushed-Stone, Furnace and dense-Chest regressions pass
**961 / 9,710 / 971 checks**.

Affected GCC and Clang selections pass **7 / 11 tests in 35.11 / 40.38 seconds**
with ASan, UBSan and leak detection. These are selected Linux results. The
complete Windows Release build and formatting of **2,528 files** pass.
At `d572d6dc`, all **1,380 Windows tests pass serially in 1804.48 seconds**, retaining every
preceding name plus exactly eight additions. Inventory/log/JUnit and unique
Start/completion joins agree, with no skips or unrun tests. All **6,601 public
files and 689 native products** stayed unchanged through the sweep. The prior
local suite used four workers, so elapsed times are not a performance
comparison.

[Hosted run 44016329965](https://github.com/frankischilling/minecraft-c/actions/runs/44016329965), attempt 1, passes all four jobs for `26e634d33f95e552936d40f3ec14f2d9183a9417`: **Windows 1,356/1,356 in 598.97 seconds**, **GCC 1,415/1,415 in 550.24 seconds**, **Clang 1,415/1,415 in 546.52 seconds**, and formatting of **2,528 files**. All preceding test names remain plus exactly eight additions, with complete unique ordinals/IDs/names and Start/completion joins and no skips or unrun tests. Source bindings, controller mirrors and lifecycle checks pass. The actual merge checkout `8a0568bf` has the same tree as the published head; independent API records verify the corrective head → `d572d6dc` → `4a550e57` lineage and the eight-file test/provenance/docs delta. Successful hosted jobs do not publish JUnit XML; no local XML is credited as hosted evidence.
The hosted `4a550e57` results below belong to the preceding identity checkpoint.
Placement and editing were outside that earlier checkpoint; full parity, sustained play and gameplay FPS remain open.
The [main repository record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/signs.md)
preserves the exact scopes and earlier failed observer/reader attempts.

The first hosted Sign run at `d572d6dc` passes Windows and formatting, but
both Linux profiles pass **1,414 / 1,415** tests. Their sole failure is the
terminal Font control expecting committed color where the measured Mesa
profile retains pending CURRENT-only attributes. The corrective commit
`26e634d33f95e552936d40f3ec14f2d9183a9417` changes the test, provenance and
scope documentation. It captures and byte-checks both states and the full
matrix without getters, flushes or tolerances. Production code is unchanged.
The corrected monitor-2 Windows control passes **681 checks**; the measured
Mesa hosted control now passes on both GCC and Clang at the corrective head. Local Mesa 26 completes 678 assertions
before a **320-byte / three-allocation Fontconfig 2.17.1 leak**, reproduced
by a separate Fontconfig-only match/destroy program. That process remains
a failed sanitizer result.

## Native object identity

At `2543f72edc15935a06ee47aeeaeb3b9e141fd555`, the full MSVC Release build and all **1,372
Windows CTests pass in 539.74 seconds**. Every prior test remains,
with complete unique inventory/log/JUnit and Start/completion joins, no skips,
and frozen source/products throughout the sweep.

Final affected selections pass **6 Windows, 9 GCC and 12 Clang tests**. Both
Linux selections enable ASan, UBSan and leak detection. The new lazy Class
consumer/collision test passes **299 checks**. The monitor-2 pushed-Stone,
Furnace and dense-Chest scenes pass **964 / 9,540 / 1,016 checks**, including
ordinary save/reselection, input/assets continuity and closed windows.

Genuine original DK observations and a separate **523-operation JDK structural
corpus** retain their own scopes. No captured hash, Thread state or order drives
native execution. The approved native startup preserves lazy hashing and
collection history while allowing concrete identity outputs to differ.

The public Integer workload records mixed costs: **+5.22% dispersed operations,
-1.62% collision trees and -25.93% sparse copying** versus the pre-refactor code.
Every attempt remains recorded, including an explicitly excluded header-binding
capture. The dispersed regression remains unresolved. No gameplay FPS gain is
claimed. [Workload and measurement scope](https://github.com/frankischilling/minecraft-c/blob/4a550e57c6a61526bf6fdc6c1234d4393a55bc54/docs/performance/integer-sets.md).

The snapshot declaration now follows the existing scoped MSVC C4200 guard for standard C17 flexible arrays. Local MSVC 14.51 Debug compilation and **1,132 Tile Set checks** pass. MSVC/GCC/Clang preprocessing preserves all non-diagnostic C output; an unrelated warning remains fatal under `/W4 /WX`. The hosted MSVC 14.44 build and its complete test suite also pass.

[Hosted run 43985728514](https://github.com/frankischilling/minecraft-c/actions/runs/43985728514), attempt 1, passes all four jobs for `4a550e57c6a61526bf6fdc6c1234d4393a55bc54`: **Windows 1,348/1,348 in 802.84 seconds**, **GCC 1,407/1,407 in 545.43 seconds**, **Clang 1,407/1,407 in 544.30 seconds**, and formatting of **2,515 files**. Every preceding name remains plus exactly three additions, with complete unique ordinals/IDs/names and Start/completion joins and no skipped or unrun tests. Source bindings, controller mirrors and lifecycle checks pass. All four raw checkouts identify merge `44133101dad7bf0f8e332615b404b971fae1e642`; its tree `60e6fc18006e4ce3fdcea31785cf3f0086e4bf18` equals the published head. API records also join `4a550e57c6a61526bf6fdc6c1234d4393a55bc54` to `2543f72e` and `1be733fe`. The preceding run retains its Windows C4200 build failure and cancelled Linux jobs; it is not credited as a pass.

[Identity contract and limits](Native-object-identity). At this earlier checkpoint,
formatting checks **2,515 files** and source-binding checks pass. Full parity and unrestricted play
remain incomplete.

## Piston activation and moving geometry

At `1be733fe26744259f4a2cb9fd87a9141d3bb99e7`, the full MSVC Release build and
all **1,369 Windows tests pass in 462.59 seconds**. Every preceding name remains
plus exactly seventeen additions. Unique inventory/log/JUnit and Start/completion
joins agree, with no skips or unrun tests. All 6,528 public files and 682
executables/DLLs stay unchanged during the sweep. Later validation annotations
and admission fingerprints preserve the tested runtime/native harness bytes.

GCC 15.2 and Clang 21.1.8 pass **19/19 and 22/22 selected Debug tests** in
**85.07 / 90.77 seconds** with ASan, UBSan and leak detection. These are selected
local Linux results. Native gameplay passes **nine cases/273 checks**.
The actual acquisition producer/receipt regression rejects the preceding
notification object with the same test object/library tail.

The final monitor-2 empty-front SDK passes **951 checks** through ordinary
save/reselection, with five returned transient World/HUD draws and six fresh
visually inspected PNGs. Separate Furnace and dense-Chest regressions pass
**9,241 / 975 checks**. The direct geometry comparison matches **27 original
cases**, with **2,054 checks** including a separate native lighting-NULL control.
Six original/native activation scenarios match **48 phases, 94 ordered
callbacks and 315 independently hashed array planes**. Two original ordinary
VMs also cover all **96 registered Blocks**' virtual movement rules.

Formatting checks **2,503 files**; current admission bindings cover
**16,062 entries/6,385 files**, five live bundles and 232 source/helper entries.
The pushed-Stone profile remains a genuine DK multiple-new-Tile ordering
**FAIL** with two actual moving Tiles and actual Frame close. General Map order,
unsaved RNG/Piston pitch, original pixels/save round trips, sustained play and
FPS remain outside these results. See [Pistons](Pistons) for reproduction and
[the sanitized capture record](https://github.com/frankischilling/minecraft-c/blob/1be733fe26744259f4a2cb9fd87a9141d3bb99e7/tests/benchmarks/piston_windows.json).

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

## Expired MobSpawner ticks

At `c1edfca2381da62a2af2aa4fbd4335463c4c47fd`, the full MSVC Release build and
all **1,352 Windows tests pass in 448.92 seconds**. Unique names/IDs, completion
ordinals, Start/completion joins and JUnit records agree. Every earlier name
remains plus exactly seven additions, with no skips or unrun tests. All 6,465
public worktree files stayed unchanged through the sweep. Validation text,
admission fingerprints and byte-preserving reference-file attributes were
updated afterward; runtime and native harness bytes stayed unchanged.

Each native host passes **518 Spawner checks over sixteen Worlds** and
**277 Living-effect checks**. The eight-test affected selection passes on
GCC 15.2 / Clang 21.1.8 in **9.11 / 9.07 seconds** with Debug `-g1`, ASan,
UBSan and leak detection. These are selected local Linux results.

Four fresh serial monitor-2 SDK processes pass **374 / 942 / 971 / 461 checks**:
real countdown, independent one-Pig and two-Pig save/reselection, then actual
post-publication failure cleanup. Two ordinary original VMs each execute ten
direct expired ticks; their entropy and different success counts remain
separate. Native tests compare four finite branch projections and effect
counts. The packet rejects 69 corruptions normally and with Python optimization.

[Hosted run 43906547624](https://github.com/frankischilling/minecraft-c/actions/runs/43906547624),
attempt 1, passes all four jobs for `c1edfca2381da62a2af2aa4fbd4335463c4c47fd`: **Windows 1,328/1,328 in
578.56 seconds**, **GCC 1,387/1,387 in 538.03 seconds**, **Clang 1,387/1,387
in 843.75 seconds**, and formatting of **2,491 files**. Complete raw logs retain
every prior name plus exactly seven additions per platform, with unique
ordinals/IDs/Start-completion joins and no failed, skipped or unrun tests.
Source bindings, controller mirrors and lifecycle checks pass. All four raw
checkouts identify merge `e99a5ea333ee5e72c33a47d437848c3c9e742572`; its tree `0cd5e448489b83825564321669092019ddd1b7af` equals the published
head. Ordered merge parents, the head's af9d031d parent and tree identities
are independently joined through commit API records.

Fresh post-push monitor-2 Furnace and dense-Chest regressions pass **10,067 / 918 checks** with ordinary save/reselection and checked window cleanup. Earlier profiles retain their own revisions.

The [implementation contract](Spawner-ticks) and
[sanitized SDK record](https://github.com/frankischilling/minecraft-c/blob/c1edfca2381da62a2af2aa4fbd4335463c4c47fd/tests/benchmarks/spawner_tick_windows.json)
preserve the input/product/image/receipt scope. No original graphics, gameplay
FPS, full local Linux suite or whole-game parity is inferred.

## Loaded MobSpawner preview

At `af9d031d189a62b6fbafac892273844252489d72`, runtime and harness validation
includes the full MSVC Release build and all **1,345 configured Windows tests**
in **472.08 seconds**. Every earlier name remains, with exactly four additions,
complete unique Start/completion joins and no skipped or unrun cases.

The [hosted run](https://github.com/frankischilling/minecraft-c/actions/runs/43882201132)
passes all four jobs for `af9d031d189a62b6fbafac892273844252489d72`:
Windows **1,321/1,321 in 564.46 seconds**, GCC **1,380/1,380 in 738.59 seconds**,
Clang **1,380/1,380 in 734.99 seconds**, and formatting of **2,483 files**.
Full raw-log audits verify every configured ordinal, ID, name and
Start/completion join, with no failed, skipped or unrun tests. Every preceding
name remains plus the same four additions on each host. Source bindings,
controller mirrors and lifecycle checks pass. All four checkouts identify
`c22544f728055c18b2a96bbccfd654239b9539a9`; its tree
`4cfcbb5cfcc188ff05e39a4624ec7a51e76f77f3` equals the published head, with
parents and ancestry verified through raw checkout logs and commit API records.

Fresh current-head monitor-2 regressions also pass **10,250 Furnace checks** and
**960 dense-Chest checks**, including ordinary save/reselection, unchanged
selected inputs/assets and checked window cleanup. Earlier measurements and
profile captures retain their own source revisions.

GCC 15.2 passes 29 selected tests in 103.05 seconds. Clang 21.1.8 passes 20 in
53.86 seconds plus two corrected selector/recenter replays in 1.60 seconds.
Both use ASan, UBSan and explicit leak detection. The 31 GB WSL filesystem
could not hold both complete sanitizer executable trees; those failures remain
separate and generated products were cleaned before rebuilding only affected
targets. Full local Linux suites are not claimed.

The [Spawner scene](Spawner-rendering) passes 1,236 monitor-2 checks across
sixteen full World/HUD frames, ordinary save/reselection, stable cached Pig
identity, actual World rebinding, live Entity-list exclusion and checked window
cleanup. Its selected saved Chunk retains the Spawner with an empty Entity list.
Named-factory fixtures pass 552 native checks on all three hosts, with a separate
finite original-backed subset. Sixty-four packet corruption controls pass in
ordinary and optimized Python. Formatting covers 2,483 files; current admission
bindings cover 15,694 entries and 6,293 distinct files.


## Fire reader and native focus observations

At `bd1a164a5a09c659cb68083ef334d78cdf27fb8c`, the complete Windows Release build and all **1,341 tests** pass
in **454.53 seconds**, with complete configured names/IDs, unique ordinals and
Start/completion joins. All preceding names remain; no case is skipped or unrun.
Four Fire reader/packet CTests pass under WSL in 30.26 seconds. Formatting covers
2,473 C/header/fragment files; current bindings cover 15,566 entries, 6,261 distinct
files and five live bundles.

The [Fire reader cost record](Fire-reader-cost) compares four fresh-process
Windows pairs. Normal medians change from 57.890 to 8.507 seconds; optimized
Python from 58.204 to 8.828. All ten cases, 143 subtests and 71 positive synthetic
transports remain unchanged. This measures the tool workload plus capture
overhead, not native replay, whole-CI latency or gameplay FPS.

[Native focus observations](Native-focus-trace) retain 55 monitor-2 save/title
processes, 35 instrumented and 20 untraced, completing 62,870 native checks.
The 35 traces include 70 transient hook-boundary NULLs during native handoff;
all 814 active-after queries name Canvas, with no fixture-step NULL/candidate.
Cause of the earlier persistent mismatch remains unresolved. The exact generated
SDL/object/archive/map/PE lineage and opt-in-only priming are retained separately
from any claim about entered code. Final Furnace, Lever and Redstone Torch
cycles pass 10,155, 2,005 and 1,212 checks with unchanged inputs/assets and completed
source-window cleanup. Current scene admission changes no historical plan.

[Hosted checks](https://github.com/frankischilling/minecraft-c/actions/runs/43862974587) pass all four jobs for `bd1a164a`: Windows **1,317/1,317** in 770.35 seconds, GCC **1,376/1,376** in 538.87 seconds, Clang **1,376/1,376** in 734.08 seconds, and formatting. Raw-log audits verify every ordinal, ID, name and Start/completion join, with no failed, skipped or unrun tests. The test-name sets exactly match the preceding `82a0a89d` revision. All four checkouts use merge `22f5269df038aafc720437ede60edeb6e40b9038`, whose tree `cc564a44a538b9b24c034678861a9dc3c786274d` equals the published head.

## Retained Furnace lookup checkpoint

At `82a0a89df053c15e9c5c21f524a05dbe2a114e0f`, all **1,341 Windows Release tests** pass in **618.75 seconds**.
The complete audit matches configured names/IDs, unique ordinals and
Start/completion joins; all 1,335 preceding Furnace names remain with exactly
six additions and no skips or unrun cases. GCC passes **27/27** selected tests
in 694.88 seconds; Clang passes **28/28** in 681.40 seconds with ASan, UBSan and
leak detection. Both batches cover the real server prefix and shared
lookup/Arrow/Ray regressions.

Serial monitor-2 Furnace, Chest-placement and Workbench cycles pass 9,113,
1,723 and 2,052 checks. Every process preserves all 2,344 selected inputs/assets
and completes source-window cleanup. Thirty-six original save-readback packet
controls pass normally and optimized on Windows and WSL; the exact executed
observer and both complete original stdout streams remain unchanged.
Formatting checks all 2,472 selected C/header/fragment files. Current bindings
check 15,546 entries across six profiles, 6,256 distinct files and five live
bundles. Historical receipts retain their own source revisions.

Additional current-head monitor-2 tests pass all six Chest scenarios, Inventory
normal/helmet (756/836 checks) and one ordinary save/title cycle (1,178 checks).
Their selected inputs/assets remain unchanged and source windows close. The
save/title pass supplies no cause or fix for the intermittent native focus mismatch.

[Hosted checks](https://github.com/frankischilling/minecraft-c/actions/runs/43845544579) pass all four jobs for `82a0a89d`: Windows **1,317/1,317** in 832.63 seconds, GCC **1,376/1,376** in 603.69 seconds, Clang **1,376/1,376** in 565.24 seconds, and formatting. Raw-log audits verify complete unique ordinals, IDs and names, every Start/completion join, no skipped or unrun cases, all preceding names and exactly six additions. All four checkouts name merge `4f264d7e31a9de3c6359ae44e62f509dca64a6e6`, whose tree `0775a6116bd8b0cce7af565a814fcea7d30f850e` equals the published head.

The [retained lookup record](Furnace-lazy-lookup) separates native constructed
controls from original qualification and the remaining full-client work.

## Preceding Furnace checkpoint

[Furnaces](Furnaces) at `9c2fb78e` pass the complete Windows Release build and
all 1,335 tests in 531.50 seconds, with complete configured-name/ID/ordinal
coverage and all 1,326 preceding names retained. Nine focused MSVC/Clang and
eight GCC tests pass with Linux sanitizers and leak detection. All 22 selected
shared Clang regressions are qualified across their batch and frozen retry.
The final Furnace SDK cycle passes 9,242 checks on monitor 2; all six Chest
profiles and Inventory/Workbench save regressions also pass with unchanged
selected inputs/assets and successful window cleanup. The
[hosted run](https://github.com/frankischilling/minecraft-c/actions/runs/43824390534)
passes all four jobs: Windows 1,311/1,311 in 829.21 seconds, GCC 1,370/1,370
in 791.71 seconds, Clang 1,370/1,370 in 758.25 seconds, and formatting. All
ordinals, IDs, names and Start/completion joins are complete and unique; no
case is skipped or unrun and every preceding name remains. Native checkout
merge `b6ef2b40a99553f9e55856641d7b270b21b23dc5` has tree
`5d735c90f947e2aee0230e698df8feff5cd9ea84`, equal to this published head.
Earlier checkpoint results below retain their own scope.

## Chest gameplay checkpoint

[Chest gameplay](Chest-access) at `549471ea` passes six authored Windows
monitor-2 profiles, including placement with 1,846 checks. All 55 public
predicate outcomes and exact original query traces match on Windows, GCC and
Clang. Fifteen selected Clang sanitizer tests pass in 60.18 seconds; ten packet
and 24 reader controls pass normally and optimized on Windows and WSL.
The complete Windows MSVC Release build and all 1,326 tests pass in 491.75
seconds without failures, skips or unrun cases. A log audit matches every
configured name/ID and complete ordinals. The
[hosted checks](https://github.com/frankischilling/minecraft-c/actions/runs/43812294394)
pass all four jobs: Windows 1,302/1,302 in 820.43 seconds, GCC 1,361/1,361
in 563.00 seconds, Clang 1,361/1,361 in 766.40 seconds, and formatting.
Every ordinal, ID and name is complete and unique; no case is skipped or
unrun. All preceding test names remain. The three native checkouts use merge
`f6789b9616ed8a2edd2281de066c16f338290ea8`, whose tree
`f885c25e51d9650ab8c3a3086ee8c4a84d67b072` equals published head `549471ea`.

CPU receipt copying/expiry is independent of startup/audio. Constructor checks
run in the no-audio build and explicitly report event controls unavailable;
default builds retain those actual event controls. A rendering fixture now
initializes Java NEW defaults before the constructor stores. Explicit
stack-pattern compile/link variants fail before the fix and pass afterward;
normal Clang sanitizer execution also passes.

## Preceding Chest access checkpoint

[Chest access](Chest-access) passes five authored Windows monitor-2 scenarios,
twelve selected MSVC Release tests and five GCC Debug sanitizer controls.
Eleven original-packet corruption controls pass normally and optimized on
Windows and WSL; fifteen GUI-observer controls pass on both hosts. A null-Font
regression fails before the shared drawing fix and passes afterward. Existing
Inventory and Workbench CPU and SDK/save regressions also pass. These results
apply to `1cfcd9fe`. The complete Windows MSVC Release build and all
1,323 configured tests pass in 481.22 seconds, without failures, skips or unrun
cases. A log audit verifies complete ordinals and unique names/IDs against the
configured test inventory. Hosted Windows passes 1,299/1,299, GCC passes
1,358/1,358 and formatting passes. Clang passes 1,357/1,358, exposing the CV
fixture corrected in the later checkpoint. The failed result remains separate.

## Orphan Bed foot validation

Two fresh unchanged-original JDK17 runs agree on the normal wake and an Item
publication exception. Native comparisons select 44 values per case. Separate
controls exercise multiple drops, crop constructor order, a missing Math owner,
an outstanding callback scope and staged cleanup of a real sleeping-Player
Arrow hit. Ordinary and optimized Python reject nineteen damaged packet inputs.
[Testing details](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#orphan-bed-foot-drop-during-player-wake)

The complete Windows client suite passes 1,148 tests in 545.26 seconds. The
Linux Clang 18.1.8 Debug headless suite passes all 994 in 538.29 seconds with
ASan, UBSan and leak detection. All earlier names remain, nine are added on
each host, and none is skipped or unrun. Both native hosts match 88 selected
original values with checked cleanup. The first Linux sweep finds a leaked
Math hold in the multiple-drop test fixture; the corrected fixture retires
both occurrences before its final release.

Fresh monitor-2 scenes pass 1,515 Bed sleep/dawn/save checks and 396 Arrow/Pig
checks, with independent save readback, window cleanup and six inspected
images. The runtime qualification freezes 6,074 public files; formatting checks
all 2,378 C source/header/fragment files. These scenes cover ordinary wake and
an awake Pig. Graphical sleeping-Player Arrow damage remains unqualified.

## Recursive wake validation

Two unchanged original client runs agree on 405 values across three prepared
wake cases. Native tests compare 34 values per case, including both callback
snapshots, final Bed cells, raw pose and size words, the sleeping flags and
the return or exception. Native controls also check height changes, a failed
range observer, and cleanup of the actual retained wake during an Arrow hit.

The complete Windows MSVC Release client suite passes all 1,139 tests in
526.20 seconds. All earlier names remain and nine tests are added. The first
full sweep catches a redundant legacy producer retain during owned wake
cleanup. The final control saturates the receipt count and requires successful
retirement without changing that count or replaying a callback.

Linux Clang 18.1.8 Debug passes all 985 headless tests in 585.73 seconds with
ASan, UBSan and leak detection. Neither final suite skips or leaves tests
unrun. Each host matches all 102 selected original wake values and finishes
checked cleanup with empty native stderr. The earlier failed sweeps remain
separate in the detailed test record.

Two fresh monitor-2 scenes pass 1,949 Bed placement/sleep/dawn/save checks and
463 Arrow/Pig impact/pause/save checks. Independent state readback, window
cleanup and inspection of all six images pass. These scenes exercise ordinary
World wake and damage to an awake Pig; graphical sleeping-Player damage remains
unqualified. Formatting checks all 2,376 source/header/fragment files.
[Testing details](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#recursive-bed-notification-during-player-wake)

## Slime removal validation

The focused native tests cover signed size, exact-zero health, callback
mutation, publication order, Math refusal and checked cleanup. They also prove
that retiring a rejected call leaves the older work alive. Eleven ordered
records per native host match an unchanged client capture made with Windows
JDK17. Child constructor entropy is separate.

The final Windows MSVC Release client suite passes all 1,130 tests in 571.08
seconds. The final Linux Clang 18.1.8 Debug headless suite passes all 976 tests
in 592.10 seconds with ASan, UBSan and leak detection.

The two monitor-2 scenes pass 863 and 712 checks with ordinary Timer and World
ticks. Each returns terrain and HUD, pauses and saves through the SDK, and
independently reads four living size-one Slimes from committed NBT. Both
windows are gone after cleanup. The split, pause and title images were
inspected. Direct call receipts and original comparisons come from separate
tests.

The [test record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#slime-removal-and-splitting)
keeps the focused runs, broader runs and earlier setup refusals separate.

## Arrow damage and Ladder qualification

The complete strict Windows MSVC Release client build passes all 1,099
configured tests in 475.42 seconds. Linux Clang18 Debug with ASan, UBSan and leak
detection passes all 251 selected tests in 85.93 seconds. Neither run has failed,
skipped or unrun tests; full Linux-suite qualification remains separate.

Twenty fresh unchanged-original Ladder records match each native host. Both
original runs use Windows JDK17. Native fixtures pass 434 checks each, including
ordinary drops and failures; the original remote-World fixture excludes Item
construction and keeps notification counts separate.

Two rebuilt monitor-2 scenes pass: Arrow/Pig with 462 checks and Zombie with
466 checks. Pig health changes from ten to six with no surviving Arrow. Zombie damage changes Player
health from twenty to fifteen and statistic 2021 by five. SDK pause/save,
independent committed-state readback and absent windows pass. All six captures
were inspected. The first hit frames qualify terrain/HUD and state; actors are
visible in the paused frames, without an individual actor-draw receipt. The
Arrow scene is causal evidence, not a direct receipt for bytecode 741.

The 6,025-file public inventory stays frozen through builds, tests, original
comparisons and gameplay. Six current maps cover 14,641 entries and 6,024 files;
five bundles retain 224 source/helper pins and five exact digests. All 2,362 C
files pass the pinned formatter. Each scene preserves 2,374 source/product
inputs and 413 assets during execution. After those frozen runs, two
presentation inputs are normalized from CRLF to their exact staged LF bytes.
Python AST and exact Windows/Linux test inventories remain identical; all forty
affected tests pass again on Windows and sanitized Linux. Runtime/native C
sources and scene executables keep their qualified bytes. Three result documents
and four current maps record that successor without a retrospective byte claim.
Two admitted old-fixture failures and the strict-Clang conversion failures remain recorded; final thirteen protected
compatibility tests pass in 29.21 seconds.

The [current test record](https://github.com/frankischilling/minecraft-c/blob/0eefdcf476d3630cf5566b9fac56cce3a3cc201b/docs/testing.md#arrow-victim-damage-player-drops-and-presentation-ownership)
keeps finite native modes, historical comparisons and the remaining GS35 wake,
cold/foreign graph, delayed Slime, audiovisual and FPS limits separate.
Historical results below retain their original scopes.

The first exact-head hosted run passes formatting and both full Linux jobs
(1,170 tests each), but Windows Debug exposes three Math fixture comparisons
that assume pooled string addresses. The corrected fixture preserves exact
copied-proof and owner checks while comparing independent labels by text.
All three unpooled modes and five ordinary checks per host pass locally.
Bounded console diagnostics and retained CI Math captures now expose future
failures directly. [Follow-up run 42895038271](https://github.com/frankischilling/minecraft-c/actions/runs/42895038271)
passes exact head [`0eefdcf4`](https://github.com/frankischilling/minecraft-c/commit/0eefdcf476d3630cf5566b9fac56cce3a3cc201b):
all four jobs succeed. Windows passes 1,111 tests in 688.43 seconds, GCC passes
1,170 in 872.82 seconds and Clang passes 1,170 in 593.62 seconds. Formatting
checks all 2,362 C files. There are no skipped or unrun tests. The actual checkout
merge tree equals the published head tree. This includes the corrected Math
controls under Windows Debug; the earlier failure keeps its original scope.

## Arrow early-failure regressions

Six retained-parent modes now cover nullable World/code/Math, failed and cold
Math, and admission/FP refusal with real construction, typed inspection and
checked retirement. Local Windows MSVC Release and Linux Clang18 Debug with
ASan, UBSan and leak detection each pass the same 32 selected tests without
skips, in 55.24 and 34.04 seconds. The six new native modes pass 1,194 checks
per host; each normal/optimized Python protocol control passes twelve synthetic
positives and 205 refusals. The [testing record](https://github.com/frankischilling/minecraft-c/blob/df9538d0bc0d32126b1ccec1699b3a4bbe0ada0e/docs/testing.md#arrow-early-failure-controls)
retains the exact scope. These are targeted tests, not a full-suite or FPS result.

[Hosted run 42714384900](https://github.com/frankischilling/minecraft-c/actions/runs/42714384900)
passes this exact head: Windows 891 tests in 670.71 seconds, GCC 950 in
582.16 seconds, Clang 950 in 477.32 seconds, and formatting of 2,317 files.
There are no skipped or unrun tests. Every prior name remains, with exactly
eight additions per platform; the tested checkout tree equals the published
head. All three jobs compile and link the new fixture. The optional Arrow
workload is not compiled by these Debug jobs; its local Release comparison
retains its separate scope.

Repeated [Arrow World intervals](https://github.com/frankischilling/minecraft-c/blob/67a8dfe8cf6c5f1bd4980551fb2e03fa34445ad5/docs/performance/arrow-world-tick-baseline.md), [`67a8dfe8`](https://github.com/frankischilling/minecraft-c/commit/67a8dfe8cf6c5f1bd4980551fb2e03fa34445ad5):
twelve strict Windows Release processes pass 276 fresh intervals, 2,208 World
returns and 437,184 checks. Each process retains two warmups, 21 measurements
and 64 separate raw clock pairs; complete observations and checked cleanup pass.
Independent retained-data replay and source/product guards verify. Eighteen
affected regressions pass in 26.42 seconds. The eight-Arrow process medians
range 8.0175 to 8.2700 ms per eight-call interval. This is a local baseline,
without allocator attribution, an optimized comparison or FPS/Linux-workload
qualification. [Hosted run 42691268404](https://github.com/frankischilling/minecraft-c/actions/runs/42691268404)
passes Windows 883, GCC 942, Clang 942 and formatting 2316. No tests are
skipped or unrun; every prior test name remains, and the actual checkout
tree equals this head. Hosted Debug jobs do not enable the optional
benchmark, so this adds no Linux benchmark runtime qualification.


Optional [Arrow World tick workload](https://github.com/frankischilling/minecraft-c/blob/446fc86af727cb99278d727e01d3f5069f561b14/docs/performance/arrow-world-tick-baseline.md), [`446fc86a`](https://github.com/frankischilling/minecraft-c/commit/446fc86af727cb99278d727e01d3f5069f561b14):
three fresh Windows Release cells qualify empty/one/eight Arrows with thirty
loaded Chunks and eight real World calls each. All 4,752 checks and checked
cleanup pass; eighteen affected regressions pass in 27.81 seconds. Raw clocks
and complete observations are retained. These are single cold intervals,
without allocator attribution, repeated-cohort, Linux benchmark or FPS
qualification. [Hosted run 42686436401](https://github.com/frankischilling/minecraft-c/actions/runs/42686436401)
passes Windows 883, GCC 942, Clang 942 and formatting 2316 with no skipped
or unrun tests and the same prior test names. Its Debug jobs did not
compile the optional benchmark; local Release qualification stays separate.


Recorded Native close: [`c72316cb`](https://github.com/frankischilling/minecraft-c/commit/c72316cb3c02b16f1cb1f8e79f289f09badaceb7).
Windows MSVC Release and Linux Clang18 Debug ASan/UBSan with leak detection
each pass eighteen selected tests in 25.74 and 19.20 seconds, with no skips
or failures. Four real direct modes perform 175 checks; two existing SDK
modes add 390 checks and six World C entries. All seven target products,
complete captures, current Source and dependency/ownership guards verify.
The final eighteen-test logs are retained. The initial fixture compiler
failure and earlier missing-summary-log limitations remain documented.

[Hosted run 42677382059](https://github.com/frankischilling/minecraft-c/actions/runs/42677382059) passes this head:
Windows 883/883 in 666.00 seconds, GCC 942/942 in 603.70 seconds,
Clang 942/942 in 752.11 seconds and formatting of 2,315 files. Complete
logs show no skipped or unrun tests. All preceding names remain; exactly
six damage-close tests are added per platform. The checkout merge tree
equals the pushed head tree.
The [Living sound contract](https://github.com/frankischilling/minecraft-c/blob/c72316cb3c02b16f1cb1f8e79f289f09badaceb7/docs/entity/living-damage.md#recorded-native-close)
and [Player ally contract](https://github.com/frankischilling/minecraft-c/blob/c72316cb3c02b16f1cb1f8e79f289f09badaceb7/docs/entity/player-ally-alert.md#recorded-native-close)
describe the exact token and saved operand. Canonical ally fault branches,
consumed-nonOK, full victim741, unrestricted play and FPS remain open.


Arrow flight checkpoint: [`309f4d86`](https://github.com/frankischilling/minecraft-c/commit/309f4d86ab932747d4f49f9eb346cb4134e68e23).
Windows MSVC Release and Linux Clang 18 Debug with ASan, UBSan and leak detection
each pass fifteen selected flight/SDK/protocol/regression tests in 42.31 and
21.32 seconds. Each host executes six new native modes with 1,170 checks and
21 World C entries, without failures or skips. Source, actual runtime products,
complete captures and applicable input guards pass. Only final documentation
and its global admission record change after native execution.

The [finite original/native observations](Arrow-flight) retain all 126 fields at
seventeen paired snapshots, plus six unpaired original stages. Exactly 1,615 of
1,666 primitive cells match; constructor clock/entropy, Random, representation
and input differences remain visible. No whole-method or FPS claim follows.
The [new-head hosted run](https://github.com/frankischilling/minecraft-c/actions/runs/42657228869)
passes this exact head: Windows 877/877 in 486.90 seconds, GCC 936/936 in
778.15 seconds, Clang 936/936 in 443.02 seconds and formatting of 2,314 files.
Complete retained logs confirm unique passed names and no skipped or unrun
tests. The prior green run below qualifies its own head only.

Saved-encounter reader: [`809b9637`](https://github.com/frankischilling/minecraft-c/commit/809b9637a99a1d7d8fc917060f4ac7b29cef0307).
[Hosted run 42667830526](https://github.com/frankischilling/minecraft-c/actions/runs/42667830526)
passes this head: Windows 877/877 in 557.14 seconds, GCC 936/936 in
792.64 seconds, Clang 936/936 in 796.74 seconds and formatting of 2,314 files.
Complete retained logs confirm unique passed names and no skipped or unrun
tests. The completed flight results above qualify `309f4d86`.

A fresh visible saved-Zombie encounter passes 435 native checks on physical
monitor 2, with genuine focus, health 20 to 15, statistic 2021 plus 5, returned
terrain/HUD, SDK pause/save/title, independent NBT/statistics, screenshots and
checked shutdown. All 384 saved Chunks remain inventoried: the target Zombie
and an additional Creeper in Chunk (4,-9) are retained. Source5890, assets413
and native products stay unchanged.

The preceding native child passes 430 checks, but its controller fails an
incorrect assumption that the save contains only one Zombie: it has the target
in Chunk (0,0) and another Zombie in (6,-9). Matching every paused tag and value
with exact types now requires one target match while retaining all extras.
Normal and optimized Python controls pass. Corrected processing of those old
files is separate from the later fresh whole-scene PASS; the original FAIL
remains retained. This supplies no FPS, unrestricted combat or original
audiovisual qualification.

Preceding repair: [`1a1ce139`](https://github.com/frankischilling/minecraft-c/commit/1a1ce139fd851c8c8404a20b3a504a8c8a1a9453).
[Repair run 42625153592](https://github.com/frankischilling/minecraft-c/actions/runs/42625153592)
passes Windows 867/867 in 673.85 seconds, GCC 926/926 in 603.63 seconds,
Clang 926/926 in 714.28 seconds and formatting of 2,306 files. It updates
stale selected controller/helper/source pins and
retains the omitted failure reports. A coherent five-target Windows MSVC rebuild
passes all twelve affected CTests in 39.56 seconds, with 807 native assertions,
complete captures and unchanged source/literal-input guards.

[Run 42620910071](https://github.com/frankischilling/minecraft-c/actions/runs/42620910071)
for `3ea96305` failed eight nested/activation/kernel preflight checks per platform:
Windows ran 867 tests, GCC and Clang 926 each; formatting passed.
Local Windows passes 56 tests in 222.28 seconds,
then nineteen new/shared checks in 93.86 seconds, covering 73 unique names.
Linux Clang Debug ASan/UBSan passes all 73 together in 142.60 seconds. The 56
query modes pass 3,173 native checks per host, without failures or skips. Both
selected builds pass; this is targeted coverage. The file guard's measured local
mean falls from 4.6294 to 2.5890 seconds with identical maps, without a hosted
duration or gameplay FPS claim.

The preceding [f732094f hosted run](https://github.com/frankischilling/minecraft-c/actions/runs/42587387204)
passed Windows 830, GCC 889, Clang 889 and formatting 2,290 on attempt 1.

Earlier hosted checkpoint: [`4cfe4dc4`](https://github.com/frankischilling/minecraft-c/commit/4cfe4dc4964dc231b0dfac940a93bccb72aa79ba). All four jobs pass [run 42266346440](https://github.com/frankischilling/minecraft-c/actions/runs/42266346440): Windows 729/729 in 338.67 seconds, GCC 787/787 in 673.68 seconds and Clang 787/787 in 673.97 seconds, plus formatting of 2,189 files. Every preceding native test name remains, exactly four are added per host, none is skipped, and all four actual checkout trees equal pushed tree `0758d8c4e10f37a1a39c2bcf79d205a37508aac0`. Earlier failed full, fixture-binding and output-contract attempts retain their own scope.

The [sleeping Player reader](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-nbt.md)
adds four public cases: normal/optimized portable packet controls, native
ownership controls and the forty-row parent replay. Two fresh original VMs
each record 29 parent returns and eleven first exceptions. Both native hosts
match all forty rows, 9,909 typed scalars and 58 active source positions, with
7,600 within-call preservation cells. Portable readers pass 93 controls per
Python mode; optional private-sample transport controls pass 349 rejections
and five scope checks without launching a native process.

Two local Windows SDK profiles run on monitor 2. They check saved sleep,
Pause/Save and Quit, reselection, independent awake NBT and retained
Load/Respawn failures. Complete builds pass on Windows and sanitized Linux;
strict GCC syntax passes twelve units and clang-format 18.1.3 checks 2,189
files. The full selection history, stale scene-binding failures and exact
follow-up scope are in the [testing record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#player-sleeping-nbt-continuation).
This is finite component and prepared SDK evidence, with natural night,
original frames, whole restart and server gameplay still unqualified.

Complete public selections now pass Windows 780/780 in 577.15 seconds and sanitized Linux 766/766 in 1101.11 seconds, without skips. Every preceding public name remains and exactly four are added per host. All 5,552 guarded public inputs stay unchanged through both accepted cohorts; all 24 placed Windows game windows are on monitor 2.

The [Player tick parent comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-sleep-tick.md)
adds six public cases: normal/optimized portable readers and native transport
controls, native parent replay and client cleanup. Focused Windows and
sanitized Linux cohorts pass 11/11 in 43.73/59.89 seconds, with all 5,522 public
inputs unchanged. Readers reject 362 changed copies per mode and transport
controls reject 2,859. Native replay matches 36 profiles and 1,625 scalars;
client cleanup passes 219 checks without executing a Minecraft frame.
Original parent returns, the 32-row differing App input and unselected native
continuation effects retain their explicit comparison limits.

Complete public selections pass Windows 776/776 in 349.20 seconds and
sanitized Linux 762/762 in 994.85 seconds, without skips. All preceding
names remain, exactly six are added per host, and all 5,523 guarded inputs
stay unchanged. All 24 visible Windows test windows are placed on monitor 2.

Preceding exact source `21effab7` passes
[run 42214978291](https://github.com/frankischilling/minecraft-c/actions/runs/42214978291):
Windows 719/719 in 426.28 seconds, GCC 777/777 in 613.64 seconds and Clang
777/777 in 472.51 seconds, plus formatting of 2,180 files. All four checkout
trees equal that pushed source; all preceding test names remain, with no skips.
This checkpoint precedes the Player tick parent changes.

The [Player sleep/wake qualification](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#player-sleep-and-wake)
adds seven registered cases without removing any preceding name. Complete
Windows and Clang Linux builds pass; Windows public tests pass 770/770 in
356.59 seconds, without skips, with all 24 visible windows on monitor 2.
Linux retains 755/756 public tests in 1,039.77 seconds, with no skips; the sole failure is the unchanged 180.01-second storage guard timeout. All 5,498 frozen public inputs remain unchanged.

Native replay matches all 76 original sleep/wake profiles and 9,784 scalars
on both hosts. Eight World caller controls, Bed occupancy and native HUD/Display
controls also pass. The complete stored-air World modes perform all 361 Chunk
acquisitions and 28,880 samples. Their range callback count may be zero;
positive range coverage is not claimed. Earlier padding, buffered-output,
shader-alpha, notification and footprint fixture failures remain recorded.
Original observations, source completion checks, sanitizer settings and
watchdogs retain their scope. The storage metadata fast path preserves all 1,503 protected inputs and the unchanged 76 guards. Direct Linux runs pass in 133.149 seconds before and 123.046 after; this pair establishes no benchmark percentage. Registered follow-up passes 11/11 Windows cases in 26.08 seconds and the concurrent Linux trio 3/3 in 159.13 seconds, with storage at 133.74 seconds under the unchanged 180-second limit. The failed full run remains separate.

The preceding exact `727d4aa9` source passes
[hosted run 42191771974](https://github.com/frankischilling/minecraft-c/actions/runs/42191771974):
Windows 712/712 in 409.76 seconds, GCC 770/770 in 350.89 seconds and Clang
770/770 in 435.79 seconds, plus formatting of 2,176 files. All four checkout
trees equal pushed tree `345db345cd31fcec04af310cfcecc516490548d8`.
These results do not qualify later source or the loaded-night route.

Hosted [run 42189248809](https://github.com/frankischilling/minecraft-c/actions/runs/42189248809)
at `fd11d600` passes Windows 712/712, Clang 770/770 and formatting. Every
prior native test name remains and thirteen are added in each completed job.
GCC fails before runtime on two fixture sign-conversion warnings; explicit
unsigned byte promotion resolves the reproduced local diagnostics without
changing production, original observations, assertions or strict flags.

The broader Bed public cohort passes Windows 763/763 in 353.88 seconds.
Sanitized Linux retains one unchanged 180-second storage-guard timeout at
748/749 in 955.85 seconds. No registered test is skipped, all prior names
remain and all 5,474 public inputs stay unchanged. A subsequent one-file
catalog change preserves all 1,502 protected entries and all 76 guards;
diagnostic profiles reduce directory enumeration while leaving workdir/alias
validation intact. Registered storage follow-up passes in 10.08 Windows
seconds and 124.95 Linux seconds; the Linux three-case cohort passes 3/3
in 136.85 seconds with unchanged inputs and watchdog. These results have
separate scope from the failed full run in the
[test record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#broader-public-suite-and-storage-source-catalog).

The [Bed placement/daytime qualification](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#bed-placement-and-daytime-interaction)
keeps the initial 12/13 component failures and the corrected World replay:
85 original profiles, 2,569 scalar comparisons and 4,834 native checks pass
on Windows and sanitized Linux. Five fresh headless cases pass in 19.46
seconds. The visible placement opportunity fails focus during loading before
any Bed action; its two Python input-fixture controls pass. All 5,473 public
files remain unchanged across that cohort. Loaded placement, notice and
save/readback receive no credit from the failed opportunity.

Canonical portable packets retain all observations, journals, historical
producer/helper identities and 98 JDK/SDK fingerprints; raw attempt trees
remain private. The [reader CPU cohort](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/reference-readers.md)
uses twelve serial fresh processes and retains every one of 1,167 controls.
Normal-reader CPU medians are 66.95295% lower on Windows and 64.83001% lower
on WSL. Neither native execution, whole-CI time nor FPS follows from those figures.

Hosted [run 42167936398](https://github.com/frankischilling/minecraft-c/actions/runs/42167936398)
qualifies source `0f706d1`: Windows 699/699 in 385.35 seconds, GCC 757/757
in 565.98 seconds and Clang 757/757 in 305.51 seconds; formatting checks
2,162 files. Every preceding test name remains, with twelve Windows and
thirteen Linux additions, and no registered skip. All four merge-checkout
trees equal source tree `2c5ba121`. These results precede the new Item355,
Bed activation and sleep-prefix work.

The [saved-Bed qualification](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#saved-bed-respawn-geometry-and-hud-messages)
records native/original coordinate, exit, geometry and chat comparisons on
Windows and sanitized Linux. Valid/missing Windows scenes pass 1,013/977
checks in 14.86/11.00 seconds on monitor 2, including direct source save,
independent NBT readback and cleanup. Two original VMs accept copies of earlier
C-written Player files; this does not establish a complete World restart.
The initial chat-setup and empty-list assertion failures remain retained.

The frozen full suites retain Windows 769/770 in 449.91 seconds and sanitized
Linux 746/748 in 753.05 seconds, with all 5,412 files unchanged and no skipped
registered test. An old Bed-render frontier assertion is corrected to check
real geometry. The storage fixture reuses its normalization table within
each Chunk, preserving all assertions and the 180-second watchdog. Both
follow-up cases pass on each host; the failed full runs remain retained.
Eight fixed-work processes show identical outputs and a 98.519% lower
fixture-construction median. This establishes no gameplay FPS improvement.

At `148379ff`, the exact local selection passes 14/14 Linux cases and
15/16 Windows cases. The failed valid-Bed receipt completes replacement
with health 20, while Pause is open and Remote Desktop owns foreground
focus. Hosted run `42166741097` exposes a separate MSVC Debug local-view
warning. Explicit native-local initialization preserves the source call
order and strict diagnostics. The failed build and focus opportunity
remain recorded in the test guide.

At preceding checkpoint `b379e08f`, hosted
[run 42153149676](https://github.com/frankischilling/minecraft-c/actions/runs/42153149676)
passes Windows 687/687 and both Linux compilers 744/744. All four checkout trees
match the pushed tree, all prior test names remain, five are added per native
job, and none is skipped. These public cases keep separate scope from local
SDK foreground failures and the later saved-Bed source.

The [death/respawn guide](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/death-respawn.md)
records new Java-free death/scatter and World controls, a 72-row original
death-screen component packet and bounded Windows loaded integration. The
first loaded opportunity passes 1,049 checks in 14.83 seconds on monitor 2:
two real Respawn clicks and one partial-publication cleanup. Captures show the
death screen and healthy returned World. That scene covers World spawn;
Nether routes, Linux loaded play, original pixels/audio, general focus
reliability and FPS remain unqualified.
The strengthened opportunity passes 943 checks in 21.11 seconds, adding a
borrowed-display retirement assertion. Focused checks pass 14/14 on Windows
and 13/13 on sanitized Linux. The separate full runs retain Windows 750/755 and
Linux 731/735: older removal assertions and inherited-fixture guards fail.
The test guide records their corrections and subsequent reruns; these failures
remain separate from the preceding historical focus/draw failures.
Corrected selections pass 16/16 on sanitized Linux and 17/18 on Windows,
including a fresh 1,911-check Lever scene. The remaining respawn assertion gets
a three-opportunity diagnostic cohort: pass/fail/pass. Its failed receipt has
a healthy new Player and completed replacement, but Pause is open and Remote
Desktop owns foreground focus. The whole cohort remains failed.

Player damage has a Java-free 28-call original replay and separate armor,
burning-timer and fall-landing controls. The [test scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#player-damage-armor-and-landing)
keeps component comparisons, authored landing checks and the preceding Windows
reload-cycle run separate. The reload window ran on monitor 2; no fresh manual
pixel or FPS qualification is claimed.

Hosted [run 42135866656](https://github.com/frankischilling/minecraft-c/actions/runs/42135866656)
passes exact source checkpoint `359e663a`: Windows 682/682, GCC 739/739,
Clang 739/739 and formatting at 2,126 files. Every preceding test remains,
four Player/armor tests are added per native job, and none is skipped. The
interrupted local full suites remain incomplete, with separate foreground and
Zombie draw failures. Two later unchanged Zombie opportunities fail at row
selection and pass; the original draw cause remains unresolved.

## Grass and Leaves query diagnostics

The [qualification and reproduction guide](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/random-block-ticks.md)
retains two separate CPU cohorts of 168 measured samples each. Complete planes,
persistent scratch, ordered queues, callbacks, Random state and native owners
match across the real detailed/failure bodies. A narrow untouched cave seed
word remains recorded independently. Three caller failure controls retain exact
nested diagnostics and provider GET counts; the existing eighteen leaf profiles
remain unchanged.

Full Windows and Linux builds pass. Each host passes 16 focused tests with
3,215 unchanged guards; Linux uses Clang Debug with ASan/UBSan and leak checks.
The six-process native frame cohort remains unqualified after two baseline
focus failures. All attempts and rejected harness builds remain retained,
without an FPS improvement claim or new original-game coverage.

## EW render getter diagnostics

The [CPU receipt and reproduction guide](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/chunk-rendering.md)
retain eight processes and all 336 samples over six typed getters. One compiled
workload supplies identical actual calls. Native replay preserves 950 original
rows and passes 8,470 checks; a deliberate success-contract mutation is rejected.
Windows passes 22 focused tests with 5,058 unchanged inputs. Linux Clang Debug
passes 20 with ASan/UBSan, leak detection, Xvfb/software GL and 4,001 unchanged
inputs. These checks cover actual compilation, flat/AO faces, Fluid, Lever
geometry, Redstone and both benchmark adapters.

The separate six-process uninstrumented frame cohort remains failed. Two
baseline processes lose foreground validity, end paused and advance fewer
World-time steps than coordinator returns. All three optimized processes pass,
but no aggregate or passing-subset FPS gain is qualified. Every attempt stays
retained, including the earlier failed three-process baseline. General native
focus reliability and sustained FPS remain unqualified.

## Saved Lever circuit and Redstone particles

The [saved scene](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/lever_placement/README.md) passes
one post-fix Windows opportunity: 1,945 checks, 19 evidence-corruption controls,
four ordinary SDL taps, Dust power 0/15/0/15 and powered save/reselection.
All 2,143 guarded source/product inputs and 413 assets stay unchanged. Six
actual terrain batches match active words from a new 160-row original scene
packet; the full CPU replay also checks inactive words. Outlines and selected
cell operands are checked independently. Natural Redstone particles occur
during returned World/HUD frames.

The prior actual missing-allocation failure remains retained. The implementation
adds genuine IM constructors, tick and XW draw. Two original VMs agree on 30
component rows; native replay matches all 30, audits 38 independent constructors
and rejects 53 corruptions. A deterministic WorldAccess regression and separate
CPU draw/admission controls pass. The documented unbegun-NW and NULL-display
fixture corrections preserve their failed runs and original comparison rows.
Windows MSVC Release passes all 20 focused tests in 11.29 CTest seconds.
Linux Clang 18 Debug builds the client and passes 20 focused ASan/UBSan tests
in 39.17 CTest seconds, with all 4,954 guarded non-document inputs unchanged.
The wider display-enabled Windows public run remains failed at 701/704 in
481.62 seconds. Cow and Ladder failures record `msrdc.exe` holding foreground
focus. A returned-frame light-control pause assertion also fails; focus/timing
is a hypothesis for that case, and its isolated counterpart passes in the same
run. No reroll or source repair replaces the failed evidence. General circuits,
Linux loaded play, focus reliability, original pixels/audio and FPS remain
outside this finite qualification.

The first `7b84fae3` hosted run passes both 733-test Linux jobs; Windows passes
675/676. MSVC Debug exposes a scene fixture that omitted Java's zeroed allocation
prestate before constructor stores. Two local debug-stack runs reproduce the
failure. Zeroing the fixture restores all 160 literal rows, with runtime and
original observations unchanged. Earlier SDK receipts retain their captured
source scope.

## Lever behavior and geometry

The [Lever component checks](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/lever.md) pass on Windows MSVC Release and Linux Clang 18 Debug with ASan/UBSan. Native replay checks 209 complete original effect records and two floor choices against its own Random stream. The original packet retains 244 calls per VM; its 33 left-click wrapper rows stay outside that replay. Separate actual mining-start tests exercise left-click toggles and a retained failed activation. Rendering matches 32 original flat-shading rows and all 576 words per row.

At `eb94d63b`, the full enabled Windows suite passes 652/652 in 238.64 seconds. The earlier 650/652 run remains failed; two negative Rail/Detector fixtures used a formerly unimplemented Lever child. They now use Button 77 without changing the failure-order assertions. Linux builds the graphical client and passes seven focused tests in 5.85 seconds, preserving 4,895 non-document inputs. GCC 13.3 syntax-checks 12 selected units. Loaded gameplay, persistence, original pixels/audio, arbitrary circuits, server lifecycle and FPS remain separate work.

Hosted formatting then exposes the local 18.1.8 versus CI 18.1.3 mismatch. The follow-up restores five initializer macro layouts and requires clang-format 18.1.3 before editing. Earlier format results keep their own version scope; gameplay logic and initializer data are unchanged.

## Redstone Torch lifecycle

The [client 75/76 replay](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/redstone-torch.md) matches 203 original case records on Windows MSVC Release and Linux Clang Debug ASan/UBSan. Eight fresh original VMs retain two complete repeats. Twenty-one packet controls pass; separate native controller controls audit the actual four processes. List lifetime and allocation controls pass 1,946 checks per host. The metadata texture packet separately covers 160 calls per original VM, 160 native calls and 54 native detail checks.

One Windows SDK opportunity observes lit76 and its actual future deadline, then natural off75, continued World/HUD/held frames and normal save/reselection. It passes 1,193 checks and independent NBT readback with all 3,784 conservative frozen inputs unchanged. The saved pressed Plate is a declared transient input. Four unpublished Item constructions retain an explicit unobserved Entity frontier; full entropy qualification remains false. General circuits, original GUI/pixels/audio and FPS remain separate.

The separately built public SDK fixture also passes its first opportunity: 1,232 checks, save at time 14, distinct-owner reselection at time 15 and all 3,792 frozen inputs unchanged. Its C and scene ledger match the first fixture exactly. Eleven final focused CTests pass in 19.22 Windows and 88.35 Linux seconds. The full Windows build passes.

## Redstone Item use and SDK placement

The [54-call replay](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/redstone-use.md) passes on MSVC Release and Clang Debug ASan/UBSan. Four fresh original VMs preserve separate use/support cohorts. Sixteen packet tests and 106 comparator controls reject corrupted outcomes, frames, entropy, queue/Set history and native protocol. All 17 focused CTests pass in 24.76 Windows and 30.40 Linux seconds.

One Windows SDK placement/save/reselection scene passes 3,051 checks in 8.41 seconds and 27 post-capture corruption controls. Actual terrain bytes, held count, used331 and independent Region/Player NBT agree. Placement compile operands are paired; reload initial compile is explicitly unpaired. This establishes neither a loaded original scene nor general focus reliability or FPS.

## Redstone World rendering

The five original cohorts contain 100 direct renderer calls. Their packet has 26 integrity and semantic tests. Windows MSVC Release and Linux Clang Debug ASan/UBSan each pass seven focused CTests and nine neighboring renderer regressions. Replay matches 310 literal records and the separate original owner receipt; the native dispatcher join has 70 assertions.

The signed input has twelve request slots and ten actual Chunk owners. Original packed keys alias the final two requests to loaded base Chunks. Native preparation and unique retirement preserve those aliases. A separate internal stress uses different Block/code Registries and establishes no ordinary Java cross-loader behavior.

[Redstone World rendering](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/redstone-world.md) records the commands, exact source scope and retained failures. No loaded rendering or FPS gain is claimed.

## Native product retention

Visible World controllers preserve the selected executable, adjacent native
libraries and available SDL candidates before launch. Eighteen filesystem and
controller tests pass on Windows and Linux, including preservation of native
failures when the final save snapshot also fails.

The first two-mode validation passes Torch placement and fails during support
mining. Its preserved executable contains the existing corrected SDL focus
body. Windows reports Canvas focus while SDL reports no keyboard owner; the
cause remains open. Finite green controls do not qualify general reliability.

[Capture contract and remaining focus work](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing/native-product-capture.md)

## Ordinary Torch placement and removal

Two fresh original VMs agree on 193 Torch effect records and nine exceptions.
Windows MSVC Release and Linux Clang Debug ASan/UBSan match every record and
independently audit each process's own 34 drops, without reseeding streams.
Packet and comparator tests reject 75 and 49 corruptions. Ten focused tests
pass in 17.66 Windows and 27.77 Linux CTest seconds.

The final Windows SDK placement and support-removal profiles pass 3,242 and
5,724 checks in 6.66 and 7.87 seconds. Each preserves 1,999 inputs and 413
assets, checks exact native Torch geometry and normally propagated light,
then independently decodes Region/Player NBT after save/reselection. All
thirteen files retain their bytes except the actual eight-byte session token.

[Detailed scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/torch-placement.md)
records the 441-Chunk prelaunch correction, three earlier lighting failures
and two native focus refusals. Neither runtime lighting nor focus handling
changed. No original-pixel, general focus-reliability, Linux loaded-play or
FPS result is claimed.

## Plant placement and save cycles

Two ordinary original VMs repeat all 864 plant predicate calls. Windows MSVC
Release and Linux Clang Debug ASan/UBSan match the complete 873-line transcript,
with 61 packet and 34 comparator corruption controls. Ten focused tests pass
in 16.50 Windows and 28.03 Linux CTest seconds.

Two Windows SDK placement/save/reload profiles pass 1,617 Sapling checks and
1,627 Flower checks, each in 8.00 seconds. Each preserves 1,992 inputs and 413
assets, checks exact native crossed-plant geometry, and independently decodes
the saved Block, metadata and Player Inventory. All thirteen files preserve
their bytes through reselection except the actual eight-byte session token.

[Detailed scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/plant-placement.md)
retains the pre-change native refusal, preparation and path-comparison
failures. No runtime change was made for the fixture corrections. Original
pixels/audio, Linux loaded play and FPS remain outside these finite checks.

## Item appearance and foliage GUI

Windows MSVC Release and Linux Clang Debug ASan/UBSan match all 4,307 selected
original lines: 202 Item class rows, 4,040 appearance profiles, 64 live-texture
profiles and completion. The original packet has 49 corruption controls and
the native comparator has 35. Native Inventory Block controls pass 19,999
checks per host; six parent-renderer regressions also pass on each host.

Sixteen genuine native GUI calls pass 350 checks per host. Windows takes 5.67
CTest seconds; Linux software GL takes 12.64 seconds for its outer cohort,
with leak detection and halt-on-error. Actual cleanup takes four calls/three
BUSY returns on Windows and 26 calls/25 BUSY returns on Linux. Both preserve
their captured inputs and all 413 assets. Linux isolates the actual account
game-directory path and preserves the host directory's contents and identity.

[Detailed scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/appearance.md)
retains the first Windows transport failure and pre-change UBSan overflow.
Native imported-texture checks establish no original-pixel, loaded-play or
FPS result. Historical Workbench joins and failed frame/focus cohorts remain
separate.

## Placement metadata comparison

Two fresh unchanged original VMs agree on all 4,040 metadata calls across
202 Items and 38 runtime classes. Windows MSVC Release and Linux Clang Debug
ASan/UBSan match the full scalar/class transcript. Both hosts pass eight
focused tests; Linux completes in 7.52 CTest seconds with leak detection and
halt-on-error. Real Item-use controls pass 861 checks on each host, including
five Wool/Log/Leaves placement prefixes and normal false-setter branches.

The historical Workbench receipt is sealed and has 74 public controls.
Its explicit `--current-sources` comparison still rejects source drift;
later unrelated edits grant no new SDK qualification and need no replacement
capture to keep the old evidence valid. No new FPS measurement is claimed.

## EW metadata CPU and frame scopes

The [metadata guide](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/chunk_cache_metadata.md)
records the optional public/failure targets and coordinator. One compiled
workload serves both accessors. Retained Windows qualification includes 950
unchanged original-reference rows, 3,541 native checks, 26 CPU control rows and
56 samples. Median cost per 65,536 reads falls from 9.06405 to 1.08805 ms;
the 87.995984% reduction applies to this getter workload, not scene FPS.

The separate [EW frame cohort](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/chunk_cache_metadata_frames_windows.json)
retains eight attempts: five pass admission and three lose foreground validity
and end paused. Source/product/asset guards pass, but the cohort remains FAIL.
No retry, aggregate or passing-subset gain estimate is claimed. Current public
suite outcomes are recorded below; the CPU timing scope is unchanged.

## Captured EW Workbench native completion

Four Windows SDK profiles pass 7,446 checks in 29.83 CTest seconds. In
Clean / Container / Player / World order, counts are 1,679 / 1,677 / 2,064 /
2,026 and CTest times are 7.57 / 7.31 / 7.33 / 7.59 seconds. All 1,979 inputs
(1,450 runtime, 527 harness and two binaries) and 413 assets remain unchanged.
The guard records zero last-input timestamp changes and the passive monitor
records one; neither observation identifies a human or establishes no input.

The fixture drives the documented BUSY-only bootstrap join with the normal
35,000-attempt bound, 1 ms delay and same retained nonnull owner. Controlled
menu/ownership refusals remain one-shot, and window/disk checks stay intact.
All four joins actually take one call with zero BUSY returns. Three separate
clean regressions pass 1,677 / 1,797 / 1,619 checks, also with one-call joins.
The earlier startup-resource-cleanup BUSY failure remains preserved; its exact
child is unresolved, and a natural BUSY-to-OK transition remains unobserved.
These results retain their native completion scope alongside the full suites.

## EW checkpoint public suites

Windows finishes 684/685 CTests in 247.42 seconds (255.9969 seconds outer).
Only `client.world_selection_animals` fails: its Pig profile records Source
focus 0, paused 1 and display-active 0 at 77 frames/35 ticks, with
`msrdc.exe` / `TscShellContainerClass` in the foreground. This is distinct from
the historical frustum failure. Three passive input-timestamp changes establish
neither a human nor the cause. No current full Windows pass is claimed.

Linux Clang 18 Debug passes 674/674 in 147.72 CTest seconds (268.4867 seconds
outer), using ASan/UBSan with leak detection, halt-on-error and stack traces,
under Xvfb/software GL. Both cohorts preserve 4,767 source inputs, 638 products
and 413 assets, with no drift or observer errors.

Both metadata CPU executables pass 6,342 fresh controls each on each host,
with zero timing samples. ChunkCache and Fluid pass, along with the 43-method
frame, 18-method static-CPU and 71-method native-packet audits on both hosts.
The earlier qualified MSVC getter timing remains separate from these semantic
controls, all historical full suites and the two failed frame cohorts.

## Ordinary frame admission

The [earlier frame receipt](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/client_frame_work_qualification_windows.json)
retains all eight attempts from four alternating rounds. Seven pass individual
admission. Round 1 current fails focus/native-foreground checks and ends paused,
with 191 World coordinator returns, 189 World-time steps and 189 calls each
to random-Chunk and random-display work.
Source, product and asset guards pass; the cohort remains FAIL. No aggregate
FPS or passing-subset gain estimate is claimed; there is no retry.

Each interval needs at least ten seconds, complete focused frames, finite
identical endpoint pose, and complete matching graphics identity. Outside the
timed window, the observer reads completed counters and live World time.
The parser requires coherent raw/checkpoint baselines and actual unpaused
simulation advancement. Individual zero-tick frames remain included, and
natural work totals may differ between processes. Every declared profile must
qualify and match save/assets/context/GPU/entry pose before cohort admission.
Legacy frame-only captures lack these independent checkpoints and keep their
original historical scope. Audit the new receipt with
`python -B tests/tools/benchmarks/test_client_frame_work_qualification.py`.
The [frame contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/client_frames.md)
records the endpoint and graphics-identity limits.

## Registry, cache and save progress

The current Windows Release rebuild completes 811 commands in 74.333 seconds.
Seven focused Registry/cache/source-saving tests pass in 1.42 seconds. The
registered-target Windows build then passes in 25.61 seconds. Public stage
passes in 0.55 seconds, its nine parser methods in 1.37 seconds and the CPU
auditor's eight tests in 2.95 seconds. Linux Clang 18 Debug ASan/UBSan builds
in 26.656 seconds and passes nine focused tests in 2.04 seconds, including
all six public stage cases, with leak detection and halt-on-error enabled.
An initial strict Clang test-literal failure remains retained; grouping the
literal preserves its intended bytes. The preceding repaired Linux build takes
118.257 seconds. These build times are not a controlled speed comparison.

The five-test Windows client cohort passes in 55.51 CTest/55.626 outer seconds:
World selection takes 35.45 seconds; farming passes 2,289 checks in 6.03 seconds,
Food 1,847 in 7.03, Dye 2,857 in 6.76 and Create World unit controls 207 in 0.20.
The last is not fresh World-creation SDK coverage. All 1,978 selected sources,
635 products and 413 assets stay unchanged. The 31-sample guard has zero changes;
the during-run monitor has one, so strict quiet and input-cause qualification
are not established.

A separate actual `client.create_world_loop` SDK run passes 2,616 checks in
26.50 CTest/26.639 outer seconds. Typed name/seed777, normal-loader HUD return,
initial-save=1, ordinary Save and Quit, independent disk/Player readback and
reselection through two distinct epochs pass; reload has initial-save=0.
The same source/product/asset counts stay unchanged, with zero guard and monitor
changes. The local option adds this test without changing runtime or Settings.
The first frozen full suites remain FAIL: Windows 683/684 in 291.08 CTest /
295.948 outer seconds, Linux 672/673 in 156.78 / 210.689 seconds. Their sole
failure is the previous Workbench packet's exact old runtime-source set.
Both retain all 4,754 sources, 635 products and 413 assets unchanged. Windows
products are 546 executables/88 libraries/one DLL; Linux has 547 ELFs/88 archives.
The Windows monitor records one change in 1,147 samples, without strict quiet
or cause qualification. All Windows native graphical/reload/creature tests pass.

A fresh four-profile Workbench successor passes 7,574 checks in 30.28 CTest /
41.386 outer seconds. Clean/Container/Player/World have 1,722/1,741/2,045/2,066
checks and 7.55/7.56/7.45/7.70 seconds. Its 1,450 runtime files, 526 harness files,
two binaries and 413 assets remain unchanged. Guard changes are zero and monitor
changes one; all 57 controls and current/private/history/log audits pass. The
prior Dye packet, validators, captures, binaries and failures remain immutable;
no old receipt is rebound. This fresh terminal-flow capture does not replace
full-suite results or establish an FPS, full-save or growth comparison.

Default cache controls are added after the frozen suites: all 780 pass on both
hosts, in 0.15 native/0.21 total Windows seconds and 2.16/2.18 Linux seconds.
GCC 13.3 syntax-checks 19 units under the actual C17/FP/sanitizer options, without
full GCC runtime credit. clang-format 18 passes all 2,050 files. Source-binding
preflight now calls the packet's unchanged strict audit before a long suite;
it refreshes no native receipt and supplies no bypass.

The final Linux full suite passes 674/674 in 151.85 CTest/205.075398 outer
seconds. Windows remains FAIL at 684/685 in 269.09/274.0573 seconds. Both preserve
all 4,754 sources, 636 products and 413 assets, and the Workbench packet passes.
Windows fails only the animal scenario's Pig draw-prefix gate: eight frames,
delayed=1, undrawn=7, entityframes=0, bt=0, paused=0 and screen=NULL. Returned-frame
guards succeed, but Pig frustum selection is false before presence/model calls.
The cause remains unresolved, without Timer/focus/input/FPS attribution or a
waiver/repeat. Its monitor records one timestamp change. The earlier native
animal pass, first packet-binding failures and older focus failures retain
separate scope.

At that checkpoint, hosted exact-revision checks were still pending.
Later results retain their own scope and do not replace the native Windows
failure recorded above.

The [frozen Windows CPU receipt](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/static_cpu_windows.json)
keeps four alternating rounds/eight fresh processes for the Block public getter:
168.526 to 28.962 ns/get, 82.814% lower median cost, with 1,011 controls per
process. The selected cache validator reduces mixed-key medians by 96.625%,
97.323% and 93.703% for 513/1,024/4,096 entries. Deliberate one-bucket keys are
7.552%, 3.343% and 2.592% slower. All 780 controls per process pass. QPC is
primary; coarse raw CPU values, rejected candidates and unfavorable rows remain
retained. These are CPU workloads, not FPS or original-method comparisons.

The receipt keeps all 32 processes and 440 timed samples in their distinct
cohorts; its auditor and eight corruption-test methods pass. Separate Windows
public smoke checks pass 1,032 Block and 780 cache controls without timing or
comparison credit. Additional untimed checks and the new Block POSIX clock
path do not inherit historical binary or Linux timing qualification.

Six frozen Source save-stage profiles pass 378 native checks. The first full
save's 63-check capture remains the same process: its original parser failure
is preserved, while a pure retained audit requires exact Compound10 empty
lists before writing and Byte1 empty lists afterwards. All nine other checked
Chunk fields and unwritten record bytes remain exact. Five subsequent profiles
pass both progress failures, NULL override, nested restoration and permanent raw export.
The public projection has separate current Windows/Linux passes above. The
[saving contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/saving.md#source-progress-ownership)
records the shared Source/public/options behavior and lifetime limits.

The retained private Linux Food phase capture has 33.716 seconds in population
and 1,235,464 generic GETs after a definite historical observer export. Maximum
cache count is 382, excluding the larger-map path from that stall. The Source
progress escape is separate. Eligibility-only fixture reads now use the current
provider's scalar count; captured-provider rebinding and malformed-cache tests
retain their declared limits. No Source work, input, frame, clock or gameplay
assertion is repaired. Linux Food interaction, current scene FPS and full
parity remain unqualified. See [phase scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/world-queries.md#retained-linux-phase-diagnosis).

## Dye checkpoint

Hosted [run 41794361719](https://github.com/frankischilling/minecraft-c/actions/runs/41794361719)
passes all four jobs for `44483ff9`: formatting checks 2,043 files, Windows
passes 630 tests in 257.93 seconds, GCC passes 687 in 517.30 seconds and Clang
passes 687 in 381.09 seconds. Every actual checkout is merge `3f6e98de`, whose
Git tree equals the pushed head's tree. These asset-independent checks have a
separate scope from the local Windows scene failures retained below.

The [bone meal comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/dye-use.md)
replays a separately captured 39-wrapper original cohort on Windows and
sanitized Linux. Thirty-six complete selected outcomes match; three callback
effect prefixes retain distinct native LIMIT and original IllegalStateException
causes. Both actual Random owners, live GM.b aliasing, count/callback order,
all five Chunk-array diffs, final Block/metadata maps and used statistics stay
checked. Twenty-three comparator corruption controls and ten malformed-output
fixtures pass. Windows and sanitized Linux separately match 33 original Dye
icon profiles; the four focused Windows icon/render tests also pass.

The Windows `client.dye_loop` scene passes 3,136 checks in 7.96 seconds with
1,994 selected inputs/products and 413 assets unchanged. One ordinary input
matures Crop stage 0 to 7, changes the same Dye Stack from count 2 to 1 and
increments its real used statistic once. HUD/held icon 191, health 5, section
replacement and save/title/reselection pass. All 48 position/UV records at both
stages match executed-original Crops geometry; colors use a separate
source-lighting check. Independent Region/NBT decoding confirms Crop stage 7,
health 5 and slot 0 Dye 351/count 1/damage 15. This is not an original-pixel
comparison. Enable `MC_ENABLE_CLIENT_DYE_TESTS=ON` with display tests and
imported resources, build `mc_test_dye_loop`, then select `^client.dye_loop$`.

The first SDK process reaches its completed input receipt, then fails a compound
post-use assertion; the exact failed term remains unresolved. The first native
replay parser also rejects the existing bootstrap prelude before its exact
two-line contract is corrected. An initial cold-owner fixture wrongly expects
the Java-new facade to produce a cold RAW Item; the corrected test uses
Registry-owned RAW metadata. The original GM-first initializer failure and its
declared LF/path diagnostic projection retain their raw evidence. No passing
retry erases these failures or establishes the first SDK failure's cause.

Four fresh Workbench shutdown processes pass 8,259 checks in 61.63 seconds,
preserving 1,449 runtime files, 526 harness files, two binaries and 413 assets:
1,977 selected inputs. All 57 public controls and private/history/cohort-log
audits pass. The first guard refuses launch and remains NOT_RUN. The passing
guard records no timestamp changes; its passive cohort monitor records one,
which identifies neither a human nor a cause. The previous 8,499-check,
63.31-second Food/Registry receipt remains historical. This Workbench scenario
does not invoke Dye growth or measure frame rate.

The final Linux build completes, and its Clang 18 Debug ASan/UBSan public
suite passes 670/670 tests in 164.89 seconds under Xvfb/software GL, including
the 33-profile icon replay. The enclosing helper takes 221.574 seconds.
GCC 13 passes syntax-only checks for seven units; this supplies no full GCC
build or runtime credit.

Windows passes 679/681 public tests in 350.24 seconds, with chicken/Wolf focus
failures. A separately retained quiet repeat passes 679/681 in 317.34 seconds:
Wolf passes, Cow fails initial loaded focus, and the reload decoder rejects a
metadata-only rotation. Neither is a full Windows pass. All four Dye
packet/native tests pass in both Windows cohorts and Linux. Each bracket
preserves 4,742 source files, 544 products and 413 assets; Windows products
are 543 executables plus one DLL, and Linux products are ELFs.

The quiet guard has 31 samples and zero timestamp changes; its passive cohort
monitor records nine, identifying neither a human nor a cause. All 17 public
visible foreground tests share `mc_desktop_focus`; no overlap gap was found.
The reload native process completes ten epochs and 5,931 checks, and all ten
individual save-stage decoders pass. Only `after-3` to `before-4` changes
`alpha/level.dat` LastPlayed and rotates its prior bytes to `level.dat_old`;
Time 23, Player data and region bytes are unchanged. That interval includes
a completed loaded frame. Pause pass-0 saving is consistent with the bytes,
but the exact writer remains unresolved. No test waiver, automatic retry or
production repair follows. [Detailed test scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#bone-meal-block-use-dye-icons-and-loaded-crop)
retains the failures. Broader single-player completion, loaded Grass/tree
growth, Sheep coloring, original pixels/audio and FPS remain open.

## Earlier build and qualification scopes

Linux hosted builds compress final ELF debug sections with
`CMAKE_EXE_LINKER_FLAGS=-Wl,--compress-debug-sections=zlib`. Source-line
diagnostics, sanitizer instrumentation and the full test inventory remain
enabled. The change addresses a GCC runner disk-exhaustion failure during
linking. The parallel unused-SDK cleanup now also removes .NET to reserve
capacity. Local compression and sanitizer checks are separate from hosted
qualification. See [build details](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/building.md).

The Food/Registry frozen public cohort passes 677/677 Windows tests and
666/666 Linux sanitizer tests, with source/product guards unchanged. The
separate Windows Food scene passes actual clicks, HUD/held drawing and
save/reselection; Linux loaded input retains its own pre-input diagnosis.
See [current test scopes](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#food-use-and-registry-random-ticks).

The preceding farming Linux sanitizer cohort passes 663/663 tests. Windows passes
671/674; three saved Water/Lava/Ladder camera or picking checks remain failed.
The [test record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#hoe-and-seeds-use)
keeps their source/product guards and refused passive input retries. Linux CI
now overlaps Android cleanup with configuration and waits for both before build;
the orchestration controls establish no whole-job speedup.

The [Hoe/Seeds packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/item/farming_use/README.md)
has 118 original calls from two ordinary VMs and a read-only JDI target with
identical stdout. Windows and sanitized Linux compare 57 Stack-wrapper effect
rows: 54 complete selected outcomes and three native callback-refusal prefixes
whose exception classes remain unqualified. All 24 packet corruption controls
and nine negative comparator controls pass. Separate actual-owner controls pass
519 checks, including 32 farming calls and a sealed-inventory refusal control. The 61 direct original Item calls remain
outside native replay.

The saved Windows farming scenario passes 2,343 checks in 6.84 seconds. Actual
clicks till Dirt and plant Seeds; the hotbar key, used statistics, two replaced
section definitions and all 48 original stage-zero position/UV words are checked.
Ordinary Save and Quit and reselection preserve Farmland, Crops and both Inventory
slots under independent Region/Player decoding. It retains 1,984 inputs and 413
resources unchanged. Broader farming, original pixels/audio, Linux loaded play
and FPS remain unqualified. See the
[farming contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/farming-use.md).

The final native Player-retain classifier preserves BUSY for a sealed terminal
Inventory. Its genuine lifecycle regression passes with the existing controls.
The rebuilt loaded farming scenario separately passes 2,640 checks in 9.76
seconds. Four fresh Workbench shutdown profiles pass 8,515 checks in 66.08
seconds; all 57 packet controls and capture/history/log audits pass. Each capture
retains 1,967 selected inputs and 413 resources unchanged. Earlier source/product
snapshots retain their own qualification scope.

## Crops checkpoint

Crops rendering matches 44 original calls, 88 native input/observation rows and
15,744 appended words. Three original VMs agree; all 20 packet corruption
controls pass. Four metadata stages extend the real section fixture to sixteen
profiles. A saved Windows Farmland/Crops scene passes 2,624 checks in 9.39 seconds,
including all 48 original position/UV records, picking/outline, mesh reuse,
light-driven recompile and cleanup. See
[Crops evidence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/crops-world.md).

The optional [raw Chunk benchmark](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/world_random_tick.md)
retains all 504 timed samples across initial and independent confirmation
cohorts. Confirmation medians fall 14.92% for air and 9.60% for stone, with all
361 Chunks and 28,880 samples active. Complete error/cursor/owner/Random controls
and all 76 frozen-original/public outputs match. These bounded CPU results do
not establish an FPS improvement.

The current runtime's four Windows Workbench shutdown profiles pass 8,115 checks
in 60.86 seconds. Each capture retains 1,448 runtime files, 514 harness files,
two binaries and 413 resources unchanged. The earlier failed cohort and refused
input guard remain retained; the complete passing cohort follows a coordinated
idle interval without source or assertion changes. General focus stability
remains unqualified.

All 57 Workbench packet controls and public/private/history/cohort-log audits
pass. clang-format 18 checks 2,033 C/header/handwritten-fragment files. GCC 13.3
compiles all eleven changed/new C units across six actual configured Ninja option
sets with unchanged warning, C17, floating-point and sanitizer flags. This is a
compiler-substitution replay of the Clang configuration, not a complete GCC build.

The full Linux Clang 18 Debug ASan/UBSan public suite passes 661/661 tests in
181.82 seconds under Xvfb/software OpenGL. Windows MSVC Release passes 669/672
in 352.94 seconds. Creatures record Remote Desktop foreground; Zombie fails its
initial display-active gate; Water reports missing SDL keyboard focus despite
native Canvas focus. All 4,631 source inputs, including 1,448 runtime files,
match across hosts and remain unchanged. Windows preserves 537 executables and
413 resources; Linux preserves 538 executables. The Crops scene passes within
the Windows cohort. The three failures remain unresolved, and current bindings
cover 11,227 entries across 4,630 paths. See the
[test scopes](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md).

## Ladder checkpoint

Ladder rendering matches 35 original calls, 70 selected native rows and 960
appended words. Three original VMs agree; all sixteen packet corruption
controls pass. Four orientations compile through real sections, and a saved
Windows mounted Ladder scene passes 1,454 checks in 8.35 seconds with actual
Player camera, picking, mesh reuse, light-notification recompile and cleanup.
See [Ladder evidence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/ladder-world.md).

The optional [ChunkCache benchmark](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/chunk_cache.md)
retains an initial 42 samples and an independent 84-sample confirmation. Both
published targets pass untimed controls. The internal accessor preserves values,
failure details and ownership while leaving success diagnostics untouched;
the public accessor still supplies its full success record. Its CPU timings
do not establish scene FPS. Original pixels and unrestricted play remain open.

The C17 Ladder fixture successor's four Windows Workbench shutdown profiles pass
8,340 checks in 60.01 seconds. All 57 packet controls and public/private,
cohort-log and historical-failure audits pass. Each capture retains 1,960
selected inputs and 413 imported resources unchanged. Formatting passes all
2,029 C/header/handwritten-fragment files with clang-format 18. Full suite
results and their exact scopes are kept in the
[testing record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md).

The full Linux Clang 18 ASan/UBSan public suite passes 658/658 tests in 162.30
seconds. Windows MSVC Release passes 658/668 in 270.92 seconds, with ten
graphical foreground/focus or saved-camera/picking failures retained. An idle
guard refuses a later Ladder recheck before launch. Both broad cohorts preserve
4,607 sources; Windows preserves 535 executables and 413 resources, Linux 536
executables. All 1,446 runtime files match across hosts. The earlier isolated
Ladder and fresh Workbench passes retain their own scope; no full Windows or
general FPS pass is claimed.

GCC's strict C17 build caught a nested-array qualifier conversion in the new
test helper. The parameter fix retains every assertion and all runtime bytes.
The same configured GCC command now passes, as do Windows and sanitized Linux
replays. The earlier 62.43-second Workbench receipt remains separate evidence.
CI also omits the recursive Android size probe; cleanup and both capacity
reports remain. Prior traversal-output intervals and their limits are recorded
in the [testing notes](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#hosted-runner-storage).

## Fluid checkpoint

Fluid World rendering now has 104 original CPU calls and 416 exact native
input/cell/geometry/pool rows. All nine original VMs complete, with matching
stdout within each cohort. The packet retains 9,504 appended words and
12,209 cache queries. Its 31 corruption controls, real section compilation and
Windows saved Water/Lava scenes pass. See the
[fluid evidence and limits](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/fluid-world.md).
Original whole-frame pixels, unrestricted play and FPS remain unqualified.

## Torch checkpoint

`client.torch_world` passes all 132 input/observation rows from 66 original
calls, including 14,640 appended words and separate own-backing/FP/cleanup
receipts. Twelve complete original target streams agree. Two retained JDI
observer-deadline failures have exact partial-trace prefixes; the completed
public cohort uses two ordinary VMs and a read-only JDI VM. Its trace retains
286 EW queries, 235 static reads, 13 live Code pins and all raw selected words.

The 167-action Windows rebuild and focused ten-test cohort pass, the latter in
5.18 seconds. Native Smoke/Flame draw matches 18 rows and 25,165,440 own-inactive
words with exact nested failure prefixes. The later helper build passes 33
actions; formatting still covers 2,021 files. The final Torch scene passes 1,624
checks in 13.87 seconds (13.91 CTest total). A separately entered World draw
visits both recorded callback-created identities once in all four DN entries,
with Timer/loop counts/clocks unchanged and checked World-call retirement.
Ordinary source execution then returns five World/HUD frames, two reuse frames,
one dirty recompile,60 vertices and `cleanup=1`. The identity proof belongs to
the entered draw. Earlier scene receipts/failures retain their distinct premises.
Final full public CTest runs pass 660/660 Windows MSVC Release in 338.89 seconds
and 653/653 Linux Clang 18 ASan/UBSan in 162.88 seconds. Each preserves 4,548 source
inputs and 532 products; Windows also preserves 823 assets. All 1,445 runtime
files match across hosts. Guarded execution/post-hash intervals remain separate
from these CTest times. Four Workbench SDK profiles pass 8,137 checks in 59.92
seconds, retaining 1,955 selected inputs and 413 resources; all 57 controls and
public/private/history/cohort audits pass. The three harvest scenes pass in
33.02 seconds, each retaining 1,956 inputs and 413 resources. GCC 13.3 passes 27
changed translation units across 28 actual configured option sets with 2,203
unchanged inputs on both hosts. The pre-documentation source-binding audit
covers 11,051 entries in 4,547 files. Historical Cactus totals below retain their
original scope; documentation/binding checks are separate.
The original packet audits 37
constructor roots per VM and compares 30 deterministic components across three
VMs. Original ticks explicitly use no-clip movement; native fixtures use real
World owners. Pixel, collision and general FPS qualification remain separate.

The preceding [Cactus CI at `193192e1`](https://github.com/frankischilling/minecraft-c/actions/runs/41678998367)
passes all four jobs: 608 Windows tests in 335.75 seconds, 665 GCC tests in
498.34 seconds, 665 Clang tests in 499.58 seconds and formatting for 2,015 files.
Those hosted checks precede the current Torch and particle work.

The first Torch Clang hosted build exhausted disk while linking. Linux jobs
now remove the unused preinstalled Android SDK/NDK and report disk/build/cache
sizes, while retaining Java 17, sanitizer coverage, line diagnostics and all
tests. [Runner storage](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#hosted-runner-storage)
keeps that failure and the provisioning scope separate from local results.

`client.cactus_world` compares 25 original wrapper/body calls and 5,232 appended
words. Its 19 packet controls retain three agreeing VMs, source query/store
traces and exact failure prefixes. `client.chunk_compile` checks a real
Sand/Cactus section. The opt-in Windows `client.world_selection_cactus` scene
checks an ordinary saved Player pose, visible Cactus, picking/outline, section
reuse, light-notification recompile and cleanup. Its isolated run passes in
11.53 seconds; a separate foreground-loss failure remains recorded.

`client.inventory_geometry`, `client.nw_translation` and
`client.piston_inventory_texture` cover the new Item geometry and texture
bodies. Hidden-display comparisons execute complete native calls, compare all
7,596 active submitted words and audit own-prior inactive words. Original
immediate and GL_COMPILE cohorts retain separate device scopes. The packet's
19 integrity controls use bounded role coverage across every batch; their
primary loop passes in 3.732 seconds after a redundant exhaustive negative
loop was stopped at 243.92 seconds. No positive geometry comparison is reduced.

The Cactus runtime passes all 654 Windows MSVC Release public tests in 344.06
seconds and all 648 Linux Clang 18 Debug ASan/UBSan public tests in 150.29
seconds. Both runs preserve 4,507 sources and 529 products; Windows also
preserves 823 assets. All 1,442 runtime files match across hosts. Linux uses
Xvfb/software GL with leak detection and halt-on-error. All seven changed C
translation units pass strict GCC 13 syntax checks; formatting covers 2,015
C/header/fragment files. The final documentation/binding follow-up has separate
verification. Earlier focus failures remain recorded alongside the successful
full cohort; uniform desktop stability and unrestricted play remain unqualified.

The rebuilt Workbench shutdown cohort passes four profiles and 8,337 native
checks in 61.47 seconds. Its 57 packet controls and retained private/log audits
pass. Leaf, Sand and Tall Grass mining/pickup scenes pass in 29.48 seconds with
unchanged selected inputs, resources and stopped/closed saves.

`client.inventory_block` matches 13,098 original behavior rows and the retained
17 Leaf rows. TallGrass tint and controller comparisons match 28 and 192 rows.
The asset-independent packets keep their own corruption controls.
`MC_ENABLE_CLIENT_SAND_HARVEST_TESTS=ON` and
`MC_ENABLE_CLIENT_TALL_GRASS_HARVEST_TESTS=ON` add separate Windows desktop
scenes with imported assets and display tests enabled. Both reach actual
mining, Item drawing/pickup, held rendering, Inventory and checked cleanup.

`MC_BUILD_BENCHMARKS=ON` also builds `mc_benchmark_light_drain`. Its
[fixed-work runner](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/light_drain.md)
compares public drains and retains every sample with state/ownership receipts.
The recorded 6.76% median CPU reduction is separate from frame-time testing.

The [concrete harvest tests](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/block-harvest.md)
match 63 original controller scenarios and 208 rows. Four failure-prefix controls
bring the native run to 67 processes and 6,158 checks. The original packet has
32 validation tests; its 29 direct calls are supplemental original observations.
Leaf inventory controls pass 2,863 checks and 17 original color/shape rows.
`MC_ENABLE_CLIENT_LEAF_HARVEST_TESTS=ON` adds the local Windows SDK scene when
display tests and imported resources are enabled. Its declared scene passes
469 checks in 7.56 seconds, with strict NBT, returned Item drawing and cleanup.

The CPU query observer now also measures provider presence hits/misses and
accepts 1, 289, 410 or 512 loaded Chunks. The additional recorded comparison
has 1,260 samples and changes only one compiled provider object. Its failed
six-process frame repetition remains separate and supports no FPS aggregate.

`MC_BUILD_BENCHMARKS=ON` adds the optional `mc_benchmark_world_queries` target.
Its [asset-independent runner](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/world-queries.md)
compares fixed public queries and retains raw samples and state checks outside
timing. It needs a Release build, no original assets and no display. Timing
thresholds are excluded from CTest; these measurements do not establish FPS.
The public mining and tool tests also replay hash-bound original speed,
harvest, destruction and controller observations without Java.

The Windows-only `scripts/benchmarks/client_frames.py` toolkit builds an
observer from an existing Release Ninja/MSVC SDK configuration and compares
ordinary source frames in one authored save. Use a Visual Studio developer
shell and locally imported assets. Its [recorded frame intervals](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/world-queries.md#matched-windows-frame-intervals)
include a valid matched pair and every failed attempt in the longer repeat.
The public toolkit smoke passes; general gameplay FPS remains unqualified.

## Current qualification

The expanded runtime passes 634/634 Linux Clang 18 ASan/UBSan public tests in
169.24 seconds. Its 4,374 copied files and 522 executables stay unchanged, and
all 1,438 runtime files match Windows. Windows Release passes 638/639 in 215.48
seconds with unchanged sources, products and assets. The one Creature/Slime
failure records Remote Desktop foreground loss and the source Pause screen;
earlier zero-draw assertions remain separately unconfirmed. The unchanged
Creature recheck also loses foreground, during Creeper after Slime passes.

Those full public suites precede a test-only GCC portability follow-up.
Runtime bytes remain unchanged. The follow-up removes a shadowed test local
and makes benchmark setup nibble extraction explicitly unsigned, outside
timing. All 19 changed C translation units pass strict GCC syntax checks;
Windows and sanitized Clang rebuilds and the color replay pass. Fresh Leaf
and four-profile Workbench SDK captures bind the updated test sources.

The [open-Workbench shutdown profiles](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/workbench-open-shutdown.md)
pass four fresh Windows MSVC Release processes in 60.97 seconds. Clean,
Container, Player and World hold cases pass 1,856, 1,970, 2,191 and 2,308
checks. The selected Source state and stopped save-tree bytes stay unchanged;
releasing only the actual blocker permits full cleanup. Public local Inventory
and genuine Player/OO controls pass 96 and 229 checks. These are native
ownership results, not original shutdown, GC timing or FPS comparisons.

The previous close/crafting selection also passes on this runtime: four
Windows CTests across five processes in 103.80 seconds. The full Windows build
and all 1,990 C/header/fragment formatting checks pass.

## Preceding automatic-close checkpoint

The [automatic-close scenarios](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/workbench-auto-close.md)
pass four Windows CTests in 102.10 seconds across five fresh processes. Removal
passes 747 checks in 19.38 seconds and distance passes 725 in 21.71 seconds.
The callback failure/fresh-default pair passes 505/500 checks; the crafting
regression passes 1,817 in 27.14 seconds. Exact source/harness inputs and 413
imported assets remain unchanged per process. Seven selected ownership/tick
tests pass after extending live pickup-particle terminal collection.

The final runtime passes all 631 Windows public tests in 361.32 seconds and
all 626 sanitized Linux public tests in 208.75 seconds. Windows preserves
4,298 authored files, 514 products and 823 assets; the Linux copy preserves
all 4,298 files and matches all 1,426 runtime sources. Linux uses Clang 18
Debug ASan/UBSan, leak detection, halt-on-error and Xvfb/software GL. Formatting
passes 1,982 C/header/fragments; ten current translation units also pass GCC
syntax/shadow checks with their actual target arguments. An earlier RDP-focus
failure, its passing isolated recheck and the final full pass remain distinct.
Documentation/binding-only follow-ups receive separate checks.

Storage measurements show 22,432 added
bytes in the per-tick World record on x64 MSVC and no new allocation. They
do not measure frame time or establish an FPS result.

## Preceding crafting qualification

The Workbench runtime passes all 630 Windows public tests in 326.54 seconds
and all 625 Linux public tests in 189.95 seconds. The Windows snapshot keeps
4,275 authored inputs, 512 products and 823 assets unchanged. Linux uses
Clang 18 Debug ASan/UBSan, leak detection and halt-on-error with Xvfb/software
OpenGL; all 4,275 copied files match between hosts. Formatting passes for
1,979 C/header/fragments and bindings cover 10,391 entries in 4,274 files.
Documentation/proof-only updates after those runs have separate binding
checks and leave production source unchanged.

The [Workbench SDK](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/workbench.md)
passes 1,853 checks in 22.96 seconds on Windows MSVC Release. It completes
crafting, placement/activation, Shift transfers, close drops, three equipped
Pickaxe frames, ordinary Save and Quit, exact NBT and cleanup. Independent
decoding checks all 40 Inventory cells, every live Item, the Table and 403
saved Chunks; unrelated region bytes, source inputs and assets stay unchanged.
The same runtime passes the ordinary Inventory SDK in 16.71 seconds with 705
checks and Pumpkin armor in 22.75 seconds with 828 checks.

Full Windows Release and Linux Clang 18 Debug ASan/UBSan builds pass. The
15-test component selection passes in 1.69 seconds on Windows and 4.34 seconds
on sanitized Linux. These results keep original/runtime, graphical/zero-draw
CPU prefix and static-only evidence separate. They do not qualify original
pixels, unrestricted play, Linux SDK gameplay, global focus stability or FPS.

## Preceding Inventory qualification

The Inventory runtime passes the full Windows MSVC Release build and the full
Linux Clang 18 Debug ASan/UBSan build. Linux passes all 615 public tests in
204.09 seconds under Xvfb/software OpenGL, with leak detection and halt-on-error.
Windows initially passes 618 of 620 public tests in 295.95 seconds. Its source
snapshot keeps all 4,175 inputs, 507 built products and 823 assets unchanged.
An old input test expected the former E-key Inventory frontier; it now uses the
remaining F11 fullscreen frontier. A separate save/title test records lost
Display focus without a specific foreground-owner receipt. Both isolated
follow-ups pass in 53.72 seconds. All 620 named tests have passing results
across those selections; the initial broad run remains failed.

The final Windows Inventory SDK profiles pass in 16.42 seconds with 741 checks
and 13.24 seconds with 806 checks for Pumpkin armor. They use real E/Escape
keys and left/right clicks, retain World ticks, draw the actual Player and held
Dirt, publish the carried six-Dirt Stack on close, save exact Inventory/Item
NBT and complete checked cleanup. Original Container comparison covers 73
calls; native quad kernels match 108 active words and audit 84 inactive words
against each process's own backing. See the
[Inventory contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/inventory.md).

Formatting passes for 1,965 C/header/fragments, and source bindings cover
10,141 entries in 4,174 files. Test/documentation-only changes after the broad
runs retain separate synchronization checks. These results do not qualify
original pixels, global graphical focus stability, Linux SDK gameplay,
unrestricted play or FPS. Hosted checks apply only to their exact commit.

The preceding held-Item runtime passed all 611 Windows public tests in
280.15 seconds and all 606 Linux public tests in 145.58 seconds. Its 4,105-file
source archive matched on both hosts. The following held-Item SDK and component
results retain that earlier source scope.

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

The held Item component selection passes eight Windows tests in 17.75 seconds.
It includes 425 genuine attacks/37,416 checks, 422 exact selected original rows,
three Cow deaths with per-process entropy audits, and all 19,008 direct original
Sword/Bow geometry words. The attack and geometry packets pass ten and eight
corruption tests. Twelve additional Windows callback/order controls retain the
five original unarmed rows unchanged. A later six-test core selection passes
in 4.14 seconds. These earlier component selections retain their own scope. The
[component record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#held-item-attacks-and-direct-extrusion)
keeps these results separate from the historical full runs below.
The damaged-Item bar now passes nine profiles and 576 active XYZ/color words.
The original completes 24 draws; native CPU prefixes complete zero. Each
process validates its own inactive backing without a fabricated clear. The
three-test Windows selection passes in 0.76 seconds, including eight packet
controls. Its [fixture](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/item_durability_overlay/finite.json)
and [provenance](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/item_durability_overlay/provenance.json)
retain the exact comparison scope.

Sixteen public Inventory corruption controls run in CI. The producer observer
tracks only the actual active `GS.d` Sheep producer; its failed predecessor
counted an unrelated distant Seed Item, ID 295, after correct Wool publication.
The geometry test-only optimization replaces a three-row `deepcopy` and keeps
eight tests/478 comparison calls, source, captured helpers and fixtures intact.
Paired elapsed time decreases from 11.352 to 10.662 seconds, about 6.1%; this
measures packet tests and provides no client FPS result.

The historical Windows full run passed 593/602 in 215.03 seconds, with 3,293 selected
inputs and 823 resources unchanged. Two Slime/Cow failures record foreign
Remote Desktop foreground activation and correct Pause. Seven source-binding
gates separately reject metadata stale after diagnostic-fixture changes;
the declarations are now refreshed and the exact seven tests pass separately
in 13.29 seconds with comparisons and guards unchanged. The historical
593/602 run remains failed; the focused rerun did not itself establish a full pass. The preceding 26-test selection passes
24 in 188.02 seconds, including local attack in 12.65 seconds, with actual
`msrdc.exe` owners for Slime/Wolf focus failures. Whole Windows focus stability
remains unqualified; older uninstrumented owners remain unknown. Byte predicates
and focus behavior are unchanged.

The historical broad Linux full build and 597 public tests pass in 166.82 seconds with
Xvfb/software GL, display tests, Clang ASan/UBSan, leak detection and halt-on-error.
Later 747-check component controls retain separate source scope; the Linux SDK
death/autosave encounter remains unqualified. Earlier broad Windows failures,
isolated five-test and 1,900-check repeat passes retain their
[exact qualification scopes](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#current-targeted-and-public-qualification).
Hosted validation applies only to its exact tested commit.

## Create World and block geometry

The [Create World contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/create-world.md)
records the new name/seed screen, native SDK control input, real generation and
initial saving, and the separate full-session acceptance scenario. The client
remains pre-playable; finite menu or component tests do not qualify unrestricted
gameplay.

The current Windows Release lifecycle passes 3,266 native checks, with independent
decoding of 390 saved Chunks and captured Player/WorldInfo state. The final focused
selection passes 22 Windows CTests and 20 Linux Clang ASan/UBSan CTests, plus a
separate X11 SDK input check. Falling Sand passes 112 authored controls per host;
Wolf attack passes 75 controls and 24 exact unchanged-original CPU comparisons.
The newer [animal damage](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/animal-damage.md)
selection now passes seventeen Windows tests and sixteen Linux Clang ASan/UBSan
tests, followed by a separate passing Linux terminal-inventory regression.
Both hosts pass 146 authored checks and 27 original comparison rows, with
the completed sheared fatal return and distinct callback-failure scopes.
[Animal death and drops](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/animal-death.md)
add 2,709 native checks, 43 original CPU calls and 69 shared Entity-drop controls.
The retained drop module also serves Falling Sand. Other concrete overrides,
broader Player combat and Inventory compatibility remain unfinished.

The named-data identity validator now queues containers and avoids repeated
identity-syntax checks while retaining every reference occurrence type/class
check and the complete graph budget. One local Windows CPython 3.14.3 pair
changes from 25 tests in 31.124 seconds to 28 in 27.436 seconds. This measures
validator preparation; no hosted CI or gameplay-speed result is claimed.
[Measurement scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#named-data-identity-validation-cost)
records the graph size, profiler count and retained checks.

The region-writer validator retains every corruption check while avoiding
redundant snapshot copies. One local Windows Python pair changes from 34 tests
in 33.67 seconds to 35 in 28.37 seconds. [Testing details](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#region-validator-preparation-cost)
record hardware, profiler evidence and measurement limits; this is not a hosted
CI or gameplay-speed result.

The [crossed-plant packet](https://github.com/frankischilling/minecraft-c/tree/feature/normal-population/tests/reference/client/render_blocks_special)
compares 125 exact unchanged-original CPU rows on Windows and Linux ASan/UBSan.
Whole type1 climate color/jitter, GL and pixels are outside that comparison.
Native Water/Lava geometry passes 306 checks per host. A generated World also
exposed a native Snow-stack overflow; its minimized 22-layer cascade and retained
failure prefix now pass within the 700-check Snow suite on both hosts.

## Earlier broad qualification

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

Single-player remains pre-playable. Wolf, Zombie and Skeleton with its genuine
held Bow remain unfinished. Active achievement/tutorial notices, real Canvas
focus/resize, Mob NBT and source-region writes, save/detach/reload, populated
item/HUD interactions, mining/placement, combat, further Block overrides and
TileEntities still require work. Server work follows single-player. Account
authentication is the sole approved gameplay exclusion.

Bare CTest uses authored native inputs. Optional original comparisons require
fully audited captures and never become constructor entropy, model, query or
image execution inputs. The PB packet requires its explicit post-capture
current-output audit; Creeper uses a separate raw-revalidated companion.
Independent process controls verify truthful failure reports and nonzero exits
on drift, bad provenance or undeclared stdout.

## Preceding client paths and Creature following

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

## Preceding client Mob active tick checkpoint

All 87 selected targets build on Windows MSVC Debug and Linux Clang18 ASan/UBSan.
All 111 Windows tests pass in 185.60 seconds and all 107 Linux tests in
221.09 seconds, without failures, skips or sanitizer findings. The same 2,473
C, helper, build and reference inputs remain unchanged through both builds and tests.
Formatting checks 1,702 files; source bindings cover 8,002 entries and 3,414
current files.

Each host passes 113,477 Mob checks over 62 scenarios and twelve native
controls. Original comparisons verify 19,800 typed field and state checks,
14,476 cross-phase reference identity relations, and all 72 events. It distinguishes
48 full returns, two callback failures, four source-null failures and eight
missing-child prefixes. Every selected child operand and twelve sight-ray
argument words match. Six deliberately wrong reference mutations are rejected.
Constructor entropy remains independent and unnormalized.

## Preceding client random display checkpoint

All 78 selected targets build on Windows MSVC Debug and Linux Clang18 ASan/UBSan.
All 93 Windows tests pass in 150.97 seconds and all 89 Linux tests in
209.98 seconds, without failures, skips or sanitizer findings. The same 2,441
C, helper, build and reference inputs remain unchanged through all four phases.
Formatting checks 1,685 files; source bindings cover 7,909 entries and 3,381 files.

Windows MSVC Debug and Linux Clang18 ASan/UBSan each pass 72,124 checks.
All 111 original state rows and 2,162 sound/particle events match exactly.
The twelve World inputs and 99 direct Block inputs cover all eleven original
display declarations. Three additional native sampler controls check the
independent local Random, null whole-table ordering and native retirement.
See [source scope and reproduction](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/random-display.md).

## Preceding client random Chunk checkpoint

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

Those controls preserve saves, resources and all 72 original focus histories.
At that checkpoint, a focused profile completed 361 random Chunk coordinates
and 28,880 samples before reaching the display-call dependency at
`Minecraft.k:1311`. That call is now connected; further Block simulation
overrides, Mob ticking/storage/drawing, concrete display particles and gameplay
remain unfinished.
The null-byte-array control retires its retained call unrepaired; complete
Store shutdown with that malformed source field remains unsupported.

## Preceding default-Mob checkpoint

All 68 selected targets build on Windows MSVC Debug and Linux Clang18 ASan/UBSan.
All 77 Windows tests pass in 105.78 seconds and all 73 Linux tests in
141.36 seconds, without failures, skips or sanitizer findings. All 2,387 C,
helper, build and reference inputs remain unchanged through both builds and tests.
Formatting checks 1,665 files; source bindings cover 7,766 entries and 3,324 files.

Each host passes 1,667 constructor checks over 33 actual constructors, with 8,244
independent original field comparisons and 165 separately labelled scalar checks.
Spawning adds 6,451 checks over 115 genuine predicates and 18 Chunk Random leaves;
136 selected predicate/Chunk/thunder rows match the original exactly. Original
constructor capture checks 25 live methods and 561 checkpoints. Predicate capture
checks 19 live methods and 2,138 checkpoints. Independent JVM/native constructor
entropy is not equated.

The World tests separately check false continuation, group counts, cumulative
totals, Sheep colors and real Skeleton publication/mounting. The current jockey
control completes four Spiders, one Skeleton and the full random Chunk body,
with independent Random/LCG checks and checked cycle retirement.
The focused loaded profile reaches `fd.l:195`/`fd.n:207` and uses the normal
terminal coordinator. Source-only cases and entropy boundaries are documented
in [Mob spawning](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/mob-spawning.md).

## GuiIngame checkpoint

The [GuiIngame fixture](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/gui-ingame.md)
records 26 complete original calls, including vignette and successful in-height
brightness. Native controls compare source state, Random, matrices and final
NW payloads, then inspect authored HUD pixels and nonblack blend results.
The visible loaded Windows profile requires a complete frame return. A fresh
repeated-loop profile reaches the unpaused Mob constructor and retires the
graph through the normal coordinator. Hidden inactivity preserves its actual
pause-screen save failure. Whole-frame and original pixel parity remain unverified.

All 55 selected targets build on Windows MSVC Debug and Linux Clang18
ASan/UBSan. All 64 Windows tests pass in 84.40 seconds and all 60 Linux tests
in 124.25 seconds, with no failures, skips or sanitizer findings. All 2,349
C/helper/build inputs remain unchanged. The 26 paired state/Random/payload
rows and matrix words match exactly. Authored pixel and nonblack blend controls
pass on both hosts; the native HUD PNG bytes are identical.

The [first-person hand](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/first-person-hand.md)
builds all 53 selected targets on Windows MSVC Debug and Linux Clang18 ASan/UBSan.
All 62 Windows tests pass in 79.72 seconds and all 58 Linux tests in 120.12
seconds, without failures, skips or sanitizer findings. All 2,341 C/helper/build
inputs remain unchanged. Both hosts compare 64 original
outer outcomes/stack/mode, four complete RA states, arm compilation/reuse,
16 Biped poses and six face hashes. Outer matrix tolerance is 2e-6. Native
authored-skin pixels and pending-call/foreign-lookup controls pass. The loaded
Windows World draw now returns1013 and reaches parent delay/HUD383, while
preserving saves/resources and 72 input histories. Whole-frame, original pixel
and repeated gameplay parity remain unverified. Each host passes 1,741 hand/arm
checks and renders 146 authored-skin pixels.

The [cloud selection](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/clouds.md#qualification)
builds 48 targets on Windows MSVC Debug and Linux Clang18 ASan/UBSan. All 57
Windows tests pass in 75.89 seconds and all 53 Linux tests in 96.70 seconds,
without failures, skips or sanitizer findings. Both hosts compare 72 original
post-call states and 72 final NW batch hashes exactly. Current-color queries
follow the original order, including Mesa's attribute commit. Full frame and
original pixel equality remain unverified. The loaded Windows suite preserves
saves/resources and 72 input histories, then reaches the hand call at997.

The weather checkpoint passes hosted formatting and Linux jobs; Windows stops
before compilation on a GitHub HTTP500 dependency download. CI now caches only
verified archives and retries one qualifying transient download failure. Local
reuse, corruption and retry controls pass. The following
[cloud run](https://github.com/frankischilling/minecraft-c/actions/runs/41129544397)
passes formatting, Windows and both Linux jobs. No controlled speedup is claimed.

The [precipitation selection](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/precipitation.md#qualification)
builds 46 targets on Windows MSVC Debug and Linux Clang18 ASan/UBSan. All 55 Windows
tests pass in 74.43 seconds and all 51 Linux tests in 112.59 seconds, without
failures, skips or sanitizer findings. Each host passes 677 weather checks and
compares 100 original dry/null-camera prefixes. Native snow/rain rendering,
cleanup and alpha pixels have separate scope from original weather equality.
All 2,319 C/helper/build inputs remain unchanged. The loaded Windows suite keeps
saves/resources and 72 focus histories intact, then reaches clouds963.

The preceding [published particle checkpoint](https://github.com/frankischilling/minecraft-c/actions/runs/41120338107)
passes all four hosted jobs and 1,578 tests. Hosted checks apply to their exact tested commit. The following particle results describe that preceding increment.

The [particle selection](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/particle-rendering.md#qualification)
builds all 45 targets on Windows MSVC Debug and Linux Clang18 ASan/UBSan.
All 54 Windows tests pass in 79.27 seconds and all 50 Linux tests in 103.43
seconds, without failures, skips or sanitizer findings. Each host passes
661 native draw checks and 44 shared-origin checks; Windows also executes
the real-batch replay control. All 2,313 C/helper/build inputs stay unchanged.
Seven Windows selection modes preserve saves/resources and both loaded modes
retain 72 input histories. The terminal profile reaches exactly weather932.
Original observations have separate finite scope and zero C comparison credit.

At checkpoint 9fb0b27 the Entity-pass selection builds all 42 targets on Windows MSVC Debug
and Clang18 ASan/UBSan. All 51 Windows and 48 Linux CTests pass in 70.85/105.25
seconds, with no failures, skips or sanitizer findings. Native distance/List
checks pass 193/95 per host; local Windows N composition passes 34 checks.
The retained original TH/LL comparisons keep their separate limits. Hosted
menu executables compile, while their resource-dependent tests stay local.

The [RenderGlobal controls](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/render-global-entities.md) use a genuine loaded native App and a
second SOURCE-constructed N. They cover real constructor/rebuild delays,
nondefault FTZ on a delay call, null World after both binds, nonempty Player
traversal and exact consumer cleanup. Original LL/TH comparisons retain their
separate scope; no composed original N or full-frame equality is claimed.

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

The [terminal prefix controls](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/terminal-retirement.md)
pass 41 Windows tests in 55.82 seconds and 39 Linux Clang18 ASan/UBSan tests in
79.85 seconds. All 32 selected targets build on both hosts. Real callback
failure and foreign WorldAccess membership exercise separate cleanup stages;
TH fields, the other N and a constructed GAME World stay live. This is one App
with two N owners, not a completed outer shutdown or two-App qualification.
Those recorded controls predate the normal coordinator qualification above.
Those current N calls are adopted; deferred old Worlds and draw children remain unfinished.

The [RenderManager CPU frame](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/render-manager-frame.md)
retains all 432 original rows on Windows MSVC Debug and Linux Clang18 ASan/UBSan.
Its ledger credits 2,738 exact columns and two declared failure projections;
136 columns remain unqualified. Two new native tests pass in 6.15 seconds on
Windows and 77.08 seconds on Linux, including input hashing. Native sleeping
and lifetime controls use real World, Math and service owners and record all
15 expected rows. Sleeping behavior has no original-runtime equality claim.
Pig construction, actor Random/Watcher state and Java reflection counts remain
uncredited. The broader selection passes 35 Windows tests in 53.07 seconds and
34 sanitized Linux tests in 79.00 seconds, with no failures or skips. All 27
selected targets build on both hosts. Live RenderGlobal adoption, traversal
and draws remain unfinished.

The [TileEntityRenderer CPU comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/tile-entity-renderer.md)
matches all 254 constructor/lookup, 251 null-World/failure and 96 frame-method
rows on Windows MSVC Debug and Linux Clang18 ASan/UBSan. The broader selection
passes 27 Windows tests in 46.56 seconds and 26 Linux tests in 47.60 seconds.
Native lifetime and quota controls use real RAW owners. The original Pig
constructor and instantiated Random/Watcher channels remain uncredited; native
arithmetic uses common pose fields on a genuine RAW LocalPlayer. This does not
complete RenderGlobal traversal, renderer drawing or playable frames.

The [vertex-lighting backend](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/lighting-raster.md) now consumes source normals, materials,
lights and the same matrix ledger. Separate NVIDIA and Mesa device captures
each match all 58 profiles and 59 full RGBA8 frames exactly. Material sequences,
compiled-list state, normal/color GPU inputs and numerical admission have their
own controls. The selections pass 19 Windows MSVC Debug CTests in 47.10 seconds
and 18 Linux Clang18 ASan/UBSan CTests in 34.23 seconds, without CTest failures or
skips. Windows N replay compares all 35 rows; llvmpipe compares 30 and leaves
five ARB occlusion rows explicitly uncredited. The loaded-World regression
takes 14.08 seconds. Check the [hosted matrix](https://github.com/frankischilling/minecraft-c/actions/workflows/ci.yml)
for the exact revision. Entity/TileEntity rendering510 and complete World
frames remain unfinished.

The [standard-lighting extension](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/standard-lighting.md)
matches all 86 original state/parameter rows on Windows MSVC Debug. Three
focused lighting tests pass in 2.05 seconds. The loaded-World test passes in
18.59 seconds, preserves all 72 focus histories and saves/resources, and reaches
Entity/TileEntity rendering at PX510 after lighting and eye-position return.
The state capture does not qualify pixels; repeated interactive frames remain unfinished. Hosted
[lighting source 0c0cc5a](https://github.com/frankischilling/minecraft-c/actions/runs/40968986848)
passes all four jobs and 1,520 tests: Windows 484/GCC 518/Clang 518, with zero
failures/skips and no dropped names from the preceding terrain checkpoint.
Both Linux sanitizer profiles match all 86 lighting rows; hosted Windows runs
the CPU control, with local device evidence described above.

The preceding terrain [source checkpoint 33f12b1](https://github.com/frankischilling/minecraft-c/actions/runs/40966959872)
passes all four jobs and 1,513 tests: Windows 483/GCC 515/Clang 515, with zero
failures/skips and no dropped names from 6ccdc82. Linux software contexts compare
30 ordinary N rows and leave five unsupported occlusion rows uncredited; strict
local Windows replay compares all 35. Linux CI now caches compilation separately
for GCC and Clang and saves successful builds before running tests. Warm builds
take 91/85 seconds, versus 304/294 during the preceding cache population. Both
compilers report 97.99% cache hits. These runs use different revisions and
runner instances; every test still executes.
The earlier native terrain qualification follows.

The [terrain-submission increment](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/terrain-submission.md)
implements N outer/subset paths, recenter/JO, TG buffers and ARB query operations.
At that checkpoint the frame called real N at PX486 and reached the explicit
U.b496 dependency. Seven selected MSVC Debug targets were built one at a time;
all eight focused CTests pass in 4.51 seconds, zero failures/skips. Whole-N
comparisons cover 12 CPU failure profiles and 35 exact device rows. The loaded
UI separately passes 704 checks in 12.69 seconds, preserves all 72 focus histories
and resource/save bytes, and reaches 496. Its inspected back buffer shows real
authored grass terrain with Sky and no HUD. That local result included no ALL
build or local Linux runtime suite. Issued-query
N execution, including a 17-entry case, and matched whole frames remain outside
the qualification. The [testing record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#terrain-submission-windows-qualification)
records the fixture corrections and first hosted attempt.

The following [standard Block geometry](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/render-blocks.md)
results belong to the previous checkpoint `6ccdc82`. Six focused MSVC Debug CTests
passed in 1.61 seconds. Exact replays covered 1,680
face/float-color rows, 25 flat calls, 48 AO calls, 25 Block colors and seven
actual static AO queries. Native DK controls published one draw with 36 expanded
vertices and preserved it across a following specialized-family failure.
The loaded UI passed 702 checks, preserved saves/resources and all 72 focus
histories, and reached PX486 before submission was connected. Its inspected
back buffer showed Sky without terrain or HUD. Hosted [source checkpoint 6ccdc82](https://github.com/frankischilling/minecraft-c/actions/runs/40947497797)
passed all four jobs and 1,490 tests: Windows 478 in 338.57 seconds, GCC 506
in 200.46 seconds and Clang 506 in 365.99 seconds. There were zero failures/skips,
no dropped preceding test names and five additions per platform. Formatting
checked 1,557 files. Runtime/test sources qualified there were those of `6ccdc82`;
subsequent record edits changed documentation and bindings. The
remaining totals below qualify the earlier cache/compiler checkpoint.

The preceding [cache/compiler checkpoint](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/chunk-compilation.md)
passes selected Windows checks for 950 original ChunkCache rows, 42 whole
selector profiles, a complete empty DK compiler call, eight sky-change profiles,
three lighting rows and 108 JDK17 sort histories. The loaded App/World/Player graph reaches the real
RenderBlocks geometry failure at `dk.a()V:464`, retained by
`n.a(Lls;Z)Z:442` under frame `px.a(FJ)V:396`. Save/resource checks and all 72
focus histories pass.

The final Windows MSVC Debug ALL build passes after the lease-publication fix.
All 512 selected CTests pass in 215.93 seconds, retaining every one of the 506
prior test names and adding six. Seven separate JDK/Sky device cases also pass.

Qualified source checkpoint
[`91da6e2`](https://github.com/frankischilling/minecraft-c/actions/runs/40937788071)
is terminal SUCCESS in all four hosted jobs, with 1,475 tests and zero failures
or skips. Every preceding hosted test name remains.

| Hosted profile | Tests | Test time (seconds) |
| --- | ---: | ---: |
| Windows | 473 | 241.13 |
| GCC | 501 | 344.56 |
| Clang | 501 | 348.19 |

Hosted Windows adds five tests because the device-only `client.chunk_compile`
case is disabled in that profile. Local Windows and both Linux software-GL
profiles execute all six additions. The hosted GCC/Clang runtime suites pass at
this source checkpoint.

Local Linux build evidence is separate. The phase 1 Clang full build completed
2,233 actions in 168.659 seconds. The current GCC full build also passes after
regenerating a zero-byte FreeType object caused by host-disk EIO. No local Linux
runtime tests ran after host-disk exhaustion; the Linux runtime passes above
come from hosted CI.

The preceding published fog/Sky/culling checkpoint
[`e65860c`](https://github.com/frankischilling/minecraft-c/actions/runs/40920088558)
passes all four hosted jobs and 1,458 tests: Windows 468, GCC 495 and Clang 495,
with zero failures or skips. Test times are 346.10/198.39/367.95 seconds,
respectively. This hosted checkpoint precedes the current compilation/callback
increment.

## Previous full checkpoint: fog, Sky and culling

The preceding source fog/Sky/culling extension passes Windows Debug ALL and all
506 selected CTests in 304.44 seconds, retaining all 502 preceding cases.
Fresh ext4 GCC13/Clang18 audio-enabled sanitizer ALL builds pass; all 489 selected
public tests pass in 286.34/290.68 seconds, respectively. Six additional
JDK-reference cases pass per compiler. All final runs have zero failures/skips.
Windows has 553 configured cases and 47 reference-label exclusions; each Linux
graph has 495 cases, with six JDK-reference cases executed separately.

That checkpoint's fixtures cover 366 World/provider sky rows, 48 fog-state rows,
30 exact authored GPU pixels, eight culling rows, four early Sky outcomes and 48 whole-Sky
post-call states. The local Windows Sky-device profile uses real startup and
compiled N lists with declared prepared World/camera operands. NV-absent Linux
replays compare common original fields separately from source-derived skipped
selector behavior. No complete original NV-false profile is claimed.
[Qualification](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#source-fog-sky-and-chunk-culling-qualification)
preserves the initial stale GL_FLAT assertion failure and the final full passes.
The correction verifies real FLAT/SMOOTH state and keeps invalid-mode admission
checks. Formatting checks 1524 files. Full terrain frames remain unfinished.

Earlier published [`06aa85f`](https://github.com/frankischilling/minecraft-c/actions/runs/40902957232)
passes all four hosted jobs and 1,448 tests: Windows 466/GCC 491/Clang 491, without
failures or skips. It precedes the fog/Sky/culling extension. The older b1bb968
initializer failure is retained in repository history and was fixed before that
green checkpoint.

## Earlier build and runtime results

Windows CI uses Ninja Debug with the x64 MSVC environment, explicit selected
JDK17 and the same four build/test workers and full suite. A local VS18 Ninja
ALL graph and all 461 asset-independent tests pass, with zero failures or
skips. Hosted VS17/Ninja also passes at the renderer-tick checkpoint below.
Its configure/build steps took 68/231 seconds versus 132/388 seconds at the
preceding input checkpoint. Source and runner differences prevent a controlled
causal speedup claim. No compiler/build tree
cache or omitted test replaces the existing source and dependency checks.

Published renderer-tick checkpoint [`07e41f6`](https://github.com/frankischilling/minecraft-c/actions/runs/40879213780)
passes all four jobs and 1,427 tests: Windows 461, GCC 483 and Clang 483, with
zero failures or skips. It precedes the focused-frame/pause/scheduler extension.

The preceding input/controller extension passes the complete Windows Debug ALL
build and all 488 selected CTests in 212.09 seconds, with zero failures or skips.
Both new public replays pass on MSVC, GCC13 and Clang18; Linux uses ASan/UBSan
and leak detection. Fresh original captures reproduce 63 inventory-wheel rows
and 60 controller rows. The loaded World-selection graph reaches input
return1073, then direct segment checks exercise movement keys, hotbar, toggles,
wheel input, stale events and failure tails. World ticks and complete frames
remain unfinished. Formatting checks 1,432 files. The
[current scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#gameplay-input-and-controller-ticks)
distinguishes runtime, compile and original-reference evidence.

The preceding picking cohort passes the complete Windows Debug ALL build and
486 selected CTests in 263.68 seconds, with zero failures or skips. There are
532 configured cases, with 46 reference-label profiles excluded and all three
optional constructor cases included. Headless Release and both actual Linux
client ALL builds pass. Formatting checks 1,423 files; strict GCC/Clang checks
pass for all 21 affected C files. Linux sanitizers pass the four new body tests
per compiler. These checks preserve the separate finite and rendering scopes
described below.

Published [`3e05fcf`](https://github.com/frankischilling/minecraft-c/actions/runs/40853180366)
passes all four jobs and all 1,391 tests: Windows 449, GCC 471 and Clang 471,
with zero failures or skips. All checkout trees match the published source;
formatting checks 1,405 files and each native preflight checks 5,684 bindings
across 2,565 files. This includes renderer attachment, image workers and the
corrected bounding-box/Tessellator archive ownership. It precedes picking.

The later picking extension matches 26 prepared original singleplayer cases
on Windows, GCC and Clang and passes eight ownership/failure controls. Its golden
compares target order, result fields and every used pooled vector. One original
PJ-controller case is retained but excluded because that concrete controller
is unimplemented. Windows also invokes the real READY PX after World loading
and checks return452, source publication, pooled-vector use and retirement.
Separate geometry, World-ray and Living-view comparisons cover 942 rows per
source side, 365 rows and 192 rows respectively. These body checks do not
qualify a full frame or playable session. See the
[exact scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#picking-body-and-geometry-qualification).

The genuine World-selection loop passes empty, populated, sixteen-save scrollbar
and real double-click Windows profiles:
real SaveFormat metadata and stable sorting, row selection during drawing,
same-parent Cancel, original-receiver trailing input and retained-old-RQ cleanup.
Select constructs the actual controller and enters the retained source World
loader. The existing-save profile completes all 289 samples, renderer/particle
attachment, real Player insertion, view publication and healthy null-screen
focus. Gameplay input now continues through 1073 and the admitted World/frame
segment; whole scheduling and terrain frames remain unfinished. The preceding separate
generated-terrain Release profile also reaches full World-load return and
cleanup under a 300-second process bound.
Version-zero conversion stops at 52.
Empty, populated and bottom-scroll 854 by 480 captures were inspected. Save and resource hashes remain unchanged,
without a new session lock. At that checkpoint Create/Rename remained at `NEW162`/`NEW189`; the current Create World scenario has its separate contract. Delete
stops at preparation 21 without skipping its prefix. The Windows MSVC Debug
ALL build and all 482 selected CTests pass without failures or skips in
209.59 seconds, excluding 46 of 528 configured reference-label profiles.
The separate headless Release ALL build and formatting for 1,405 files also
pass. All 43 affected translation units pass 86 strict GCC/Clang checks.
Thirty Linux sanitizer cases pass across the two compilers: 26 public headless
cases and four private Engine/RR CPU-wrapper cases. Full Linux graphical play
remains unqualified. The [testing record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#renderer-attachment-and-image-worker-qualification)
records the Player stack regression, exact scopes and original pixel observer.
Unrestricted World entry, dynamic rendering and gameplay remain unfinished.

The DateFormat owner matches 2,926 JDK17 vectors on Windows and Linux for
English/en_US, UTC/Eastern and UTC years 1967..2099. Other locales, zones and
ranges fail explicitly. The
[observations](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/platform/date_format/README.md)
record the selected JDKs and exact UTF16 scope. Native runtime requires no JVM.
The [World-selection contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/world-selection.md)
and [testing record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#world-selection-in-the-default-runtime)
give the focused checks and remaining dependencies.

The [exact World-selection run at `1334db5`](https://github.com/frankischilling/minecraft-c/actions/runs/40813601193)
is terminal: Windows 440/440 pass in 243.78 seconds, Clang 461/461 pass in
370.74 seconds and GCC 460/461 pass in 193.30 seconds. Formatting passes for
1,356 files, with matching checkout trees and zero skips. The fingerprint
regression passes on all three hosts; `client.startup` passes in both Linux
selections. GCC's sole failure is a real
Display creation refusal in the third later-owner constructor profile. Its
cleanup succeeds, but the captured SDL operation/detail was not printed and
the cause remains undiagnosed. A diagnostic-only follow-up prints those fields
without changing assertions or runtime behavior. Both optional constructor
profiles and the additional inventory callback-ownership case pass separately
on Windows in 0.89 seconds. The complete 468-case run had these optional
profiles disabled, so this is not a complete 471-case rerun.

The later [`d71bd94` run](https://github.com/frankischilling/minecraft-c/actions/runs/40815149868)
passes Windows 440/440 in 278.67 seconds and Clang 461/461 in 372.76 seconds.
GCC passes 460/461 in 348.97 seconds, now failing SDK transport at actual
`SDL_InitSubSystem(SDL_INIT_VIDEO)`. The later-owner case passes. All unique
starts/results match, with zero skips, unchanged test-name sets, matching
checkout trees and restored timing caches. Formatting passes for 1,356 files.
The hosted SDL error string is absent; the SDK test now prints it immediately
on refusal while preserving its checks and cleanup.

A private WSL test links pinned SDL3.4.18 with `SDL_X11_SHARED=OFF` and repeats
real video init, hidden-window creation/destruction and quit on Xvfb. Three of
four default-server runs fail: six child processes report `x11 not available`
and one exits on SIGPIPE. The passing default run is retained. Single-process
window repetition and parallel init/quit without windows pass. Changing only
`-noreset` passes all 2,400 window cycles across three fresh servers and twelve
processes. This establishes a reproduced reset failure pattern, while the
historical hosted error strings remain unavailable.

Linux CI now adds `-noreset`, preserving the default 1280 by 1024 screen,
four workers and complete suite. The actual SDK transport test passes its
37 checks in the private sanitized Linux build; an unsupported-driver refusal
verifies the diagnostic without turning failure into success. The
[detailed evidence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#sdl-initialization-and-xvfb-lifetime)
includes the controls and X.Org flag contract. The exact
[`9d83665` run](https://github.com/frankischilling/minecraft-c/actions/runs/40819123976)
passes Windows 440/GCC 461/Clang 461: all 1,362 selected tests, with zero skips,
matching trees and unchanged test names. Formatting passes for 1,356 files.
Both preceding Linux refusal cases pass. This hosted checkpoint precedes the
source World-loading extension and does not recover the old SDL error strings.

The preceding default source menu passes four focused Windows MSVC Debug CTests:
GuiIngame, texture uploads, source screen events and the native menu loop.
Its 100-frame/32-tick run completes with cleanup and an inspected 854 by 480 capture.
That result does not qualify complete source run/PX/render/shutdown or gameplay.

The preceding startup/menu-initialization source passes all 460 selected CTests without
failures or skips in 207.15 seconds. The selection excludes configured
reference-label profiles. Nine focused cases also pass, including real normal
Session and GL-error startup through the source startup return, statistics and
source-file deletion, and MouseHelper CPU behavior. MouseHelper methods pass
4,225 CPU checks and 91 real-window checks; four consecutive window runs pass.
Formatting checks 1,325 files. A separate headless Release ALL build passes.
These results do not establish Linux qualification, original visual
correspondence, a running dedicated server or a playable session.

The preceding runtime passes all 463 selected Windows CTests, excluding 45 configured
reference-label profiles. Formatting checks 1,341 files and a separate headless
Release ALL build passes.

The first runtime [hosted run at `fab3769`](https://github.com/frankischilling/minecraft-c/actions/runs/40801330270)
stops both Linux builds on signed diagnostic-site conversion before tests.
The corrected transport preserves native `-1` and unsigned source sites.
Strict GCC/Clang syntax checks under WSL and three rebuilt Windows tests pass.

The later [exact `de4290b` run](https://github.com/frankischilling/minecraft-c/actions/runs/40802203908)
is terminal: Windows 435/435 pass in 329.63 seconds, Clang 454/454 pass in 189.45
seconds and GCC 453/454 pass in 339.00 seconds. Formatting passes for 1,341 files.
Unique Start/result pairs match every native selection, with zero skips; all
four checkout trees match that published head. Both Linux effect-upload and
source-event cases pass.

GCC's sole failure is the prelaunch `client.startup` fingerprint guard, whose
old assertion combines regular-file type and a 128 MiB bound. The log contains
no actual mode or size. A larger linked artifact is inferred from the completed
link and resolved path; the original artifact's size was not measured. The
current fix hashes complete executables in 1 MiB chunks with a separate 1 GiB bound,
retains identity/before-after checks, and reports actual type/size on rejection.
The public regression uses an authored sparse 134,217,985-byte regular file,
checks its full SHA256 including the nonzero tail and bounded memory, and
preserves the 128 MiB resource and 16 MiB PNG limits. It passes on Windows and Linux,
normally and under optimized Python. The fix is included in the current
increment; its later hosted result is recorded above.

Published predecessor `3ec9892` passes [all four hosted jobs](https://github.com/frankischilling/minecraft-c/actions/runs/40796960416):
434 Windows, 452 GCC and 452 Clang tests, 1,338 total, zero failures or skips.
Formatting checks 1,325 files and all tested checkout trees match that head.
The old Clang Display failure below remains undiagnosed despite passing later.

Published source `8288290` has a [failed hosted run](https://github.com/frankischilling/minecraft-c/actions/runs/40792366222).
GCC passes all 452 cases. Clang passes 451 of 452; `client.source_gl_startup_device`
fails during Display creation, and its log does not establish the underlying
cause. Windows stops during compilation on MSVC C4127 for a constant layout
condition. Formatting passes for 1,319 files. Both Linux jobs have 452 unique
Start/result pairs and zero skips; all four tested checkout trees match the
published source. The current source preserves the layout invariants with
compile-time assertions and adds actual Display error details without changing
the failing check. The later `3ec9892` hosted run verifies those test-source changes.

Earlier hosted baseline `5d61f89` passes
[all four hosted jobs](https://github.com/frankischilling/minecraft-c/actions/runs/40746811719):
1,264 public/JDK cases, with 410 Windows, 427 GCC and 427 Clang cases. None failed
or skipped. Formatting checks 1,220 files. Native jobs check 4,445 current source
bindings across 2,283 distinct files before configuration and retain their
complete test suites. Audited logs contain matching unique Start/Passed pairs;
all four tested merge checkouts have the same complete tree as the published
head. Supplied-original comparisons keep their separate scopes.

That hosted checkpoint uses four CTest workers. A timing-dependent
owned-child fixture was corrected with a real live-inventory handshake; its
supervisor, validation assertions and timeout stay unchanged. The corrected
run retains every baseline case. Its test steps took 346/355/371 seconds on
Windows/GCC/Clang, compared with the earlier two-worker 432/417/273 seconds. These
separate hosted observations include cloud/build variance and do not establish
a general or causal speedup.

The [testing record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md)
keeps this hosted baseline separate from the newer local results.
[Build instructions](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/building.md)
cover prerequisites, resource import and opt-in window/reference profiles.

CI caches CTest timing estimates by platform/compiler and retains four workers
and complete suites. Both Linux jobs in the `8288290` run had cold timing
caches; the successful GCC job saved its estimates. GCC restores estimates in the `3ec9892` run and starts long cases early. Its
test step takes189.20 seconds versus253.61 seconds in the earlier cold run;
source/cloud differences prevent a causal speedup claim.

## Earlier checkpoints

The preceding resource-startup increment passed 460 selected CTests without
failures or skips, including real startup windows, resource HTTP/XML and source
menu controls. The selection excludes configured reference-label profiles.
Formatting checked 1,319 files. A separate headless Release ALL build passed.
That local result did not establish Linux qualification.

An earlier startup-tail source has focused local coverage of 47 selected
Windows cases. Nine Core output cases retain their earlier Windows source and
test-header binding. Clang 18 and GCC 13 each pass 41 CPU/protocol and twelve
real-device cases, 53 per compiler, with ASan, UBSan and leak detection. Fresh
Windows normal Session and real-GL-error startup profiles pass 103 and 109
checks. At that source, startup reached the second GL diagnostic at 466 and
stopped before `cx` allocation at 470; the last App publication was MouseHelper
`C380`.

That earlier Release headless build completed all 372 build steps and linked the
actual `mc_region_inspect` utility, with `MC_BUILD_CLIENT`,
`MC_BUILD_CLIENT_SOUND`, `MC_BUILD_CLIENT_AUDIO` and `BUILD_TESTING` disabled.
No runtime tests ran in that graph. Utility linkage does not qualify server
behavior. The focused client cases do not establish a complete local suite,
Linux default-directory/Session startup, original-JVM or visual correspondence,
World entry or a playable client.

Earlier hosted checkpoint `671c003` passes [all four jobs](https://github.com/frankischilling/minecraft-c/actions/runs/40639702371):
1,226 public/JDK cases, with 398 Windows and 414 per Linux compiler. Formatting
covers 1,164 files. The Font cleanup correction and preceding failures remain
in the testing record.

Earlier focused native coverage includes nineteen Windows loading-screen drawing
profiles with 888 checks and nine Windows startup profiles with 173,090 checks
across twelve actual Apps. At that source, startup reached EntityRenderer and
RenderManager construction, then stopped before statistics at offset 324. A combined
source snapshot also passes 29 selected CTests on both sanitized Clang and GCC
builds and links the native client. These selected runs do not establish a
playable session. The separate SaveHandler metadata/session cohort passes 27
selected tests per Linux compiler, with native Windows coverage recorded in
the [test record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md).

An earlier statistics/callback/logo/input composition reaches Controllers383
on the genuine Windows Session path (92 checks). Its Windows qualification
retains 26 actual CTests and two direct profiles over separately recorded
source phases. Clang and GCC each build the client and pass 56 selected CPU
plus six real graphics cases; the GCC source includes the later strict-warning
correction. A separate headless encoder scope passes fifteen selected cases
per compiler, including 91 new checks. These are focused native results;
World entry and a connected playable session remain unfinished.

An earlier normal-startup graph builds ALL on MSVC, Clang and GCC. Windows
passes 67 distinct selected CTests; Clang and GCC each pass 74 distinct cases
across 81 executions. None failed or skipped. This focused scope retains
774 constructor and 196,715 array/class checks and is separate from the
preceding hosted matrix. A real Windows startup process exited zero with
166 assertions, but its aggregate window qualification stopped afterward on
capacity and still has a reader grammar gap; six modes remain unrun.
[Client startup](Startup) links the exact scope and remaining work.

The earlier startup/resource cohort retains its separate 48 focused local
checks per compiler. Neither selected matrix establishes a playable session.

The preceding 1,885-file Timer, Minecraft class/worker, rendering and World/Player
cohort passed 1,163 local CTests: 393 Windows MSVC Debug cases and 385 cases on each
sanitized Clang/GCC Debug build with leak detection. Every preceding 389/381/381
case remained enabled, with no skip or failure. All profiles exercised real
OpenGL startup, title and World inspection. Formatting passed for 936 C/header
files; that cohort had 1,643 non-Markdown inputs.
Source and all products remained unchanged; all 283 Windows executables retained
their default 1 MiB stack. Documentation updates preserve pinned inputs.

The [test record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md) separates the complete matrix from
individual operation profiles:

| Operation | Scoped evidence |
| --- | --- |
| Standalone App and array owners | 774 constructor and 196,715 array/class checks per compiler in the focused local scope; public constructor/array controls also run in hosted CI |
| Resource lookup observations | Three native compilers pass six selected CTests plus eleven profiles each; one retained Windows CPU default original attempt matches seven rows after independent read-only admission. The initial refusal remains retained. Hosted `37dc83f` compiles the probes and passes four pure checks per compiler; original ZIP/static/GL and normal startup remain outside these results |
| Ordered Timer | 1,267 constructor checks per compiler, existing arithmetic/clock controls; separate original eight-rate/ten-field qualification |
| Minecraft class and kg worker | 225 native checks and 70 normal/optimized controls per compiler; five original class/worker projections on prepared receivers, no instance-constructor claim |
| RenderEngine | 8,333 CPU/223 device/55 separate trace checks; 19 normal/optimized controls; fresh original 4,096-pixel/ten-glyph comparisons on both hosts and ten original GL rows on Windows |
| Biped construction | 4,381 checks/435 allocation prefixes; 128 normal/optimized driver controls and 838 fresh original records per compiler |
| LocalPlayer NBT and first-Player metadata | 490 NBT, 110 coordinate, nine diagnostic and 169 publication checks per compiler; 33 original cases and 1,302 normal tags. Fresh Windows originals, retained Windows observations for current Linux executables; separate 37-record wake prefix contains 33 tags, with full wake unfinished |
| Lava CPU animation | 132,659 native checks per compiler; fresh Windows/Linux originals match all 348 records across 23 cases and 31 calls |
| Singleplayer controller | 230 normal and 256 allocator checks per compiler; twenty original records per target, with fresh original execution on Windows |
| World Entity/TileEntity updates | 881 native checks and 54 exact original records per compiler |
| Weather method | 473 native checks, unchanged 8,565-check Info regression and 68 exact original records per compiler |
| Player spawn/reset | 270 native checks and 273 allocator checks; Windows compares 42 reset records and 36 position vectors |
| Selected camera | 438 native checks and 1,198 callback checks per profile; declared Windows original matrix comparison |
| Pickup particle and CPU manager | 4,571 native checks; 71 exact original records with 4,592 paired checks |
| Manager ownership | 12,095 native checks |
| Complete-App pickup/lifetime | 82 native checks |
| Active Player/Input/allocation | 678 active, 1,222 Input and 247 allocator checks |
| Active animation arithmetic | 8,676 JDK atan2 results |
| Water animation | 103,098 native checks and the separate exact original array/RGBA comparison |
| Item tick | 1,089 native checks and 70 original records: 37 states, 33 complete calls and four prefixes |

Earlier isolated profiles retain their own coherent products. The genuine
active-App original profile retains its Windows LWJGL scope. These component
comparisons do not establish a connected World gameplay loop or original visual
parity. Native startup and drawing results above keep their separate scopes. See [active Player ticking](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-active-tick.md),
[pickup/effects](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/particles.md) and [Item ticking](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/item-tick.md).

The preceding published `4a6b805`
[hosted validation](https://github.com/frankischilling/minecraft-c/actions/runs/40464703757)
passed all four jobs and 1,055 public/JDK cases: 345 Windows and 355 per Linux
compiler. All 1,043 preceding cases remained. All four checkout trees matched
the reviewed `c3c7e45cb8b9b94d86078cea1dd8ac41289c0315` tree. Formatting checks
936 C/header files, controller mirrors and 556 positive/2,011 negative lifecycle
controls passed per platform. Its original-archive comparisons retain their local
scope. Current owner and gameplay limits are in
[development status](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md).

At `4a6b805`, CI ran two CTests concurrently and allowed four parallel Windows
build jobs. In that run, both Linux jobs restored 11,318,434 cache bytes and downloaded no
additional package archives from the required 11.4 MB. Dependency installation
took eleven/twelve seconds; each package-index update still fetched 12.6 MB.
All compiler, sanitizer, graphics,
formatting and controller checks remained enabled. These observations do not
establish a controlled whole-run speedup. The earlier
[scheduling comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#continuous-integration-scheduling)
retains its separate measurements.

Build with C17, CMake 3.24+ and Python 3.10+. Client audio also needs a C++20
compiler for OpenAL Soft; project-owned runtime remains C17. Ordinary native
public tests require neither Java nor original archives. Follow
[building](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/building.md) for Windows/Linux tools, offline overrides and
separate build directories.

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

Optional reference tests require the locally supplied, verified archives and
the dependencies declared by each profile. Missing prerequisites do not count
as parity passes. The [parity matrix](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/parity.md) and
[development status](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md) describe the remaining acceptance work.

<a id="normal-generation-checks"></a>

The [former build page](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/history/wiki-builds.md), including its
[normal-generation checks](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/history/wiki-builds.md#normal-generation-checks),
retains older commands, counts and their original scope. Current reproduction
commands and finite comparison limits are in the [test record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md).

## Lava wake comparison

Two fresh unchanged-original VMs agree on 29 fixed Lava mixing/fizz profiles.
The independent Java-free model checks exact callback/Random prefixes, rounded
sound/particle parameters, Chunk planes, height/light effects and scheduling.
Original-reader corruption tests pass six groups with ordinary Python and
`-O`; native-reader tests pass eight groups, including exact before-state and
duplicate-field checks. Native FP and descendant-scope controls have their own
qualification. Reproduction and regression results are in the
[test record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#lava-mixing-during-player-wake).

The full Windows MSVC Release suite passes 1,246 tests without skips; focused
Linux Clang ASan/UBSan/leak detection passes 112. Strict GCC compilation passes
the fixture and three changed runtime units. Each host pairs 9,811 selected
original scalars plus 748 from supported controls. The preceding fluid body
fails all 29 Lava regressions in isolation; restoring the candidate passes.
Fresh monitor-2 Bed and Arrow/Pig scenes pass independent save readback, six
inspected captures and complete window cleanup. These results qualify neither
unrestricted play nor a measured FPS gain.

## Fire component evidence

The [Fire test record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#fire-source-bodies) separates the
71-profile unchanged-original capture, native replay, callback receipt lifetime
controls and regression suites. It also records two independent JDK17 collection
observations: scheduled membership and Player-chunk Set traversal. Prepared
class counters and Random inputs remain explicit; native replay does not claim
Java stack objects, unused constructor entropy, cold MathHelper initialization
or original graphics/FPS.


The current Windows MSVC Release run passes all 1,256 tests in 364.40 seconds.
Selected Linux Clang ASan/UBSan/leak checks pass 80 cases plus the revised plant
lifecycle regression; strict GCC compilation covers 25 changed C units. The
component replay matches 88,077 selected original scalars per host. Releasing
an unnecessary shared lock lets 56 isolated query controls pass with eight jobs
in 52.54 seconds; the
[timing record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/query-controls.md) separates these
observations from broader suite timings and gameplay/FPS work.

Fresh monitor-2 graphical qualification remains incomplete. Failed Bed and
Arrow/Pig opportunities and a separate private diagnostic Bed route retain
their own evidence; acceptance predicates were kept intact. The test guide
records the unresolved input/focus and frame-predicate limits.

## Redstone Ore component evidence

Two fresh unchanged-original VMs agree on all 67 declared profiles. Windows
and sanitized Linux each match 19,187 selected original scalars and pass 15
separate retained-receipt controls. The complete Windows MSVC Release build
and all 1,261 tests pass without skips or source changes. All 15 selected
Linux Clang Debug tests pass with ASan, UBSan and leak detection; strict GCC13
compilation covers 12 changed C units. Pinned formatting checks 2,404 C files
and fragments. Linux captures and source/product receipts are archived before
the isolated temporary build is removed.

The selective predecessor control retains current common helpers while
restoring old mining/tick dispatch and right activation. All 67 processes
complete with exact preparation: 32 eligible dispatch cases reject the original
comparison, seven retained walking/display controls still match, and 28 new
direct-left cases remain excluded from predecessor claims. Original and
native corruption readers also pass normally and with Python optimization.

These checks qualify the prepared component and focused platform scopes.
Fresh graphical input/focus, unrestricted play, original audiovisual equality
and measured FPS retain their own limits in the
[test guide](https://github.com/frankischilling/minecraft-c/blob/0991f664c68d9b053ebc31eb00d29afdbf6d9e36/docs/testing.md#redstone-ore-activation-and-decay).

## Flint and Steel component evidence

The complete Windows MSVC Release build and all 1,266 tests pass in 529.65
seconds with four jobs, no skips and all 6,226 source inputs unchanged. All
13 selected Linux Clang Debug tests pass in 116.65 seconds with ASan, UBSan and
leak detection; strict GCC13 compilation covers six changed C units. Pinned
formatting checks 2,407 C files and fragments. Detailed Linux captures and
source/product receipts are archived before removing the isolated 908.6 MB
temporary build. This is a focused Linux qualification.

The selective predecessor restores the authentic old Item dispatcher while
retaining current common code and the new direct entry. All 104 native
processes complete with exact original preparation: 39 actual old YE0 cases
reject comparison, and 65 retained positives still match. Candidate captures
and the exact executable snapshot are independently revalidated. Invalid
processes never count as negative evidence. Original and native corruption
readers also pass normally and with Python optimization.

The separate [native frame baseline](https://github.com/frankischilling/minecraft-c/blob/ff81d0eaa9508e8f7e4c83253622794d86db9c0c/docs/performance/client-frame-baseline.md)
records 374 complete frames and 194 World ticks in 10.0085 seconds: 37.37 FPS,
frame-time p50 20.83 ms and p95 63.34 ms. Foreground, pose, source and asset
guards pass. This is one authored Tiny interval, with explicit source/product,
clock and placement-evidence scope. It establishes no optimization result or
original-game FPS comparison. Intermittent input/focus and extended frame-time
qualification remain open.

## Provider cache scope validation

Windows validation: all 1,268 MSVC Release tests pass in 460.51 seconds, with no failures or skips and all 6,232 frozen inputs unchanged.

The [cache scope increment](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/docs/performance/provider-cache-scopes.md)
has sixteen actual source-World modes. A final shared test object produces
byte-identical old/new stdout for thirteen retained modes. The three old owner
modes fail their intended semantic assertions without a timeout or crash;
every candidate mode passes. These controls keep Source dispatch distinct
from native descriptor ownership and leave malformed payloads live through
the outer failure proof before restoring them for cleanup.

Linux Clang 18 Debug passes twelve focused tests in 16.92 seconds with ASan,
UBSan and leak detection. Strict GCC13 compilation covers the two changed
runtime units, the native ownership fixture and the benchmark: four units in
total. The public benchmark runner's four unit methods pass normally and with
Python optimization on Windows and Linux; a native eight-resident depth-two
smoke also passes its guards. This focused evidence does not replace the full
Windows result above.

The [public runner](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/scripts/benchmarks/provider_cache_scope.py) creates
fresh asset-independent authored World files and retains native output plus
checked semantic and file-continuity receipts. Build
`mc_benchmark_provider_cache_scope` with `MC_BUILD_BENCHMARKS=ON`; the
[reproduction guide](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/docs/performance/provider-cache-scopes.md#reproduce-one-resident-scene)
gives the command. One executable run cannot establish a revision speedup.
The normal and optimized runner controls also check all 256 sparse Chunk
records. Focused CTests can be selected with:

```sh
ctest --test-dir build --output-on-failure -R 'source_owned_cache|provider_cache_scope'
```

The preceding `ff81d0ea` hosted GCC job passed 1,341 of 1,343 tests; the Ore
native reader's normal and optimized cases alone timed out at 180 seconds
alongside the Fire controls. Windows, Clang and formatting passed. The
[Ore fixture change](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/docs/performance/reference-readers.md#redstone-ore-fixture-construction)
builds each pristine profile once, then supplies fresh deep copies to every
existing parser and corruption check. All 67 old/new fixture transports are
byte-identical; all ten test methods pass normally and under `-O`. The parser,
independent model, assertions and 180-second watchdog remain unchanged. Hosted results for this exact commit are recorded in the
[build-and-test run](https://github.com/frankischilling/minecraft-c/actions/runs/43707938484).




## Quiet-setter acquisition validation

The [quiet-setter increment](https://github.com/frankischilling/minecraft-c/blob/607c5ad1e66e60317f164ce6923253b1ee4fcc35/docs/performance/quiet-setter-acquisition.md) retains two separate smokes and all 64 processes/448 timings. Eight resident AIR no-op scene medians are 4.635% to 10.086% lower, with all three paired regressions and both order strata included. The clocks cover full setters plus loop work; they establish no population or FPS gain.

Ten fresh setter/failure-prefix controls and eight normal observations pass. Both optional MSVC targets build in five strict steps, two public semantic smokes pass, and the reader's fifteen methods pass normally and with Python optimization. Formatting passes 2,410 files/fragments. The one-process public runner cannot establish a revision speedup.

Windows passes 1,270/1,270 in 525.01 seconds with no skips or duplicate names; its 441-step build passes in 110.54 seconds. Focused Linux ASan/UBSan/leak passes 3/3 in 19.16 seconds after a 506-step build; one strict GCC13 unit passes. Both hosts preserve all 6,238 frozen inputs. [Exact-head hosted validation](https://github.com/frankischilling/minecraft-c/actions/runs/43727259540): in progress at publication, final hosted counts pending.

The failed V1 compile, V2 baseline smoke and original path-confounded qualification remain recorded. Existing wiki validation above retains its original checkpoint and scope. See [Quiet setter acquisition](Quiet-setter-acquisition) for the new controls and reproduction limits.


Lake placement now reuses the feature's mutation diagnostic for quiet
writes. Ten paired Windows Release runs used 29.3% fewer thread cycles at
the median across accepted placements, with nine pairs faster. All 6,315
World query checks passed in every process. Chunk data, lighting queues,
Random states and Region payloads matched.
[Lake placement measurements](https://github.com/frankischilling/minecraft-c/blob/f50325b90207df98a6b404501e4e0497d7deab52/docs/performance/far-terrain-frames.md#quiet-lake-writes)

## Completed quiet-setter hosted qualification

Published head [`607c5ad1`](https://github.com/frankischilling/minecraft-c/commit/607c5ad1e66e60317f164ce6923253b1ee4fcc35) passes [run 43727259540](https://github.com/frankischilling/minecraft-c/actions/runs/43727259540): **Windows 1,288/1,288** in 462.70 seconds, **Clang 1,347/1,347** in 562.59 seconds, **GCC 1,347/1,347** in 582.46 seconds, and formatting of **2,410 files**. Every Passed name/ordinal is unique and complete; there are no skips or unrun names. All three actual test checkouts use merge `baa3623d0a602ee50ebf2f049c142e9d8dde574d`, whose tree `0e89d5c767c5fc570ee5ce327f5d278310cdfff5` equals the published head. The in-progress status above records publication time; this is its terminal result.

Additional local Linux checks compile both optional public benchmark sources with strict Clang18 and GCC13 C17 syntax checks. All fifteen public reader methods pass normally and with Python optimization there. These checks preserve their source pins and execute no native benchmark; they supply no Linux timing or gameplay FPS claim. The complete earlier Linux runtime archive is preserved, and a later read-only check finds its temporary root absent.

## Ordinary setter diagnostic projection

Published head [`32265e8a`](https://github.com/frankischilling/minecraft-c/commit/32265e8a775cedaabd0b6d727b83ebf17059757d) adds direct caller success diagnostics while preserving ordinary failure projection and retained-frame resets. [World setter diagnostics](World-setter-diagnostics) links the full explanation and record.

All 188 finite native controls pass before the fixed 64-process/448-sample Windows cohort. Independent audits retain every raw sample, all 32 adjacent pairs, both order strata, 8,448 decoded Chunk records and 13,833 unchanged input pins. Scene-median elapsed is 7.8% to 20.2% lower for resident AIR quiet setters plus loop work with a nonnull diagnostic; this supplies no gameplay FPS or changed-cell/population result.

The integrated 444-step Windows build passes all 1,271 local CTests without skips in 458.00 seconds. The new 51-case regression passes normally and with optimized Python. Its fourteen pure protocol controls pass in both modes. Linux Clang18 Debug with ASan, UBSan and leak detection passes mutation, query, rail, client/server ring and ordinary-projection controls, 5/5 in 15.83 seconds; GCC13 strict syntax checks pass the World implementation and new fixture. All 6,243 source snapshot files remain unchanged through Linux qualification. The complete Linux tree archive is retained; a later cleanup guard refuses an absent owner before deleting anything, and a separate read-only check finds the temporary root absent.

[Hosted validation for this exact head](https://github.com/frankischilling/minecraft-c/actions/runs/43747626675) passes all four jobs: **Windows 1,289/1,289** in 853.74 seconds, **Clang 1,348/1,348** in 1070.20 seconds, **GCC 1,348/1,348** in 624.08 seconds, and formatting **2,411 files**. Every Passed name and test ID is unique, all expected ordinals are present, and none is skipped or unrun. The three actual test checkouts use merge `33f4d9dd4a66067f4cb05067d7839308aa1dcbde`, whose tree `675cd205ee20c0d5cc7e714e4d60afce261da15d` equals published head `32265e8a`. Earlier checkpoints above retain their original commits and scopes.

## Windows clean links and test probe output

Windows CI links Debug executables without incremental link databases and
still generates PDBs. In six paired local batches with four concurrent
links, the median for eight executables fell from 1.49 to 0.63 seconds.

Buffered hex output reduced the median time for six storage and population
tests from 37.94 to 23.23 seconds in three local pairs. All 275 Chunk probe
requests matched exit status and both output streams. Six focused Linux
ASan/UBSan tests passed. The Windows Debug run covered 1,382 tests, including
four successful reruns after selecting JDK 17.
[Performance record](https://github.com/frankischilling/minecraft-c/blob/da780b830412a8dd726305931fdd0479bd5b9910/docs/performance/ci-storage.md)

Client screenshot checks now copy unfiltered PNG rows directly from the
bounded deflate output. On Windows, the median paired reduction was 33.0%
for World inspection and 46.8% for client startup. All 60 captures used
filter-zero RGBA rows, and every paired pixel digest matched.
[Capture test measurements](https://github.com/frankischilling/minecraft-c/blob/f50325b90207df98a6b404501e4e0497d7deab52/docs/performance/ci-storage.md#screenshot-pixel-validation)

## Section rebuild checks during movement

On the authored Far route at 854×480, the normal Windows Release client
moved 42.91 blocks, advanced 200 World ticks and saved through the menu.
The ten-second calibration recorded 76.35 FPS and a host frame p99 of
15.65 ms. Two instrumented repeats matched the movement, simulation
counters and saved Player state.

Each repeat replaced 624 populated display lists. The vertex cache held
none of the old draws at replacement time, so reusing their old vertex
buffers offered no gain on this route.

Six pairs of fixed-work runs tested combining the minimum-brightness
light table operations. The median for 65,536 calls went from 3.2567 to
3.3025 ms. Untouched getters also took longer in the trial executable.
The evidence did not support keeping the change. Both ChunkCache and
Chunk compilation tests passed before and after reverting it.

## Floating-point checks in the Block renderer

The Block renderer can inline its check of the live MXCSR control bits.
Eight Windows Release pairs per lighting mode matched vertex hashes, draw
counts, Chunk planes and World bindings. The filled ambient-occlusion
median fell from 4.919 to 4.845 ms and the surface median fell from
0.698 to 0.677 ms. Both flat-lighting medians also fell.

Eight moving pairs at Far distance matched 200 World ticks, movement,
simulation counters and saved Player state. The median paired FPS change
was −0.13. Frame interval p99 took 0.07 ms longer at the median paired
difference. Some runs improved each metric. The compile savings were
repeatable across these fixed workloads.


All five focused tests passed on Windows MSVC Release and Linux Clang Debug
with ASan and UBSan.
[Performance record](https://github.com/frankischilling/minecraft-c/blob/9abbff7ce8e548f037d9cd9197c482d0ba487430/docs/performance/chunk-rendering.md#floating-point-checks-during-block-rendering)

## World display sampling

The display sampler now specializes the constant-bound Random draws and
uses the live Block array directly when the Registry is ready. Cold and
refused reads still follow the checked diagnostic path. The callback
test checks the active source position and empty child diagnostics.

Eight paired Windows Release runs per workload improved median sampler
time from 0.1217 to 0.0960 ms for Air and from 0.1755 to 0.1172 ms for
Stone. In one instrumented client pair, the median sampler body time
fell from 0.1178 to 0.0734 ms across 200 calls per build.

Four settled Far pairs matched 200 World ticks per run. Median FPS
moved from 526.88 to 527.04. Overall frame interval p99 rose from
5.650 to 5.741 ms. Host frame p99 on frames that ran a tick fell from
8.136 to 7.894 ms and improved in all four pairs.

Six focused tests passed on both Windows Release and Linux Clang
with ASan and UBSan.
[Performance record](https://github.com/frankischilling/minecraft-c/blob/68a4c97c43c276184ef16f1d5bcd91eb7598a316/docs/performance/random-display.md#random-draws-and-block-selection)

## Weighted spawning and client tick setup

Weighted spawning now reads the live list's entries directly for one
pick. The client tick clears its diagnostics around the inactive Entity
child payload. The tests cover wrapping weights, live entry replacement,
admission refusal and retained Entity cleanup.

Eight fixed-work Windows Release pairs improved the two-entry pick from
47.30 to 24.69 ns and the six-entry pick from 74.11 to 34.24 ns at the
median. A World-less client tick went from 10.52 to 3.66 µs. All fixed
pairs matched their observable state.

Four qualified settled Far pairs improved FPS in every pair. Median FPS
was 524.23 before and 528.71 after. Median host p99 for frames with a
World tick fell from 7.824 to 7.732 ms. Overall interval p99 moved from
5.613 to 5.669 ms and the median longest interval rose from 8.721 to
10.767 ms. One settled pair was repeated after a pinned helper changed
during its first capture. The two moving pairs split on FPS and p99.

All 13 focused Windows tests and six Linux Clang tests passed. Linux
used ASan and UBSan.
[Performance record](https://github.com/frankischilling/minecraft-c/blob/8466e3a4710e7476d2ac9cbe5c45ed8007c890ae/docs/performance/client-frame-baseline.md#weighted-spawn-selection-and-client-tick-setup)

## Settled render phase timing

A 30-second Windows Release capture at 854×480 and Far distance
included 14,909 settled frames without a World tick. Clouds took
0.595 ms at the median, including 0.361 ms in draw calls. Each frame
submitted 6,432 cloud vertices in 72 draws.

A separate capture timed the cloud draw calls in more detail. The buffer
bindings and upload path took 0.118 ms per frame at the median, the
native draw call took 0.109 ms, and vertex allocation and conversion
took 0.033 ms. These are elapsed times on the client thread. Reusing
packed attribute conversions for adjacent vertices made little
difference with repeated NVIDIA inputs and slowed varied inputs in
all eight pairs. The trial was reverted.

Display swap took 0.116 ms at the median and 0.874 ms in the slowest
1% of frames without a tick. The longest such frame was 4.195 ms and
spent 3.693 ms in World draw.

### Upload and cloud pass trials

In two alternating pairs at 854×480 and Far distance, replacing the
vertex buffer storage on every immediate upload reduced median FPS from
529.01 to 487.87. Appending uploads into a larger buffer reduced it to
493.44. A compiler ran during the first append measurement. In the
reverse order, append reached 506.44 FPS and 5.839 ms p99, compared with
529.28 FPS and 5.561 ms p99 for the current path.

Converted vertices matched in all 5,940 sampled pairs of cloud draws.
A guarded reuse trial brought median conversion time from 32.25 to
26.90 µs per frame without a tick. Median FPS across two instrumented
pairs rose from 498.52 to 507.88. All reuse lookups hit in this scene.
Runtime integration still needs coverage for cache lifetime and misses.

The clocks already recorded in the earlier 16.213 ms spike place
16.051 ms between the end of the tick block and the pre-HUD timestamp.
That span covers the early display update and World draw.

### Runtime cloud cache trial

The Display-owned cache passed 12 focused Windows Release tests.
Four uninstrumented settled Far pairs put median FPS at 526.70 before
and 522.57 with the trial. Host frame p99 on frames without a tick
rose in all four pairs. Its median moved from 2.557 to 2.633 ms.

The two moving pairs matched 200 World ticks and 42.91 blocks of
movement. Median FPS fell from 77.03 to 76.36, and interval p99
moved from 15.317 to 15.294 ms. The runtime trial was reverted.

### Display swap and render-thread dispatch

A two-minute settled Far capture included 59,653 frames without a
tick. Swap had the largest increase over its usual time in 443 of
the slowest 597 frames. Median swap time rose from 0.116 ms across
all frames without a tick to 0.893 ms in that group.

A one-minute follow-up timed Win32 `SwapBuffers` inside SDL. All
2,375 context switches counted in the SDL swap span across the
slowest 303 frames without a tick occurred inside the Win32 call.

The longest frame without a tick in that follow-up took 6.527 ms,
including 5.559 ms in World draw with zero switches there. The
earlier 16.213 ms spike remains unclassified by these measurements.

### Terrain selection and frustum trials

The terrain trial shortened two fixed CPU scans by 8.1% and 11.5%.
Across four valid settled Far pairs, median FPS fell from 526.42 to
519.64 and interval p95 rose from 2.519 to 2.598 ms. All four pairs
had a higher p95. The runtime trial was reverted and the wrapped
list ID regression test was kept.

Packed frustum subtraction and the single-control-check trial both
slowed the steady-camera workload. Both were reverted. A second frame without a tick
lasted 16.278 ms and spent 16.113 ms in the pre-HUD span.
The individual call responsible remains unresolved.
[Terrain measurements](https://github.com/frankischilling/minecraft-c/blob/471fd328c5beba25c25439e191a943323d1bc426/docs/performance/chunk-rendering.md#terrain-section-selection-trial) and [frustum measurements](https://github.com/frankischilling/minecraft-c/blob/471fd328c5beba25c25439e191a943323d1bc426/docs/performance/client-frame-baseline.md#frustum-cpu-trials)

## Raw chunk reads during random block ticks

The scheduler now performs the shared raw Chunk read inside its sampling
loop. On Windows Release, medians fell by 4% to 11% across the two pinned
and unpinned workloads. Tail times improved in the pinned run and rose
in the unpinned run. Foreground loss paused the World during the Far
comparison, so that capture could not establish a frame-time gain.

The same change fixes two client ownership errors. Sign allocation rejects
an occupied output, and dirty-range marking rejects sections owned by
another renderer. Six focused tests passed on Windows and Linux. The
Linux run used ASan and UBSan.
[Benchmark and test details](https://github.com/frankischilling/minecraft-c/blob/a0291b2facf1c98eadb18d486b3195fc1c04dcdf/docs/performance/world-queries.md#scheduler-raw-reads)
