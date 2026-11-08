# minecraft-c

A C17 client matching Minecraft Beta 1.7.3, with current development focused on
a playable single-player session. Full parity remains incomplete; multiplayer
and the dedicated server follow the client work. Account authentication is the
only approved gameplay exception.

The current published commit,
[9578e261](https://github.com/frankischilling/minecraft-c/commit/9578e26137c391ee8c3fe5acc620a194c8a6a692),
adds [Arrow collision-box methods](Arrow-collision) inside the actual World
query. Genuine held READY Arrows return the inherited null shapes while nearby
ordering, duplicate holds and the independent moving call stay intact.

The same fixture fails the old callee, then passes **794 checks** on Windows
and sanitized Linux. Current focused suites pass **Windows 51/51** and
**Linux 49/49**, without skips. Both builds, formatting of 2,257 files and
GCC syntax checks of both changed C units pass. Full flight, swept impacts,
pickup and a natural Skeleton encounter remain unfinished.

[Hosted run 42497638621](https://github.com/frankischilling/minecraft-c/actions/runs/42497638621)
passes all four jobs: **Windows 787/787**, **GCC 846/846**,
**Clang 846/846**, and formatting. Every actual checkout used merge
`ea44002f`, whose tree equals the published commit. The preceding
[Skeleton checkpoint](Skeleton-firing) passes
[all four hosted jobs](https://github.com/frankischilling/minecraft-c/actions/runs/42493606126):
Windows 787/787, GCC 846/846, Clang 846/846 and formatting. That result and its
complete local suites retain the earlier `0a191cd1` source scope.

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
- [Monster melee behavior and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/monster-melee.md)
- [Original Monster parent comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/monster-damage.md)
- [Player ally-alert behavior and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-ally-alert.md)
- [Original ally-alert comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/player-ally-alert.md)
- [Cleanup measurements and raw receipts](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/player-ally-retire.md)
- [Mob diagnostic CPU comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/mob-tick-diagnostics.md)

Import original resources locally. The normal C runtime then needs no JVM or
original archive. Original audio/pixel equality, unrestricted play and
sustained FPS remain unqualified.
