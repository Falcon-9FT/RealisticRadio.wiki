# CommNet and Routing

## A single source of truth

RealisticRadio does not remove CommNet; it decides CommNet's links with its own calculation. The CommNet network is replaced
by a subclass that consults the [[Link Budget]] for each pair of nodes. So the route on the map, vessel control, science
transmission and the mod window all see the same link.

## When a link exists

A link between a vessel with deployed antennas of this mod and a ground station (or another such vessel) exists only if
**both directions** work:

- **down**, data: the hop from the vessel to the station carries at least 10 bit/s;
- **up**, commands: some station can send commands to this vessel.

A vessel with this mod's antennas connects only to stations from `DsnStations.cfg` and to other vessels with this mod's
antennas. Stock KSP stations do not exist for it.

## Three-way mode

One station receives the data while another can send the commands. If the receiving station does not transmit in the
spacecraft's band (Madrid DSS-63, for example, has no S-band transmitter) or lacks the power, the best station of the network
that can reach the spacecraft sends the commands. This is how three-way operation works in the real DSN.

In the mod window this appears as a line starting «Команды: с …» (Commands from …), and in the Link tab as «Трёхсторонний
режим: данные принимает …, команды посылает …» (Three-way mode: data received by …, commands sent by …).

## Choosing a route

Stock CommNet picks the route with the highest product of hop "signal strengths". This mod picks by **bottleneck data rate**:
hop quality is `Q = lg(1 + R[bit/s]) / 10`, and route quality is the lowest hop quality, multiplied by 0.9999 per hop (at equal
rates, the shorter route wins). So a direct link at 40 bit/s loses to a route through a relay whose slowest hop carries
2 kbit/s.

The data rate of a route is that of its slowest hop, and the delay is the sum of hop delays (over in-game distances).

## Vessels without this mod's antennas

A vessel with no antennas of this mod, or with all of them folded (a rocket on the pad), connects under the stock rules
through the standard KSC station. Built-in probe antennas stay stock.

## Range for CommNet

Stock CommNet still needs an antenna "power" for tooltips and the map. The mod sets it so that range to a station matches the
range of a 10 bit/s link, and range between vessels follows the stock formula `√(P_a·P_b)`. Whether a link actually exists is
decided by the calculation.
