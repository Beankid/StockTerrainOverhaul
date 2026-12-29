# Stock Terrain Overhaul (Early Access)

Stock Terrain Overhaul is a mod that aims to improve KSP's terrain and heightmap by resculpting it by hand, using erosion tools, and procedural detail algorithms.

<img width="60%" alt="ea1_post_map" src="https://github.com/user-attachments/assets/7fef5400-cb47-4de3-b5b9-4fc2955b35fc" />

*Currently only applies to the area inside the red line*

## Install
1. Download and unzip `StockTerrainOverhaul-EA1.zip` from [Releases](../../releases/latest)
2. Place `StockTerrainOverhaul` into the KSP `GameData`
3. Optional: move `zNoEveCityOverlay.cfg` from the zip's `Optional` folder into KSP `GameData` to remove EVE's city textures and night lights (needs Module Manager).

## You need
- KSP 1.12.5, or 1.13 ([Retooled](https://ksp1retooled.github.io/), recommended since much of development and testing was on there)
- [BurstPQS](https://github.com/Phantomical/BurstPQS/releases/latest)
- [KSPBurst](https://github.com/KSPModdingLibs/KSPBurst/releases/latest)
- [Harmony](https://github.com/KSPModdingLibs/HarmonyKSP/releases/latest)
- [Parallax Continued](https://github.com/Gameslinx/Tessellation/releases/latest) is strongly recommended
- [Module Manager](https://github.com/sarbian/ModuleManager/releases/latest), for the optional city removal

These have requirements of their own, so installing them with CKAN is easiest (tick **KSPBurst Compiler** too).

## Notes
- It's early, so don't start a long save with it yet, and it can break existing saves.
- A good CPU is recommended.
- Low fps? Turn down Mesh detail in the STO window.
- You can switch it off, or turn snow off, from the STO button in game.

## Compatibility
**Compatible:**
- Parallax Continued
- Non-terrain visual mods like EVE, Volumetric Clouds, Scatterer etc.
- Planet packs that leave Kerbin alone, like OPM and MPE

**Not fully supported yet:**
- Kerbal Konstructs, untested (compatibility will be worked on)
- Rescales seemingly work but aren't fully supported yet, and minimal testing has been done.
- Mac and Linux, untested

**Not compatible:**
- Any mod that changes Kerbin's terrain


## Found a bug?
Open an [Issue](../../issues) with what happened, where you were, a screenshot and your `KSP.log` 

## Credits and licence
- Map is designed and sculpted by me, based on KSP's map and libnoise
- Some procedural detail methods were made by other people (open source and credited in the mod)
- No AI generated images or textures are present
- AI tools assisted with the development process

Free to play, all rights reserved. See `LICENSE.txt` in the download.
Future stable versions will be open sourced.

## Follow along / support
[Patreon (free to join)](https://www.patreon.com/Beankid)

[YouTube](https://www.youtube.com/@beankid3)

