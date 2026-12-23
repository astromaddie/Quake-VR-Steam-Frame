# Quake VR Unleashed for Steam Frame

This is my native Steam Frame build of [Vittorio Romeo’s Quake VR Unleashed](https://github.com/vittorioromeo/quakevr), based on [Ironwail](https://github.com/andrei-drexler/ironwail). I use OpenXR, SteamVR and a desktop GL context. I tested VR Calibration, E1M1 and the Destruction Yard. Menus stay at the recommended eye size. The world can drop to 80% per axis during busy scenes.

## Install on Steam Frame

Extract the [install ZIP](https://github.com/astromaddie/Quake-VR-Steam-Frame/releases/tag/v0.2.0) on the headset. Exit Steam fully, open a terminal in the extracted folder and run

```sh
bash install-quakevrunleashed.sh
```

Install Quake in Steam or put your own `id1/pak0.pak` and `id1/pak1.pak` under `~/.local/share/QuakeVRUnleashed/Quake`. The installer downloads the pinned Quake VR source archive and checks each mod file. Allow space for the mod and a large download.

Start **Quake VR Unleashed** from Steam and follow VR Calibration. Pick **Try it out** on the dynamic destruction card to visit the yard. Campaign destruction is experimental and starts off. Saves and settings live in `~/.local/share/QuakeVRUnleashed/quakevr`.

For a custom game location, run `~/Games/QuakeVRUnleashed/quakevr.sh --quake-dir "/path/to/Quake" --dry-run` to check the path. Remove `--dry-run` to start with that location.

The installer uses Python 3.11 or newer. It adds a VR shortcut to each local Steam profile and backs up changed files beside the originals. Start Steam again after installation. Use `--check` to verify the extracted ZIP or `--no-shortcut` to add the printed path and compatibility tool yourself. For an offline install, pass `--source /path/to/archive.tar.gz` with the [pinned source archive](https://codeload.github.com/vittorioromeo/quakevr/tar.gz/0a1c7e63550749c19650de2ef8c137906bee88e1).

Run the installer again to update. It keeps the previous program beside `~/Games/QuakeVRUnleashed`. To uninstall, remove the shortcut and that program directory. Keep the separate data and save folders.

## Custom maps

Pick **Download Maps** on the main menu to browse the maps on Quaddicted and Slipseer. They download while you keep playing, and **Play** starts them once they're in. Mods with their own game code can't be installed, because Quake VR only runs its own. If you search for one, it says so.

To add a map yourself, put its `.bsp` in `~/.local/share/QuakeVRUnleashed/quakevr/maps` and restart the game. You'll find it under **Play Custom Map**. [FRAME.md](FRAME.md#custom-maps) covers map packs and reinstalling.

## Source

The preparation script fetches [the pinned upstream revision](https://github.com/vittorioromeo/quakevr/tree/0a1c7e63550749c19650de2ef8c137906bee88e1) into a new directory and applies the Frame changes. It leaves existing checkouts alone.

```sh
python3 prepare-source.py source
cd source
```

See [the ARM64 build](FRAME.md#building), the [GPLv2 license](LICENSE.txt) and [upstream credits](https://github.com/vittorioromeo/quakevr/blob/0a1c7e63550749c19650de2ef8c137906bee88e1/docs/vr-port/CREDITS.md). The port uses the [Khronos OpenXR loader 1.1.63](https://github.com/KhronosGroup/OpenXR-SDK/releases/tag/release-1.1.63).
