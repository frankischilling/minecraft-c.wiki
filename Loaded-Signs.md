# Loaded Signs

Signs now support ordinary Item placement, the four-line editor, live preview,
Done, saving and world reselection. Loaded standing and wall Signs retain their
four UTF-16 lines and draw through the actual board/pole model, texture lookup
and BitmapFont. Bounds, inherited empty ticking and client support/removal hooks
keep their separate loaded-world contract.

The pinned [storage and renderer contract](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e/docs/world/signs.md) and
[placement and editor contract](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e/docs/client/sign-editor.md) describe the
implementation at `cf8cb269`.

## Placement and editing

The Sign Item rejects the bottom face and a nonsolid clicked Material. It offsets
the target with Java integer wrapping and uses the standing Sign Block's
inherited placement predicate. An upward face creates a standing Sign with
yaw-derived metadata; side faces create wall Signs. A normally returned false
World setter result is discarded before the Stack decrement and Tile lookup.
The concrete client LocalPlayer hook constructs YC and enters the normal App
display path. A late failure preserves completed placement and count changes.

Each accepted character appends one UTF-16 code unit to the selected line while
that line has fewer than 15 units. Admission uses the captured local `font.txt`
String. Up and Down wrap across four rows; Return advances a row. Numpad Enter
has no special row change, and Escape without a character leaves the editor
open. Backspace removes one code unit and can split a pair already present in a
line. Character admission follows the key branch, including direct combined
Backspace/character and Return/character inputs.

The SDK converts a valid supplementary UTF-8 character into two UTF-16 units and
tests each separately. The tested mapping rejects both units of the tested
pair. Isolated surrogate controls belong to direct calls, not malformed UTF-8
input. Editing and ticking do not dirty the TileEntity or repair its public
read/edit fields. Nullable individual rows retain their reached String failure;
null or short replacement arrays remain outside the native representation.

Done runs the actual TileEntity dirty body before requesting a null screen.
Close disables keyboard repeat before reading App and World. Each queued Done
call owns its display child, and an input drain holds the old receiver even
after App's current screen changes. Cleanup ends later children before their
Source parents; external holds can return BUSY without discarding the owned
slot. Actual WorldAccess failure producers remain held until native terminal
cleanup expires their borrowed views. Native cleanup performs no Source close
or field repair.

## Text, NBT and preview

The [original NBT packet](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e/tests/reference/world/sign_nbt/README.md) retains
constructor/read/write observations. Reading assigns coordinates and lines in
order and truncates each line to fifteen UTF-16 units, even across a surrogate
pair. A later failure preserves earlier assignments. Writing preserves current
full line lengths. Native immutable NBT builders do not claim the original
mutable writer's partial-output prefix or binary tag order. Line getters return
independent holds.

Loaded rendering covers all sixteen standing rotations and the wall angles and
fallback. Centering preserves Java integer division and the spaces in `> ` and
` <`. The title uses DA's captured Font, LL uses its bound Font, and the Done
button reads the current App Font. The direct fixture exercises those reads
with two actual Fonts. Blink states at ticks 0, 5, 6, 11 and 12 preserve the
selected-row marker's store and normal clear. Font and NW failures retain the
reached marker, matrix, depth and open-batch prefix; native retirement adds no
missing Source pops or restores.

Renderer warmup matters. The early `I=1` to `I=0` traversal returns at N17 and
leaves LL unbound. The gameplay fixture waits for an actual full traversal that
enters LL44 and returns at N569. It changes no production delay or renderer
field. Original static Code proves that early-return order; no actual original
cold-input null failure is claimed.

The shared [whole-String lowercase hex projection](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e/tests/reference/core/string_lower_hex/README.md)
admits formatted Unicode such as `§béΩ` in its qualified domain. It refuses
possible Locale-dependent UTF-16 insertion or removal, including unsafe dotted
capital I contexts. It is a bounded color-code projection, not general Unicode
lowercase support.

## Current finite validation

Two ordinary Windows monitor-2 captures each place two Signs with single SDK
taps, edit four rows per Sign, press Done, save through the menu and select a
distinct reloaded World/Player. All eight UTF-16 rows survive, five fresh images
are retained, and both windows close. The captures retain different work counts:

