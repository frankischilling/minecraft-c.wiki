# minecraft-c

A C17 client matching Minecraft Beta 1.7.3, with current development focused on
a playable single-player session. Full parity remains incomplete; multiplayer
and the dedicated server follow the client work. Account authentication is the
only approved gameplay exception.

The current published commit,
[a97b7501](https://github.com/frankischilling/minecraft-c/commit/a97b750142857d21948a113e17cf80253c39fb2f),
adds [owned World acquisition and TileEntity calls](World-acquisition-execution).
Shared query/activation bodies preserve evaluated receivers, actual pending
outcomes and the first native ownership error without changing public error
layouts or replaying source work.

Both native hosts pass **193 kernel checks** in four fresh processes. Frozen
regressions pass **Windows 94/94** and **sanitized Linux 92/92**, without skips.
Both builds, thirteen actual GCC syntax recipes and exact formatting of 2,281
files pass. Real input/source/product/capture guards remain unchanged through
each opportunity. Linux's two unavailable CPU Arrow drawing cases receive no
credit.

Published head [`a97b7501`](https://github.com/frankischilling/minecraft-c/commit/a97b750142857d21948a113e17cf80253c39fb2f) passes [hosted run 42531098757](https://github.com/frankischilling/minecraft-c/actions/runs/42531098757), attempt 1: **Windows 807/807**, **GCC 866/866**, **Clang 866/866**, and formatting of **2,281 files**. Actual Passed names are unique, contain no skipped or unrun tests, and preserve every preceding hosted test name. All four actual checkouts use merge `eae2cf29be6072ccf14acb097d8ce5f4d5a3d7d9`; its tree `66bb82a6e641f750ca9855d517617d6dd5033005` equals the published head.

These finite controls enter Tile Map registration. Cold owned Tile lookup/lazy
construction, new-entry malformed loading, general caller lifetimes and foreign
World/joint Store teardown remain open. Complete Arrow flight, pickup and actual
World-tick dispatch are unfinished. This work adds no original JVM, visible game,
returned-frame or FPS qualification. Test timings are not game performance data.

Earlier [nested World ownership](World-execution),
[callback ownership](World-callback-ownership), [Math/base](Arrow-base),
[collision](Arrow-collision) and [Skeleton firing](Skeleton-firing) checkpoints
retain their separate evidence in [History](History) and the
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
