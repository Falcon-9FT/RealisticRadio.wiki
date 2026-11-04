# Antenna Configuration

Two modules describe a part's antenna:

- **`ModuleRadioLink`**: the link to Earth and relays. It subclasses the stock `ModuleDataTransmitter` and replaces it.
- **`ModuleRadioAntenna`**: the antenna as a physical device: matching band, dish or whip, receive chain noise.

Stock antennas are described in `GameData/RealisticRadio/Antennas.cfg`; antennas from other mods are configured automatically
in `AntennasAuto.cfg`.

## ModuleRadioLink

| Field | Meaning |
|---|---|
| `frequencyMHz` | link frequency, MHz |
| `antennaGain` | gain, dBi |
| `transmitPower` | transmitter power, dBm (30 = 1 W, 40 = 10 W, 43 = 20 W, 46 = 40 W) |
| `beamwidth` | beamwidth, degrees; 360 is omnidirectional |
| `bandwidthMHz` | channel bandwidth, MHz, which sets the rate at full signal (see [[Data Rate and Modulation]]) |
| `isRelay` | relay |
| `DeployFxModules` | stock field: the link works only when the antenna is deployed |

If `frequencyMHz` is not set, the parameters are chosen automatically (see below).

## ModuleRadioAntenna

| Field | Meaning |
|---|---|
| `minFrequencyMHz`, `maxFrequencyMHz` | matching band (VSWR no more than 2); outside it the antenna works with losses |
| `dishDiameter` | dish diameter, m: gain and beam are calculated from frequency |
| `antennaGain`, `beamwidth` | gain and beam of a whip, helix or array |
| `noiseTemperature` | receive chain noise, K (150 K if unset) |
| `lnbDefaultMHz` | receive converter local oscillator (for SDR reception in RealisticRadioPlus); 0 means no converter |
| `kind` | type name for windows: plain text or a localization tag |

## Example

```
@PART[HighGainAntenna]:AFTER[Squad]
{
    -MODULE[ModuleDataTransmitter*],* {}
    -MODULE[ModuleAntennaFeed],* {}

    MODULE
    {
        name = ModuleRadioLink
        isRelay = false
        frequencyMHz = 8420
        antennaGain = 38
        transmitPower = 43
        beamwidth = 2.1
        bandwidthMHz = 2
        DeployFxModules = 0
    }

    MODULE
    {
        name = ModuleRadioAntenna
        kind = X dish 1.2 m
        minFrequencyMHz = 8400
        maxFrequencyMHz = 8500
        dishDiameter = 1.2
        noiseTemperature = 80
        lnbDefaultMHz = 7800
    }
}
```

The stock transmitter is removed along with the Near Future Exploration feed (`ModuleAntennaFeed`) that mod turns stock
transmitters into; otherwise the part would have two transmitters.

## Antennas from other mods

Antennas from other mods (Bluedog, Tantares, RN Soviet Probes, Tundra Exploration, HabTech2, ReStock+...) have only stock CommNet
parameters in their configs: type (direct, relay) and range "power". The patches in `AntennasAuto.cfg` run after all mods and:

1. turn the stock transmitter into `ModuleRadioLink`;
2. add `ModuleRadioAntenna` to the part.

Band and antenna type (whip, helix, phased array, dish) are guessed from the part name (S-Band, VHF, High Gain, Whip...), and dish
size and transmitter from the stock power. The numbers are plausible rather than from a datasheet. The result is written to
`GameData/RealisticRadio/PluginData/AntennaReport.txt`.

These are left alone and stay on the stock link calculation:
- built-in antennas (`antennaType = INTERNAL`);
- Near Future Exploration reflectors and feeds (`ModuleDataTransmitterFeedeable`), including NFEX's own antennas and antennas from
  other mods that NFEX has turned into feeds (for example, RemoteTech Redev Antennas). They still receive `ModuleRadioAntenna`;
- DMagic science dishes;
- parts whose transmitter is switched by B9PartSwitch.

To give another mod's antenna your own numbers, add a `ModuleRadioAntenna` block to it as in the example above: the automatic
patches leave a part that already has the module alone.

## Ground stations

The `DsnStations.cfg` format is described in [[Ground Stations]].
