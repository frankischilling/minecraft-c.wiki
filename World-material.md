# Owned World material lookup

**Source revision: [f732094f](https://github.com/frankischilling/minecraft-c/commit/f732094f3554c0073c293193ea11d6d9338df821). [Hosted CI](https://github.com/frankischilling/minecraft-c/actions/runs/42587387204): passed.**

The owned material entry shares the ordinary material lookup body: one actual
Block-ID query, then the same air return or Registry array and selected material
reads. Existing ordinary wrappers keep their behavior.

The caller already holds the evaluated World, defining code namespace and real
provider/Store/import graph. It supplies stable lower-query diagnostics, exact
returned query status and the native execution result. This entry does not infer
ownership from mutable World or Chunk fields or adopt a foreign graph.

Query status and ownership status are separate. Native refusal stops before
Registry or output work, including when the lower query returned OK. Source
failure remains in its actual typed lower frame; ownership success alone does
not classify it as a Java exception. Pending selections and close results remain
owned through checked unwind, and borrowed views end before their owners retire.

Three finite native modes use the genuine saved-World graph. Four successful
calls cover domain air, stored air, stone and dirt. Ten admission calls preserve
scratch and input state for missing outputs, a nested NULL World scope and a cold
other code namespace. One malformed-root call retains the actual selected loader
diagnostic through scope close and retirement. The common controller checks all
four authored files, exact setup banners/call counts, retained captures and source,
product, helper and six-table guards. These are native component controls, not new
original/JVM or complete Arrow observations.

The coherent new recorder Core/header passes these three modes on both hosts:
55 successful-lookup, 69 admission and 42 loader-error checks, totaling 166.
They are included in 1,079 native query checks across nineteen modes per host.
Local Windows passes all 820 configured tests; local Linux passes 25 selected Clang
ASan/UBSan tests with leaks enabled, with no full-suite or GCC claim. Nullable
material remains open: the discarded private fixture failed native initialization
admission before reaching material lookup and supplies no nullable coverage.
GET-OK/native-completion refusal, Blank/foreign Store graphs, the scanner,
parent classification/unwind and full SL remain unfinished.

See the [contract](https://github.com/frankischilling/minecraft-c/blob/f732094f3554c0073c293193ea11d6d9338df821/docs/world/material-execution.md),
[interface](https://github.com/frankischilling/minecraft-c/blob/f732094f3554c0073c293193ea11d6d9338df821/src/world/runtime/registry_execution_internal.h)
and [native controls](https://github.com/frankischilling/minecraft-c/blob/f732094f3554c0073c293193ea11d6d9338df821/tests/world/runtime/world_access/test_collision_query_execution.c).
