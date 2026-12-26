# Sonic Spinball recompiled

A PC port of Sonic Spinball (Genesis, USA), built by translating the 68000 code
in **your own ROM** into C. No game data is included in the source; the ROM is
read at run time. Because a built program contains code translated from the ROM,
do not share builds (share the source folder instead).

## Playing (Windows)

1. Put these together in one folder: `spinball.exe`, `spinball.ini`, and your
   **unzipped** USA ROM (`Sonic Spinball (USA).md`).
2. For the second soundtrack, put the prototype ROM in the same folder
   (or drag it onto the window).
3. Run `spinball.exe`.

| Keyboard | Gamepad | Action |
|---|---|---|
| Arrows | D-pad / left stick | Move |
| Z, X, C or Space | X, A, B | Genesis A, B, C |
| Enter | Start | Start / pause |
| F1 | | Swap soundtrack (retail / prototype) |
| F2 | | Widescreen on/off |
| F3 | | CPU speed 100% / 200% / 500% |
| F4 | | Drop dash on/off |
| F5 | | Reset |
| F11 | | Fullscreen |
| Esc | | Quit |

**Drop dash** (walking sections): jump, let go, press jump again and hold it
until you land.

## What the features do

- **Widescreen (398x224):** extra level columns come from the game's own level
  maps, and objects are kept visible out to the new edges. At level edges the
  view slides so no blank strip appears. Menus and other non-level screens stay
  4:3. The status bar is stretched.
- **500% CPU:** removes slowdown. In a scripted Toxic Caves test the game
  finished 1618 of 1800 frames in time at 100%, and 1800 of 1800 at 500%.
  Game speed, video timing and sound are unchanged.
- **Prototype soundtrack:** the Sept 17 1993 prototype has the same sound driver,
  instruments and samples; 19 of the 126 sequences (music and effects) differ.
  Other prototypes with the same GEMS start-up code may also work (untested).
- **Bug fixes:**
  - Losing your last ball to certain hazards no longer wraps the count to 255.
  - Slowdown is removed (by the overclock).
  - In widescreen, the sprites-per-line limit is doubled.

## Building (Linux, macOS, or MSYS2 on Windows)

Needs a C compiler, Python 3 and SDL2 (`libsdl2-dev`, `brew install sdl2`, or
`mingw-w64-x86_64-SDL2`). `pip install capstone` is optional and adds the
original assembly as comments in the generated C.

    ./build.sh "path/to/Sonic Spinball (USA).md"
    build/spinball "path/to/Sonic Spinball (USA).md"

`build-windows.sh` cross-compiles the .exe from Linux. Only Linux and the Windows
cross-build (run under Wine) have been tested.

## How it works

`recomp/recompile.py` turns the ROM's code into C in `build/gen/`. `src/` is the
Genesis hardware (video, input, Z80, YM2612, PSG) and the enhancements. If the
game ever jumps somewhere the recompiler missed, an interpreter runs that code,
so it keeps working.

## Testing

- `tests/run_fuzz.sh`: every valid 68000 opcode, translated and compared with the
  Musashi emulator on random register states.
- `tests/run_features.sh ROM`: the lives fix, the rewritten visibility routines
  against the originals, function replacement, and the slowdown measurement.
- `tests/soak.py ROM`: random input on all four levels; also records missed code.

## Limits

- Levels 2-4 were tested by forcing the level number, not by playing through.
  Bosses, bonus stages, the ending and two-player mode have had no real testing.
- Nobody has played this by hand yet; testing was automated with screenshots,
  and audio was checked by measurement, not by ear.
- Video and sound timing are approximate (line-based), not cycle-exact.
- No save states.

## Credits

Musashi 68000 (Karl Stenerud, MIT), z80 (superzazu, MIT), Nuked OPN2
(Alexey Khokholov, LGPL 2.1), SDL2 (zlib).
