# minecraft-c

A C17 client matching Minecraft Beta 1.7.3, with current development focused on
a playable single-player session. Full parity remains incomplete; multiplayer
and the dedicated server follow the client work. Account authentication is the
only approved gameplay exception.

The current published commit,
[daa3158a](https://github.com/frankischilling/minecraft-c/commit/daa3158a20bf6f72712edef9ef18cd281bef33a8),
adds [nested World ownership and entered Entity activation](World-execution).
Stable slots keep independently evaluated Worlds and callback producers alive;
alias Worlds own separate bindings. The existing activation/publication bodies
preserve actual Chunk.d evaluation and callback order.

Both native hosts pass **181 nested-owner checks**, **310 activation checks**,
**76 real loader checks** and **47 source-load/cache checks**. Actual failure
controls reproduce both missing guards, then pass the unchanged fixtures after
the checked-state fix. Frozen regressions pass **Windows 88/88** and **sanitized
Linux 86/86**, without skips. Both builds, nine-unit GCC syntax and exact
formatting of 2,274 C/header/fragment files pass. Linux's two unavailable CPU
Arrow drawing cases receive no credit.

Published head [`daa3158a`](https://github.com/frankischilling/minecraft-c/commit/daa3158a20bf6f72712edef9ef18cd281bef33a8) passes [hosted run 42525664377](https://github.com/frankischilling/minecraft-c/actions/runs/42525664377), attempt 1: **Windows 801/801**, **GCC 860/860**, **Clang 860/860**, and formatting of **2,274 files**. Actual Passed names are unique, contain no skipped or unrun tests, and preserve every preceding hosted test name. All four actual checkouts use merge `5fafbd505179d912f94fd4098223ad942f86e9eb`; its tree `5693b5c248d2877b4f21843b90a1e617565db15c` equals the published head.

Earlier [callback ownership](World-callback-ownership), [Math/base](Arrow-base),
[collision](Arrow-collision) and [Skeleton firing](Skeleton-firing) checkpoints
retain their separate evidence. Complete acquiring/TileEntity caller composition,
Arrow flight, pickup and natural encounters remain unfinished. These component
checks add no original JVM, visible game, returned-frame or FPS qualification.

Arrow
[construction](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/arrow-construction.md),
[persistence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/arrow-nbt.md),
[rendering](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/arrow-rendering.md)
and direct-Arrow Player damage retain their separate finite evidence.
Concurrent validation times provide no performance or FPS comparison.
Earlier checkpoints and retained failures remain in [History](History) and the
[testing record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md).

## Start here

- [Client startup and controls](Startup)
- [Build and resource import](Build-and-tests)
- [World simulation](World-simulation)
- [Storage and reference evidence](Storage-and-reference)
- [Architecture](Architecture)
- [Current status and remaining dependencies](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md)
- [Parity matrix](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/parity.md)

## Behavior and evidence

- [Skeleton firing](Skeleton-firing)
- [Arrow collision boxes](Arrow-collision)
- [Arrow inherited base and Math](Arrow-base)
- [Protected World callback ownership](World-callback-ownership)
- [Nested World ownership and Entity activation](World-execution)
- [Monster melee behavior and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/monster-melee.md)
- [Original Monster parent comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/monster-damage.md)
- [Player ally-alert behavior and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-ally-alert.md)
- [Original ally-alert comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/player-ally-alert.md)
- [Cleanup measurements and raw receipts](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/player-ally-retire.md)
- [Mob diagnostic CPU comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/mob-tick-diagnostics.md)

Import original resources locally. The normal C runtime then needs no JVM or
original archive. Original audio/pixel equality, unrestricted play and
sustained FPS remain unqualified.
