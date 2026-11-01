# Dirt mining and pickup

The Windows Release SDK scenario at `975f5e3cee94cc630e50d845669d4e533001cde5` completes empty-hand
Dirt mining, dropped-Item drawing, an ordinary save/title/reselection, keyboard
approach and pickup, held-block HUD/hand drawing, then a second save/title/
reselection. Three consecutive runs pass in 21.53, 22.39 and 19.46 seconds; the last has
1,843 native checks and checked
window/owner cleanup.

The test uses real SDK clicks, held buttons, movement keys and returning frames.
It preserves the original 200 ms mouse freshness rule and ten-tick frame cap.
It does not assign runtime pose, Hit, Timer, progress or actors. Independent
decoding checks air and metadata, saved Player fields and every persisted Item
against live paused-entry NBT. The first dropped Dirt crosses into its actual
neighboring Chunk; incidental seed Items remain in the comparison.

Two real pickups exercise dead Items with zero-count Stacks and verify that
failed work preserves another caller's pending TH draw. Nine focused mining,
particle, inventory-Block, HUD and lighting tests pass on
Windows MSVC Debug and Linux Clang18 with ASan/UBSan. Separate unchanged-original
NW observations establish the direct-normal retention needed by the following
shadow draw on the exact NVIDIA 581.42 and Mesa 25.2.8 profiles. Static mining
source identities cover 19 classes and 58 methods; they are distinct from native
execution.

A Debug SDK run under parallel build load discards all twelve real taps because
rendering exceeds the original freshness interval. Its failure remains recorded.
The Release scenario uses the same strict assertions and real clocks.

A separate Release run fails in a natural Mob tick during the second pause
transition, after pickup. Its descendant remains unresolved; failure-only
diagnostics preserve that case for follow-up. The client remains pre-playable. Tools, combat, placement, Inventory UI,
unrestricted World reselection, default-Far qualification and extended play
remain unfinished or unqualified. The session still admits eight World loads.
Server work follows the single-player client.

The [mining contract](https://github.com/frankischilling/minecraft-c/blob/975f5e3cee94cc630e50d845669d4e533001cde5/docs/client/mining.md)
records source order, ownership and limits. The [validation record](https://github.com/frankischilling/minecraft-c/blob/975f5e3cee94cc630e50d845669d4e533001cde5/tests/reference/client/mining/native-validation.json)
identifies the finite native results. [Development status](https://github.com/frankischilling/minecraft-c/blob/975f5e3cee94cc630e50d845669d4e533001cde5/docs/status.md)
tracks the remaining client work.
