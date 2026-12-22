# Fresh Start Cleaning Simulator VR

**Unofficial OpenXR mod** · Windows x64 · v0.1.7 · [Deutsch](README.de.md)

Keep spraying a patch of dry grass while you look around for the next pile of rubbish. The cleaning tool follows your right hand independently of your head. Pull the right trigger for water or hold the left one to vacuum.

**[Download the mod](https://github.com/WyldBitLabs/Fresh-Start-Cleaning-Simulator-VR/releases/tag/v0.1.7)** · [Installation](#installation) · [Touch controls](#touch-controls) · [VR settings](#vr-settings)

| Water jet | Inventory at the top | Inventory at the bottom |
|:---:|:---:|:---:|
| [![Spraying water in the tutorial](water.png)](water.png) | [![Clear view of the nozzle](hud-top.png)](hud-top.png) | [![Original lower inventory position](hud-bottom.png)](hud-bottom.png) |

*Single-eye previews from in-game tests with simulated tracking. Click an image to enlarge it.*

## Tested setup

- [Fresh Start Cleaning Simulator on Steam](https://store.steampowered.com/app/1856030/Fresh_Start_Cleaning_Simulator/), build `26044783`, Windows x64, Direct3D 11.
- Meta Quest 3, Touch controllers and Virtual Desktop with VDXR as the active OpenXR runtime.

Version **0.1.7** keeps each pair of eye images in sync with its head pose. This resolved the stepped motion when turning your head at the Alpine railway station on the tested setup. Other headsets, runtimes and controller layouts are untested. The tool is right-handed. There are no separate virtual hands or arms.

## Installation

You need the Steam game and **two ZIPs** for a clean install. The loader is a separate download.

1. Close the game. In Steam, right-click the game and choose **Manage → Browse local files**. Find `Fresh Start.exe`.
2. Download [BepInEx 6 for Unity IL2CPP, Windows x64, build 794](https://builds.bepinex.dev/projects/bepinex_be/794/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.794%2B54792c7.zip). Extract its contents beside `Fresh Start.exe`. The same folder should now contain `winhttp.dll`, `BepInEx` and `dotnet`. Launch the game once, wait for the main menu and quit. First launch needs internet access and may take a few minutes.
3. Download **FreshStartVR-0.1.7-Windows-x64.zip** from [Release assets](https://github.com/WyldBitLabs/Fresh-Start-Cleaning-Simulator-VR/releases/tag/v0.1.7). Skip GitHub’s automatic *Source code* archives. Open `Spielordner` inside the mod ZIP. Copy the **BepInEx** folder into the game directory, merging the folders.
4. Check that `FreshStartVR.dll` and `OpenXR.dll` sit together in `BepInEx/plugins/FreshStartVR/`. Connect your headset and controllers, start the game through Steam and keep the game window in focus.

**Already using BepInEx?** Back up your plugins and check the loader version first. With a compatible IL2CPP x64 setup, skip step 2 and copy just the `FreshStartVR` plugin folder into `BepInEx/plugins/`.

> **The menu is on a virtual screen.** Point with your right hand and click with the right trigger. The game switches to stereoscopic 3D when you take control. Pauses and cutscenes use the virtual screen again.

## Touch controls

| Input | Action |
|---|---|
| Right controller | Aim the tool or point at menu items |
| Right trigger / hold left trigger | Spray water / vacuum |
| Right grip / left grip | Interact / pause or go back |
| Left stick / click it | Move relative to your view / sprint |
| Right stick left or right | Turn |
| Right stick up or down | Place a sprinkler or an automatic vacuum when available |
| Tap and release the right stick | Open or close the skill tree |
| **B** when prompted / **A** during the flyover | Restore nature / skip the cutscene |
| **A** during play | Jump |
| **X** / **Y** | Scan / toggle quests |
| Hold right stick click and press **Y** | Toggle tutorial hints |
| Click both sticks together | Recenter your view |

In menus, point at a list and tilt the right stick up or down to scroll. You can also drag the scrollbar with the right trigger. If a prompt still says **N** or **Space**, use **B** to restore nature and then press **A** to skip the flyover.

## VR settings

Open **Settings → VR** next to Sound. Changes save automatically.

[![Snap turn, smooth turn, tool angle and HUD position](vr-settings.png)](vr-settings.png)

- **Turning** — choose snap turns from 5° to 90° or smooth turning from 30°/s to 360°/s.
- **Tool angle** — if the nozzle points too high, tap **Lower**. Each tap changes the angle by 1°. This leaves menu pointing unchanged.
- **VR HUD** — choose **Top** to keep the tool in view or **Bottom** for the original inventory and coin position.

## Troubleshooting

| Symptom | What to try |
|---|---|
| Only the monitor shows the game | Check your active OpenXR runtime and headset connection. Press **F9** to retry. For graphics backend issues, try the Steam launch option `-force-d3d11`. |
| View is off-center | Look straight ahead and click both sticks or press **F8**. |
| Image is upside down | **F2** flips the menu content. **F3** flips both eye images. |
| HUD blocks the view | Press **F10** to toggle the HUD. Hold **F4** for a temporary desktop preview. |

For a bug report, include your game build, headset, runtime, level and steps to reproduce. Remove personal paths before sharing excerpts from `BepInEx/LogOutput.log`.

**Desktop mode** — Press **F9** to toggle VR. To start on the monitor, close the game and set `Enabled = false` under `[Start]` in `BepInEx/config/at.local.freshstartvr.cfg`. To remove the mod, move the `FreshStartVR` folder out of `BepInEx/plugins` while the game is closed. Keep any shared loader files.

## Credits

[Fresh Start Cleaning Simulator](https://store.steampowered.com/app/1856030/Fresh_Start_Cleaning_Simulator/) is developed by Chicken Launcher. This independent fan mod is free. The game is sold separately.

[King-EJ](https://github.com/King-EJ) · [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) · [BepInEx](https://github.com/BepInEx/BepInEx) · [HarmonyX](https://github.com/BepInEx/HarmonyX)

Thanks to Astien for the OpenXR bridge. Its license permits free, non-commercial distribution with the license included. See `OpenXR_bridge_LICENSE.txt` in the plugin folder.
