# Fresh Start Cleaning Simulator VR 0.1.7 · Third-party software

[English installation guide](README.md) · [Deutsche Anleitung](README.de.md) · [Original files and SHA-256 values](ORIGINS.md)

**Weitergabe der kompletten ZIP** — Astiens OpenXR-Brücke darf ausschließlich kostenlos und nicht kommerziell weitergegeben und genutzt werden. Das schließt bezahlte Pakete und monetarisierte Inhalte aus. Lass bei einer erlaubten Weitergabe die ursprünglichen Texte im Plugin-Ordner, die Lizenzen und das Quellarchiv in `FreshStartVR-Docs` zusammen. Für die freien Bibliotheken gelten ihre jeweils eigenen Lizenzen. Die Bibliotheken sind separat austauschbar. Der Quellcode der drei LGPL-Projekte liegt in `Sources.tar.gz`. Für die Installation ist damit nichts zu tun.

**Redistribution** — This unofficial mod is free. The bridge permits only free, non-commercial use and redistribution. Preserve its license. Retain the accompanying copyright, attribution, license and source materials when passing on this package where permitted. Each component keeps its own terms. The bridge restrictions do not relicense independent libraries. No rights in the separately purchased game are granted here.

All file paths below refer to the contents of the [all-in-one ZIP](https://github.com/WyldBitLabs/Fresh-Start-Cleaning-Simulator-VR/releases/download/v0.1.7-r2/FreshStartVR-0.1.7-Windows-x64-All-in-One.zip).

## VR bridge

`BepInEx/plugins/FreshStartVR/OpenXR.dll` is Astien’s OpenXR bridge (© 2025 Astien), supplied unchanged through [King-EJ’s Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT/releases/tag/UNITY_VR_MOD_KIT). The exact asset ID is [853109570](https://api.github.com/repos/King-EJ/UNITY-VR-MOD-KIT/releases/assets/853109570). Only the bridge and its accompanying notice come from `Unity_VR_Mod_Kit/build_refs/bridges/`.

Read the **License for OpenXR.dll** section in `OpenXR_bridge_LICENSE.txt` beside the DLL. It excludes paid mods, paid bundles and monetized content. The entire original notice is supplied, together with the referenced `LICENSE-Bepinex.txt`. The latter contains LGPL 2.1. The build-specific loader license is also in `Licenses/BepInEx.txt`. References in the general notice to MousePI_VR, Unity assemblies, bHaptics, ViGEmBus or Newtonsoft.Json do not indicate that these are bundled.

The binary contains OpenXR loader identifiers. Supplemental notices for the [Khronos loader](https://github.com/KhronosGroup/OpenXR-SDK/blob/release-1.1.49/src/loader/loader_core.cpp) and JsonCpp are included in `Licenses/OpenXR.txt` (Apache 2.0) and `Licenses/OpenXR-jsoncpp.txt`. The loader credits include The Khronos Group Inc., Valve Corporation and LunarG, Inc. These are additional notices, not a claim about a specific embedded SDK revision or a replacement for Astien’s license. The PC headset runtime and system drivers are provided by the user.

## Loader and replaceable libraries

The files come from [BepInEx build 794 for Unity IL2CPP, Windows x64](https://builds.bepinex.dev/projects/bepinex_be/794/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.794%2B54792c7.zip). See the [build recipe](https://github.com/BepInEx/BepInEx/blob/54792c7c5050542a8ae33ff1b4039c49a1fcf99f/build/Program.cs) and [IL2CPP project](https://github.com/BepInEx/BepInEx/blob/54792c7c5050542a8ae33ff1b4039c49a1fcf99f/Runtimes/Unity/BepInEx.Unity.IL2CPP/BepInEx.Unity.IL2CPP.csproj). Only the runtime payload is installed. No original binary was changed.

| Library and version | Upstream revision | Applicable license in `Licenses/` |
|---|---|---|
| BepInEx 6.0.0-be.794 | [54792c7](https://github.com/BepInEx/BepInEx/tree/54792c7c5050542a8ae33ff1b4039c49a1fcf99f) | LGPL 2.1 · `BepInEx.txt` |
| UnityDoorstop 4.6.0, installed as `winhttp.dll` | [v4.6.0 at 1c3ece1](https://github.com/NeighTools/UnityDoorstop/tree/1c3ece1f1e6c20f4aa74d5402baabf8a0098d282) | LGPL 2.1 · `UnityDoorstop.txt` |
| Il2CppInterop 1.6.0-ci.1191 | [0d422e3](https://github.com/BepInEx/Il2CppInterop/tree/0d422e3339dc68af78ed8c34361f551bf91717b7) | LGPL 3.0 and accompanying GPL 3.0 · `Il2CppInterop.txt` |

These libraries are loaded from their own DLLs at run time. You may replace them with compatible builds in the same locations. No package term restricts modifying these libraries, modifying the combined work for your own use as provided by the LGPL, or reverse engineering to debug those modifications. The checksums are for verification only. The libraries are provided without warranty as detailed in their licenses.

### Corresponding source

`FreshStartVR-Docs/Sources.tar.gz` contains the unmodified source files, interfaces, build scripts and original licenses for all three revisions above. It is for developers. To inspect it, copy it into an empty working directory and run `tar -xf Sources.tar.gz` there. See `SOURCE-INDEX.txt` for hashes and the exact upstream paths of build references. The only omitted files are four precompiled external reference DLLs. No Unity or game assemblies are distributed. Use lawfully obtained matching references for development. These references are unnecessary for installing the mod.

- **BepInEx** — Place the three external Unity references listed in the index under `Runtimes/Unity/BepInEx.Unity.IL2CPP/lib/`. The project supplies `build.ps1`, the solution, NuGet settings and the build targets in `build/Program.cs`. Use the default compile target. The `MakeDist` target also fetches dependencies.
- **Il2CppInterop** — Supply the build reference `Il2CppInterop.Runtime/Libs/Il2Cppmscorlib.dll` as listed in the index. Use the SDK specified by `global.json` and the supplied solution or the Build target in `build.cake`.
- **UnityDoorstop** — The source includes the xmake configuration and build scripts. Use `build.ps1 -arch x64` on Windows with the upstream toolchain. Consult the included README for prerequisites.

## Runtime and dependencies

The local `dotnet/` directory is the [BepInEx Windows x64 runtime 6.0.7](https://github.com/BepInEx/dotnet-runtime/releases/tag/6.0.7). Its `.version` identifies [runtime commit 0ec02c8](https://github.com/dotnet/runtime/tree/0ec02c8c96e2eda06dc5b5edfdbdba0f36415082). See `runtime-commit-license.txt` (MIT), `runtime-be-commit.txt` (third-party notices at that commit), `runtime-be-notices.txt` (additional notices from the distribution tag) and `msquic.txt` under `Licenses/`. This copy is private to the loader. [Microsoft support for .NET 6 ended on 12 November 2024](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core).

The [interop manager](https://github.com/BepInEx/BepInEx/blob/54792c7c5050542a8ae33ff1b4039c49a1fcf99f/Runtimes/Unity/BepInEx.Unity.IL2CPP/Il2CppInteropManager.cs) obtains missing Unity base libraries from the configured server. The URL for the tested game build is `https://unity.bepinex.dev/libraries/2020.3.49.zip`. Those downloads and the locally generated interop assemblies are outside this distribution.

The following notices are in `Licenses/`. [ORIGINS.md](ORIGINS.md) identifies the original text for every file. Versions below follow the delivered assemblies and project files.

| Component | Terms and notice files |
|---|---|
| HarmonyX 2.10.2 and Harmony | MIT · `HarmonyX.txt`, `HarmonyX-Harmony.txt` |
| MonoMod RuntimeDetour and Utils 22.07.31.01, Common, Backports 1.1.2 and ILHelpers 1.1.0 | MIT · `MonoMod.txt`, `MonoMod.Common.txt`, `MonoMod.Backports.txt` (both helper packages at a1b82852b) |
| Mono.Cecil 0.11.4 including Rocks, Mdb and Pdb | MIT · `Mono.Cecil.txt`, `Mono.Cecil-pdb.txt` |
| UnityInjector console code in BepInEx, © Usagirei 2015 | MIT · `UnityInjector.txt` and retained source headers |
| Dobby 1.0.5 | Apache 2.0 · `Dobby.txt` |
| Cpp2IL 2022.1.0-development.1772, LibCpp2IL, StableNameDotNet and WasmDisassembler | MIT · `Cpp2IL.txt` |
| AsmResolver 6.0.1 with DotNet, PE and PE.File | MIT · `AsmResolver.txt` |
| AssetRipper.CIL 1.3.2 and Primitives 3.2.0 | MIT · `AssetRipper.CIL.txt`, `AssetRipper.Primitives.txt`, `AssetRipper.Primitives-uTinyRipper.txt` |
| Disarm 2022.1.0-master.117 and Iced 1.21.0 | MIT · `Disarm.txt`, `Iced.txt` |
| Gee.External.Capstone 2.3.2 and supplemental Capstone notice | MIT and BSD 3-clause · `Capstone.txt`, `Capstone-native.txt` |
| TerraFX.Interop.Windows 10.0.22621.2 | MIT and additional notices · `TerraFX.txt`, `TerraFX-notices.txt` |
| SemanticVersioning 2.0.2 | MIT · `SemanticVersioning.txt` |

`SHA256SUMS.txt` lists paths relative to the game directory for every file in the distribution except the checksum list itself.
