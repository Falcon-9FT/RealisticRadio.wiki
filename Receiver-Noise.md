# Receiver Noise

The noise temperature of the receiving system has four components:

```
T_sys = T_rx + T_sky + T_bodies + T_atm
```

## Receive chain

The receive chain's own noise (amplifier, feed), set on the antenna or station:

| Receiver | T_rx |
|---|---|
| DSN stations (cryogenic amplifiers) | 14-25 K |
| small near-space stations | tens of K |
| vessel, if not set | 150 K |

Stations can set noise separately per feed (`noise = L 28, Ka 27`, see [[Ground Stations]]).

## Sky

Galactic background and the cosmic microwave background:

```
T_sky = 60·λ^2.55 + 2.7 K     (λ in metres)
```

At VHF the galactic background gives hundreds of kelvin; at microwave frequencies it is close to zero.

## Bodies in the beam

The Sun and planets within the antenna pattern add their brightness temperature, weighted by the share the antenna collects.

**Brightness temperature:**
- Sun (quiet): `T = 5672·λ[mm]^0.24517` K, from DSN handbook 810-005, module 105. That is about 19,000 K in S-band,
  13,600 K in X-band and 10,000 K in Ka-band.
- Planets and moons: the atmospheric temperature at the surface, or without an atmosphere the equilibrium temperature
  `T = (F·(1 − A) / 4σ)^¼`, where `F` is the solar flux at the orbit's semi-major axis and `A` is the body's albedo.

**Share collected by the antenna:**
- an omnidirectional antenna sees the whole sphere equally, so the share is the body's solid angle divided by 4π;
- a directional antenna: a body wider than the beam and at its centre gives its full temperature; a body smaller than the
  beam gives the share of its area in the beam; a body off axis is attenuated by the ITU-R F.699 pattern (see [[Antennas]]).

The body a ground antenna stands on is not included: its heat is already part of the receive chain noise.

Examples: a 70 m dish pointed 0.5° from the Sun in X-band picks up about 39 K; an omnidirectional antenna in low Earth orbit
gets about 66 K from Earth.

## Atmosphere

The atmosphere above a ground antenna emits as much as it absorbs:

```
T_atm = 275·(1 − 10^(−L_atm/10)) K
```

where `L_atm` is the absorption along the beam (see [[Signal Path]]). In X-band this is about 3 K at the zenith, 15 K at
10° elevation and about 90 K at the horizon.

[[/images/en/atmosphere.svg|alt=Atmospheric noise against elevation for S, X and K bands]]

For a DSN receiver with 14-20 K of its own noise, the X-band atmosphere roughly doubles `T_sys` at 10° elevation and
multiplies it several times at the horizon; in K-band (22 GHz water vapour line) the effect is stronger still. So a low
elevation costs decibels even with nothing in the way.

## Result

The Link tab («Линия связи») breaks down the noise of each hop: receive chain + sky + bodies in the beam + atmosphere = T_sys.
The figure of merit of the receiving system is shown as `G/T = G_rx − L_feed − 10·lg T_sys` (dB/K).
