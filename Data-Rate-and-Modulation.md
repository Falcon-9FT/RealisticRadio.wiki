# Data Rate and Modulation

The data rate of a hop is set by C/N0 (see [[Link Budget]]) and the antenna's channel bandwidth `B`.

## Modulation and coding modes

The modem picks the fastest mode the signal-to-noise ratio in the channel can sustain:

```
Es/N0 = C/N0 − 10·lg B
```

Each threshold is raised by a 1 dB implementation margin (a real modem is worse than an ideal one). The modes follow the
DVB-S2 and CCSDS tables (deep-space turbo codes):

| Mode | Efficiency, bit/s/Hz | Es/N0 threshold, dB |
|---|---|---|
| BPSK, rate 1/6 turbo | 0.167 | −7.0 |
| BPSK, rate 1/3 turbo | 0.333 | −4.0 |
| QPSK 1/4 | 0.490 | −2.35 |
| QPSK 1/2 | 0.988 | 1.00 |
| QPSK 3/4 | 1.487 | 4.03 |
| 8PSK 2/3 | 1.980 | 6.62 |
| 8PSK 5/6 | 2.479 | 9.35 |
| 16APSK 3/4 | 2.967 | 10.21 |
| 16APSK 8/9 | 3.523 | 12.89 |
| 32APSK 4/5 | 3.952 | 13.64 |
| 32APSK 9/10 | 4.453 | 16.05 |

At full bandwidth the rate is `R = B · η`, where `η` is the efficiency of the selected mode.

[[/images/en/rate-cn0.svg|alt=Data rate against C/N0 for 4 kHz, 1 MHz and 4 MHz bandwidths]]

### Why the rate moves in steps

While the signal can fill the whole channel, the symbol rate is fixed (equal to the bandwidth) and only the modulation and
coding mode can change, and modes are discrete. The modem holds its current mode until `Es/N0` reaches the threshold of the
next one, then switches, and the rate jumps by the ratio of the two efficiencies (QPSK 1/2 → QPSK 3/4 is a factor of 1.5).
Between thresholds the rate stays constant even though C/N0 is rising. This is adaptive coding and modulation (ACM), as used
in DVB-S2 and CCSDS.

To the right of the last threshold (32APSK 9/10) the rate is limited by the bandwidth: the channel cannot give more than
`4.45·B`. To the left is a smooth slope with no steps: there the vessel reduces the symbol rate itself, which changes
continuously, so the rate is proportional to C/N0 (−10 dB means 10 times slower). On this slope all bandwidths give the same
rate, because only signal power determines it.

## Rate reduction

When the signal cannot sustain even the slowest mode across the full band, the vessel lowers the symbol rate (narrowing the
band) and holds BPSK 1/6 at its threshold:

```
R = η_min · 10^((C/N0 − (−7 + 1)) / 10),   η_min = 0.167
```

So the rate falls smoothly with distance, by a factor of 10 per 10 dB of loss. Free-space loss grows by 20 dB per tenfold
increase in distance, so far away the rate falls by a factor of 100 per decade of distance.

[[/images/en/rate-distance.svg|alt=Data rate against distance for three antennas]]

The chart shows three pointed antennas linking to DSN stations, against real distance. On the left is a shelf where the rate
is limited by the channel bandwidth. Then come the modulation steps, then a −20 dB per decade slope down to the 10 bit/s
limit. A larger vessel dish and a 70 m station antenna shift the whole curve to the right: the 88-88 in X-band holds hundreds
of kbit/s at Mars and a few kbit/s at Pluto, while the RA-2 relay in S-band loses the link beyond Saturn.

## Lower limit

The slowest link is 10 bit/s. Below that there is no link:

```
C/N0_min = −6 + 10·lg(10 / 0.167) ≈ 11.8 dB-Hz
```

The margin in the mod window is `C/N0 − C/N0_min`: how many decibels remain before the link is lost.

## Command link

Commands to the vessel use a 4 kHz band (up to about 2 kbit/s). Their rate is calculated the same way, from the C/N0 of the
uplink hop.

## Antenna range

The part description lists link ranges to the best station that hears this frequency (with the antenna pointed):

- maximum, at 10 bit/s;
- working, at 1 kbit/s (science data leaves in a reasonable time);
- at the full channel rate.

Ranges are given in in-game distances, accounting for the [[system scale|System Scale]].
