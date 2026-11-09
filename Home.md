# minecraft-c

A C17 client matching Minecraft Beta 1.7.3, with current development focused on
a playable single-player session. Full parity remains incomplete; multiplayer
and the dedicated server follow the client work. Account authentication is the
only approved gameplay exception.

The current published commit,
[e6abac40](https://github.com/frankischilling/minecraft-c/commit/e6abac400ffbac817cd9d74a46c27fe1d3f62006),
verifies [direct owned loader diagnostics and cold Tile lookup](World-acquisition-execution#direct-loader-errors-and-cold-tile-lookup).
The shared runtime remains unchanged. Real loader errors preserve their selected
copy after caller diagnostics disappear; real lazy construction and callback
admission use the existing entered bodies.

Both native hosts pass **424 checks** in seven fresh query processes. Frozen
regressions pass **Windows 103/103** and **sanitized Linux 101/101**, without skips.
Both builds, both new GCC syntax recipes and exact formatting of 2,283 files pass.
Each final test preserves its literal inputs, raw captures and full
source/product/helper/six-table guards. Linux's two unavailable CPU Arrow drawing
cases receive no credit.

Published head [`e6abac40`](https://github.com/frankischilling/minecraft-c/commit/e6abac400ffbac817cd9d74a46c27fe1d3f62006) passes [hosted run 42536442509](https://github.com/frankischilling/minecraft-c/actions/runs/42536442509), attempt 1: **Windows 816/816**, **GCC 875/875**, **Clang 875/875**, and formatting of **2,283 files**. Actual Passed names are unique, contain no skipped or unrun tests, and preserve every preceding hosted test name. All four actual checkouts use merge `3eb0f618439d0b965bfdb5a0e644ed7cf5b85306`; its tree `700e8d3b7954fbfdbeb0be6ada85a12604572996` equals the published head.

The source Chest distinction remains exact: construction keeps 36 physical slots;
NBT import uses 27. The initial fixture failure is retained and its corrected
expectation leaves every other ownership check intact. A separate WSL configure
probe removes only imported Windows drive search paths from its child process,
reducing configure time while preserving all cached values; see
[build guidance](https://github.com/frankischilling/minecraft-c/blob/e6abac400ffbac817cd9d74a46c27fe1d3f62006/docs/building.md#wsl-configure-search-paths).
This is build-maintenance evidence, not game FPS data.

Foreign World/joint Store, canonical NULL Chunk.d construction and general
caller/descendant lifetime composition remain open. Complete Arrow flight,
pickup and World-tick dispatch are unfinished. No original JVM, visible game,
whole-frame/audiovisual equality or sustained FPS qualification accompanies
these component controls.

Earlier [owned acquisition](World-acquisition-execution),
[nested World ownership](World-execution), [callback ownership](World-callback-ownership),
[Math/base](Arrow-base), [collision](Arrow-collision) and
[Skeleton firing](Skeleton-firing) checkpoints retain their separate evidence
in [History](History) and the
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
