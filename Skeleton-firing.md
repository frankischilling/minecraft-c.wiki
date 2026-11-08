# Skeleton firing

[Published commit 0a191cd1](https://github.com/frankischilling/minecraft-c/commit/0a191cd192fe705d80312131d1d4c3c59926f486)
implements the complete 189-byte `FR.a(Entity,float)` parent through Creature's
actual II97 dispatch. The [source contract](https://github.com/frankischilling/minecraft-c/blob/0a191cd192fe705d80312131d1d4c3c59926f486/docs/entity/skeleton-firing.md)
and [runtime body](https://github.com/frankischilling/minecraft-c/blob/0a191cd192fe705d80312131d1d4c3c59926f486/src/entity/mob/tick/skeleton_attack.c)
describe the method and its ownership.

## Source order

Distance at least 10 or NaN returns before reading the target. Below that range,
target X and Z are read before cooldown. Any nonzero cooldown skips construction
but still reaches facing and the attacking flag. A null target fails before
that cooldown test.

Zero cooldown allocates a genuine Arrow and runs its Living constructor and
first heading. FR raises its Y by widened `1.4f` without rebuilding the bounds,
then evaluates target eye height and lift. It captures the current World before
drawing the Skeleton's separate sound float. After bow sound, it reloads the
current World for publication. A normal false publication still reaches the
second heading on the same Arrow, using speed `.6f` and spread `12f`. Successful
heading reaches cooldown 30, facing and the attacking flag. There is no remote
World guard in this body.

Creature dispatch holds its evaluated target across callbacks. The firing body
owns the actual NEW Arrow, including failed-constructor prefixes. A separate
component output may take that owning occurrence; ordinary dispatch releases the local.
World and Chunk publications retain their own independent occurrences. Later
failure preserves completed effects.

Optional private observations retain both headings' actual arguments, Gaussian
results and Random transitions. The argument buffers are 32 bytes and share the
one entered implementation; public calls pass no observer. Public Arrow errors
remain 464 bytes, Mob-call details 464 and Entity NBT errors 568. No persistent
Arrow/Mob field or entropy draw is added. Concrete WorldAccess diagnostics borrow
their real producer graph; a null sound receiver instead has a value-only
null-reference failure.

## Finite comparison

The [unchanged-original packet](https://github.com/frankischilling/minecraft-c/blob/0a191cd192fe705d80312131d1d4c3c59926f486/tests/reference/entity/skeleton_fire/README.md)
retains 24 profiles in each of two ordinary and two passive debugger VMs:
96 calls, 60 normal returns and 36 exceptions. Its four-VM common domain agrees
on 9,270 scalars. Two passive VMs supply 252 additional local-Arrow scalars for
six profiles whose locals ordinary observation cannot retrieve. Ordinary rows
keep those fields null.

| Native comparison on each host | Result |
| --- | --- |
| Actual calls | 23; profile 21 is unexecuted |
| Complete outcomes | 21: 14 normal returns and seven null-reference exceptions; 7,929 matched scalars |
| Callback-failure prefixes 15/17 | 816 matched scalars; authored Java Throwable details remain source-only |
| Six passive-local Arrow profiles | 252 matched scalars |
| Focused firing controls | Eight groups, 704 checks |
| Native comparison emitter | 4,768 checks |

Default constructor entropy stays independent. Each run's heading arithmetic is
checked against its own actual arguments and Gaussian results. The literal
publication-callback reseed in profile 23 is a separate declared input.

Profile 21 changes the Skeleton's World from A to B during sound while the Arrow
keeps constructor World A. Publication itself admits that different World; the
single-World terminal collector cannot retire the resulting graph. The native
comparison records this profile as unexecuted before fixture or FR entry. It
receives no native prefix or outcome credit, and no source fields are rebound to
force cleanup.

## Local qualification and next work

Both full builds and both twelve-test focused selections pass. The frozen
Source3 configured suites pass Windows **777/777** in **1,414.89 seconds** and
sanitized Linux **632/632** in **1,482.27 seconds**, without skips. Formatting
covers 2,257 files. GCC 15.2 syntax-only checks pass the 16 changed headless C
units represented by actual Linux recipes; the client-only renderer bridge is
explicitly uncovered. These runs provide no GCC runtime or performance credit.

[Hosted run 42493606126](https://github.com/frankischilling/minecraft-c/actions/runs/42493606126)
passes all four jobs: Windows **787/787**, GCC **846/846**, Clang
**846/846**, and formatting. Every actual checkout uses merge `ee5d45f8`,
whose tree equals the published commit. Windows selected its available
compiler cache; the hosted download-failure fallback was not entered.
The [testing record](https://github.com/frankischilling/minecraft-c/blob/0a191cd192fe705d80312131d1d4c3c59926f486/docs/testing.md#skeleton-firing-and-inherited-arrow-predicates)
preserves the earlier fixture and layout failures. The prior
[3079a3d2 hosted result](https://github.com/frankischilling/minecraft-c/actions/runs/42478186878)
retains its historical scope.

Genuine held READY Arrows also execute inherited h_/i_ false predicates; current
[constructor/predicate controls](https://github.com/frankischilling/minecraft-c/blob/0a191cd192fe705d80312131d1d4c3c59926f486/docs/entity/arrow-construction.md)
pass 237 checks. [Arrow persistence](https://github.com/frankischilling/minecraft-c/blob/0a191cd192fe705d80312131d1d4c3c59926f486/docs/entity/arrow-nbt.md)
and [rendering](https://github.com/frankischilling/minecraft-c/blob/0a191cd192fe705d80312131d1d4c3c59926f486/docs/entity/arrow-rendering.md)
have separate evidence. SL ticking/collision, pickup and a natural Skeleton
encounter remain unfinished. This component comparison supplies no returned
game frame, original audio/pixel equality or FPS qualification.
