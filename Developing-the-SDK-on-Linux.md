# WARNING!!

**There's currently a [bug](https://bugs.winehq.org/show_bug.cgi?id=60247) in latest wine (11.11 or newer) that will crash your game if you're focused on the external console window while the game starts up. Simply click away onto another window until this is resolved.**

# WARNING!!

---

The SDK can be developed on Linux and cross-compiled to Windows. There are some caveats to this, as explained below.

## 1. Requirements

Make sure [Nix](https://nixos.org/download/) (the package manager) is installed, and support for [flakes](https://nixos.wiki/wiki/Flakes) is enabled (this usually involves modifying your `nix.conf`, or adding a setting to your config if you're already on NixOS).

For debugging, only CLion has been tested against, so you'll need that as well if you intend to debug.

## 2. Create the `CMakeUserPresets.json` file.

Create a `CMakeUserPresets.json` file that points to your game's installation directory. Two sample preset files are provided in this repository as `CMakeUserPreses.json-epic_sample` and `CMakeUserPresets.json-steam_sample` for Epic Games Store and Steam users respectively. Copy one of these files to `CMakeUserPresets.json`, open it, and ensure that `GAME_INSTALL_PATH` is pointing to the directory where your game is installed.

Since you're cross-compiling, you will also need to make sure that the `inherits` configurations point to `x64-Debug-Cross` and `x64-Release-Cross` (notice the `-Cross`). 

## 3. Enter a nix shell and download dependencies

Nix is used to provide all the tools and the environment required to build the project.

To enter the development shell, run `nix develop` inside the project directory.

After you've entered the shell, run `./cmake/scripts/fetch-xwin.sh` to download the required dependencies.

## 4. Open the project with CLion

From inside your nix shell, run CLion (e.g. by running `~/.local/share/JetBrains/Toolbox/apps/clion/bin/clion` if you have a JetBrains Toolbox based setup). Keep in mind that if there's another instance of CLion running, you might need to close it first.

The, open the project directory inside CLion. After opening the project, you might get prompted to select which profiles you want to use. Select the `Debug` profile and disable it, and then enable the two `Install` profiles.

If you don't get prompted, you'll find those under `File > Settings > Build, Execution, Deployment > CMake`.

![Disable the Debug profile in the Open Project Wizard](https://i.nofate.me/9hNPUJP5x1Igt0rPLDHNlLN.png)

![CMake Profiles Screen](https://i.nofate.me/NG5pg8i9GNueoxfN0PES0mi.png)

## 5. Installing the built mod and debugging

This is a bit finicky, or at least I haven't figured out a better way to do this at the moment.

To install the mod files after building and launch the game, select either the `Linux (Heroic)` or `Linux (Steam)` configuration (depending on where you own the game), and run as per usual.

![The linux configurations](https://github.com/user-attachments/assets/150cfdab-c31a-43bd-93ae-940a8271529c)

However, you will not be able to debug directly like this by pressing the Debug button. What you have to do instead is launch the game first (using the Play button), and the use the `Attach to process` option (Ctrl+Alt+5) to attach to it while it's running. Make sure that `ZHMSdk GDB` is selected when you do, or otherwise select it manually.

![Select the ZHMSdk GDB option](https://github.com/user-attachments/assets/25fdf853-db21-4d00-9069-394ce2ecfe68)

Good luck 47!