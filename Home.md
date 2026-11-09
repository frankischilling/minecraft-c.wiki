# minecraft-c

A C17 client matching Minecraft Beta 1.7.3, with current development focused on
a playable single-player session. Full parity remains incomplete; multiplayer
and the dedicated server follow the client work. Account authentication is the
only approved gameplay exception.

The current published commit,
[af6b08b0](https://github.com/frankischilling/minecraft-c/commit/af6b08b00506ad3a57674bf8deabe24a009af2f2),
adds [activation close continuations](Activation-close). An actual failed scope
close returns its exact callee-created token and drained phase, even when that
child made no get. Native recovery closes that one recorded scope and completes
the actual parent query without replaying source work.

Both native hosts pass **114 new recovery checks** and **913 native query/close
checks** in sixteen fresh processes. The common 18-test selection and disjoint
broader runs pass **112 unique Windows tests** and **110 sanitized Linux tests**,
preserving every preceding name without skips or unrun cases. Both builds,
formatting of **2,286 files** and three actual GCC recipes pass. Exact returned
captures, literal inputs and source/product/helper/six-table guards remain intact.

Published head [`af6b08b0`](https://github.com/frankischilling/minecraft-c/commit/af6b08b00506ad3a57674bf8deabe24a009af2f2) passes [hosted run 42545472462](https://github.com/frankischilling/minecraft-c/actions/runs/42545472462), attempt 1: **Windows 825/825**, **GCC 884/884**, **Clang 884/884**, and formatting of **2,286 files**. Actual Passed names are unique, contain no skipped or unrun tests, and preserve every preceding hosted test name. All four actual checkouts use merge `7ad293abc602e8101b8aea7cb71b2488a2ebf1b7`; its tree `a8377468f7ea7cff5571561ce0622d3cde80364c` equals the published head.

The first broader run retained eight setup refusals from an older kernel bundle
that still pinned the preceding source. An explicit five-file source projection
and approved bundle/selection literals restore those controls without changing
native fixtures, recipes, assertions or guards. All four old programs then run
and pass on both hosts. The initial refusals receive no native execution credit.

Tile refused-close, consumed-nonOK, direct close wrong-current/matching-child-get
and unrecorded descendants remain unqualified where no genuine case was reached.
Arrow parent/result/classifier/unwind, foreign World/joint Store, full flight,
pickup and World-tick dispatch remain unfinished. Unrestricted play, original
audiovisual equality and sustained FPS remain unqualified. These controls add no
original JVM or visible game observation.

Earlier [owned block values](World-block-values),
[acquisition and Tile calls](World-acquisition-execution),
[nested ownership](World-execution), [callback ownership](World-callback-ownership),
[Math/base](Arrow-base), [collision boxes](Arrow-collision) and
[Skeleton firing](Skeleton-firing) retain separate evidence in [History](History)
and the [testing record](https://github.com/frankischilling/minecraft-c/blob/af6b08b00506ad3a57674bf8deabe24a009af2f2/docs/testing.md).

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
