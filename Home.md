# minecraft-c

Development commit [372230b4](https://github.com/frankischilling/minecraft-c/commit/372230b47e34770dc84a2999d950297726b06a62) is pushed on the existing draft PR. Hosted checks for this commit are pending.

Development focuses on a playable single-player C17 client matching Minecraft Beta 1.7.3. Full parity remains incomplete; multiplayer and the dedicated server follow the client work.

The default-hostile nightmare spawner now runs real Mob construction, one reused direct-World pathfinder, Bed exits, publication, postspawn, Player wake and ambient sound. Four original VMs each execute 28 prepared calls. Windows and sanitized Linux match 39,908 selected scalars; two caught-printer cases remain explicit native prefixes.

Two prepared Windows nighttime scenes pass on monitor 2. Ordinary mouse taps place and activate the Bed; natural sleep progresses through CQfalse, dawn, copied spawn, fade, source save/readback and checked cleanup. The later scene passes 2,072 checks after the ownership fixes. Four earlier failed opportunities remain retained. This does not establish unrestricted night, original pixels/audio or sustained FPS.

The pathfinder reuses its diagnostic journal without discarding source heap/map/Point state. Native ownership controls cover eligibility callbacks, loader failures, receipt capture, literal limits and cleanup retry. Complete configured local suites pass Windows 729/729 in 485.57 seconds and sanitized Linux headless 586/586 in 450.24 seconds, without registered skips. These cohorts open no game windows; the SDK scenes have their separate scope.

The preceding exact `61b29420` source passes [all four hosted jobs](https://github.com/frankischilling/minecraft-c/actions/runs/42288383704): Windows 735 tests, GCC and Clang 793 each, plus formatting. Those results qualify the preceding damage-wake and ambient increment.

Earlier [ambient CPU measurements](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/random-display.md) retain their own frozen source/product scope: fixed air and stone workloads have 40.45% and 22.82% lower median CPU time, with all 1,000 samples and 6,000 World Random draws preserved. They supply no gameplay FPS claim.

- [Current status and remaining dependencies](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md)
- [Nightmare source behavior and comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/nightmare.md)
- [Loaded nighttime scene and retained attempts](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/bed-sleep.md)
- [Test scope and reproduction](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md)
- [Parity matrix](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/parity.md)
- [Client startup and controls](Startup)
- [Build and resource import](Build-and-tests)
- [World simulation](World-simulation)
- [Storage and reference evidence](Storage-and-reference)
- [Architecture](Architecture)
- [Earlier checkpoints](History)

Import original resources locally. The normal C runtime then needs no JVM or original archive. Account authentication is the only approved gameplay exception.
