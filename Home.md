# minecraft-c

A C17 client matching Minecraft Beta 1.7.3, with current development focused on
a playable single-player session. Full parity remains incomplete; multiplayer
and the dedicated server follow the client work. Account authentication is the
only approved gameplay exception.

The current published commit,
[49972297](https://github.com/frankischilling/minecraft-c/commit/49972297b013b4c364b3ca9ad889d1e01f6fb8fb),
adds [protected World callback ownership](World-callback-ownership). Failed
callbacks transfer an existing active receiver right before dispatcher release.
The single evaluated-World owner and actual sound/particle children preserve
typed failures through diagnostics without a new failure-time allocation.

Both hosts pass **326 handoff checks** and **148 child checks**. The same reentry
fixture fails before the checked-release preflight fix and passes afterward.
Frozen local regressions pass **Windows 78/78** and **sanitized Linux 76/76**,
without skips. Linux's minimal client graph omits two CPU Arrow drawing cases;
they receive no Linux credit. Both builds, six-unit GCC syntax and exact
formatting of 2,267 files pass. The restored real Linux client graph also runs
actual RenderGlobal baseline controls, matching 342 checks and eight finite
sky-change rows on each host.

Published head [`49972297`](https://github.com/frankischilling/minecraft-c/commit/49972297b013b4c364b3ca9ad889d1e01f6fb8fb) passes [hosted run 42516824462](https://github.com/frankischilling/minecraft-c/actions/runs/42516824462), attempt 1: **Windows 795/795**, **GCC 854/854**, **Clang 854/854**, and formatting of **2,267 files**. Actual Passed names are unique, contain no skipped or unrun tests, and preserve every preceding hosted test name. All four actual checkouts use merge `c28993f35cdc3b2671d4a97ebeded1d7dcef0972`; its tree `7ee4e22a084586890d969995ce06e60c4b7e9b65` equals the published head.

Earlier [Math/base](Arrow-base), [collision](Arrow-collision) and
[Skeleton firing](Skeleton-firing) checkpoints retain their separate evidence.
Complete Arrow flight, impacts, pickup, nested World acquisition and a natural
Skeleton encounter remain unfinished. No new original execution, visible game,
returned game frame or FPS measurement accompanied this component increment.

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
- [Monster melee behavior and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/monster-melee.md)
- [Original Monster parent comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/monster-damage.md)
- [Player ally-alert behavior and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-ally-alert.md)
- [Original ally-alert comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/player-ally-alert.md)
- [Cleanup measurements and raw receipts](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/player-ally-retire.md)
- [Mob diagnostic CPU comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/mob-tick-diagnostics.md)

Import original resources locally. The normal C runtime then needs no JVM or
original archive. Original audio/pixel equality, unrestricted play and
sustained FPS remain unqualified.
