# minecraft-c

A C17 implementation of Minecraft Beta 1.7.3 for x86-64 Windows and Linux.
Development focuses on the single-player client. Full parity and unrestricted
play remain incomplete; multiplayer and the dedicated server follow client work.
Account authentication is excluded. The approved [native object identity
startup](Native-object-identity) also permits concrete hashes and traversal order
to differ from a JVM launch while preserving lazy hashing and collection rules.

[Signs](Loaded-Signs) now support ordinary Item placement, the four-line editor,
live preview, Done, menu saving and world reselection. Two finite Windows
monitor-2 runs each place and edit two Signs through real SDK input, then reload
all eight text rows and close both windows. The
[placement and editor contract](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e/docs/client/sign-editor.md)
describes the input rules, retained calls and remaining limits.

At [`cf8cb269`](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e), the complete Windows Release build and all **1,387 tests**
pass in 654 seconds, retaining the preceding 1,380 names and adding exactly
seven tests without skips or unrun tests. GCC and Clang client builds and seven
selected sanitizer tests also pass. The exact-head hosted matrix passes
Windows 1,363 tests, GCC and Clang 1,422 each, and formatting of 2,546 files.
Local Linux sweeps retain their separate configuration and timeout limits.
[Build and tests](Build-and-tests#sign-placement-editor-and-save) records the
separate captures and the status of
[hosted run 44052551098](https://github.com/frankischilling/minecraft-c/actions/runs/44052551098).

The earlier eight-profile loaded-Sign sweep remains a separate **7,895-check**
result. Original caller observations cover finite fields, method sites and GL
state; they establish no complete payload or pixel equality. Full parity,
unrestricted play, sustained save drift and gameplay FPS remain unqualified.

At the preceding `b30453b5` checkpoint, monitor-2 [Piston](Pistons), [Furnace](Furnaces) and
[dense-Chest](Chest-access) regressions pass **961 / 9,710 / 971 checks**.
That copy cursor reduces measured Integer dispersed/sparse costs by
**5.95% / 8.47%** versus the preceding implementation. Fontconfig defaults use
the owned config, resolving the reproduced local leak. The complete Windows
Release build and **1,380 tests** pass with four workers in 571.01 seconds.
All four jobs of [hosted run 44025423327](https://github.com/frankischilling/minecraft-c/actions/runs/44025423327) pass for `b30453b5`:
Windows **1,356**, GCC/Clang **1,415 each**, and formatting **2,528 files**.
[Build and tests](Build-and-tests#integer-copy-cursor-and-fontconfig-ownership)
records exact scopes and limits; no gameplay FPS gain is claimed.

Earlier identity validation remains historical: the Windows suite at
`2543f72e` passes **1,372 tests**, and all four hosted jobs for `4a550e57` pass
Windows **1,348**, GCC and Clang **1,407 tests each**, plus formatting.
Those checkout trees and tested revisions are recorded in
[Build and tests](Build-and-tests#native-object-identity). They do not validate
the later Sign increment. Unrestricted play, sustained save drift and measured
gameplay FPS remain unfinished or unqualified.

[MobSpawner gameplay](Spawner-ticks) now runs the real expired-delay factory,
population cap, Pig eligibility, publication, smoke/flame and Living explode
methods across four attempts. Published Pigs remain separate from the cached
[preview](Spawner-rendering), survive ordinary save/reselection and remain
published after a later callback fails. Checked App cleanup ends the retained
child without restoring sampled World fields.

At `c1edfca2`, the full Windows Release build and all 1,352 tests pass in 448.92 seconds.
GCC/Clang sanitizer selections and four monitor-2 gameplay processes also pass.
Hosted results for `c1edfca2` are recorded in
[Build and tests](Build-and-tests#expired-mobspawner-ticks). Unsupported named
constructors, original whole-frame equality, sustained play and FPS qualification
remain open.

[Native focus capture](Native-focus-trace) now distinguishes transient native
handoff from the earlier unresolved SDL-owner mismatch. Fifty-five monitor-2
save/title cycles pass. [Fire reader validation](Fire-reader-cost) keeps the
existing cases while cutting measured tool time in four Windows pairs.
Neither result establishes gameplay FPS or complete input parity.

[Furnaces](Furnaces) connect placement, inventory, real smelting, output
callbacks and source save/reselection. [Retained lazy lookup](Furnace-lazy-lookup)
also completes client orientation with checked Arrow/Ray ownership. All 1,341
local Windows tests and the final monitor-2 Furnace/Chest-placement/Workbench
cycles pass. Two original VMs read a historical native save. Full save round
trips, sustained play and FPS remain unqualified.

[Chest gameplay](Chest-access) now covers actual placement, single/double
storage, transfers, save/reselection and shutdown with the screen open. Six
authored Windows monitor-2 scenarios pass; unrestricted play and FPS remain
unfinished.

[Player wake during damage](Combat-and-projectiles#recursive-bed-notification-during-wake)
now reaches the original Bed update through the same wake body as direct Player
damage. A nearby orphan head or foot removes itself through the recursive
neighbor call. The foot publishes one Bed Item before wake finishes. The
[Ladder neighbor](Combat-and-projectiles#ladder-drop-during-wake) also publishes
its Item before the notifying air setter removes the Ladder. Interrupted
observers preserve each completed prefix and inserted Item. Prepared real
Arrow hits cover wake and staged failure cleanup. The
[ordinary Torch neighbor](Combat-and-projectiles#torch-removal-and-scene-inputs)
shares that execution through both support-loss removal paths. The
[Flower neighbor](Combat-and-projectiles#flower-survival-during-wake) keeps
supported Flowers and orders unsupported removal after Item publication.

[Sapling and Tall Grass neighbors](Combat-and-projectiles#sapling-and-tall-grass-during-wake)
now share that retained survival path with their actual virtual drops. Tall
Grass can remove itself without publishing an Item or requiring Math. Finite
original comparisons and actual Arrow-hit controls retain separate scopes.

[Slime removal](Combat-and-projectiles#slime-removal-and-splitting) runs through
ordinary Mob ticks. Two Windows scenes use the usual controls to pause and
save after four children replace the parent. Independent readback finds the
four living Slimes.

Graphical wake from damage, other neighbor hooks, full Mob
environment and particles, original audiovisual equality, and measured FPS
remain open.

## Start here

- [Startup and controls](Startup)
- [Chest access](Chest-access)
- [Loaded Signs](Loaded-Signs)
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

[Dead Bush, Crops and Mushroom neighbors](Combat-and-projectiles#dead-bush-crops-and-mushrooms-during-wake)
now share retained wake execution. Prepared original comparisons and native
Arrow-hit controls keep their separate qualification scopes.

[Cactus and Reeds neighbors](Combat-and-projectiles#cactus-and-reeds-during-wake)
also retain recursive drops, reached Sand/Water scheduling and interrupted
range callbacks. Twenty-one prepared original profiles have Windows comparison;
broader platform, graphical and natural-play qualification remains separate.

[Lava mixing and fizz](Combat-and-projectiles#lava-mixing-during-wake) now share
retained Player wake execution. Twenty-nine prepared original profiles cover
replacement, light/height effects, two fizz passes and interrupted callbacks;
natural encounters and whole-game parity remain separate.

## Ordinary Fire simulation

[Fire source bodies](World-simulation#ordinary-fire-source-bodies) now run through
ordinary client scheduled and Player-centered random ticks. Seventy-one prepared
unchanged-original profiles cover Fire, reached Portal/Stairs calls and immediate
TNT priming. Full single-player play, original presentation and measured FPS
remain unfinished.

## Redstone Ore activation and decay

[Ore activation and decay](World-simulation#redstone-ore-activation-and-decay)
now connects ordinary client mining, walking, held Item continuation and
scheduled/random World ticks. Sixty-seven prepared original profiles qualify
the component scope. Full single-player parity, sustained play and measured
FPS remain unfinished.

## Flint and Steel use

[Flint and Steel](World-simulation#flint-and-steel-use) now connects ordinary
right use to Fire addition and Portal creation. One hundred four prepared
original profiles qualify the component scope. A separate finite native frame
baseline records current timing without claiming an optimization or original
whole-scene equality. Full single-player parity and sustained play remain open.

## Provider cache reads during callbacks

[Resident provider reads](World-simulation#provider-cache-reads-during-callbacks)
now use live-checked positive hints and retain the actual cache owner across
Source provider changes. Fixed-work measurements show lower elapsed time for
larger resident maps; eight-Chunk results are mixed. Four finite native frame
intervals retain different work counts and establish no isolated attribution
or original-game FPS result. Full single-player parity remains unfinished.


[Quiet setter acquisition](Quiet-setter-acquisition) records the ordinary setter optimization, complete finite measurement history, functional controls and reproduction guide.

[World setter success diagnostics](World-setter-diagnostics) avoids redundant successful diagnostic copies. The complete finite quiet-setter measurement and portable 51-case regression have separate performance and semantic scopes.
