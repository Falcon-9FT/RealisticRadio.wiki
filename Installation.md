# Installation

## Requirements

- Kerbal Space Program 1.12.x (built against 1.12.5)
- [ModuleManager](https://github.com/sarbian/ModuleManager) 4.2.x

## Installing

Copy the `GameData/RealisticRadio` folder from the archive into the game's `GameData` folder:

```
Kerbal Space Program/
  GameData/
    ModuleManager.4.2.3.dll
    RealisticRadio/
      RealisticRadio.dll
      Antennas.cfg
      AntennasAuto.cfg
      DsnStations.cfg
      Icons/
      Textures/
```

## Updating

Delete the old `GameData/RealisticRadio` folder and install the new one. Mod settings (window positions and so on) are
stored in `GameData/RealisticRadio/PluginData/Settings.cfg`: save that file before updating and put it back afterwards.

## Compatibility

| What | Support |
|---|---|
| Stock system | yes, Kerbol scale (see [[System Scale]]) |
| Sol (Real / Quarter / Stock) | yes, the scale is read from the Sol settings |
| Real Solar System | yes |
| Other planet packs | work; a warning at load, calculated at Kerbol scale |
| Antennas from other mods | configured automatically, except Near Future Exploration antennas (see [[Antenna Configuration]]) |
| RealAntennas, RemoteTech (plugin), CommNet Constellation | **incompatible**: they replace the CommNet network themselves |
| Kerbalism | not tested: it has its own communications and science transmission |
| RemoteTech parts without the plugin | work |

## Removing

Delete the `GameData/RealisticRadio` folder. Antenna parts lose this mod's modules, and KSP warns about that when loading
a save. Data waiting in the [[science transmission queue|Science Transmission]] is lost. Back up your saves first.
