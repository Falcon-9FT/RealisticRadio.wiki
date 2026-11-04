# Antennas

## Gain

For a parabolic antenna, gain and beamwidth follow from the diameter `D` and the wavelength `λ`:

```
G = η·(π·D/λ)²,   η = 0.55
θ₃dB ≈ 70·λ/D  (degrees)
```

The same dish has more gain and a narrower beam at a higher frequency: a 70 m antenna gives about 62 dBi in S-band
(2.25 GHz) and about 73 dBi in X-band (8.42 GHz). For whips, helices and arrays, gain and beamwidth are set as numbers in
the config. If only the gain is known, beamwidth is estimated as `θ ≈ √(41253 / G)`.

## Omnidirectional and directional antennas

The higher the gain, the narrower the beam, because gain comes from concentrating energy in one direction. This gives two
classes of antenna that behave differently in the game.

### Omnidirectional: whips, dipoles, turnstiles

- 360° beam, 1.5-3 dBi gain (a quarter-wave whip has 2.15 dBi).
- **No pointing loss**: the link does not depend on vessel orientation. The vessel can spin, tumble or sit on a surface at
  any angle.
- Low gain means short range: a ⌀1.2 m X-band dish has 36 dB more gain than a whip, which, all else being equal, is 60
  times the range.
- Noise: the antenna sees the whole sphere. Bodies enter the noise by solid angle: from low orbit, Earth fills almost half
  the sky and adds about 66 K. At VHF there is also strong galactic background (hundreds of kelvin).

### Directional: helices, Yagi-Uda, medium-gain antennas, phased arrays, dishes

- The beam ranges from tens of degrees (helix, about 51°) to a fraction of a degree (a ⌀2.5 m X-band dish, about 1°).
- **The antenna axis is the part axis.** If the direction to the station or relay moves off that axis, gain drops according
  to the F.699 pattern (below). The vessel has to be turned with its antenna towards the target, for example with SAS modes.
- **Tracking.** The antenna menu has a Tracking toggle («Сопровождение»), switching between along the part axis («по оси
  детали») and following the target («следит за целью»). Tracking stands for a gimbal mount: the antenna holds the target
  itself, with no pointing loss.
- For a vessel in the background (not loaded) the orientation is unknown, so the antenna is treated as pointed.
- Noise: only bodies in the beam count fully; bodies off to the side are attenuated by the pattern. The Sun inside the beam
  adds thousands of kelvin, so near solar conjunction a link suffers from both noise and the corona (see [[Receiver Noise]],
  [[Signal Path]]).

[[/images/en/pattern.svg|alt=Radiation patterns of a whip, a helix, a dish and a DSN antenna]]

The chart shows off-axis gain for four antennas. The whip is the same in every direction. The helix loses 3 dB at the edge
of its 51° beam. The ⌀1.2 m X-band dish (38 dBi) loses 3 dB just 1° off axis and more than 25 dB at 10°. The 34 m DSN
antenna in S-band has a 0.27° beam.

### Antenna types from other mods

Antennas from other mods are configured by part name (see [[Antenna Configuration]]):

| Type | Gain | Beam | Link transmitter |
|---|---|---|---|
| Whip (whip, stub) | 2.15 dBi | 360° | 1 W below 1 GHz, 2 W above |
| Omnidirectional (LGA, dipole, monopole, turnstile, discone...) | 3 dBi | 360° | 1 W below 1 GHz, 2 W above |
| Yagi-Uda | 10 dBi | 64° | 5 W |
| Helix | 12 dBi | 51° | 5 W |
| Medium gain (MGA) | 14 dBi | 41° | 5 W |
| Phased array | by size, 0.2-8 m | from frequency | 10 W |
| Dish | by size, 0.3-30 m | from frequency | 10-100 W by stock "power" |

## Radiation pattern and pointing

The loss when the other end is `θ` off the antenna axis follows the **ITU-R F.699** reference pattern:

- main lobe: `G(θ) = G_max − 2.5·10⁻³·(D/λ·θ)²` (3 dB at the beam edge);
- first sidelobe plateau: `G₁ = 2 + 15·lg(D/λ)`;
- sidelobe envelope: `32 − 25·lg θ` (for small antennas, `52 − 10·lg(D/λ) − 25·lg θ`);
- back level: −10 dBi for large antennas; for small ones, no closer than 15 dB to the maximum.

`D/λ` is recovered from the beamwidth: `D/λ ≈ 70 / θ₃dB`. Omnidirectional antennas (360° beam) receive equally from all
sides.

[[/images/en/pattern-polar.svg|alt=Polar radiation pattern per ITU-R F.699 for a whip, a helix and two dishes]]

On the polar chart the antenna axis points up and distance from the centre is gain in dBi. The main lobe of the ⌀1.2 m X-band
dish (38 dBi, 2°) is barely visible in width: 1° off axis it has already lost 3 dB. Next come the first sidelobe plateau and
the sidelobe envelope, and behind the dish is the back level. F.699 defines an envelope: a real pattern consists of separate
lobes and nulls beneath it. For a link calculation, the envelope is a conservative worst case for interference and a fair
estimate for pointing loss.

