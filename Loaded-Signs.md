# Loaded Signs

Saved standing and wall Signs now reach the ordinary World renderer with four
held UTF-16 lines, actual board/pole models, texture lookup and BitmapFont
calls. State-dependent bounds, inherited empty ticking and client support/removal
hooks are implemented. Sign placement and the editor remain open.

The [implementation contract](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/world/signs.md) and
[current status](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md) describe the admitted behavior and limits.

## Text and rendering

The [original NBT packet](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/world/sign_nbt/README.md)
retains constructor/read/write observations. Reading assigns coordinates and
lines in order, truncating each line to fifteen UTF-16 units even when that
splits a surrogate pair. Native reads preserve earlier coordinate and line
assignments when a later read fails. Writing preserves current full line lengths.
The original mutable Compound retains earlier output fields after a later write
fails. Native immutable NBT builders do not claim that mutable writer prefix or
original binary tag order. Native line getters return independent holds;
arbitrary replacement of the entire Java text array remains outside the native
owner API.

Drawing uses the existing board and pole parts and their lazy compilation
history. Standing Signs use all sixteen metadata rotations; wall Signs use the
original facing angles and fallback. Text centering preserves Java integer
division and the selected-row spaces in `> ` and ` <`. A Font failure retains
the reached matrix/depth prefix; native owner cleanup adds no missing Source
pops or depth restore.

The shared [whole-String lowercase hex projection](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/reference/core/string_lower_hex/README.md)
admits formatted Unicode such as `Â§bÃ©Î©` within its qualified domain. It refuses
possible Locale-dependent UTF-16 insertion or removal, including unsafe dotted
capital I contexts. This is a bounded color-code projection, not general Unicode
lowercase support.

## What has been verified

The direct observer passes **36 cases / 4,760 checks** against two original
ordinary VM modes: 35 completed draws and a terminal null-Font failure. It
covers rotations, wall fallbacks, shared board/pole caches, Unicode and surrogate
boundaries, selected-row markers and odd-width centering. Both qualified V2
debugger modes provide **140 measurements and 140 draws per VM**. Their raw
UTF-16 arguments join to native argument lengths/digests and exact widths and
coordinates. Original active Font buffers remain separate evidence; native
active GL-list payload equality is not claimed.

The final eight-process SDK sweep on physical monitor 2 passes **7,895 checks**:

| Saved Sign profiles | Checks in metadata order |
| --- | --- |
| Standing 0 / 4 / 8 / 12 | 1,009 / 1,000 / 967 / 963 |
| Wall 2 / 3 / 4 / 5 | 1,002 / 1,012 / 976 / 966 |

Each process loads one prelaunch saved Sign, runs ordinary Timer/World/HUD/Sign
frames, saves through the menu, reselects the world and closes both native
windows. Prelaunch text, actual Font arguments and independently decoded saved
text agree on **31 UTF-16 units**. Independent readback checks **48 draws,
32 PNGs, 40 selected saved Chunk/metadata copies and 2,398 shared input/product
pins**. Complete **413-file asset inventories** agree before and after the sweep.

The corrected SourceFont control passes **681 checks**. Its final unsafe U+0130
input refuses at SJ178 after queuing an earlier glyph; the GL/NIO prefix survives
alias release and final native retirement. Current pushed-Stone, Furnace and
dense-Chest regressions pass **961 / 9,710 / 971 checks**.

Seven GCC and eleven Clang affected tests pass in **35.11 / 40.38 seconds** with
ASan, UBSan and leak detection. The complete Windows Release build and formatting
of **2,528 files** pass. At `d572d6dc`, all **1,380 Windows tests pass serially in 1804.48
seconds**. All four [hosted jobs](https://github.com/frankischilling/minecraft-c/actions/runs/44016329965) pass for `26e634d3`. [Build and tests](Build-and-tests#loaded-signs-and-formatted-unicode)
keeps these results separate from earlier hosted checkpoints.

The later `b30453b5` runtime-cost change passes the full Windows suite and all
four hosted jobs with unchanged test names. It also resolves the local Fontconfig
leak. [Current results](Build-and-tests#integer-copy-cursor-and-fontconfig-ownership)
keep those checks separate from this earlier Sign gameplay cohort.

## Remaining scope

Placement, the editor, unrestricted play, sustained save drift, gameplay FPS and
complete Sign parity remain unqualified. Client hook controls do not establish
dedicated-server behavior or arbitrary recursive mutation graphs. Cold legacy
matrix values, texture matrices/stacks and display-list mode/index are outside
the represented native GL comparison; offscreen observations establish no
visible-window, physical-monitor or pixel equality.

The [native direct observer](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/client/render/tile_entity_renderer/test_sign_geometry.c)
and [saved-world SDK scenario](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/tests/client/test_sign_sdk.c)
retain their distinct component and ordinary-play scopes.
