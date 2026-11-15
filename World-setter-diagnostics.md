# World setter success diagnostics

Ordinary setters now initialize the caller's success diagnostic directly. Failure projection and allocation admission remain intact; retained calls keep their existing frame reset and checked lifetime behavior.

The [guide](https://github.com/frankischilling/minecraft-c/blob/32265e8a775cedaabd0b6d727b83ebf17059757d/docs/performance/quiet-setter-diagnostics.md) and [finite record](https://github.com/frankischilling/minecraft-c/blob/32265e8a775cedaabd0b6d727b83ebf17059757d/tests/benchmarks/quiet_setter_diagnostics_windows.json) retain 64 fresh processes, all 448 raw QPC samples, every pair and both run-order strata. Eight warmed resident AIR quiet-setter scene medians are 7.8% to 20.2% lower, and all 32 adjacent pairs favor the candidate. This measures complete setters plus loop work with a nonnull diagnostic. Gameplay FPS, changed-cell and population performance remain unmeasured.

The same genuine World objects passed 188 finite native semantic controls before timing. Independent audits reproduce the samples, pair statistics, authored Chunk inputs and input fingerprints. The guide distinguishes the measured source from its formatting-only public derivative. Earlier failed preparations remain failed; corrected inputs use fresh qualification runs.

The portable `world.ordinary_projection` regression runs 51 fresh cases across all five ordinary APIs. It checks changed/no-op/bounds results, optional and poisoned diagnostics, all five planes, callback ordering, Random state, queues and checked cleanup. Its compiler-derived mask compares every UNKNOWN byte and excludes only proven padding.

Local Windows Release passes all 1,271 configured tests without skips in 458.00 seconds. Linux Clang18 ASan/UBSan/leak checks pass five focused tests in 15.83 seconds, including the new regression; GCC13 strict syntax checks pass both changed C units. The regression passes normally and with optimized Python, as do fourteen pure controller checks. [Hosted validation for this head](https://github.com/frankischilling/minecraft-c/actions/runs/43747626675) passes all four jobs: Windows 1,289/1,289, Clang 1,348/1,348, GCC 1,348/1,348 and formatting 2,411 files. [Build and tests](Build-and-tests) records complete test ordinals and the exact checkout tree.

The preceding [acquisition change](Quiet-setter-acquisition) uses a different baseline. Its percentages are separate. Full single-player parity and sustained-play qualification remain unfinished.
