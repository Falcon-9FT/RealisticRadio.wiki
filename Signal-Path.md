# Signal Path

Path loss has four components: free space, diffraction on bodies, atmosphere and solar corona.

## Free space

```
L_fs = 20·lg d[km] + 20·lg f[MHz] + 32.44  (dB)
```

`d` is the distance multiplied by the system scale factor (see [[System Scale]]): antenna and transmitter parameters are
real, so attenuation is calculated over the real distance.

## Bodies on the path: diffraction

Every body in the system is treated as a sphere. For a line `a-b`, the point of the segment closest to the body's centre is
found. If it lies between the ends, the mod calculates how far the line passes below the surface (`h`, negative when above)
and the Fresnel-Kirchhoff parameter:

```
ν = h·√( 2/λ · (1/d₁ + 1/d₂) )
```

where `d₁` and `d₂` are the distances from that point to the ends of the line. The loss follows the **ITU-R P.526**
approximation for a knife edge:

```
J(ν) = 6.9 + 20·lg( √((ν − 0.1)² + 1) + ν − 0.1 )   for ν > −0.78, otherwise 0
```

The bulge of a planet is a rounded obstacle, and the signal fades faster behind it, so `8·ν` dB is added to `J(ν)` when
`ν > 0`. If the loss on any body reaches 60 dB, the line counts as blocked by that body.

For a body with a link end on its surface, the sphere radius uses the terrain height under that end (for two ends on one
body, the lower of them), and a ground antenna stands 20 m above the ground. So near the horizon the signal does not cut off
abruptly but fades over a few degrees. Individual hills and mountains are not modelled here, only the sphere of the body.

## Atmosphere

For a link end on the surface of a body with an atmosphere (a ground station, a landed vessel), clear-sky atmospheric
absorption applies. Zenith attenuation at the surface at Earth pressure:

| Frequency | below 3 GHz | 3-10 GHz | 10-18 GHz | 18-28 GHz | 28-40 GHz | above 40 GHz |
|---|---|---|---|---|---|---|
| Zenith attenuation, dB | 0.035 | 0.045 | 0.07 | 0.20 | 0.13 | 0.3 |

The peak near 22 GHz is the water vapour absorption line. Attenuation scales with the ratio of surface pressure to Earth's
(101.325 kPa) and is multiplied by the Kasten-Young airmass:

```
AM(e) = 1 / ( sin e + 0.50572·(e + 6.07995°)^−1.6364 )
```

where `e` is the elevation angle. At the zenith `AM = 1`; at the horizon it is about 38.

The atmosphere also emits as well as absorbs, which is a component of receiver noise: see [[Receiver Noise]].

## Solar corona

When the beam passes close to the Sun, coronal plasma degrades the signal (scintillation and spectral broadening). The mod
models this as extra attenuation by the closest approach `ρ` of the line to the centre of the Sun, in solar radii:

```
ρ_max = 12·√(8420 / f[MHz])
L_corona = 60·x²,   x = (ρ_max − ρ) / (ρ_max − 1),   for 1 < ρ < ρ_max
```

In X-band the corona matters within 12 solar radii, in S-band within about 23, and the zone is smaller at higher frequencies.
A line through the Sun's disk (`ρ ≤ 1`) is blocked.

[[/images/en/corona.svg|alt=Attenuation in the solar corona for S, X and Ka bands]]

This is why higher frequencies help near solar conjunction: a Ka-band link survives a geometry where S-band loses tens of
decibels.
