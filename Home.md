# minecraft-c

A C17 client matching Minecraft Beta 1.7.3, with current development focused on
a playable single-player session. Full parity remains incomplete; multiplayer
and the dedicated server follow the client work. Account authentication is the
only approved gameplay exception.

This increment adds [Random constructor recording](Random-recording) and
[owned World material lookup](World-material), with separate observation,
lower-query and native ownership results.

**Source revision: [f732094f](https://github.com/frankischilling/minecraft-c/commit/f732094f3554c0073c293193ea11d6d9338df821). [Hosted CI](https://github.com/frankischilling/minecraft-c/actions/runs/42587387204): passed.**

Hosted attempt 1 passes **Windows 830/830**, **GCC 889/889**, **Clang 889/889**,
and formatting of **2,290 files**. All preceding test names are preserved,
with exactly five new tests per native host and no skipped or unrun cases.
All four jobs check out merge `7209eb0a5018d1d727e4d50083d8773325f50826`;
its tree equals the published source revision.


The local Windows Release graph passes all **820 configured tests**:
26 focused and 794 disjoint remaining cases, with no skips or unrun cases.
The local Linux Clang ASan/UBSan graph passes **25 targeted tests** with leak detection;
this is not a Linux full-suite or GCC result, and its runtime graph has no
bootstrap admission target. Windows passes 14 no-window bootstrap checks.

Both local hosts pass 1,079 native query checks across nineteen modes, including
166 material checks. Actual local fixed thread cohorts qualify both overlap cases
without retry. Exact formatting covers 2,290 files. After execution, only five
documents and their publication-admission metadata change; code and test inputs
remain exact. [Details and limits](Random-recording) retain the separate counts.

The earlier healthy monitor2 recording and sole replay with 227 unused inputs
remain separate evidence; the replay is unqualified and no new replay is counted.
Nullable material, foreign graphs and complete Arrow parent/flight/pickup remain
unfinished. Original audiovisual equality, unrestricted play and sustained FPS
remain unqualified. Prior published results are preserved in [History](History).

## Start here

- [Client startup and controls](Startup)
- [Build and resource import](Build-and-tests)
- [World simulation](World-simulation)
- [Storage and reference evidence](Storage-and-reference)
- [Architecture](Architecture)
- [Current status and remaining dependencies](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md)
- [Parity matrix](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/parity.md)

## Behavior and evidence

- [Random constructor recording](Random-recording)
- [Owned World material lookup](World-material)
- [Skeleton firing](Skeleton-firing)
- [Arrow collision boxes](Arrow-collision)
- [Owned World block values](World-block-values)
- [Activation close continuations](Activation-close)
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