A vessel's directional antenna points along the part axis. A ground antenna points at the vessel; it does not go below its
minimum elevation (`minElevation`), so a vessel near the horizon is received at the edge of the beam, with the corresponding
loss.

## Matching and bandwidth

The antenna is matched to a 50 Ω feed line in the band `[f_min, f_max]` (VSWR no more than 2 at the edges). Outside the band
the reactance grows and part of the power is reflected; the mismatch loss is the same for receive and transmit.

### Model

The antenna is a resonant circuit with a centre frequency and a quality factor set by its band:

```
f₀ = √(f_min · f_max)
b  = (f_max − f_min) / f₀             relative bandwidth
Q  = 1 / (b·√2)                       for a dish feed, Q ≤ 3.5 (band no narrower than about ±20 %)
```

For resonance `n` (for a whip, `n` = 1, 3, 5, 7: the quarter wave and its odd multiples; for a feed, only `n` = 1):

```
x = f / (n·f₀) − (n·f₀) / f            detuning
|Γ|² = (Q·x)² / (4 + (Q·x)²)           share of power reflected
L_n = −10·lg(1 − |Γ|²) + 0.8·(n − 1)   dB
```

At the band edges `Q·x ≈ 1/√2`, which gives `|Γ| = 1/3` and VSWR 2. At higher resonances the whip's impedance is above 50 Ω
(about 100 Ω at 3/4 wave): `|Γ|²` does not go below 1/9, and 0.8 dB is added per order, because the pattern breaks up into
lobes there. The smallest loss across resonances is taken: `L_match = min(L_n)`, capped at 45 dB, since no antenna is
completely deaf and something always couples into the feed line and the hull.

A dish feed is a length of waveguide: below the cutoff frequency `f_c = 0.62·f_min` the wave does not pass, and
`40·log₂(f_c / f)` dB (at most 60) is added to the loss.

VSWR comes from `|Γ|`: `VSWR = (1 + |Γ|) / (1 − |Γ|)`. Above VSWR 3 the transmitter reduces its power by a factor of
`(3/VSWR)²` to protect the output stage from the reflected wave.

### What it looks like

[[/images/en/matching-s11.svg|alt=S11 of VHF and UHF whips against frequency]]

|S11| is how much power the antenna reflects back into the feed line. Away from resonance almost everything is reflected
(|S11| ≈ 0 dB); at resonance there is a dip, where the antenna is matched and radiates. The VHF whip has dips at 142 MHz
(quarter wave) and at 3/4, 5/4 and 7/4 wave (426, 710 and 994 MHz), but the higher ones are shallow, at the VSWR 2 level.
That is why a VHF whip can still roughly receive UHF at 435 MHz.

[[/images/en/matching-loss.svg|alt=Mismatch loss of whips and a dish feed against frequency]]

The same antennas from the mod's point of view: how many decibels are subtracted from the link budget. An X-band dish feed
receives over a wide range, with under 2 dB of loss from about 7 to 10.5 GHz and about 4 dB at 6 and 12 GHz, but below the
waveguide cutoff (about 5.2 GHz) it falls off a wall. So an X-band dish cannot hear S-band, while a whip on a foreign frequency
loses tens of decibels but never goes completely deaf.

## Input filters

The receiver of a station or relay passes only its own band: 1 % beyond the edge costs 10 dB, and a foreign band is not heard
at all. So a station hears only the frequencies of its feeds (see [[Ground Stations]]).

## Receive chain noise temperature

The receive chain's own noise is set on the antenna (`noiseTemperature`, K). A vessel without it uses 150 K (an uncooled
chain); DSN stations have 14-25 K. The other noise components are in [[Receiver Noise]].

## Stock antennas

| Part | Type | Frequency, MHz | Gain, dBi | Power | Beam | Channel bandwidth |
|---|---|---|---|---|---|---|
| Communotron 16 | VHF whip | 137.5 | 2.15 | 1 W | 360° | 25 kHz |
| Communotron 16-S | UHF whip | 437 | 1.5 | 1 W | 360° | 25 kHz |
| Communotron DTS-M1 | L/S dish, ~0.8 m | 2250 | 23 | 10 W | 12° | 1 MHz |
| RA-2 | L/S relay, ~0.6 m | 2250 | 20 | 10 W | 16° | 1 MHz |
| MPO Probe | built-in X ~1 m, relay | 8420 | 36 | 20 W | 2.5° | 2 MHz |
| Communotron HG-55 | X dish, ~1.2 m | 8420 | 38 | 20 W | 2.1° | 2 MHz |
| RA-15 | X relay, ~1.25 m | 8420 | 38 | 20 W | 2° | 2 MHz |
| Communotron 88-88 | X dish, ~2.5 m | 8420 | 44 | 20 W | 1° | 4 MHz |
| RA-100 | X relay, ~2.5 m | 8420 | 44 | 40 W | 1° | 4 MHz |

Dish diameters are estimated from the part models. For antennas from other mods, see [[Antenna Configuration]].
