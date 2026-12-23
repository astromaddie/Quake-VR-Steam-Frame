# Quake VR Unleashed on Steam Frame

I'm building the upstream `next` branch at `0a1c7e6355`. It has the destruction code and The Destruction Yard. The executable runs on Linux ARM64 and talks to SteamVR through OpenXR and GLX.

## Playing

I use a native Steam shortcut to `quakevr.sh` with Steam Linux Runtime 4 ARM64. I set the VR flag and use `icon.png` from the package.

The launcher looks for `~/.local/share/QuakeVRUnleashed/Quake/id1/pak0.pak` and checks the usual Steam libraries. You can also run `./quakevr.sh --quake-dir "/path/to/Quake"` once. Keep your own PAKs and music in their original folders. The engine writes settings and saves under `$XDG_DATA_HOME/QuakeVRUnleashed/quakevr` (normally in `~/.local/share`). Use `--dry-run` to see the paths or `--flat` for the windowed engine.

First launch goes to VR Calibration. Pick **Try it out** on the main menu's **Dynamic destruction system** card for the yard. It turns destruction on for that scenario. For a campaign, the experimental switch is in **Advanced Settings > World > Destructible World**. I've left it off by default.

## Custom maps

**Download Maps** on the main menu opens the Map Library. It lists maps from Quaddicted and Slipseer and installs them over HTTPS while you keep playing. Mods with their own game code can't be installed, because Quake VR only runs its own. They're hidden in the plain list. A search shows them with the reason. Downloads are unpacked into `~/.local/share/QuakeVRUnleashed/qvr_addons`.

**Reinstall** swaps in a fresh copy of a map once all its files are there. The one you have stays playable until then, and it's kept if the download fails or the game closes halfway. Saves are kept in `quakevr`, so installing and uninstalling maps doesn't touch them.

To add a single map yourself, copy its `.bsp` (and its `.lit`, if it has one) into

```
~/.local/share/QuakeVRUnleashed/quakevr/maps/
```

It shows up under **Play Custom Map** after a restart, or you can type `map <name>` in the console. Capital letters in these file names are fine.

A map pack with its own folder goes beside `quakevr`, so its maps are in `~/.local/share/QuakeVRUnleashed/<pack>/maps/`. Add `-game <pack>` to the shortcut's launch options, or type `game <pack>` in the console. Use lower case for the folders and any textures, sounds and models in the pack, because Linux tells `Sound` from `sound`. A pack with its own `progs.dat` stops with a message when its map loads.

## Resolution

On a fresh profile I use SteamVR's recommended eye size, 1728 × 1728 on my Frame. The world can scale down to 80% on each axis (1382 × 1382). Menus and VR Calibration text stay at full resolution. The launcher leaves saved graphics settings alone.

I've turned off light shafts, dust motes and colour grading. Light shafts alone were taking about 18 ms per eye in the yard. The renderer picks simpler shaders for the effects in use and draws straight into the OpenXR images when it can. SteamVR can sample a smaller rectangle in each image when the resolution drops.

## Building

I cross-compile from Ubuntu with Clang and LLD 18, the GNU AArch64 cross toolchain (GCC 13), CMake and Ninja. I use an ARM64 development prefix with headers in `include`, shared libraries in `lib`, SDL2's CMake config and pkg-config files for OpenXR and Vorbisfile. The other dependencies are GL/GLX, X11, Vorbis, Ogg and libcurl. I used the Khronos loader 1.1.63. The packaging script uses binutils, rsync and Python with Pillow.

libcurl has to be the OpenSSL build, with `libcurl.so.4` and the `CURL_OPENSSL_4` symbol version. I use Ubuntu 24.04's arm64 `libcurl4-openssl-dev` and `libcurl4t64` 8.5.0 in the prefix. I don't put libcurl in the package. SteamOS on the Frame has 8.18.0 and Steam Linux Runtime 4 has 8.14.1, both with the same symbol version and their own certificates in `/etc/ssl/certs`. Certificates are always checked.

From the checkout root, with `FRAME_SDK` set to that prefix's absolute path and `BUILD` set to an empty directory outside the checkout, I run

```sh
cmake -S . -B "$BUILD/out" -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=Misc/linux/frame/arm64.cmake -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_FLAGS_RELEASE="-O2 -DNDEBUG" -DCMAKE_CXX_FLAGS_RELEASE="-O2 -DNDEBUG" \
  -DCMAKE_SKIP_RPATH=ON \
  -DQVR_GAME_UNITY=8 -DQVR_LINKER=default -DENABLE_USERDIRS=OFF \
  -DQVR_OPENXR=ON -DQVR_NO_TESTS=ON -DQVR_STEAM_FRAME=ON
cmake --build "$BUILD/out" -j3
bash Misc/linux/frame/package.sh "$BUILD/out" "$FRAME_SDK/lib/libopenxr_loader.so" "$BUILD/QuakeVRUnleashed"

```

CMake stops if it can't find libcurl, and the packaging script checks the engine is linked to it. The launcher turns off Ironwail's own add-on list, and this build skips the start-up check for new PC releases.
