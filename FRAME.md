# Quake VR Unleashed on Steam Frame

I'm building the upstream `next` branch at `0a1c7e6355`. It has the destruction code and The Destruction Yard. The executable runs on Linux ARM64 and talks to SteamVR through OpenXR and GLX.

## Playing

I use a native Steam shortcut to `quakevr.sh` with Steam Linux Runtime 4 ARM64. I set the VR flag and use `icon.png` from the package.

The launcher looks for `~/.local/share/QuakeVRUnleashed/Quake/id1/pak0.pak` and checks the usual Steam libraries. You can also run `./quakevr.sh --quake-dir "/path/to/Quake"` once. Keep your own PAKs and music in their original folders. The engine writes settings and saves under `$XDG_DATA_HOME/QuakeVRUnleashed/quakevr` (normally in `~/.local/share`). Use `--dry-run` to see the paths or `--flat` for the windowed engine.

First launch goes to VR Calibration. Pick **Try it out** on the main menu's **Dynamic destruction system** card for the yard. It turns destruction on for that scenario. For a campaign, the experimental switch is in **Advanced Settings > World > Destructible World**. I've left it off by default.

## Resolution

On a fresh profile I use SteamVR's recommended eye size, 1728 × 1728 on my Frame. The world can scale down to 80% on each axis (1382 × 1382). Menus and VR Calibration text stay at full resolution. The launcher leaves saved graphics settings alone.

I've turned off light shafts, dust motes and colour grading. Light shafts alone were taking about 18 ms per eye in the yard. The renderer picks simpler shaders for the effects in use and draws straight into the OpenXR images when it can. SteamVR can sample a smaller rectangle in each image when the resolution drops.

## Building

I cross-compile from Ubuntu with Clang and LLD 18, the GNU AArch64 cross toolchain (GCC 13), CMake and Ninja. I use an ARM64 development prefix with headers in `include`, shared libraries in `lib`, SDL2's CMake config and pkg-config files for OpenXR and Vorbisfile. The other dependencies are GL/GLX, X11, Vorbis and Ogg. I used the Khronos loader 1.1.63. The packaging script uses binutils, rsync and Python with Pillow.

From the checkout root, with `FRAME_SDK` set to that prefix's absolute path and `BUILD` set to an empty directory outside the checkout, I run

```sh
cmake -S . -B "$BUILD/out" -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=Misc/linux/frame/arm64.cmake -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_FLAGS_RELEASE="-O2 -DNDEBUG" -DCMAKE_CXX_FLAGS_RELEASE="-O2 -DNDEBUG" \
  -DCMAKE_SKIP_RPATH=ON -DCMAKE_DISABLE_FIND_PACKAGE_CURL=TRUE \
  -DQVR_GAME_UNITY=8 -DQVR_LINKER=default -DENABLE_USERDIRS=OFF \
  -DQVR_OPENXR=ON -DQVR_NO_TESTS=ON -DQVR_STEAM_FRAME=ON
cmake --build "$BUILD/out" -j3
bash Misc/linux/frame/package.sh "$BUILD/out" "$FRAME_SDK/lib/libopenxr_loader.so" "$BUILD/QuakeVRUnleashed"

```
