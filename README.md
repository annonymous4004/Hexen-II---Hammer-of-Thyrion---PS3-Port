# Hexen II for PlayStation 3 — v1.0

The first release of a native PS3 port of **Hexen II**, based on Hammer of Thyrion (uHexen2 1.5.9) and built with the open PS3 SDK (PSL1GHT).

☕ **Support me on Ko-fi: https://ko-fi.com/vinnie1552**

## Highlights

- **Hexen II and Portal of Praevus.** The original game and the mission pack, with the Demoness playable.
- **Custom map packs.** Drop a pack into a `CUSTOM` folder and it appears under *Single Player > Custom Maps*, with its own saves. The Demoness is available there too when the pack supports her.
- **A renderer built for the hardware.**
  - The world and the models are transformed by the RSX itself.
  - Everything else runs on up to 5 SPUs.
  - Repeat light lookups for models are cached, which keeps the PPE free for the game.
- **720p** in original 4:3 or widescreen, scaled to fill the TV.
- **Gamepad controls made for the pad.**
  - An alt layer (hold or tap) doubles the number of actions.
  - Crouch can be held or toggled.
  - Quick save and load are in the pause menu.
  - Every button can be rebound.
- **Music** from ripped CD tracks (OGG/MP3/WAV) or the game's own MIDI songs. Music decoding runs on the PPE's second hardware thread.
- **Reorganised options menu:**
  - **Controls:** customize controls, look speed, always run, alt button, crouch, crosshair, chase mode.
  - **Video:** widescreen, upscale filter, VSync, brightness, screen size, text scale.
  - **Audio:** music and sound volume, music type.
  - **Debug:** FPS counter, render budget, and a PPE/SPU/RSX workload monitor.

## Installing

1. Install `hexen2-ps3-v1.0.pkg` on a PS3 that can run homebrew.
2. Copy your own game data. It is **not included**:
   ```
   /dev_hdd0/data-hb/hexen2/data1/pak0.pak
   /dev_hdd0/data-hb/hexen2/data1/pak1.pak
   /dev_hdd0/data-hb/hexen2/portals/...      (Portal of Praevus, optional)
   ```
   The game also looks in `/dev_hdd0/game/HEXEN2PS3/USRDIR`, `/dev_hdd0/hexen2` and the `hexen2` folder on a USB drive.
3. Optional: put music in `data1/music/` (`track02.ogg`, `track03.ogg`, ...).

Saves and `config.cfg` are written next to the data. If the game stops at start-up, look for `hexen2_error.txt` there.

## Default controls

| Button | Action | Button | Action |
|---|---|---|---|
| Left stick | move | Right stick | look |
| Cross | jump | Circle | crouch |
| Square | attack | R1 | attack |
| R2 | jump | L2 | use item |
| L1 | alt (tap on/off) | L3 | full inventory |
| D-pad left / right | inventory | R3 | centre view |
| Select | scores | Start | menu |
| Alt + R2 | crouch | Alt + d-pad left / right | previous / next weapon |

Always run and the crosshair are on by default. *Options > Defaults* restores this layout.

## Known limitations

- No network play (single player only).
- No stencil shadows (`r_shadows` draws plain shadows).
- Lightmaps need the multitexture path (the default).

## Building from source

You need ps3toolchain and PSL1GHT, plus rsxkit and spukit with the two patches in `docs/`. The tested versions are rsxkit `23f3524` and spukit `76cd155`.

```
git clone https://github.com/ricowp81/rsxkit.git
git clone https://github.com/ricowp81/spukit.git
cd rsxkit && git checkout 23f3524
git apply ../hexen2source-1.5.9/docs/rsxkit-st2-second-texcoords.patch
git apply ../hexen2source-1.5.9/docs/rsxkit-mesh-indexed-draws.patch
cd ../spukit && git checkout 76cd155
cd ../hexen2source-1.5.9/engine/hexen2
make -f Makefile.ps3 RSXKIT=$PWD/../../../rsxkit SPUKIT=$PWD/../../../spukit pkg
```

Full details are in [`docs/README.PS3`](docs/README.PS3). Notes for other PS3 projects are in [`docs/PS3_PORTING_LESSONS.txt`](docs/PS3_PORTING_LESSONS.txt).

## Credits

- [rsxkit](https://github.com/ricowp81/rsxkit) and [spukit](https://github.com/ricowp81/spukit) by ricowp81 (MIT): RSX drawing and SPU workers
- The ps3dev community: [ps3toolchain](https://github.com/ps3dev/ps3toolchain) and [PSL1GHT](https://github.com/ps3dev/PSL1GHT)
- [Hammer of Thyrion / uHexen2](http://uhexen2.sourceforge.net/) by O. Sezer and contributors
- Raven Software and id Software, for Hexen II and its source
- stb_vorbis (Sean Barrett), dr_mp3 (David Reid) and libtimidity, for the music

## AI disclosure

This port was developed with the help of an AI assistant (Claude, by Anthropic). Most of the PS3-specific code, the tests and the documentation were written by the AI. The maintainer directed the work, tested every build and decided what went into the release. The host tests in `engine/ps3test` check the GL layer, the SPU jobs, input and the lighting cache on a PC. Please report problems as issues.

## Support

If you enjoy the port, you can support it on Ko-fi: **https://ko-fi.com/vinnie1552**

---

Licensed under the GNU GPL v2 or later, as uHexen2. Not affiliated with Sony Interactive Entertainment, Raven Software, id Software or Activision.
