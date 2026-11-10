# minecraft-c

A C17 implementation of Minecraft Beta 1.7.3 for x86-64 Windows and Linux.
Development focuses on the single-player client. Full parity and unrestricted
playability remain incomplete; multiplayer and the dedicated server follow
the client work. Account authentication is the only approved gameplay exception.

[Slime removal](Combat-and-projectiles#slime-removal-and-splitting) now runs
through ordinary Mob ticks. A loaded Arrow reduces a Slime from four health to
zero, then four children replace it at World tick 26. Both Windows scenes
pause and save through the usual controls. Independent readback finds four
living Slimes and no parent or Arrow.

Earlier [combat work](Combat-and-projectiles) connects Arrow impact to the
shared damage and drop bodies. [World simulation](World-simulation) covers
Ladder support and drop order. Full owned Mob environment and particle work,
complete Player wake, original audiovisual equality and measured FPS remain
open.

## Start here

- [Startup and controls](Startup)
- [Build and resource import](Build-and-tests)
- [Combat and projectiles](Combat-and-projectiles)
- [World simulation](World-simulation)
- [Storage and reference evidence](Storage-and-reference)
- [Architecture](Architecture)
- [Current status](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md)
- [Parity matrix](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/parity.md)
- [Test results and limits](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md)
- [Earlier evidence](History)

Import original resources locally. After import, ordinary runtime operation needs
no JVM, original archive or account services. Original resources and reference
binaries remain outside the distributed project.