| Capture | Native checks | Frames | Returned editor frames | Strafe attempts |
| --- | ---: | ---: | --- | ---: |
| First qualified capture | 1,833 | 118 | 31 and 15 | 4 |
| Post-push current-wrapper capture | 2,013 | 134 | 32 and 13 | 8 |

The post-push run keeps all 2,425 selected inputs and 413 imported assets
unchanged. The first capture's independent physical audit has 219,994 parser and
consistency checks; that audit is not a post-push result or a coverage count.
The saved strings, typed inventory/coordinates, support Blocks and save-order
details are recorded in the [save evidence](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e/docs/client/sign-editor.md#save-and-reload-evidence).

Five fresh native direct-preview processes cover 25 returned draws and four
terminal failures. Eighteen fresh original VMs cover three caller cohorts:
healthy, captured-screen-Font-null and manager-Font-null, six VMs per cohort.
Their finite fields, method sites, public GL state and active Font-buffer views
retain separate scopes. The healthy original caller has 20 draw inputs versus
25 native normal inputs, so complete caller-wide active payload equality is not
claimed. These observations establish no original pixel equality.

The event ownership control passes 47 component checks, including queued Done
calls and external-hold retirement. Windows editor/dirty components report
663 CPU or 713 SDK checks. Linux passes three core tests, 54 real-World dirty
ownership checks and 711 SDK checks. The complete current Windows suite passes
1,387 tests in 654 seconds, with all preceding 1,380 names and exactly seven
additions. GCC and Clang client builds and seven selected sanitizer tests pass;
current full Linux and hosted runtime results remain pending in
[Build and tests](Build-and-tests#sign-placement-editor-and-save).

## Earlier loaded-Sign checkpoint

The earlier [native direct observer](https://github.com/frankischilling/minecraft-c/blob/cf8cb269054eb1f908f6381f4ed5db7679a61f8e/tests/client/render/tile_entity_renderer/test_sign_geometry.c)
passes 36 cases and 4,760 checks against original owner/model/Font/NW state and
represented GL fields: 35 completed draws and one terminal null-Font failure.
Both V2 debugger modes provide 140 measurements and 140 draws per VM. Exact
raw UTF-16 arguments join to native lengths/digests, widths and coordinates.
Original active Font buffers remain separate evidence.

The eight-process preloaded-Sign monitor-2 sweep passes 7,895 checks:

| Saved Sign profiles | Checks in metadata order |
| --- | --- |
| Standing 0 / 4 / 8 / 12 | 1,009 / 1,000 / 967 / 963 |
| Wall 2 / 3 / 4 / 5 | 1,002 / 1,012 / 976 / 966 |

Each process loads one authored saved Sign, runs ordinary Timer/World/HUD/Sign
frames, saves through the menu, reselects the world and closes both native
windows. Prelaunch text, Font arguments and saved text agree on 31 UTF-16 units.
Independent readback checks 48 draws, 32 PNGs, 40 selected saved Chunk/metadata
copies and 2,398 shared input/product pins. All 413 asset files agree before
and after. That sweep predates placement/editor qualification.

At this earlier checkpoint the corrected SourceFont control passes 681 checks,
including the unsafe U+0130 refusal at SJ178 after an earlier glyph was queued.
GCC and Clang affected selections pass 7 and 11 tests in 35.11 and 40.38 seconds
with ASan, UBSan and leak detection. At `d572d6dc`, the serial Windows suite
passes 1,380 tests in 1804.48 seconds. The later `26e634d3` hosted run passes all
four jobs; `b30453b5` then passes its own complete Windows and hosted suites and
resolves the local Fontconfig leak. These historical results remain separate
from the current increment in [Build and tests](Build-and-tests).

The pushed-Stone, Furnace and dense-Chest regressions retain their separate
961, 9,710 and 971-check scopes.

## Remaining scope

Unrestricted play, sustained save drift, gameplay FPS and complete Sign parity
remain unqualified. Component and authored SDL transport controls do not prove
physical input timing, arbitrary recursive mutation graphs, dedicated-server
or remote-network behavior. Cold legacy matrix values, texture matrices/stacks
and display-list mode/index remain outside the represented GL comparison.

Linux component passes do not establish ordinary editor gameplay. Mesa 26 full
startup still stops before the editor at an explicit unmeasured graphics-attribute
requirement. The unexecuted transform-feedback-only observer revision supplies
no material, matrix or raster qualification. Offscreen observations establish
no visible-window, physical-monitor or original pixel equality.
