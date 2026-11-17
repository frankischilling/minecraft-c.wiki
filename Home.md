# minecraft-c

A C17 implementation of Minecraft Beta 1.7.3 for x86-64 Windows and Linux.
Development focuses on the single-player client. Full parity and unrestricted
play remain incomplete; multiplayer and the dedicated server follow client work.
Account authentication is excluded. The approved [native identity
profile](Native-object-identity) preserves lazy hashing and collection rules
while allowing concrete hashes and traversal order to differ from a JVM launch.

[Loaded, unpowered Dispensers](Dispensers) now connect inventory access, slot
clicks, screen closing, menu saving and World reselection. The finite Windows
monitor-2 scene uses authored SDK input. Placement, orientation, random slot
selection and powered firing remain unfinished.

[Signs](Loaded-Signs) support placement, the four-line editor, preview and Done.
[Chests](Chest-access), [Furnaces](Furnaces) and [Pistons](Pistons) have separate
gameplay and persistence scenarios. Each subsystem page records its remaining
dependencies and the boundary between native tests and original observations.
Sustained play, save drift, original pixels and gameplay FPS remain unqualified.

Current Dispenser revision: `d770aa916b7903b7f514db1cae83adbb5cda326a`.

Full Windows validation: All 1,394 configured tests pass in 516.09 seconds; all 703 native products remain unchanged.

Hosted validation: [All four jobs pass](https://github.com/frankischilling/minecraft-c/actions/runs/44100548281): Windows 1,370 tests, GCC and Clang 1,429 each, and 2,569 formatted files.

[Build and tests](Build-and-tests) keeps the current results separate from
historical checkpoints, including the qualified hosted matrix at `cf8cb269`
and its failed local GCC execution-view run.

## Start here

- [Startup and controls](Startup)
- [Dispensers](Dispensers)
- [Signs](Loaded-Signs)
- [Build and resource import](Build-and-tests)
- [World simulation](World-simulation)
- [Combat and projectiles](Combat-and-projectiles)
- [Storage and reference evidence](Storage-and-reference)
- [Architecture](Architecture)
- [Earlier evidence](History)

Import original resources locally. After import, ordinary runtime operation
needs no JVM, original archive or account services. Original resources and
reference binaries remain outside the distributed project.
