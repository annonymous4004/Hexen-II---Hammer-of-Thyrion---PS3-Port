Hexen II (Hammer of Thyrion 1.5.9) for the Sony PlayStation 3
==============================================================

Version 1.0 (the first release).

- Hexen II and the Portal of Praevus mission pack, with the Demoness;
  custom map packs from a CUSTOM folder, the Demoness there too.
- OpenGL renderer on the RSX: the world and the models transformed by
  the RSX, the rest by up to 5 SPUs; 720p, original 4:3 or widescreen.
- Gamepad controls with an alt layer, crouch toggle, quick save/load;
  music from OGG/MP3/WAV or MIDI.
- Options: Controls, Video (brightness, VSync), Audio, Debug (frame
  budget and workload monitors, SPU and RSX switches, console).
- Game data from /dev_hdd0/data-hb/hexen2 (see "Game data").

Builds tested with rsxkit 23f3524 plus the two patches in docs/, and
spukit 76cd155.  The package is build-ps3/glhexen2.pkg, also copied as
build-ps3/hexen2-ps3-v1.0.pkg; its XMB icon and background are
engine/hexen2/ps3/ICON0.PNG and PIC1.PNG.

The OpenGL renderer, drawn on the RSX through rsxkit
(https://github.com/ricowp81/rsxkit, MIT), built with PSL1GHT.
Game textures use nearest filtering with no mipmaps, so the game keeps
its original look; lightmaps are filtered linearly so the lighting stays
smooth.  Music plays from OGG/MP3/WAV files or, with instrument patches,
from the game's own MIDI files.


Building
--------

Needs ps3toolchain and PSL1GHT (PS3DEV and PSL1GHT set), and a checkout
of rsxkit, which needs NVIDIA's Cg toolkit for cgcomp.

    cd engine/hexen2
    make -f Makefile.ps3 RSXKIT=/path/to/rsxkit          # .elf, .self, .fake.self
    make -f Makefile.ps3 RSXKIT=/path/to/rsxkit pkg      # installable .pkg

Options: DEMOBUILD=yes for the demo, H2MP=yes for the Portal of
Praevus build.  V=1 shows the full compiler commands.

Recommended: SPUKIT=/path/to/spukit (https://github.com/ricowp81/spukit)
adds the SPU vertex workers (see "SPU workers" below):

    make -f Makefile.ps3 RSXKIT=/path/to/rsxkit SPUKIT=/path/to/spukit pkg

This needs spu-gcc from ps3toolchain.  The game's build compiles spukit
and the SPU program (engine/h2shared/spu/xform.c) itself.  Without
SPUKIT all vertex work stays on the PPE, as before.

The exact steps for the tested versions:

    git clone https://github.com/ricowp81/rsxkit.git
    git clone https://github.com/ricowp81/spukit.git
    cd rsxkit && git checkout 23f3524
    git apply ../hexen2source-1.5.9/docs/rsxkit-st2-second-texcoords.patch
    git apply ../hexen2source-1.5.9/docs/rsxkit-mesh-indexed-draws.patch
    cd ../spukit && git checkout 76cd155
    cd ../hexen2source-1.5.9/engine/hexen2
    make -f Makefile.ps3 RSXKIT=$PWD/../../../rsxkit SPUKIT=$PWD/../../../spukit pkg

Recommended: apply docs/rsxkit-st2-second-texcoords.patch to rsxkit
first (cd /path/to/rsxkit && git apply .../rsxkit-st2-second-texcoords.patch).
It lets the second texture unit have its own coordinates per vertex, so
lightmapped walls are drawn in batches instead of one draw call each.
The port builds and runs without it too (the debug panel says "lm per
poly" then, "lm batched" with it); the game's build compiles rsxkit
itself, so a clean build picks the change up.

Recommended too, on top of that one: docs/rsxkit-mesh-indexed-draws.patch
(cd /path/to/rsxkit && git apply .../rsxkit-mesh-indexed-draws.patch).
It adds three vertex programs and indexed draws, so the RSX transforms
the walls and the models itself (see "World and models on the RSX"
below).  It needs the st2 patch first, and cgcomp builds the new
shaders.  (Update 19 changed this patch: re-apply it to a clean rsxkit,
after the st2 patch.)

The package installs as "Hexen II" with the title ID HEXEN2PS3.


Music
-----

Two ways, chosen with the bgmtype cvar (Options or console):

bgmtype cd (the default) plays ripped CD tracks.  Put them in
data1/music/ (or portals/music/) as track02.ogg, track03.ogg ...
(.mp3 and .wav work too).  The game asks for the same track numbers as
the CD did.  If a level's track has no rip, its MIDI song is tried
instead (as a converted file in music/, or through the synthesizer
below).  Type "music track02" in the console to test a file; a missing
or unreadable file prints why.

bgmtype midi plays the game's own MIDI songs.  Either:
  - put converted songs in data1/music/ named like the MIDI files
    (casa1.ogg for midi/casa1.mid), or
  - let the built-in synthesizer (libtimidity) play the MIDI files
    themselves: copy a timidity.cfg and its instrument patches (e.g. the
    free "freepats" set) into the game folder, next to data1/.

bgmvolume sets the music volume.  "music <name>" plays a file by hand.

OGG and MP3 files are decoded on a thread of their own, on the PPE's
second hardware thread, about a second ahead; the game only copies the
decoded sound.  ps3_music_thread 0 decodes on the game's thread instead
(as before), if music ever stutters or stops.  MIDI through the
synthesizer still runs on the game's thread.


Game data
---------

Not included: copy your own data1/ folder (pak0.pak, pak1.pak) and, for
the mission pack, portals/ to one of these; the first that has
data1/pak0.pak is used:

    /dev_hdd0/data-hb/hexen2            (the homebrew data folder)
    the folder the program runs from
    /dev_hdd0/game/HEXEN2PS3/USRDIR     (where the .pkg installs)
    /dev_hdd0/hexen2
    /dev_usb000/hexen2, /dev_usb001/hexen2, /dev_usb006/hexen2

The mission pack loads by itself when portals/pak3.pak is there (a
portals folder that isn't the real mission pack is ignored).

config.cfg is written to data1/ there.  If the game stops at start-up,
look for hexen2_error.txt in that folder.


Single player and saves
-----------------------

Single Player lists OLD MISSION (Hexen II), NEW MISSION (Portal of
Praevus, when portals/ is there) and CUSTOM MAPS.  Each mission opens
its own menu: NEW GAME, LOAD, SAVE; NEW MISSION also has VIEW INTRO.

The Options menu has CONTROLS, VIDEO, AUDIO, DEFAULTS (asks first) and
DEBUG:

    Controls  Customize controls, Look speed, Always run, Alt button
              (hold / tap on/off), Crouch (hold / tap on/off:
              cl_crouch_toggle), Show crosshair, Chase mode
    Video     Screen (original / widescreen), Upscale filter, VSync
              (vid_vsync: on waits for the TV, off may tear),
              Brightness, Screen size, Text scale
    Audio     Music volume, Sound volume, Music type (none, MIDI only,
              all codecs, CD)
    Debug     the debug overlays and switches, and Console

Every mission keeps its own saves: Hexen II in data1/, Portal of
Praevus in portals/, a custom pack in its own folder.  LOAD shows only
that mission's saves (the Load screen names the mission), and loading
one switches to that mission by itself.  Going into or out of a custom
pack while a game is running asks first, since changing the game
folder ends that game.  SAVE works
in the menu of the mission being played; in another mission's menu it
says so.

Saves made by earlier builds while the mission pack was installed are
in portals/ and show up under NEW MISSION.  To play one of those with
the old mission, move its sN folder to data1/.

Console: ps3_savedir data1 / ps3_savedir portals picks the save folder
by hand.


Custom maps
-----------

Single Player > CUSTOM MAPS lists map packs from a CUSTOM folder next to
data1/.  Each pack is a folder of any name inside it, with its files
laid out like a game folder (maps/, progs.dat, ...), and a MAP.FLAG
file that gives the name for the list and the map to start:

    CUSTOM/Mission Pack by Rino/MAP.FLAG
        name="Mission Pack by Rino"
        map="mpbyrino"

A folder without a valid MAP.FLAG (both lines, a plain map name) isn't
listed; docs/MAP.FLAG_template is a blank one.

The Demoness (the mission pack's class) can be picked in a pack when
the mission pack (portals/) is installed and the pack doesn't bring a
progs.dat of its own, loose or in one of its pak files: the mission
pack's progs run the pack then, and they have her.  A pack with its own
progs was usually made for the four classes of the original game, so
she isn't offered there.  The optional third MAP.FLAG line decides
instead: demoness="yes" offers her (the pack's progs must support her),
demoness="no" never does, an empty value or no line is automatic.  In the list, CROSS opens
the pack's own menu: NEW GAME (class and difficulty as usual), LOAD and
SAVE, like the two missions.  CIRCLE goes back.

While a pack is played its folder is the game folder on top of data1
(and portals): its files win, and its saves are kept in its own folder.
Starting the old or new mission goes back to the plain game.  In the
console: ps3_gamedir "CUSTOM/<folder>" or ps3_gamedir data1.


Controls
--------

Gamepad.  In menus: D-pad moves, Cross selects, Circle or Start goes
back.  In the game (defaults; the buttons are named CROSS, CIRCLE,
SQUARE, TRIANGLE, L1, R1, L2, R2, L3, R3, DPAD_UP, DPAD_DOWN, DPAD_LEFT,
DPAD_RIGHT and SELECT, e.g. "bind R2 +attack"):

    left stick    move              right stick   look
    CROSS         jump              CIRCLE        crouch
    SQUARE        attack            TRIANGLE      (free)
    R1            attack            R2            jump
    L1            alt (tap on/off)  L2            use item
    DPAD_LEFT/RIGHT   inventory     DPAD_UP/DOWN  (free)
    L3            full inventory    R3            centre view
    SELECT        scores            START         menu
    alt + R2      crouch
    alt + DPAD_LEFT/RIGHT   previous / next weapon
Running is always on (cl_forwardspeed 400) and the crosshair shows.
Options > Defaults puts all of this back (pad_defaults in the console
does only the gamepad part).

Alt modifier (like Ironwail's): while the button bound to +altmodifier
(L1) is held, buttons with an alt binding do that instead; buttons
without one do their normal action.  "bindalt R2 +crouch" sets one,
"unbindalt R2" removes it; they are saved in config.cfg.  L1 moves to
the alt modifier once, if it still had the old default (run).

Options > Controls > Alt button chooses how it works (pad_alt_mode):
  hold        (0) alt bindings while the button is held;
  tap on/off  (1, default) one press switches the alt bindings on, the
              next press off.
While the alt bindings are active, [ALT] shows at the bottom left,
above the status bar, in either mode.  Changing the option turns the
alt bindings off.

Old config.cfg files with AUX1..AUX15 still load; they are written back
with the new names.

Options > Controls > Customize controls has two pages, GAMEPAD and
GAMEPAD + ALT: switch with L1/R1 or Left/Right.  Cross picks an action,
then press the button (START cancels); Square clears.  "alt modifier"
on the GAMEPAD page is the alt button; the ALT page doesn't list it.

Options > Controls > Look speed sets the right stick's speed
(pad_sensitivity).

Quick save / quick load: open the menu with START during a game; L1
loads and R1 saves the "quick" save (shown at the bottom, L1 left, R1
right).  Outside a game, quick load is on the Load screen (L1).

Console: TRIANGLE opens the system's on-screen keyboard with the line
typed so far; what you enter there runs as a command.

Yes/no questions ("start a new game?", Quit): CROSS is yes, CIRCLE no.

USB keyboard and mouse are not read in this build.  Building with
-DPS3_USE_KBMOUSE=1 added to CPPFLAGS turns them back on (with a
keyboard & mouse page in Customize controls).

Pad cvars: pad_deadzone (0.2), pad_lookspeed (200), pad_pitchspeed (140),
pad_sensitivity (1), pad_invert (0), pad_movescale (1).


Video
-----

Game textures, skins, pictures, sky and particles are always point
sampled; gl_texturemode has no effect in this port.  Lightmaps are linear.

The game renders a 720-line picture (or the TV's, if smaller) and fits
it to the screen: original is 4:3 (960x720), widescreen has the TV's
own shape (1280x720) and a wider view (fov_adapt 1).  On a 1080 TV it
is scaled up.  The switch applies at once.

    vid_ps3_aspect  0 original (default), 1 widescreen
    vid_ps3_filter  0 nearest (default), 1 linear -- only the final
                    scale to the TV; game textures stay nearest
    vid_config_glx / vid_config_gly   fixed render size (0 = follow the TV)
    vid_config_consize                console/HUD width of a 4:3 picture
                                      (default 640; widescreen is wider)
Texture memory is 96 MB of main memory (80 or 64 if there isn't that
much free); the console says which at start-up ("Texture memory:").

    vid_ps3_height  the render height at most (default 720: 960x720 or
                    1280x720, scaled up on a 1080 TV); 0 follows the TV
    vid_ps3_stats 1                   prints draw/texture statistics

Options > Video has the first two, and Brightness (the gamma cvar, 1
normal down to 0.5 brightest: everything drawn is made up to twice as
bright), Screen size and Text scale.  Options has no OpenGL Features or
mouse entries on the PS3.

Menu text stays right of the HEXEN II plaque and inside the 320 pixel
wide menu, in 4:3 and widescreen alike.

On a widescreen picture the console background behind the menus keeps
its 4:3 shape, centred with black at the sides, instead of stretching.

Under water, slime or lava the view waves like in the software renderer
(the same amounts and speed, scaled to the resolution, point sampled):
r_waterwarp 1 (default).  r_waterwarp 2 wobbles the water surfaces as
the other GL builds do instead, 0 turns both off.


Debug
-----

Options > Debug:

    FPS counter     frame rate and average frame time, top right
                    (ps3_showfps)
    Render budget   where each frame's time goes (ps3_showbudget)
    Budget refresh  60 or 50 Hz: the TV refresh the budget is one of
                    (ps3_budget_hz)
    Workload monitor  how busy the PPE and each SPU worker are
                    (ps3_showworkload)
    SPU workers     0 to 5 SPEs doing vertex work, "off (PPU)" for none
                    (ps3_spu_workers, default 5; Left/Right to change,
                    takes effect at the next frame)
    World on RSX    the RSX transforms the walls (ps3_rsx_world,
                    default on; needs SPU workers and the rsxkit mesh
                    patch)
    Models on RSX   the RSX transforms the models (ps3_rsx_models,
                    default on; same needs)

The render budget panel shows, as averages over half a second:

- fps and the frame time, with the shortest and longest frame;
- a bar where the white tick is one TV refresh (16.7 ms at 60 Hz).  The
  coloured parts are the PPU's own work per stage: input, game (server,
  client, particles), 3D (the world view), 2D (HUD, menus, console),
  present (the GL layer sending the rest of the frame and flipping) and
  sound (music decoding and mixing).  Red is time the PPU waited for
  the RSX to catch up (a fence or finish), dark grey is waiting for
  vsync (the flip);
- the same in milliseconds, plus idle time in the main loop;
- a verdict: OK with the time to spare, PPU-BOUND with the biggest
  stage (and whether the engine or the GL layer does most of it), or
  RSX-BOUND with the time spent waiting for the GPU;
- the 3D and 2D stages split into the engine's own work, the GL layer
  turning primitives into vertices ("GL verts") and the GL layer sending
  draws to rsxkit ("GL draws");
- the 3D engine work split again, GL layer and SPU waits left out:
    setup     view setup, frustum, finding visible leaves
    bsp walk  walking the BSP tree, sorting surfaces into chains
    world     drawing the world's surfaces (and sky), lightmap updates
    models    monsters, items and other models (their lighting apart)
    lighting  the models' lighting: light from the map, dynamic lights
    brush ents  doors, platforms and other moving parts of the map
    glows     torch and missile glows, dynamic light flares
    partcl    particles
    transl    water surfaces, sorting the translucent entities
    transl models / sprites   drawing the translucent models (flames,
              lightning bolts, effects) and the sprites
    lightmaps rebuilding surface lightmaps (flickering and flashing
              light styles, dynamic lights) and uploading them, with
              the number of surfaces rebuilt; taken out of the part it
              happens in (mostly world)
    weapon    the weapon in view
    other     everything else (view blends, the warp, sound updates)
  and how many brush polygons, model triangles and models were drawn;
- the GL layer's recording for the SPUs ("GL verts"): primitives,
  polygon records and batches per frame, and how often a GL state
  change needed a draw state, how many of them came from the cache of
  the 8 most recent ones, and the time spent on them;
- draw calls, triangles, triangles clipped at the near plane, whether
  lightmaps are batched (rsxkit patch), texture uploads this frame and
  texture pool use.

With SPU workers on, the budget also shows teal: time the PPU waited
for vertex jobs to come back from the SPUs, with its own line ("SPU
... waiting for vertex jobs") and an SPU-BOUND verdict when that is
the biggest part.

Reading it: a lot of dark grey means the frame is done early and waits
for the TV, so there is headroom.  If the coloured parts pass the tick,
the PPU is the limit and the biggest stage says where.  A lot of red
means the RSX is the limit (e.g. too many draw calls or fill).

The workload monitor (below the budget panel when both are on) shows,
as averages over half a second, a bar and percent per worker:

    PPE main    the game thread: everything but waiting (for the RSX,
                vsync or the SPUs) and idle time
    PPE audio   the sound thread: music decoding and mixing
    RSX         how busy the GPU was: the time between its first and
                last command of each stretch it was given, as read
                from its own clock (timestamps), and its ms per frame
    SPU n       time that SPE spent running vertex jobs, its ms per
                frame and jobs per frame

and a last line, per frame: how long the PPE waited for the SPUs, how
long it took to hand jobs to them ("posts": the doorbell, and waiting
when a worker's queue of 8 jobs is full) and how many jobs it ran
itself (when an SPU was given up; normally 0).  The title says how many SPU workers run, "off" when there are
none (SPU workers set to off, or a build without SPUKIT), or "given up".


SPU workers
-----------

With SPUKIT, the 3D vertex work moves from the PPE to SPEs: the GL layer
records each primitive (positions, texture coordinates, colours) and
hands about 24 KB at a time to a worker.  The SPU transforms, clips at
the near plane, culls back faces and writes the finished rsxkit vertices
straight into the vertex buffer by DMA; the PPE only sends the draws,
in the original order.  Triangle strips (the models are made of them)
go to the SPU whole, each vertex transformed once.  The world's polygons
aren't even copied: their record only says where the polygon's
vertices are in the map's memory, and the SPU fetches them itself by
DMA (the next polygon's fetch runs while one is transformed).  The
budget panel shows how many polygons the SPUs fetched so.  The SPU code is the
same C as the PPU path
(engine/h2shared/gl_ps3xf.c), so the result is the same picture.

The PPE waits for the jobs only where it has to (before a texture
change it can't batch, a clear, the end of the frame).  The last,
unfilled job of a stretch goes to an SPU as well, while the PPE sends the
earlier jobs' draws.  If a worker
doesn't answer within 0.25 s, the SPUs are given up for the session and
the PPE does the jobs itself; the workload title says "given up".  Set
SPU workers to "off (PPU)" in Options > Debug to rule them out if
something renders wrongly.

The PS3 gives a game 6 SPEs; up to 5 can be vertex workers.  3 is the
default; more only helps if the SPU lines in the workload monitor are
near 100%.


World and models on the RSX
---------------------------

With the rsxkit mesh patch, the world's polygons (and the other brush
models': doors, platforms, ammo boxes) are copied once, when a map
loads, into memory the RSX reads (8 MB: about 300,000 corners, plenty
for the biggest maps).  Each frame the PPE only writes three numbers
per triangle (which corners) into an index buffer, and the RSX's own
vertex program transforms, clips and culls them.  Polygons with the
same textures, colour and matrix in a row become one draw.  No SPU and
no PPE vertex work is left for the walls; the SPUs keep the models,
particles, water and sky.

The budget panel's "GL verts" part shows how many polygons the RSX
transformed and in how many draws.  Options > Debug > World on RSX
switches back to the SPUs (to compare, or if a wall looks wrong); the
workload monitor's RSX line shows what it costs the GPU.  Without the
patch, or with SPU workers off, the world goes through the SPUs (or
the PPE) as before.

Models work the same way.  The first time a model is drawn in a map,
all its poses (the bytes the model file has: about 4 bytes per corner
and pose), its texture coordinates and its triangles are copied into
the same memory.  Each frame the PPE only writes one colour per corner
(the model's light by each corner's normal) and the RSX draws the whole
model in one draw, in the pose of the frame.  The budget panel shows
"N models by the RSX (M triangles)"; Options > Debug > Models on RSX
switches back to the SPUs.  Models drawn flat-shaded go the old way.

Model lighting: looking for the floor under a model through the map is
slow on the PPE, and what it finds only depends on where the model is.
It is kept per spot, so a model that doesn't move (torches, flames,
items, a monster standing still) only adds up its light styles again,
which still flicker as before.  The budget panel's "model light" line
shows how many lookups were kept and how many were done.


What is missing in this milestone
---------------------------------

- No network play: only the loopback driver (single player works).
- No stencil buffer (r_shadows draws plain shadows).
- Lightmaps need the multitexture path (the default); -nomtex draws the
  world without lightmaps.
- Only the 3D world's vertex work runs on the SPUs; game logic, sound
  and the GL layer's draw building stay on the PPE.


Files of the port
-----------------

    engine/h2shared/gl_ps3.c, gl_ps3.h   OpenGL 1.x subset on rsxkit
    engine/h2shared/gl_vidps3.c          GL video driver
    engine/h2shared/in_ps3.c             gamepad, on-screen keyboard (USB
                                         keyboard and mouse: off)
    engine/h2shared/ps3_input.h          its settings and hooks
    engine/h2shared/gl_ps3debug.c, .h    FPS counter, render budget,
                                         workload monitor
    engine/h2shared/gl_ps3xf.c, .h       vertex job kernel (SPU and PPU)
    engine/h2shared/gl_ps3spu.c, .h      SPU workers (spukit)
    engine/h2shared/spu/xform.c          the SPU program
    engine/h2shared/snd_ps3.c, .h        libaudio sound driver
    engine/h2shared/snd_vorbis_stb.c     OGG music (libs/stb_vorbis)
    engine/h2shared/snd_mp3_drmp3.c      MP3 music (libs/dr_mp3)
    engine/hexen2/sys_ps3.c              system layer, main()
    engine/hexen2/net_ps3.c              loopback-only network drivers
    engine/hexen2/Makefile.ps3           build and packaging
    engine/ps3test/                      host tests (see below)
    docs/PS3_PORTING_LESSONS.txt         what this port taught, for the next one
    common/arch_def.h, common/net_sys.h, engine/h2shared/glheader.h,
    engine/h2shared/snd_sys.c, snd_sys.h, sys.h, glquake.h, gl_draw.c,
    engine/hexen2/gl_rmisc.c, cl_parse.c, menu.c, menu.h, keys.c,
    gl_rmain.c, gl_rsurf.c, host_cmd.c, engine/h2shared/bgmusic.c,
    bgmusic.h, bgmnull_*.c, quakefs.c, quakefs.h, gl_screen.c, keys.h
                                                  small PLATFORM_PS3 hooks
    libs/stb_vorbis, libs/dr_mp3                  decoders, unmodified

The shared-file changes only take effect with -DPLATFORM_PS3; the other
ports build as before.


Host tests
----------

engine/ps3test builds on a normal PC with gcc, no PS3 toolchain:

    make RSXKIT=/path/to/rsxkit [SPUKIT=/path/to/spukit] test
                                       # 106 checks of gl_ps3.c, 111 with the
                                       # rsxkit patch (projection,
                                       # near clipping, culling, batching,
                                       # lightmap coordinates, filters,
                                       # texture formats and re-uploads,
                                       # read-back, underwater warp), 33 of
                                       # in_ps3.c (pad, default bindings,
                                       # look speed, on-screen keyboard)
                                       # and 56 with keyboard and mouse,
                                       # 32 of the render budget, its 3D
                                       # parts, the workload monitor and
                                       # changing the SPU worker count
                                       # (gl_ps3debug.c), 66 of the music
                                       # decoder thread (real threads,
                                       # under ThreadSanitizer),
                                       # 108/113 with 2 vertex workers,
                                       # 32 comparing the PPU path with
                                       # vertex jobs over random scenes,
                                       # and with SPUKIT 34 running the
                                       # SPU program itself with every DMA
                                       # checked (size, alignment, bounds)
    make RSXKIT=/path/to/rsxkit link   # whole PS3 build linked against mocks


How the GL layer works (for debugging)
--------------------------------------

gl_ps3.c transforms vertices on the PPU, clips against the near plane,
culls back faces and sends positions as a linear function of clip space,
so the RSX still interpolates with perspective correction and clips the
rest in hardware.  Draws are scissored to the GL viewport.  Textures live
in 64 MB of RSX-mapped main memory as RGBA8888, nearest unless the
texture's GL_TEXTURE_MAG_FILTER is GL_LINEAR; a texture updated while
the RSX may still read it moves to fresh memory and the old block is
freed after a fence.

The second texture unit (lightmaps): with the rsxkit patch above, its
coordinates go in a parallel array (rsxkit_vertices_st2), so polygons
with the same texture and lightmap block share a draw; the world's
texture chains are sorted by lightmap block for that.  Without it, rsxkit
vertices carry one coordinate pair, the lightmap's coordinates are
derived from the first unit's with a per-polygon scale and offset (exact
for Quake-family surfaces), and every lightmapped polygon is a draw.

Per vertex, colours are packed to bytes once per glColor call (a float
to integer conversion stalls the PPU), and each polygon corner is
transformed once.  The models (alias models) skip the per-vertex calls:
each strip or fan goes in with PS3GL_Prim, the byte coordinates turned
into floats through a table and each normal's colour worked out once
per model.  The world's polygons go in whole with PS3GL_PolyArray,
straight from the engine's own vertex arrays.  With SPU workers both
are written straight into the SPU records (dcbz claims each new cache
line of the record buffer, so the PPU doesn't fetch it from memory
first).

The PPU waits on every cache miss, so the engine's world code has a PS3
variant that fetches ahead: the BSP walk prefetches the child nodes, the
surfaces it is about to test and the surfaces of each visible leaf, and
skips frustum planes a node is already entirely inside (as the software
renderer does); the world's texture chains prefetch the next surface's
texture info and polygon while one is drawn.  A texture chain of the
world sets the state that doesn't change once instead of per polygon,
and binds each unit's texture only when it changes.  Water polygons go
in whole, the ripple computed with float sines.  glColor with the colour
already set costs nothing.  A draw state is built from the GL state
(textures, texture environment, blend, depth, alpha test, viewport)
only when that combination wasn't among the 8 last ones: state that
flips back and forth, as for each flame or lightning segment, comes
from that cache.  Lightmaps rebuilt for light styles and dynamic lights
(a lightning flash rebuilds many at once) avoid float conversions per
texel: the same values, computed with integers and per-column tables.  Draw state is rebuilt only when GL state really
changes; setting state to what it already is costs nothing.

If something renders wrongly, build with -DPS3GL_INCREMENTAL=0 added to
CPPFLAGS to rule out rsxkit's incremental constant uploads.
