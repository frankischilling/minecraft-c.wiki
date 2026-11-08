# minecraft-c

A C17 client matching Minecraft Beta 1.7.3, with current development focused on
a playable single-player session. Full parity remains incomplete; multiplayer
and the dedicated server follow the client work. Account authentication is the
only approved gameplay exception.

The current published commit,
[3d16ff28](https://github.com/frankischilling/minecraft-c/commit/3d16ff283a033ac35fd8a449191ecfe49ecc27dc),
adds [Arrow inherited base and lazy Math](Arrow-base). The existing base and
material bodies preserve reached class activation and earlier failure order.
Math has checked ownership; returned World/producer diagnostics still require
the caller's graph to stay live.

Both hosts pass **136 base fixture checks** and **32 Math ownership checks**.
A genuine air call followed by fixture water completes one sound, eleven
bubbles and eleven splashes with exact callback arguments and Random positions.
Local focused suites pass **Windows 57/57** and **sanitized Linux 55/55**,
without skips. Both builds, six-unit GCC syntax and exact formatting pass.

[Hosted run 42507840976](https://github.com/frankischilling/minecraft-c/actions/runs/42507840976)
passes all four jobs: **Windows 791/791**, **GCC 850/850**, **Clang 850/850**
and formatting of **2,261 files**. Every actual checkout uses merge 28f2cc06,
whose tree equals the published commit. The earlier
[collision](Arrow-collision) and [Skeleton firing](Skeleton-firing) checkpoints
retain their separate finite source and full-suite results.

Complete Arrow flight, impacts, pickup, owned World dispatch and a natural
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
- [Monster melee behavior and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/monster-melee.md)
- [Original Monster parent comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/monster-damage.md)
- [Player ally-alert behavior and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-ally-alert.md)
- [Original ally-alert comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/player-ally-alert.md)
- [Cleanup measurements and raw receipts](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/player-ally-retire.md)
- [Mob diagnostic CPU comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/mob-tick-diagnostics.md)

Import original resources locally. The normal C runtime then needs no JVM or
original archive. Original audio/pixel equality, unrestricted play and
sustained FPS remain unqualified.
