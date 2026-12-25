<p align="center"><img src="images/logo.png" width="160" alt="SGE logo"></p>
<h1 align="center">Sigeon Game Engine</h1>
<p align="center"><b>Create worlds. Build games. Push graphics further.</b></p>

![The editor](images/editor.png)

SGE is a native game engine for 64-bit Windows with its own editor, written in C++20 on DirectX 12. Build a scene, give it
behaviour in C++ or in visual scripts, press **F5** to play, and export a game that runs without the engine.

**Free to use, also for games you sell.** The engine itself is closed source; this repository holds the downloads, the news
and the place to report problems.

## Download

1. Open **Releases** on the right side of this page and download `SGE-1.0.0-win64.zip`.
2. Unpack the whole file into a folder of your own, for example `C:\SGE`.
3. Start `SGEEditor.exe`, choose **New project**, take a template and press **F5**.

Windows may show *Windows protected your PC*, because SGE has no paid signature. If the file comes from this page, choose
**More info > Run anyway**. The file `.sha256` next to the download lets you check that it arrived unchanged:

```powershell
Get-FileHash .\SGE-1.0.0-win64.zip
```

## What you need

| | |
|---|---|
| Windows | 10 (version 2004 or later) or 11, 64-bit |
| Graphics card | DirectX 12: GeForce 900, Radeon HD 7000, Intel HD 500 or newer |
| Memory | 8 GB, better 16 GB |
| For scripts in C++ | Visual Studio 2022 (latest update) or newer, or its Build Tools, with *Desktop development with C++* |

Games made with visual scripting need no Visual Studio. At the first start you choose **Performance**, **Balanced** or
**Power**, so SGE also suits low-end PCs.

## What is inside

- **Rendering:** physically based materials with a node editor, dynamic global illumination, reflections, volumetric fog and
  clouds, cascaded shadows, texture and model streaming, AMD FSR 3.1 and SGE's own upscaling
- **Worlds:** terrain with erosion, plants, rivers, roads, day and night, weather
- **Animation:** state machines, blend spaces, inverse kinematics, retargeting, cutscenes, film export
- **Physics:** rigid bodies, joints, character controller, vehicles
- **Gameplay:** C++ scripts with hot reload, visual scripting with breakpoints, prefabs, navigation, behaviour trees, particles
- **Interface, input and sound:** responsive layouts, languages, gamepads, buses, reverb zones, 3D sound
- **Export:** one command makes a tested game with its own name and icon, with encrypted data if you want
- **Plugins:** a public C++ interface with an example that uses every extension point

Ten templates and the sample game *Lantern Bay* are ready to play and to take apart.

| | |
|---|---|
| ![Lantern Bay](images/lantern-bay.png) | ![Open world](images/open-world.png) |
| ![Horror](images/horror.png) | ![Third-person adventure](images/adventure.png) |

## Good to know

- Ray tracing and mesh shaders are included, but were only tested with Microsoft's software device so far. HDR output was not
  tested on an HDR display.
- Multiplayer is a prototype for local networks: no matchmaking, no encryption, no protection against cheating.
- The download exports games in the configuration **Release**.
- NVIDIA DLSS and Intel XeSS are not included.

## Help and problems

**Help > Documentation** in the editor has 24 guides and a complete reference. Found a mistake? Open an **Issue** and say what
you did, what happened, and what **About > Copy system information** gives you.

## Licence

Free for private, educational and commercial use. Your games belong to you. The engine itself may not be changed, taken apart
or passed on; see [LICENSE.txt](LICENSE.txt). Components of other people are listed in
[ThirdPartyNotices.txt](ThirdPartyNotices.txt).
