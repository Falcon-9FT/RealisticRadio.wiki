# RealisticRadio

*[[Русская версия|Главная]]*

RealisticRadio replaces the stock communications model of Kerbal Space Program 1.12 with a radio link budget. Each hop,
whether between a vessel and a ground station or between two vessels, is decided by transmitter power, antennas, path
loss and receiver noise temperature. The resulting C/N0 selects a modulation and coding mode, and that mode gives the
data rate.

The in-game interface is currently in Russian. These pages give the English name of each control followed by the Russian
label you see in the game.

## Contents

**Getting started**
- [[Installation]]
- [[Mod Window]]

**Link model**
- [[Link Budget]]: the overall calculation
- [[Antennas]]: gain, radiation pattern, matching
- [[Signal Path]]: free space, diffraction on bodies, atmosphere, solar corona
- [[Receiver Noise]]: receive chain, sky, Sun and planets in the beam, atmosphere
- [[Data Rate and Modulation]]: modulation and coding modes, the lower limit of a link

**Network**
- [[Ground Stations]]: station list and the `DsnStations.cfg` format
- [[CommNet and Routing]]: how the calculation decides CommNet links
- [[System Scale]]: Sol, Real Solar System, Kerbol system

**Gameplay**
- [[Science Transmission]]
- [[Difficulty Levels]]

**For developers**
- [[Antenna Configuration]]: `Antennas.cfg`, the `ModuleRadioLink` and `ModuleRadioAntenna` modules, antennas from other
  mods

## Add-on

**RealisticRadioPlus** is a separate mod built on RealisticRadio: an emulated SDR receiver, mission control with a command
link, and a data network through relays. It requires this mod.
