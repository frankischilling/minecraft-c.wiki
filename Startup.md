# Client startup

Build and import resources using [Build and tests](Build-and-tests). The ordinary
`minecraft-client` executable creates a native Frame and embedded Canvas, starts
its graphics and audio services, and runs the source menu and input loop.
No original archive, launcher, JVM or account service is required after import.

Pass the imported folder containing `jar/`, `resources/` and `sdk/` to
`minecraft-client --assets`. Include the LWJGL JAR when importing so the
tool can supply the two window icons. Startup reports a missing icon path.
The renderer reports the `jar/` path when it loads a placeholder texture.
[Import command](https://github.com/frankischilling/minecraft-c/blob/5176bf1e3155c5c0014ea6c2cd4963b61a932579/docs/building.md#L379-L387) · [Startup details](https://github.com/frankischilling/minecraft-c/blob/5176bf1e3155c5c0014ea6c2cd4963b61a932579/docs/client/startup.md)

Existing Worlds can be selected from the menu. The loaded client connects
physical input, Player and World ticks, targeting, terrain, Mob drawing, HUD,
particles and the first-person hand. The interaction fixtures below use authored
saves and cover individual paths through the loaded client.

## Qualified interaction paths

- [Food and soup](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/food-use.md): 28 original Stack/controller rows match both native hosts. A separate saved Windows scene passes 1,806 checks for actual clicks, health 5/9/19, Bowl replacement, HUD/held drawing and ordinary save/reselection. Linux loaded rendering has a separate unresolved pre-input gate; original pixels/audio and unrestricted survival remain unqualified.
- [Tilling and planting](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/farming-use.md): actual Hoe/Seeds clicks, hotbar selection, used statistics, Farmland/Crops mesh replacement and ordinary save/reselection pass 2,343 checks. Independent Region/Player decoding preserves Farmland, Crops, Hoe wear and Seed count. Growth, harvesting, original pixels/audio and unrestricted farming retain separate scopes.
- [Crops rendering](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/crops-world.md): 44 original calls match native replay. Four metadata stages compile through real sections. A saved Farmland/Crops scene passes 2,624 checks, including the loaded Player camera, actual picking/outline, all 48 original position/UV records, mesh reuse, light-driven recompile and cleanup. Full farming and original pixels remain unfinished.
- [Ladder rendering](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/ladder-world.md): 35 original calls match native replay, and four orientations compile through real sections. A saved mounted Ladder scene returns World/HUD frames, picking/outline, mesh reuse and light-driven recompile; original whole-frame pixels remain unqualified.
- [Water and Lava rendering](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/fluid-world.md): 104 original CPU calls match native replay. Saved Water/Lava scenes return World/HUD frames, select Sand through liquid, reuse compiled meshes and recompile after a light notification. Position/UV words match the original scene profiles; evolving colors retain separate observations.
- [Create World](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/create-world.md): actual name/seed fields, normal seed 777 generation and initial save, World/HUD frames, ordinary save/title and reselection with independent decoding of 390 Chunks and captured Player/WorldInfo values.
- [Mining and pickup](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/mining.md): fresh left click, held empty-hand Dirt break, cracks, destruction particles, dropped-Item drawing, save/reselection, keyboard pickup and held Dirt.
- [Dirt placement](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/placement.md): right-button use of collected Dirt, collision admission, terrain update, sound, consumption, statistic and swing, followed by another save/reselection.
- [Player drops](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-drop.md): the configured drop key removes one selected Item, publishes a genuine dropped Item and increments the drop statistic. Empty-hand input creates no Item.
- [Player attacks](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-attack.md): Entity-target left click, empty-hand animal damage, score/kill callbacks and owned-Wolf alert retain earlier 747-check/five-original-row Windows/Linux component snapshots. The frozen Windows unarmed SDK profile passes 2,106 checks in 13.22 seconds, completing the click, twenty death particles, age-21 removal, independently audited autosave and cleanup. Earlier missing-GY, immutable-disk, focus/Pause and unconsumed-click failures remain historical. Instrumented Slime/Cow/Wolf failures record foreign Remote Desktop foreground activation; older owners remain unknown. The new 611/606 Windows/Linux public-suite passes do not establish global focus stability or a Linux saved-World SDK pass. Hosted checks apply to their exact tested commit.
- [Animal damage](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/animal-damage.md): component and original CPU checks cover actual Wolf bites, health, hurt resistance, knockback, sound and failure prefixes.
- [Held Item components](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/combat.md): all 38 actual Item Classes, source durability/Inventory clearing and direct original Sword/Bow extrusion have finite original comparisons, with a 202-ID inventory and independent Cow-death audits. The damaged-Item bar matches nine profiles/576 active words, distinguishing original 24 draws from native zero-draw CPU prefixes. The frozen Windows SDK Dirt profile passes 1,446 checks in 14.20 seconds; Iron Sword break passes 3,631 in 16.74 seconds. Each has three before/after hand frames, the actual click, death/removal and exact live-40-slot/NBT autosave checks. Latest runs publish Wool without pickup; a separate earlier 13.38-second Sword pass proves pickup/slot-0 clone. Sixteen public Inventory corruption controls run in CI. These finite scenarios do not establish original whole-frame, unrestricted-play or FPS equality.
- [Animal death and drops](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/animal-death.md): finite native and original CPU checks cover attacker callbacks, Sheep/Pig/Cow/Chicken drops, real Item publication and failure cleanup. Complete graphical encounters remain unqualified.
- [Saving](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/world-saving.md): normal leave and separately qualified session-lock failure, with independent disk checks and native cleanup.
- [Selection](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/block-selection.md): Dirt and Snow outlines; a retained Windows Tiny scenario completes ten saved-World loads and saves, then preserves an eleventh conversion failure before storage acquisition.

Each linked contract records its exact verification scope and retained failures.
Component tests, static original-bytecode identities, executed original
comparisons and native graphical scenarios provide separate evidence.

## World reload and Far travel

From the third load onward, the client can reclaim a superseded World after
renderer handover. A retained Player or another external owner defers the
reclaim. Two Windows ten-load runs with test assets each finish with eight
reclaimed and two live World graphs. The held-Player run also confirms that a
later load retries the deferred graph. [World ownership and reload tests](https://github.com/frankischilling/minecraft-c/blob/80bb43c1c7b0a3a879d5d4b344f49ea9149ce2a0/docs/client/terminal-retirement.md#superseded-world-storage-during-play)

A Windows Far-distance run on an authored floor completed 75 seconds and
1,500 World ticks. It traveled 323.53 blocks, reached 1,204 resident Chunks
and saved through the normal menu. A new process loaded a copy of that save
and advanced another 200 ticks. [Far travel and save evidence](https://github.com/frankischilling/minecraft-c/blob/bb76aeb72e01761e8e8af6b2006e35f508bee9a0/docs/client/renderer-frames.md#resident-chunk-capacity-during-far-travel)

## Closing the client

Closing the window normally saves the active local World and Player. Open
containers complete their usual close first so the cursor and crafting
items are included as World Items. A Windows test checked an unsaved block
change, both dropped stacks, and the Player's tool in the finished save.
[Exit save and test scope](https://github.com/frankischilling/minecraft-c/blob/9039ac02d158d4beb10e87dfaa63dbf003a258e4/docs/client/menu-runtime.md#saving-on-window-close)

## Remaining work

The client remains pre-playable. General tools, combat, Inventory UI, remaining
Item/Block overrides, broader vehicle behavior, focus/native-close behavior,
unrestricted reselection and extended play still need work or qualification.
Extended Linux play, Far-distance results across ordinary terrain, and complete
original pixel, audio and save-interoperability comparisons remain unqualified.

[Current status](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md)
and the [parity matrix](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/parity.md)
track the implementation and its evidence. Historical checkpoints remain in
[History](History).
