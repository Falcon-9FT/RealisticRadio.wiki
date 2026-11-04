# System Scale

Antenna and transmitter parameters in this mod are real (watts, metres, decibels). In a shrunken planetary system they would
reach as many times farther as the system is smaller than the real one. So free-space loss is calculated over the distance
multiplied by a scale factor `k`:

```
L_fs = 20·lg(d_game · k [km]) + 20·lg f[MHz] + 32.44
```

A signal from "Mars" in a shrunken system weakens just as it would from the real Mars.

## The factor

| System | How it is detected | k |
|---|---|---|
| Sol, `SystemScale = Real` | the `Sol_Configuration` node in `Sol-Configs/Sol-Configuration.cfg` | 1 |
| Sol, `SystemScale = Quarter` | same | 4 |
| Sol, `SystemScale = Stock` | same | 9 |
| Real Solar System | the `RealSolarSystem` assembly or `REALSOLARSYSTEM` node | 1 |
| stock Kerbol system | no planet pack | 10.6 (6371 km / 600 km) |
| unknown planet pack | Kopernicus present, pack not recognised | 10.6, with a warning |

Sol divides both body radii and orbital semi-major axes by its scale, so one factor is also correct for interplanetary
distances. If there is no `Sol_Configuration` node, the scale is looked up in its copies inside `PHYSICSGLOBALS` and
`Kopernicus`.

If the planet pack is not recognised, or Sol has an unclear `SystemScale` value, a window appears in the main menu after the
game loads: link calculations run at Kerbol scale.

## What is not scaled

Geometry (horizon, bodies on the path, pointing), Doppler shift and signal delay use in-game distances. Orbital periods are
also shorter in a shrunken system, so a stretched delay would be longer than in reality relative to the flight itself.

## Where to see it

The detected system and factor are written to the log (`[RealisticRadio] Масштаб системы: ...`) and shown in the Link tab
(«Линия связи»), for example: «Система: Sol (Quarter) - потери на трассе как на расстоянии в 4 раза больше» (System: Sol
(Quarter), path loss as over a distance 4 times greater).
