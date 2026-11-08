# minecraft-c

Development commit [7162b57d](https://github.com/frankischilling/minecraft-c/commit/7162b57d3de9fbf1fc644234c8804abde69cea17) passes [all four hosted jobs](https://github.com/frankischilling/minecraft-c/actions/runs/42447313464): Windows 750 tests, GCC and Clang 808 each, plus formatting. The tested merge tree matches the published commit tree.

Development focuses on a playable single-player C17 client matching Minecraft Beta 1.7.3. Full parity remains incomplete; multiplayer and the dedicated server follow the client work.

Player incoming Living damage and outgoing attack now share the actual ally-alert body. Damage alerts eligible sitting Wolves; attack preserves its distinct sitting check. Watcher records retain declared metadata independently of actual Byte, Integer, String or null payloads. Genuine Ghast construction supports its early-return inputs, and failed alerts remain owned through cleanup refusal and retry.

Four original VMs each complete 40 prepared calls. Windows and sanitized Linux each match 57,580 shared scalar values; 111 original message/stack positions remain unpaired. Complete configured local suites pass Windows 736/736 in 331.75 seconds and sanitized Linux headless 593/593 in 290.07 seconds, without registered skips. Separate hidden GPU hand profiles pass 1,547 outer and 194 arm checks, including 64 original matrix comparisons.

Checked Wolf-query retirement uses bounded optional pointer counting, preserving duplicate holds and the original allocation-free fallback. A final-core Windows cohort retains all 2,520 measurements: at 1,024 entries, distinct/repeated medians fall from 4,559.8/4,723.45 microseconds to 16.2/9.3 microseconds. This measures CPU cleanup, with no gameplay FPS qualification. The overlay also avoids its successful-path full diagnostic clear while preserving failure details from one getter call.

Natural Monster attack still stops at GZ61 before target hurt. Connecting that caller and qualifying an actual loaded Zombie encounter are next. Earlier nightmare components and two prepared visible monitor-2 nighttime scenes retain their own source/product receipts; they do not qualify later source changes or unrestricted play.

The preceding exact `372230b4` tree passes [all four hosted jobs](https://github.com/frankischilling/minecraft-c/actions/runs/42438935164): Windows 743 tests, GCC and Clang 801 each, plus formatting. Those results qualify the preceding nightmare-spawning tree.

- [Current status and remaining dependencies](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md)
- [Player ally-alert behavior and ownership](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-ally-alert.md)
- [Original source and finite comparisons](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/player-ally-alert.md)
- [Cleanup measurements and complete raw receipts](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/player-ally-retire.md)
- [Test scope and reproduction](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md)
- [Parity matrix](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/parity.md)
- [Client startup and controls](Startup)
- [Build and resource import](Build-and-tests)
- [World simulation](World-simulation)
- [Storage and reference evidence](Storage-and-reference)
- [Architecture](Architecture)
- [Earlier checkpoints](History)

Import original resources locally. The normal C runtime then needs no JVM or original archive. Account authentication is the only approved gameplay exception.
