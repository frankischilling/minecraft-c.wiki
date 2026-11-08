# Arrow inherited base and lazy Math

[Published commit 3d16ff28](https://github.com/frankischilling/minecraft-c/commit/3d16ff283a033ac35fd8a449191ecfe49ecc27dc)
adds the inherited Arrow base component. The existing SN.U and material scanner
bodies now admit the selected held client Arrow with a private lazy Math owner.
The defining Math namespace activates only at reached IN calls; earlier bounds,
Material and null-World failures retain their order.

Both Windows and sanitized Linux pass **136 total base fixture checks** and
**32 Math execution ownership checks**. A genuine air base call followed by
fixture water completes one sound, eleven bubbles and eleven splashes through
a real native WorldAccess adapter. Every callback's arguments and Random
position are checked. The full call consumes 57 own draws, leaves World Random
unchanged and completes 22 particle iterations and final water stores.

The native controls also cover cold zero-array publication before failed Math
initialization, hot scanner FP refusal, an earlier base bounds13 refusal with
Math still COLD, sticky failure, unused-owner retirement, checked release,
null receivers, fire, lava, void death and particle ceilings. Host FP and native
ownership fault projections are restored before assertions.

Exact focused suites pass **Windows 57/57 in 67.50 seconds** and
**Linux 55/55 in 66.32 seconds**, without skips. Linux uses Clang Debug,
ASan/UBSan, leak detection and halt-on-error. Both builds and six-unit GCC syntax
pass. Exact clang-format 18.1.3 checks all 2,261 C/header/fragment files; its sole
changed fixture passes again after the final declaration fixes. The public
464-byte Arrow/Mob detail and 568-byte NBT guards remain intact.

[Hosted run 42507840976](https://github.com/frankischilling/minecraft-c/actions/runs/42507840976)
passes all four jobs: Windows 791/791, GCC 850/850, Clang 850/850 and formatting.
Every actual checkout uses merge 28f2cc06, whose tree equals the published
commit. Actual passed names are unique and contain no skips or unrun tests.
Windows uses its available compiler cache; the hosted download-failure
fallback remains unexecuted.

This component borrows the caller's actual World/Registry/producer graph
through returned diagnostics. Complete SL flight, owned callback handoff,
nested evaluated Worlds, impact/pickup and World-tick dispatch remain open.
No new original JVM, visible game, returned game frame or FPS measurement ran.
The earlier [collision](Arrow-collision) and [Skeleton firing](Skeleton-firing)
results keep their separate source scopes.

[Detailed source order and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/arrow-base.md),
[testing record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md),
and [parity matrix](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/parity.md)
retain the complete scope and remaining work.
