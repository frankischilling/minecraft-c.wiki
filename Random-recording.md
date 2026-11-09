# Random constructor recording

**Source revision: [f732094f](https://github.com/frankischilling/minecraft-c/commit/f732094f3554c0073c293193ea11d6d9338df821). [Hosted CI](https://github.com/frankischilling/minecraft-c/actions/runs/42587387204): passed.**

The private profile can record the actual inputs to default Random construction
or replay one complete declared sequence. Recording observes the committed
full-width uniquifier and the native nanoTime value actually returned at the
sampling boundary. It adds no clock read and does not infer a clock from a seed.
The ordinary constructor still runs its real commit, sample and tail.

Bind once to a fresh profile before dependent constructors or Math initialization.
Recording and replay are mutually exclusive. The caller precharges the typed
array and keeps it live, aligned and disjoint until profile retirement. Rows
identify ordinary or first-Math construction; numeric destinations are values,
not ownership or object-generation rights. Later ready-Math draws add no row.

Capacity overflow or unsupported overlap invalidates observation while the real
constructor continues with its own result. Full replay requires exact whole-history
consumption. Unused capacity is valid recording space; unused replay rows are an
unqualified replay. No trimming, padding, retry, clock override or Source repair
can turn either failure into complete evidence.

Bootstrap binds immediately after creating the real profile and before dependent
application construction. The caller-owned terminal receipt is captured at actual
profile retirement after dependents drain. Binding, observation completion and
Source/open/close outcomes remain separate. Successful close alone does not qualify
the captured history. Lifecycle quiescence requires the actual borrowers to drain;
an inactive recorder flag is insufficient.

The coherent local graph passes 220 constructor-input, 191 unchanged profile
and 18 earlier observation checks on each host. Each fixed thread cohort completes
12,289 successful constructors with both overlap flags set: 18,283 checks on
Windows and 17,539 on Linux, without retry. Exit zero alone would not qualify
overlap. Windows additionally passes 14 genuine no-window bootstrap admission
checks; that runtime target is absent from the local Linux graph.

A prior private recording completed a healthy monitor2 scene with actual focus
and checked cleanup. Its sole whole replay retained **227 unused inputs** and
remains unqualified. No replacement recording or additional replay is counted.
Evolved Math, World, DK/dirty/cache work and frame cadence remain outputs. These
observations establish no original JVM clock, whole-frame equivalence or FPS gain.

See the [contract](https://github.com/frankischilling/minecraft-c/blob/f732094f3554c0073c293193ea11d6d9338df821/docs/core/random-recording.md)
and [private interface](https://github.com/frankischilling/minecraft-c/blob/f732094f3554c0073c293193ea11d6d9338df821/src/core/java/random_profile_internal.h).
