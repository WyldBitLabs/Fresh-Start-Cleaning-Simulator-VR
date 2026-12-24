# Fresh Start Cleaning Simulator VR

**Unofficial OpenXR mod · 0.1.7 · Windows x64** · [Deutsch](README.de.md) · [Licenses and sources](THIRD_PARTY.md)

Spray dry grass with your right hand while looking around for the next pile of rubbish. The nozzle follows your controller independently of your gaze.

**[Download the all-in-one ZIP](https://github.com/WyldBitLabs/Fresh-Start-Cleaning-Simulator-VR/releases/download/v0.1.7-r2/FreshStartVR-0.1.7-Windows-x64-All-in-One.zip)** · [Installation](#installation) · [Touch controls](#touch-controls) · [VR settings](#vr-settings)

| Water jet | Inventory at the top | Inventory at the bottom |
|:---:|:---:|:---:|
| [![Spraying water in the tutorial](water.png)](water.png) | [![Clear view of the nozzle](hud-top.png)](hud-top.png) | [![Original lower inventory position](hud-bottom.png)](hud-bottom.png) |

*Single-eye previews from in-game tests with simulated tracking. Click an image to enlarge it.*

## Installation

Package revision 2 simplifies installation. If you already have 0.1.7 working, you can keep your current setup.

You need [Fresh Start Cleaning Simulator on Steam](https://store.steampowered.com/app/1856030/Fresh_Start_Cleaning_Simulator/), a working PC OpenXR runtime, a connected headset and motion controllers. **[FreshStartVR-0.1.7-Windows-x64-All-in-One.zip](https://github.com/WyldBitLabs/Fresh-Start-Cleaning-Simulator-VR/releases/download/v0.1.7-r2/FreshStartVR-0.1.7-Windows-x64-All-in-One.zip)** includes the VR mod, the OpenXR bridge, BepInEx 6 IL2CPP x64 (build 794) and its private .NET runtime. Leave Steam launch options empty. Use your existing installation.

1. Close the game. In Steam, right-click the game and choose **Manage → Browse local files**. Locate `Fresh Start.exe`. If you already have mods or Windows asks to replace files, stop and read **Existing mods** below.
2. Extract **all contents of the ZIP directly into that folder**. In Windows “Extract All”, select the folder containing the EXE as the destination. Check that `winhttp.dll`, `doorstop_config.ini`, `BepInEx` and `dotnet` are beside `Fresh Start.exe`. If they are inside an extra folder named after the ZIP, move its contents up one level.
3. Connect the headset to the PC, start your OpenXR runtime and click **Play** in Steam. Keep the game window in focus. You can play on this first launch.

**First launch** needs internet access and may take a few minutes. BepInEx automatically downloads the matching Unity base libraries from `unity.bepinex.dev` into `BepInEx/unity-libs` when missing. It generates `BepInEx/interop` locally. Let it finish. This may happen again after an update. If it stalls, check internet access and `BepInEx/LogOutput.log`. There is no separate loader download. Everything in `FreshStartVR-Docs` is documentation or source material. Leave the source archive packed.

**Existing mods** — Back up your loader files, plugins and configuration outside the game folder first. If you already run BepInEx 6 Unity IL2CPP **x64 build 794**, leave its files and settings in place. Move the old FreshStartVR plugin folder out of the game, then copy only `BepInEx/plugins/FreshStartVR/` from this ZIP to the same location in the game. Keep `FreshStartVR.dll`, `OpenXR.dll` and both notices together. Keep the ZIP for the rest of the notices. If you already have this working version, you can leave it installed. With a different loader, a different build or an unknown `winhttp.dll`, avoid merging or overwriting files. Follow the previous mod’s removal instructions before a clean installation.

**The menu appears on a virtual screen.** Point with your right controller and click with the right trigger. The game switches to stereo 3D when you take control. Pauses and cutscenes use the virtual screen again.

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
| Only the monitor shows the game | Check your active OpenXR runtime and headset connection. Press **F9** to retry. |
| View is off-center | Look straight ahead and click both sticks or press **F8**. |
| Image is upside down | **F2** flips the menu content. **F3** flips both eye images. |
| HUD blocks the view | Press **F10** to toggle the HUD. Hold **F4** for a temporary desktop preview. |

For a bug report, include your game build, headset, runtime, level and steps to reproduce. Remove personal paths before sharing excerpts from `BepInEx/LogOutput.log`.

**Desktop mode** — Press **F9** to toggle VR. To start on the monitor, close the game and set `Enabled = false` under `[Start]` in `BepInEx/config/at.local.freshstartvr.cfg`. To remove the mod, move the `FreshStartVR` folder out of `BepInEx/plugins` while the game is closed. Keep any shared loader files.

## Tested setup

- [Fresh Start Cleaning Simulator on Steam](https://store.steampowered.com/app/1856030/Fresh_Start_Cleaning_Simulator/), build `26044783`, Windows x64, Direct3D 11.
- Meta Quest 3, Touch controllers and Virtual Desktop with VDXR as the active OpenXR runtime.

Version **0.1.7** keeps each pair of eye images in sync with its head pose. This resolved the stepped motion when turning your head at the Alpine railway station on the tested setup. Other headsets, runtimes and controller layouts are untested. The tool is right-handed. There are no separate virtual hands or arms.

## Credits

[Fresh Start Cleaning Simulator](https://store.steampowered.com/app/1856030/Fresh_Start_Cleaning_Simulator/) is developed by Chicken Launcher. This independent fan mod is free. The game is sold separately.

[King-EJ](https://github.com/King-EJ) · [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) · [BepInEx](https://github.com/BepInEx/BepInEx) · [HarmonyX](https://github.com/BepInEx/HarmonyX)

Thanks to Astien for the OpenXR bridge. Its license permits free, non-commercial distribution with the license included. See `OpenXR_bridge_LICENSE.txt` in the plugin folder.

This package uses BepInEx and UnityDoorstop (LGPL 2.1) and Il2CppInterop (LGPL 3.0) as separate libraries. See [licenses and sources](THIRD_PARTY.md) for the full texts and corresponding source code.
