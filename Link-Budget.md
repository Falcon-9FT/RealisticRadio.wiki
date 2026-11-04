# Link Budget

Every hop (vessel → station, station → vessel, vessel → vessel) goes through the same procedure. Its result is the ratio of
carrier power to noise spectral density, C/N0, which selects the data rate.

## Diagram

```mermaid
flowchart TD
    TX["Transmitter<br/>P_tx, dBm"] --> M["Feed-line matching<br/>− L_match (from VSWR)"]
    M --> GA["Transmit antenna<br/>+ G_tx − L_point"]
    GA --> P["Signal path<br/>− L_fs(d·k) − L_diff − L_atm − L_corona"]
    P --> GB["Receive antenna<br/>+ G_rx − L_point − L_feed"]
    GB --> RX["Signal P_rx, dBm"]
    NS["Receiver noise<br/>T_sys = T_rx + T_sky + T_bodies + T_atm"] --> CN
    RX --> CN["C/N0 = P_rx − 10·lg(k·T_sys) − 30"]
    CN --> MC["Modulation mode<br/>Es/N0 = C/N0 − 10·lg B"]
    MC --> R["Data rate R, bit/s"]
```

Power at the receiver input, dBm:

```
P_rx = P_tx − L_match + G_tx − L_point,tx − L_fs − L_diff − L_atm − L_corona + G_rx − L_feed − L_point,rx
```

Carrier-to-noise density, dB-Hz:

```
C/N0 = P_rx − 10·lg(k·T_sys) − 30,     k = 1.380649·10⁻²³ J/K
```

## Terms

| Term | Meaning | Details |
|---|---|---|
| `P_tx` | transmitter power, dBm (30 dBm = 1 W) | [[Antenna Configuration]] |
| `L_match` | loss from antenna-to-feed mismatch outside its band (from VSWR) | [[Antennas]] |
| `G_tx`, `G_rx` | antenna gain, dBi | [[Antennas]] |
| `L_point` | loss from the direction to the other end being off the antenna axis | [[Antennas]] |
| `L_fs` | free-space path loss | [[Signal Path]] |
| `L_diff` | diffraction on bodies crossing or close to the line | [[Signal Path]] |
| `L_atm` | atmospheric absorption at link ends on a surface | [[Signal Path]] |
| `L_corona` | attenuation when the beam passes close to the Sun | [[Signal Path]] |
| `L_feed` | loss in the receiver's feed and input filter | [[Antennas]] |
| `T_sys` | receiving system noise temperature | [[Receiver Noise]] |

## Example: a relay at asteroid Ida

An RA-2 relay (⌀0.6 m dish, S-band 2250 MHz, 10 W, 1 MHz bandwidth) transmits to Madrid DSS-56 (34 m). The system is Sol
Quarter, so 148 million km in the game correspond to a real distance of 592 million km (see [[System Scale]]). The beam
passes fairly close to the Sun.

[[/images/en/budget-example.svg|alt=Link budget of RA-2 to DSS-56]]

| Step | Value | Level |
|---|---|---|
| Transmitter, 10 W | 40 dBm | 40.0 dBm |
| Matching | −0.4 dB | 39.6 dBm |
| ⌀0.6 m antenna: `0.55·(π·0.6/0.133)²` | +20.4 dBi | 60.0 dBm (EIRP) |
| Free space: `20·lg 5.92·10⁸ + 20·lg 2250 + 32.44` | −274.93 dB | −214.93 dBm |
| Atmosphere, 43° elevation | −0.05 dB | −214.98 dBm |
| Solar corona | −6.4 dB | −221.38 dBm |
| DSS-56 antenna: `0.55·(π·34/0.133)²` | +55.48 dBi | **−165.90 dBm** |
| Noise: receive chain 23 + sky 3 + Sun 3 + atmosphere 3 = 32 K | `10·lg(k·32) + 30` | −183.55 dBm/Hz |
| **C/N0** | −165.90 − (−183.55) | **17.65 dB-Hz** |
| Needed for 10 bit/s | | 11.77 dB-Hz → 5.9 dB margin |
| Data rate: not enough for 1 MHz, so BPSK 1/6 at a reduced symbol rate | `0.167·10^((17.65 + 6)/10)` | **39 bit/s** |

The Link tab in the game shows the same result: 17.7 dB-Hz and 39 bit/s.

## Hops and routes

- **Down** (data): vessel transmitter → station or relay receiver.
- **Up** (commands): station transmitter → vessel receiver. The command link bandwidth is 4 kHz.
- **Through relays**, each hop is calculated separately, and the data rate of the route is that of its slowest hop.

How the data rate changes with distance for different antennas is shown in [[Data Rate and Modulation]].

How these hops combine into a CommNet route is covered in [[CommNet and Routing]].

## Where to see the calculation

The Link tab («Линия связи») of the mod window shows every term for each hop down and up, and lists the stations that hear
the vessel directly. See [[Mod Window]].
