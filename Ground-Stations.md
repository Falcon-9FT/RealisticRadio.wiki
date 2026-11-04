# Ground Stations

Stations are defined in `GameData/RealisticRadio/DsnStations.cfg`. Each antenna is a separate station: the DSN complex at
Goldstone has several antennas, and each points at its own spacecraft. Only stations on bodies that exist in the game are
active: Kerbin stations in the stock system, and Earth stations at the real antenna locations in Sol and Real Solar System.
If there are neither, stations are placed on the home planet.

## List

**Earth**, about 48 antennas:

| Network | Stations |
|---|---|
| NASA DSN | Goldstone DSS-14 (70 m), DSS-23..26 (34 m); Madrid DSS-63 (70 m), DSS-53..56, DSS-65 (34 m); Canberra DSS-43 (70 m), DSS-34..36 (34 m) |
| ESA ESTRACK | New Norcia DSA-1, DSA-4; Cebreros DSA-2; Malargüe DSA-3 (35 m) |
| Russia | Yevpatoria RT-70 and Pluton, Ussuriysk RT-70, Bear Lakes (64 m), Kalyazin TNA-1500, Pushchino RT-22 |
| NASA Near Space Network and others | Kennedy, Wallops, White Sands, Fairbanks, Hawaii, Santiago, Svalbard, Kiruna, Hartebeesthoek, Singapore, McMurdo |
| Other | Jodrell Bank, Betzdorf (SES), amateur stations |

**Kerbin** has its own network spaced 120° in longitude (KSC Main, Madrid DSN, Goldstone DSN), plus an amateur station and
the KSC observatory.

Sources: DSN handbook 810-005 (modules 101, 103, 104, 301), ESTRACK Facilities Manual, NASA Near Space Network handbook.

## Bands

A station hears only the frequencies of its feeds: a 70 m DSN antenna is deaf at VHF and UHF, so a spacecraft at 437 MHz is
received by amateur stations and by a radio telescope with a UHF feed.

| Designator | Band, MHz |
|---|---|
| VHF | 136-148 |
| UHF | 400-450 |
| L | 1670-1710 |
| S | 2200-2300 |
| C | 3700-4200 |
| X | 8400-8500 |
| Ku | 13700-15100 |
| K | 25500-27000 (near-space Ka) |
| Ka | 31800-32300 |

Commands go out in the paired band of the same range (for DSN: S 2110-2120 MHz for 2290-2300 downlink, X 7145-7190 for
8400-8450, Ka 34.2-34.7 GHz for 32 GHz). So a feed's transmitter reaches the spacecraft that feed can hear. If the station
receiving the data cannot transmit in the spacecraft's band, another station of the network sends the commands (see
[[CommNet and Routing]]).

## Format

```
REALISTIC_RADIO_DSN
{
    Station
    {
        name = Madrid DSS-63
        displayName = #my_station_madrid
        body = Earth
        lat = 40.43121
        lon = -4.24801
        altitude = 811
        diameter = 70
        noiseTemperature = 14
        receive = L 1628-1708, S, X 8200-8600
        transmit = X 20000
        noise = L 28, S 17
    }
}
```

| Field | Meaning |
|---|---|
| `name` | permanent station identifier, also the display name if `displayName` is not set |
| `displayName` | optional display name: a localization tag or plain text |
| `body` | body (`Earth`, `Kerbin`...) |
| `lat`, `lon` | coordinates, degrees |
| `altitude` | antenna height above sea level, m |
| `diameter` | dish diameter, m: gain and beam are calculated from frequency |
| `noiseTemperature` | receive chain noise, K (without sky) |
| `receive` | feeds: band designators, a custom band (`X 8200-8600`) or a custom range (`32cm 920-932`); if unset, S and X |
| `transmit` | command transmitters per band, W (`S 20000, X 20000`); `none` means receive only |
| `noise` | noise of individual feeds, K (`L 28, Ka 27`) |
| `minElevation` | the antenna does not go below this elevation, degrees |
| `slewRate` | slew rate, °/s (by default from the diameter: 70 m is 0.25, 34 m is 0.8) |
| `antenna` | `omni` or `yagi` instead of a dish, then `gain` (dBi) and `beamwidth` (°) |
| `ANTENNA { ... }` | several antennas of one station with the same fields, receiving together |

The `rtlPortBase`, `spyPortBase`, `sdr`, `rtlPort` and `spyPort` fields are used by the RealisticRadioPlus add-on (SDR
reception through stations).

Add new stations at the end of their planet's list, so the numbering of existing stations does not shift.
