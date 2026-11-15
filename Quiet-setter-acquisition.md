# Quiet setter acquisition

The [guide and record](https://github.com/frankischilling/minecraft-c/blob/607c5ad1e66e60317f164ce6923253b1ee4fcc35/docs/performance/quiet-setter-acquisition.md) document one ordinary acquisition callee change, the complete 64-process/448-timing AIR no-op cohort and all three paired regressions. Scene medians are 4.635% to 10.086% lower for full setter-plus-loop elapsed cost. No actual-write, population or FPS result is claimed.

The failed compile, first baseline smoke and path-confounded qualification stay recorded. A separate initializer unit found 55 and 212 padding-only differences; it cannot classify the earlier smoke's unrecorded bytes. The reviewed layout excludes exactly 1,650 proven-padding bytes while retaining all unknown bytes. Eight normal observations and ten setter/failure controls pass. Both optional MSVC builds, two public semantic smokes and 15 reader methods in each Python mode pass.

Use `mc_benchmark_quiet_setter_noop` with `MC_BUILD_BENCHMARKS=ON` and the guide's one-process runner at a short writable root. Its ABI/layout guard is explicit; one invocation cannot compare revisions. Current validation and open scope are on [Build and tests](Build-and-tests) and [World acquisition](World-acquisition-execution).

The later [success-diagnostic projection](World-setter-diagnostics) is a separate change measured against the acquisition-enabled baseline. Its percentages are not additive with this result.
