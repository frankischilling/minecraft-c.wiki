# Client startup

The native executable opens its title screen and a separate fixed-camera World
inspection. There is no playable client yet.

The [normal startup owner](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/normal-startup.md)
connects Display, the default game directory, save manager, Settings, selected
Pack, RenderEngine, Font, color maps, EntityRenderer and RenderManager. It adopts
the actual Stats writer/callback, invokes the logo, creates keyboard/mouse state
and publishes MouseHelper at `C380`. Empty Controllers discovery then returns,
followed by the first GL diagnostic, GL setup through offset 460 and the second
diagnostic at 466. The next unexecuted operation is `cx` allocation at offset
470. No later capability-checker publication, sound binding or texture-effect
registration is credited by this checkpoint. The default executable still uses
title/inspection startup and has no complete World-entry or gameplay loop.

Controllers owns a real SDL joystick subsystem reference. The official HIDAPI
and virtual joystick drivers are enabled; nonempty physical-device mapping
stops at the explicit SDK Native12 frontier. Polling does not pump or remove
events from the shared queue.

Each GL diagnostic consumes exactly one glGetError result. A nonzero result
uses the counted System.out/PrintStream pipeline with three fresh receiver
reads. Source return, physical output and swallowed I/O errors remain distinct.
Retained calls keep their consumed query, evaluated Strings and captured
streams through cleanup retries without replaying the query or output.

[Current status](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md)
and the [testing record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md#normal-startup-owner-qualification)
separate hosted results from focused local tests. The startup-tail source passes
47 selected Windows cases; nine Core output cases keep their earlier Windows
source binding. Clang 18 and GCC 13 each pass 53 selected cases: 41 CPU/protocol
and twelve real-device cases, with ASan, UBSan and leak detection. Fresh Windows
normal Session and real-GL-error profiles pass 103 and 109 checks. These results
do not qualify Linux default-directory/Session startup, original-JVM or visual
correspondence, a complete local suite or gameplay.

A separate Release headless build completes 372 build steps and links
`mc_region_inspect`, with client, sound, audio and testing disabled. No utility
runtime or server behavior was tested. The next session milestone remains
loading one World, walking, changing Blocks, saving and reloading.
