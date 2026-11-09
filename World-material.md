# Owned World material lookup

[Default Arrow flight at 309f4d86](Arrow-flight) now calls these shared material,
Base, collision, nearby and raytrace bodies through the retained parent. Both
native hosts pass fifteen selected checks; the material component's earlier
evidence below keeps its own revision and scope.

**Runtime revision: [3ea96305](https://github.com/frankischilling/minecraft-c/commit/3ea96305302614a5efbc297386c4cd8b34735f26). [Hosted checks](https://github.com/frankischilling/minecraft-c/actions/runs/42620910071) failed eight stale controller-binding checks on each platform. [Repair checks for 1a1ce139](https://github.com/frankischilling/minecraft-c/actions/runs/42625153592) pass: Windows 867, GCC 926, Clang 926 and formatting of 2,306 files. All twelve affected local Windows checks also pass, including 807 native assertions.**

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

Four finite native modes use the genuine saved-World graph. Four successful
calls cover domain air, stored air, stone and dirt. Ten admission calls preserve
scratch and input state for missing outputs, a nested NULL World scope and a cold
other code namespace. One malformed-root call retains the actual selected loader
diagnostic through scope close and retirement. The common controller checks all
four authored files, exact setup banners/call counts, retained captures and source,
product, helper and six-table guards. These are native component controls, not new
original/JVM or complete Arrow observations.

The valid nullable mode uses a genuine READY GLOWSTONE class and unused ID200.
Its actual NULL-Material constructor fails after publication; cold and cache
lookup each return that real NULL field without repairing Source state. It adds
52 checks to the earlier 166 material checks per host. The discarded BASE-class
fixture did not reach initialization admission and remains invalid evidence.

MATCH, LIQUID and ACCELERATE now share their complete existing bodies with owned
callers. Six scanner modes pass 398 checks per host, using the genuine saved
World, original banners, declared pre-bootstrap inputs and checked teardown.

The current targeted composition contains 73 unique test names. Windows passes
56 tests in 222.28 seconds, then nineteen new/shared checks in 93.86 seconds;
only the two Python controller checks repeat. Linux Clang ASan/UBSan passes all
73 together in 142.60 seconds. All 56 query modes pass 3,173 native checks per
host, with no failures or skips. These are targeted native results, not a full
suite, original-VM comparison or FPS measurement. GET-OK/native-completion
refusal, foreign graphs, full victim damage, parent classification and complete
Arrow flight remain separate work.

See the [contract](https://github.com/frankischilling/minecraft-c/blob/3ea96305302614a5efbc297386c4cd8b34735f26/docs/world/material-execution.md),
[material interface](https://github.com/frankischilling/minecraft-c/blob/3ea96305302614a5efbc297386c4cd8b34735f26/src/world/runtime/registry_execution_internal.h),
[scanner interface](https://github.com/frankischilling/minecraft-c/blob/3ea96305302614a5efbc297386c4cd8b34735f26/src/world/runtime/material_movement_execution_internal.h)
and [scanner controls](https://github.com/frankischilling/minecraft-c/blob/3ea96305302614a5efbc297386c4cd8b34735f26/tests/world/runtime/world_access/test_material_scanner_execution.c).
