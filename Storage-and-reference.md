# Storage and original references

## Saved Chunk loads and Region failures

Block ID normalization now checks 16 bytes at a time when the validated
registry IDs form one range. Across three 289-Chunk saved worlds, paired
load time fell 6.0–8.0% on Windows and 4.3–6.4% on WSL. All five Chunk
planes matched. Streaming NBT parsing remains the largest step in the
profile. [Load measurements](https://github.com/frankischilling/minecraft-c/blob/2e907bd18c4b96fe8bfbbc340c2c8f9dc45aaae7/docs/world/storage.md#block-id-normalization)

The pinned zlib decoder now fills long runs of one byte and copies
disjoint matches in bulk. With Block ID normalization in both builds,
layered and mixed-ID saved worlds loaded 23–26% faster. Empty worlds
loaded 41–43% faster. All Chunk planes and the independent decode
checks matched. [Decode and load measurements](https://github.com/frankischilling/minecraft-c/blob/b1f8c8a29c627f4f7e3b70e81a4e6bbcae9bf1ee/docs/storage/compression.md#copies-in-the-inflate-fast-path)

In the Xvfb client, the first frame after reload fell from 69.02 to
56.33 ms. All eight native pairs reloaded faster. The settled scene
held roughly 86 FPS with Mesa software rendering, within the repeat
spread. [Client frame measurements](https://github.com/frankischilling/minecraft-c/blob/fa2434056e65deeed33ceac9614faa1dac8585f7/docs/performance/saved-world-frames.md)

A Region commit failure now also stops writes and source closes on
outputs that are already open. The regression test checks the retained
error, open output state, RAF counters and Region bytes through native
retirement. [Region failure handling](https://github.com/frankischilling/minecraft-c/blob/2e907bd18c4b96fe8bfbbc340c2c8f9dc45aaae7/docs/world/region-output.md#failure-ownership)

## Modified UTF-8 in NBT

Buffered NBT reads and writes reuse the string sizes established during
validation. A Windows benchmark with 64 short strings went from 16.46 to
13.17 µs per read and from 8.78 to 5.21 µs per write. The authored Chunk
showed a smaller change. Windows Save and Quit and ten reload cycles passed.
[Measurements and scope](https://github.com/frankischilling/minecraft-c/blob/737d1a2ab4efbc05fd22c6f8ee249905b5fa78bd/docs/reference/mutf8.md#buffered-string-reads-and-writes)

## Region commit writes

Region commits write each four-byte length, offset and timestamp in one
request. Twelve matched Windows pairs reduced median commit time from 116.12
to 100.89 ms for 1,024 slots and from 180.06 to 138.97 ms for 3,000 rewrites.
Payloads and offsets matched. The save controls also check the timestamp
sector, transferred bytes and native write counts.
[Measurements and test scope](https://github.com/frankischilling/minecraft-c/blob/a39eaab23256e2c10a025ab3adb796dc0b0ba9e1/docs/world/region-output.md#batched-integer-writes)

## Chunk fixture validation

The validator reuses compiled helper code by filename and exact bytes, and
uses the verified stream fingerprint when checking artifact inventories.
Four Windows pairs reduced the complete wrapper's median from 19.44 to 16.98
seconds. Each run completed all 268 native replay checks.
[Measurements and checks](https://github.com/frankischilling/minecraft-c/blob/2be0f7aa1095072e9ff23e4dfe366a8c20f2a1de/docs/reference/storage.md#public-chunk-fixture-validation).

## Region header I/O

Region opens now read the location and timestamp tables in two 4 KiB reads.
Creating an empty region writes two sectors. A Windows fixture that opens,
reads, and creates regions went from 63.06 to 5.96 ms at the median across
sixteen pairs. The resulting files matched byte for byte.
[Benchmark and scope](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/performance/client-frame-baseline.md#region-header-reads-and-writes)

## Overlap checks on cached region reads

The region reader scans occupied ranges in sector order and returns the
original slot order. Its fixed-size workspace handles disordered headers,
including out-of-file overlaps. Record bytes and diagnostics matched
across 1,600 authored images.

In eight paired Windows Release runs, the cached region probe went from
1,315 to 34.4 µs per read with 1,024 shuffled records. The 128-record
case went from 81.3 to 22.7 µs.
[Region read measurements](https://github.com/frankischilling/minecraft-c/blob/ac67e208a0f1d50f905a77bdf780fa870ae19a1d/docs/storage/region.md#overlap-checking-on-cached-reads)

Writer import checks ordered allocations in one pass and reuses the
same sector sort for disordered headers. Importing and freeing the
1,024-extent shuffled image took 714 µs, down from 1,383 µs.
[Writer import measurements](https://github.com/frankischilling/minecraft-c/blob/ac67e208a0f1d50f905a77bdf780fa870ae19a1d/docs/storage/region-writer.md#allocation-checks-on-import)

## Windows save paths and focus

The [native storage path record](https://github.com/frankischilling/minecraft-c/blob/9330528df4cde612bfdf6f7e11de3734bd1d071b/docs/world/native-storage-paths.md)
covers long Unicode names through Source File and C region storage, replacement
and fresh-cache readback. Authored Windows save/title and ten reload epochs pass
with a 300-unit game directory on monitor 2, alongside short-path controls.
These cases do not qualify unrestricted long-path play or original save round trips.

The [Frame focus listener](https://github.com/frankischilling/minecraft-c/blob/9330528df4cde612bfdf6f7e11de3734bd1d071b/docs/client/frame-canvas.md#retained-windows-focus-events)
preserves focus already acquired by a peer when an older Frame gain is
dispatched. Its regression control passes 200 genuine Frame/peer/Canvas cycles
on monitor 2. A separate native Canvas/SDL keyboard-owner mismatch remains open.

## Earlier reference records

The [Torch World packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/torch_world/README.md)
retains 66 actual calls through genuine saved-World, Chunk, EW/CV and NW owners.
Twelve complete target streams agree across the private/public cohorts; two
observer-deadline failures retain exact partial prefixes. The fresh public
two-ordinary/one-JDI cohort records 286 EW queries, 235 static captures and 13
live Code fingerprints. Selected data includes every active word and reached
failure word. Each VM also checks 138,397,392 non-emitted words against its own
prior memory. Native replay passes 132 rows and 14,640 appended words, with its
own backing and cleanup receipts separate from original provenance.

The [Smoke/Flame packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/entity/torch_particles/README.md)
records 37 constructor roots per VM with genuine independent entropy and 30
deterministic components agreeing across three VMs. JDI observes 242 shared
Math doubles, 250 private floats and 24 live Code pins. The default Smoke
delegation and Flame's local-only jitter remain explicit. Original ticks set
no-clip=true, so the cohort establishes arithmetic rather than collisions.
Native constructor/tick comparisons pass; native draw matches 18 rows and
25,165,440 own-inactive words with exact nested failure prefixes. The bounded
loaded scene separately proves both recorded callback-created identities in
an explicitly entered World draw, with full DN visitation and Timer/loop state
unchanged. Ordinary source execution then returns five World/HUD frames and
cleanup. Source pixels, entropy-distribution and general FPS remain outside
these packets.

The final public suites pass 660 Windows and 653 Linux sanitizer cases, retaining
4,548 source hashes and 532 products per host; all 1,445 runtime files match.
The refreshed Workbench packet derives8,137 checks from its actual four
captures, retains 1,955 selected inputs and 413 resources, and passes 57 corruption
controls plus the public/private/history/cohort audits. Harvest captures each
retain1,956 selected inputs and 413 resources, with unchanged stopped/closed
save bytes. These native receipts remain separate from original provenance.

The [Cactus World packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/cactus_world)
uses genuine saved Worlds, four Chunks, EW/CV constructors and the original NW
backing. Two ordinary VMs and a read-only JDI target agree on 25 complete calls.
Selected source records preserve 669 query entries, 444 ordered offset stores
and five exceptions. Native replay compares outer fields and words; native
per-query tracing and original whole-frame pixels retain separate scopes.

The [inventory geometry packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/inventory_geometry)
retains paired ordinary/read-only JDI observations of 216 actual batches in
both immediate and GL_COMPILE modes. CPU data agrees exactly; deferred device
state remains separate. Additive Tessellator translation has 106 original
calls and 318 ordered store observations. Piston texture observations retain
34,612 rows, including six individual NaN-bound scenes and real lazy Direction
initialization. Original game classes/assets remain external private inputs.

The [Block inventory packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/block_inventory/README.md)
records 96 registered original receivers and their declaring methods across
the complete class hierarchy. Native replay matches 13,098 behavior rows.
The TallGrass [tint](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/tall_grass_tint/README.md)
and [harvest](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/block/tall_grass_harvest/README.md)
packets retain two agreeing guarded original runs, with 28 and 192 selected
native rows. Supplemental direct calls remain separate from controller coverage.

The [concrete harvest packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/block/harvest/README.md)
records 92 unchanged-original calls in two matching guarded VMs: 63 complete
controller removals and 29 supplemental direct calls. Native replay matches
the 63 controller cases. The [Leaf inventory packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/leaf_inventory/README.md)
adds 17 original metadata-color/shape rows, with class/Code fingerprints and
two matching captures. These packets contain no game source, assets or binaries.

The [provider presence record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/chunk_presence_windows.json)
retains all 1,260 CPU samples, shared-object fingerprints and all six native
frame attempts. Invalid foreground/source-continuity intervals remain explicit;
there is no frame-cohort aggregate. Private source paths, process/window IDs
and resources are excluded from that projection.

The [held Item mining packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/item/mining/README.md)
records unchanged-original speed, harvesting, destruction and controller calls,
with method fingerprints and captured result hashes. Original archives and
private process artifacts remain local. The [query CPU benchmark record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/world_queries_windows.json)
contains authored-corpus fingerprints and raw timing samples, with no original
assets or private paths. It measures finite queries, not whole-game parity.
The [matched frame record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/benchmarks/client_frames_windows.json)
separately retains raw timing rows, validity and common scene settings. Failed
intervals remain recorded and do not enter an aggregate speedup claim.

The [open-Workbench native receipt](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/workbench_open_shutdown/native-validation.json)
separately binds four Windows SDK processes to the runtime. Actual Frame stop
leaves the Workbench's cursor, grid, result, Source aliases, statistics and
Random state unchanged through native ownership transfer and declared hold
retries. The selected save tree stays unchanged through final cleanup. This
packet contains native observations; it does not claim executed-original
shutdown, GC timing, original pixels or FPS equality.

The [automatic-close packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/inventory/workbench_auto_close/README.md)
retains seven calls per ordinary/read-only debugger process: four actual GS
ticks, two distance predicates and one separate direct close. Fifty-five
publication tests pass. Two native structural rows match selected original
owner, cursor, grid, Stack-alias and publication-order fields; native enclosing
World/Item ticks and independent coordinates keep their own scope.

The [native qualification](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/workbench-auto-close.md)
records removal/distance saves with exact Inventory, all Items, terrain and
unrelated regions, plus failure/fresh-default controls and checked shutdown.
All 1,426 runtime files match the five passing Windows process receipts.
Live pickup-particle ownership has separate real DN/GAME World regressions.

The [Workbench evidence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/workbench.md) separates original component observations from native
gameplay. The Container packet retains 116 calls per ordinary/read-only
debugger process; the native probe passes 39,702 checks. Its 30 corruption
controls and the drawing packet's 46 controls preserve their separate scopes.
Selected shared drawing prefixes do not establish complete native Workbench
draw equality.

The final Windows SDK capture, `workbench-ofs_rbpe`, passes 1,853 checks in
22.96 seconds. It returns three Workbench frames over seven World ticks and
three equipped-Pickaxe frames, then performs ordinary Save and Quit.
Independent NBT decoding checks all 40 Inventory cells and all three saved
Items at the paused save entry. The 403 saved Chunks include the placed Table;
the original Dirt target and unrelated region bytes are checked separately.
Cleanup completes with source inputs and imported assets unchanged.

Cold original preview calls print the null-Engine exception and then escape
the null-Camera suffix exception. Native print continuation is still missing.
Real Pressure Plate bounds and Log/Slab icon delegation have bounded evidence;
[Creeper null-attacker damage](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/creeper-damage.md) has 182 native checks and 23 static-packet controls,
with no executed-original damage capture. Open-Workbench native shutdown has
its own four-profile qualification; complete Source shutdown, GC timing,
unrestricted crafting, original pixels, Linux SDK
gameplay and FPS remain unqualified. The following records retain their earlier
checkpoint scopes.

[Player Inventory evidence](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/inventory.md) now includes 73 original controller projections with independent
source entropy audits, two returned original Inventory draws per ordinary/JDI
process and a strict comparison of 108 active quad words. Native zero-draw prefixes
keep their own inactive-backing audits. Two Windows SDK profiles separately
verify live cursor-close publication, exact saved Player/Item NBT and unchanged
unrelated region bytes. These do not establish whole-frame or unrestricted
Inventory parity.

The client now draws eight default Mob kinds: Sheep, Pig, Cow, Chicken,
Spider, Slime, Squid and Creeper. [Mob drawing](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/mob-drawing.md) uses the actual TH/GV, concrete
renderer/model, PS and NW owners. Four independent loaded Windows sessions
for Spider/Slime/Squid/Creeper each return four World/HUD frames: delay,
unticked undrawn traversal, first draw and reuse, then checked cleanup.
The new families draw 22/5/9/6 parts and 18/2/18/8 shadow quads across their
two drawn frames. Existing-player statistics are declared inputs; these
controls do not qualify fresh-player tutorials or serialized Mob loading.

The creature comparison passes 3,722 native checks and 366,155 selected
original checks per host: 341 queries, 42 lists, 252 faces and twelve rejected
corruptions. Linux ordinary/read-only JDI and the audited matching-device
NVIDIA ordinary supplement keep separate scopes. Native global invocation
order, dynamic Block classes, original/native pixels and whole-frame equality
remain unpaired. Prepared matrices alone allow four float ULP or opposite-zero
numeric equality, with raw differences retained.

[PB particles](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/particles.md) now follow the actual Slime landing through N, eight distinct PBs,
DN tick, real World movement and layer 2 sprite drawing. Both hosts pass 1,863
native checks across five fresh processes and 67,444 selected original checks
over seventeen operations, including four actual null failures, 180 identity
pairs, 45 stream-progress relations and complete 48/48/384-word batches.
Four manifest and eight targeted comparator corruptions are rejected.
Eleven direct native constructor receipts have 77 separate scalar checks;
twenty original constructor intervals retain their own proofs. Constructor
entropy and raw landing x/z remain independent. Post-array current color,
concrete JDK buffer/List layout, boxed-Byte and flattened String identity,
full texture-state graphs and original/native pixels retain explicit limits.

[Mob ticks](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/mob-active-tick.md) include the actual Creeper attack/unseen bodies. Each host passes 615
native checks and 864 selected original comparisons: nine returns, the actual
null-World failure and two explosion-entry prefixes. The real FD/QX explosion
remains unfinished; later death/attacking stores receive no completion credit.
The sound fixture's empty WorldAccess List gives no audio-device coverage.

The new frozen creature package records 13 actual draws, six uploads, 42 lists,
252 faces and 265 complete batches with 209 live Code bodies. The Windows
ordinary supplement independently audits 36 inputs/four helpers/64 artifacts.
The PB package records 17 operations and 20 constructor intervals with 117 live
Code bodies. Its 28-input/four-helper capture is bound to a separate post-capture
audit of 234 current outputs, without claiming capture-start output hashes.
Creeper records 12 cases/16 live Code bodies; its 24 original output artifacts
are separately revalidated from raw transports. Cold PB Registry initialization
failure remains separate original-only evidence, not native cold success.
The earlier Sheep, animal, Path and Mob packages remain immutable.

At `c88e648`, all 98 selected targets build on Windows MSVC Debug and Linux
Clang18 ASan/UBSan. All 129 Windows and 122 Linux tests pass without
failures, skips or sanitizer findings. CTest takes 457.67/460.55 seconds;
complete test phases including following input audits take 458.08/501.85 seconds.
The same 2,610 compiled/helper/build/reference inputs remain unchanged
through both builds and tests and match the committed Git blobs.
All 26 fresh original-comparison wrappers pass, thirteen per host. A separate
current audit verifies 4,614 resolved paths, merging Windows separators
and `/mnt/c` aliases of the same file. Formatting checks 1,757 C files.
Six current binding tables pass with historical metadata preserved. Hosted
results keep their exact published-commit scope in
[hosted validation](https://github.com/frankischilling/minecraft-c/actions).

The full local selection above was recorded at `c88e648`. A subsequent
test-only GCC repair makes the existing cosine-count assertion's `&&` grouping
explicit within `||`, preserving C precedence and every expected count. GCC13
with the actual target flags rejects the original and accepts the correction.
Rebuilt Windows and Clang18 creature comparisons each retain 3,722 native checks,
366,155 selected original checks and twelve rejected comparator corruptions.
Production and build configuration are unchanged; hosted results keep their
separate commit scope in [hosted validation](https://github.com/frankischilling/minecraft-c/actions).

The [random display observer](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/world/random_display/README.md)
executes twelve World profiles and 99 direct Block profiles through all
eleven display declarations. Ordinary and read-only debugger records match
byte for byte; 24 live methods, 172 class identities and 171 initialized
classes are checked. Both native hosts match all 111 state rows and 2,162
sound/particle events exactly. Default local Random entropy is observed
separately; seeded direct Block inputs and native-only controls retain their
own scopes. Concrete renderer Particle construction remains unfinished.

The [World random-tick observer](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/world/random_tick/README.md) executes 14 complete World calls and 18 concrete Block ticks from the unchanged JAR. Ordinary and read-only debugger runs preserve 205 class pins, 204 initialized classes, 19 live method bodies, 801 detailed samples and 77 Random returns. Both native hosts match the declared frame, array, scratch, callback and drop-position observations exactly. Cached terrain, controlled callback failures and independent constructor entropy remain explicit limits.

The [particle observer](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/particle_draw/README.md)
uses genuine unchanged-original objects and read-only state inspection. Three
fresh JVM profiles produce 124 logical rows, 30 complete exception stacks and
40 selected outcome projections with 505 actual inputs unchanged. Raw private
fields, constructor entropy and process output stay outside the repository.
The public finite projection has zero native comparison credit and does not
qualify nonempty drawing or a complete frame.

The [original N constructor prerequisite](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/render-global-entities.md#app-prerequisite-and-current-world-frame-boundary)
requires the actual App startup and CX publication. A genuine null-App N fails
at constructor190 before returning; a constructor-only App with null S instead
fails at193. The retained negative capture earns no N delay or composed parity
credit. Current N composition controls are native-only.

[LocalPlayer NBT and World metadata](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/player-nbt.md)
use the actual Player/Inventory owners. Full detailed World saving selects only
the first live Player occurrence; a completed saved Info.Player load clears that
tag before ordinary publication. Failures preserve earlier stores and the tag.
Each combined compiler product passes 490 NBT, 110 coordinate, nine diagnostic
and 169 publication checks. Thirty-three Windows original cases match 1,302
normal tag nodes; current Linux executables match the retained Windows captures.
Three LastPlayed fields have separate clock brackets. The separate wake93
prefix contains 37 records, including 33 tags; full wake, gameplay save/reload
and broader persistence acceptance remain unfinished.

The [GameSettings reference](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/game-settings.md)
records all 40 declared fields, 15 saved keys, ten distinct KeyBindings and
three original persistence profiles. It preserves charset differences,
caught failures and the lossy empty texture-pack reload. The shared
[output writer](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/core/java-writer.md)
implements counted encoding and PrintWriter policy with native stream/file
tests. The finite Windows writer comparison and declared settings-persistence
profiles have their own qualified scope. Options screens, broader file-failure
behavior and complete audio/rendering effects remain unfinished.

The [fresh World population comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/natural-population.md)
uses genuine original constructors and the production GAME implementation for
seed23 origin and ring profiles on both sides. Ring retains nine normal Chunks,
populates four and ends with 6,968 ordered light regions. Both profiles compare
complete retained arrays, cache/light ordering, numerical arrays and aliases,
and Random continuations. Public ring replay checks full original numerical
and cache golden records; public origin replay checks the older cache oracle.
Both public native replays use separately declared minimal resources. The older
MCC1 callback replay keeps its imported-effect scope.

The [populated Chunk save/readback profile](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/population-persistence.md)
adds two genuine cache saves and four direct loads in the same World. Complete
typed NBT joins the actual saved Chunk arrays; fresh readbacks use each
implementation's real block map. The second save and every read preserve all
raw disk bytes. The [full-save profile](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/population-full-save.md)
adds held-World metadata, empty named collections and exact metadata rotation.
The separate [named MapData profile](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/population-named-data.md)
compares a dirty default value through two full saves and a separate manager
load on both sides and all three local compilers. It retains the same World
and checks the fresh loaded value, shared name owner, colors, complete typed
NBT and every captured file. Nonempty Players, terrain updates, trackers and
packets, broader subtypes, source I/O failures, unrestricted ordering,
dedicated runtime, unloading and restart remain open.

Storage layers have separate contracts and ownership:

- [Raw NBT](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/storage/nbt.md) owns decoded documents, shared mutable byte-array handles and separate immutable source copies.
  Shared decoded arrays retain their document after its caller hold is released;
  mutation requires exclusive access.
- [Compression](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/storage/compression.md) consumes borrowed byte spans and
  returns owned buffers; limits and compressed-stream boundaries are explicit.
- [SavedData](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/saved-data.md) owns ID counters, the named cache and ordered values.
  GAME managers bind the client/server base type; MapData values and save records
  retain shared colors owners. Copied native path bindings have their own lifetime.
- [Read-only region records](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/storage/region.md) validate borrowed spans.
  World writes use the separate [storage](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/storage.md) and
  [saving](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/saving.md) contracts.
- [Minecart inventory and storage](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/entity/minecart-inventory.md) document
  semantic NBT and optional per-occurrence preservation; native preservation
  policy has its own finite tests.

Adler-32 now updates the second sum in bulk for verified zero groups.
Across eight fixed-work pairs, decoding the same Chunk records took
1.8% less time on Windows MSVC and 2.4% less on WSL GCC. Compressed output
matched byte for byte. The native Region rewrite and 289-Chunk load
comparisons stayed within repeat-run variation.
[Checksum measurements](https://github.com/frankischilling/minecraft-c/blob/acd755d7414dad2e61c07592744f496d7799c64f/docs/storage/compression.md#zero-runs-in-adler-32)

The [binary audit](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/binaries.md) identifies the supplied
client and server archives by hash. Original archives and imported resources
remain local; the [resource record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/resources.md) describes
observed inputs without claiming rendered or audible parity.

The [plant lifecycle comparison](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/plant-lifecycle.md) matches
59 prepared cases per side: full bounded block/metadata maps, both four-field
Random continuations and ordered actual Item drops. Public replay uses fixtures
derived from those original captures. Prepared World services execute unchanged
Block hooks and selected tree bodies; original World/Chunk, WorldAccess, neighbor
and light-propagation parity remain outside this result. Native
[plant contracts](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/plants.md) describe their own GAME services.

See [testing](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md), [development status](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md),
the [parity matrix](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/parity.md) and
[World simulation](https://github.com/frankischilling/minecraft-c/wiki/World-simulation) for current evidence and remaining work.

## Held Item reference packets

The [held attack packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/entity/held_item_attack/README.md)
contains 422 exact selected original rows and three independently audited
health-10 Cow deaths. It records all 38 runtime Item Classes and a 202-ID method
inventory, while preserving the earlier 32 Dirt/Wool observations and five
unarmed rows. Each process audits its actual Cow Random, sound, Leather quantity
and ordered publication. Raw quantities differ between processes and remain
recorded; only the declared fixed fields compare across independent entropy.

The [direct geometry packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/held_item_geometry/README.md)
uses genuine original App, Engine, Font, Player, Stack, RA and NW constructors
on a hidden Pbuffer. Ordinary/read-only-JDI execution supplies all 36 actual
Sword/Bow flush buffers and 19,008 raw words. The Font-used initial buffer is
retained; the observed inactive color/reserved slots are zero. Full-word
comparison has this finite prior-state scope and makes no original pixel or
whole-frame claim. The
[reference map](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/reference/item-registry.md#held-attack-and-renderer-references)
separates these completed prepared scenes from the older suspended initializer
projection. Current native/SDK results and exact-commit hosted scopes are in the
[combat contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/item/combat.md).

The [durability-overlay fixture](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/item_durability_overlay/finite.json)
and [provenance](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/client/item_durability_overlay/provenance.json)
add nine profiles and eight actually entered original Code pins. The original
completes 24 draws; native CPU prefixes complete zero and compare 576 active
XYZ/color words. Each process independently validates its actual inactive
backing, with all 1,152 raw words retained. Eight packet controls and a three-test
Windows selection pass in 0.76 seconds. The frozen Windows SDK Dirt and Sword
break scenarios separately pass their native graphical paths and post-death
autosaves. Independent decoding matches all 40 live Inventory slots at each
actual save entry and in the final disk image; sixteen public corruption tests
protect this comparison in CI. The native scenarios do not expand the original
packet's completed-draw or pixel scope.

<a id="storage-foundation-checkpoint"></a>
<a id="lifecycle-qualification"></a>
<a id="normal-generation-checkpoint"></a>
<a id="cache-and-region-checks"></a>

The [complete former storage/reference page](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/history/wiki-storage-reference.md)
preserves the historical [storage foundation](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/history/wiki-storage-reference.md#storage-foundation-checkpoint),
[lifecycle qualification](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/history/wiki-storage-reference.md#lifecycle-qualification),
[Overworld generation](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/history/wiki-storage-reference.md#normal-generation-checkpoint)
and [cache/region](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/history/wiki-storage-reference.md#cache-and-region-checks)
checkpoints, together with their technical details and evidence limits.

## Fire observations and ownership

The [Fire packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/world/fire/README.md) binds unchanged
client classes and Code identities to 71 literal prepared inputs and two fresh
complete VM streams. An independent Java-free model checks complete selected
planes, scheduled/light queues, Random checkpoints and ordered callbacks. The
original JAR, raw disassembly, helper products and private worlds remain local.

TNT publication and sound interruptions now preserve the actual failed
WorldAccess receipt through the enclosing scheduled World tick. Separate native
controls check identity, BUSY retirement, hold counts and final consumption;
these lifetime controls are distinct from original gameplay projection. The
[runtime contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/fire.md) states remaining owned execution,
TNT deferred behavior and presentation limits.

## Redstone Ore observations and ownership

The [Ore packet](https://github.com/frankischilling/minecraft-c/blob/0991f664c68d9b053ebc31eb00d29afdbf6d9e36/tests/reference/world/redstone_ore/README.md) binds 63
original class pins and 13 unchanged helper products to two identical complete
VM streams. Compared fields include complete loaded Chunk planes, ordered
callbacks, light/scheduled queues, both Random owners, selected Player and
controller fields, the held Stack and its selected use statistic. Original
classes, helper binaries, raw disassembly and private worlds stay local.

The original App uses its genuine headless constructor under the existing
native-link guard. Native pairing explicitly prepares the App method inputs;
it does not qualify construction, GUI or statistics persistence. Callback
receipt identity, BUSY retirement, hold counts and final consumption are
separate native ownership checks. The
[runtime contract](https://github.com/frankischilling/minecraft-c/blob/0991f664c68d9b053ebc31eb00d29afdbf6d9e36/docs/world/redstone-ore.md) states remaining server,
general mining destruction and null interface-element limits.

## Flint and Steel observations and ownership

The [Flint and Steel packet](https://github.com/frankischilling/minecraft-c/blob/ff81d0eaa9508e8f7e4c83253622794d86db9c0c/tests/reference/item/flint_and_steel/README.md)
binds 64 original classes and 13 unchanged authored helper products to two
identical complete VM streams. The independent model checks double centers,
float pitch, Random aliasing, durability overflow and strict break threshold,
late live fields and the first failed prefix. Compared state includes complete
loaded Chunk planes, callbacks, queues, full Stack fields, selected caller
state and sorted total/unsent statistic maps.

The original App uses its genuine headless constructor under the existing
native-link guard. Native App references are prepared method inputs. The
comparison does not qualify App/statistics construction or statistic files,
Java Map iteration, inactive Entity constructor entropy or Throwable text and
stacks. A null IZ receiver fails before entering any original IZ frame; only
that native facade boundary PC is unpaired. Direct YE null Stack reaches its
actual late durability invocation after prior effects.

Seven native controls retain exact callback producer identity and class,
check BUSY retirement with two holds, then consume the occurrence once after
the enclosing caller retires. The [test guide](https://github.com/frankischilling/minecraft-c/blob/ff81d0eaa9508e8f7e4c83253622794d86db9c0c/docs/testing.md#flint-and-steel-use)
keeps these native lifetime checks separate from original gameplay projection.
Original classes, archives, private worlds and raw research products stay local.

## Provider cache ownership and finite performance records

The [provider scope contract](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/docs/performance/provider-cache-scopes.md)
keeps the actual source-owned map authoritative during nested reads. Index
hints prove only a current matching live entry; stale or empty hints retain
linear lookup, and full validation precedes the outer canonical rebuild.
Construction-bound acquisition, lifecycle and saving descriptors retain
their actual cache owner across Source `World.v` replacement. Raw mutable
exports permanently retire the corresponding optional index. Source provider
dispatch and the earlier finite original-game packets retain their own scope.

Sixteen native modes qualify this ownership contract. One final test object
preserves thirteen positive old/new outputs exactly; the three preceding owner
modes fail at checked semantic guards, and all candidate modes pass. Live-map
and callback-corruption controls check the committed map and active-Chunk
prefix before cleanup, with no callback replay or index recreation after an
invalid payload causes outer validation to fail. This is not a fresh original
comparison of arbitrary malformed provider graphs.

The [fixed-work record](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/tests/benchmarks/provider_cache_scope_windows.json)
retains sixty fresh processes with one unchanged workload object, including
336 balanced timing samples. Complete planes, identities, Random state,
diagnostics, map/list/pending storage, scopes, authored files and checked
cleanup accompany the elapsed times. Larger resident maps improve in this
cohort; eight-Chunk results are mixed. A separate
[monitor-2 frame record](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/tests/benchmarks/provider_cache_scope_frames_windows.json)
retains four ABBA native intervals, source/product guards and different work
ledgers. Its 36.85-to-38.00 FPS median observation has no isolated attribution,
statistical-significance or original-game performance claim.

The [public reproduction runner](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/scripts/benchmarks/provider_cache_scope.py)
uses project-authored World inputs. The separate
[Ore reader optimization](https://github.com/frankischilling/minecraft-c/blob/986ca4f2719a597f7010c9e769656f0814890449/docs/performance/reference-readers.md#redstone-ore-fixture-construction)
retains all 67 byte-identical fixture transports and every one of the ten
normal/optimized test methods without changing the original packet, model or
watchdog. Original classes, archives, assets, private worlds and raw research
products remain outside the distributed evidence.
