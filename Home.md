# minecraft-c

A C17 client matching Minecraft Beta 1.7.3, with current development focused on
a playable single-player session. Full parity remains incomplete; multiplayer
and the dedicated server follow the client work. Account authentication is the
only approved gameplay exception.

The current published commit,
[0a191cd1](https://github.com/frankischilling/minecraft-c/commit/0a191cd192fe705d80312131d1d4c3c59926f486),
adds complete [Skeleton firing](Skeleton-firing) through the actual Creature
dispatch. The main-repository increment changes 65 files, with 20,260 insertions
and 270 deletions. Arrow
[construction](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/arrow-construction.md),
[persistence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/arrow-nbt.md),
[rendering](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/arrow-rendering.md)
and direct-Arrow Player damage retain their separate finite evidence.

Windows and sanitized Linux each execute 23 firing profiles: 21 complete
outcomes match 7,929 source scalars, two callback-failure prefixes match 816,
and six passive-local Arrow observations match another 252. Firing controls
pass 704 checks and the native comparison emitter passes 4,768. Profile 21 is
explicitly unexecuted pending cross-World terminal ownership. Arrow ticking,
collision, pickup and a natural Skeleton encounter remain unfinished.

The frozen Source3 local cohort passes both full builds and both twelve-test
focused selections. Complete configured suites pass Windows **777/777** in
**1,414.89 seconds** and sanitized Linux **632/632** in **1,482.27 seconds**,
without skips. Formatting covers 2,257 files. GCC 15.2 syntax checks pass
16 changed headless C units; the client-only renderer bridge has no recipe
in that restored Linux build. These concurrent validation runs provide no
performance or FPS comparison.

[Hosted run 42493606126](https://github.com/frankischilling/minecraft-c/actions/runs/42493606126)
passes all four jobs: Windows **787/787**, GCC **846/846**, Clang
**846/846**, and formatting. Every job checked out merge `ee5d45f8`, whose
tree equals the published commit. The preceding
[3079a3d2 hosted checkpoint](https://github.com/frankischilling/minecraft-c/actions/runs/42478186878)
passed all four jobs; that result retains its historical scope. Earlier checkpoints
and retained failures are available through [History](History) and the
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
- [Monster melee behavior and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/monster-melee.md)
- [Original Monster parent comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/monster-damage.md)
- [Player ally-alert behavior and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-ally-alert.md)
- [Original ally-alert comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/player-ally-alert.md)
- [Cleanup measurements and raw receipts](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/player-ally-retire.md)
- [Mob diagnostic CPU comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/mob-tick-diagnostics.md)

Import original resources locally. The normal C runtime then needs no JVM or
original archive. Original audio/pixel equality, unrestricted play and
sustained FPS remain unqualified.
