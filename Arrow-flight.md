# Default Arrow flight

Revision [309f4d86](https://github.com/frankischilling/minecraft-c/commit/309f4d86ab932747d4f49f9eb346cb4134e68e23)
enters the retained Arrow parent through default World dispatch. It follows the
1,537-byte original `sl.w_()V` in source order through existing Base, collision,
raytrace, nearby and presentation implementations. Defining code is held
independently of mutable World fields. Checked retirement drains the actual
child graph and clears the Arrow backlink before its final release.

Windows x64 MSVC Release and Linux Clang 18 Debug with ASan, UBSan and leaks each
pass fifteen selected tests. The six new native modes cover one/eight air ticks,
Stone impact plus two embedded ticks, the genuine Pig frontier and two production
SDK cleanup/failure cases: 1,170 checks and 21 World C entries per host. Four
protocol controls and five affected regressions also pass. Times are 42.31 and
21.32 seconds, with no failures or skips. The SDK pair does not run the full App
or window/frame loop. Hosted
[run 42657228869](https://github.com/frankischilling/minecraft-c/actions/runs/42657228869)
also passes this exact head: Windows 877, GCC 936, Clang 936 and formatting of
2,314 files; no test is skipped or unrun.

Unchanged-original and native processes separately execute fourteen World calls.
Seventeen inserted/returned snapshot pairs retain all 126 fields: 1,615 of 1,666
primitive cells match exactly, including every observed Arrow, inherited Entity
and bounds primitive. The 51 differences are the World constructor's wall clock
and two entropy fields. Independently seeded Random states also differ. All
recorded alias relations, World-list and Chunk-slice sequences agree; Java/native
reference tags, setup files and six unpaired original stages remain explicit.
No value is normalized or repaired to supply a match.

Full victim damage at 741, water flight, pickup/rider paths, foreign owner graphs,
natural ranged encounters, matched entropy, whole-method equality, visible frames,
sustained play and FPS remain unfinished or unqualified. The older whole-frame
replay with 227 unused inputs remains unchanged and is not retried.

The canonical [flight guide](https://github.com/frankischilling/minecraft-c/blob/309f4d86ab932747d4f49f9eb346cb4134e68e23/docs/entity/arrow-flight.md)
records the complete scope and input differences. The
[testing record](https://github.com/frankischilling/minecraft-c/blob/309f4d86ab932747d4f49f9eb346cb4134e68e23/docs/testing.md#default-arrow-flight-and-sdk-cleanup)
also covers the minimal OpenAL configured-copy comparator fix and Windows runtime
staging without relinking.
