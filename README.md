# Amiga pocket player

A web page that plays Amiga WHDLoad games (`.lha`) in the browser, with touch controls for iPhone and iPad.

Choose your own game file on the page and tap **Play**. Files stay on your device. No games or commercial ROMs are included; the core's built-in AROS ROM is used unless you add a Kickstart 3.1 (A1200) ROM.

## Run locally

    python3 -m http.server 8000

Then open http://localhost:8000.

## Software and source

- `ejs/`: [EmulatorJS](https://github.com/EmulatorJS/EmulatorJS) 4.2.3, GPL-3.0, unmodified.
- `core/`: the PUAE core, rebuilt with emsdk 3.1.74 because the prebuilt 4.2.3 core crashes on WHDLoad files. Licence in `core/LICENSE.txt`. Built from:
  - [EmulatorJS/libretro-uae](https://github.com/EmulatorJS/libretro-uae) at `063af5822129135c51b42c50522b71c8a01797dc`
  - [EmulatorJS/RetroArch](https://github.com/EmulatorJS/RetroArch) at `12076775af6db24b7bfb808a3ced3a760adeab63`

### Rebuilding the core

In `libretro-uae`:

    emmake make -f Makefile platform=emscripten EMULATORJS_LEGACY=1

Copy `puae_libretro_emscripten.bc` to `RetroArch/libretro_emscripten.a`, then in `RetroArch`:

    emmake make -f Makefile.emscripten HAVE_CHD=1 PTHREAD=0 ASYNC=1 WASM=1 HAVE_OPENGLES3=0 STACK_MEMORY=8388608 HEAP_MEMORY=268435456 TARGET=puae_libretro.js

`ASYNC=1` is required: without it the emulator stops after a few frames.
