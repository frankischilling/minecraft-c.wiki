# Native object identity

Actual Tile and Class owners acquire lazy cached identity hashes from the
application's persistent logical Thread. Worlds and temporary collections do
not reset that stream. The selected HotSpot transformation, null/cached behavior,
collisions and Java collection rules remain explicit. Native startup is an
approved runtime choice; concrete hashes and resulting order may differ from
a particular JVM launch. Captured original outputs never become native inputs.

The typed Tile Set shares the Integer set's bucket/tree kernel. It preserves
resize splits, tree/removal history, both removeAll size branches, snapshot
ownership and partial failure effects. DK compilation executes its real Set
and List operations, including multiple new moving Tiles and retained cleanup.
The canonical Class Map consumes the same identity interface.

Native controls and finite original observations qualify their declared scopes.
They do not establish whole-JVM startup history, arbitrary concurrent mutation,
complete game parity or an FPS result. The later copy cursor reduces measured
dispersed/sparse costs by **5.95% / 8.47%** versus the preceding implementation.
Dispersed cost versus the pre-refactor implementation is **-2.26%**, with five of
six pairs faster; tree cost versus the preceding implementation is **+0.35%**,
with mixed results. These finite workloads establish no universal speedup.
[Current measurements and validation](Build-and-tests#integer-copy-cursor-and-fontconfig-ownership).

[Full contract, source joins and evidence](https://github.com/frankischilling/minecraft-c/blob/4a550e57c6a61526bf6fdc6c1234d4393a55bc54/docs/reference/object-identity.md).
[Approved startup decision](https://github.com/frankischilling/minecraft-c/blob/4a550e57c6a61526bf6fdc6c1234d4393a55bc54/docs/adr/0001-native-object-identity-profile.md).
[Test results](Build-and-tests#native-object-identity).

The snapshot flexible-array declaration uses the same local MSVC C4200 guard
as other owners. Its layout and non-diagnostic C stay unchanged. The current
hosted compiler check and its failed predecessor remain separate in
[Build and tests](Build-and-tests#native-object-identity).
