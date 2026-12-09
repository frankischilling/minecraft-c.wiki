# minecraft-c

A C17 implementation of Minecraft Beta 1.7.3 for x86-64 Windows and Linux.
Development focuses on the single-player client. Full parity and unrestricted
play remain incomplete; multiplayer and the dedicated server follow client work.
Account authentication is excluded. The approved [native identity
profile](Native-object-identity) preserves lazy hashing and collection rules
while allowing concrete hashes and traversal order to differ from a JVM launch.

The Player's water-entry callback now queues Bubble and Splash particles.
An authored pool test covers both sprites, their movement and their removal.
Fifteen prepared ticks match the original Java results.
[Water particle behavior and test scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/particles.md#bubble-and-splash)

A Bow fires immediately when the Player right-clicks with an Arrow in the
main inventory. With no ammunition, it stays quiet. [Bow use and save checks](https://github.com/frankischilling/minecraft-c/blob/99fb221e68b32fd2923a6acf77d2a9571fc63dd0/docs/item/bow-use.md)

The single-player client can place Stone Buttons, power redstone dust with
either mouse button, and save and reload the released circuit. Charged
Creepers draw their scrolling shell. Small Slimes can bump into the Player.
Larger Slimes can hurt the Player when they have a clear view and are in reach.
[Buttons](https://github.com/frankischilling/minecraft-c/blob/31d314ab6112ab5909892997462675a93a9c3881/docs/world/buttons.md)
[charged Creepers](https://github.com/frankischilling/minecraft-c/blob/31d314ab6112ab5909892997462675a93a9c3881/docs/client/powered-creeper.md)
and [Slime contact](https://github.com/frankischilling/minecraft-c/blob/2a7f64012d03525cbfda1608f325b734f4762625/docs/entity/player-action.md#slime-contact)

[Dispensers](Dispensers) support placement, orientation and nine-slot
inventory access. Powered firing and removal drops remain open.
[Signs](Loaded-Signs) support placement, editing and preview.
[Chests](Chest-access), [Furnaces](Furnaces) and [Pistons](Pistons) have
separate gameplay and persistence tests.

The [parity matrix](https://github.com/frankischilling/minecraft-c/blob/99fb221e68b32fd2923a6acf77d2a9571fc63dd0/docs/parity.md)
records each original comparison and the limits of the scenarios tested.
[Build and tests](Build-and-tests) retains earlier validation results.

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
