# Client startup

The native executable opens its title screen and a separate fixed-camera World
inspection. A playable session remains unfinished.

The [normal startup owner](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/normal-startup.md)
connects Display, the default game directory, save manager, Settings, selected
Pack, RenderEngine, Font, color maps, EntityRenderer and RenderManager. It adopts
the actual Stats writer/callback, invokes the logo, creates keyboard/mouse state
and publishes MouseHelper at `C380`. Empty Controllers discovery returns before
the GL diagnostics and setup. Startup then constructs the capability checker,
binds SoundManager, registers nine texture effects and constructs RenderGlobal
and particles. It now constructs and starts the resource download thread, then
runs the final GL diagnostic. GuiIngame caller allocation at offset 697 is the
next unconnected operation.

Controllers owns a real SDL joystick subsystem reference. The official HIDAPI
and virtual joystick drivers are enabled; nonempty physical-device mapping
stops at the explicit SDK Native12 frontier. Polling does not pump or remove
events from the shared queue.

Each GL diagnostic consumes exactly one glGetError result. A nonzero result
uses the counted System.out/PrintStream pipeline with three fresh receiver
reads. Source return, physical output and swallowed I/O errors remain distinct.
Retained calls keep their consumed query, evaluated Strings and captured
streams through cleanup retries without replaying the query or output.

The [resource worker](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/resource-download.md)
uses native HTTP/XML and retains App dependencies until stop/join completes.
The [source screen owners](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/client/source-screens.md)
cover splash loading, initialization and buttons. Menu transitions, World entry,
physical input dispatch and gameplay still need integration.

The current Windows MSVC Debug source passes 460 selected CTests without
failures or skips, including real startup windows and resource/menu controls.
Current Linux qualification remains separate. A headless Release ALL build
passes with client, sound, audio and testing disabled; no utility runtime or
server behavior was tested.

[Current status](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/status.md)
and the [testing record](https://github.com/frankischilling/minecraft-c/blob/feature/normal-population/docs/testing.md)
separate the newer Windows results from the hosted baseline, earlier focused
GL-diagnostic profiles and original comparisons. The earlier Windows 47-case and
Linux 53-case scopes remain recorded in [Build and tests](Build-and-tests).
Neither these component comparisons nor the current local checks establish
original-JVM or visual correspondence, World entry or gameplay.
The next session milestone remains loading one World, walking, changing Blocks,
and saving and reloading.
