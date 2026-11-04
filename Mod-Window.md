# Mod Window

The window opens with the RealisticRadio button on the application toolbar in flight. It remembers its position and tab.

## Vessel tab («Аппарат»)

- **Link with Earth** («Связь с Землёй»): present or not; the route (direct or through relays) and the station receiving
  the data; the command station if it is a different one (three-way mode).
- **Data rate** and modulation mode, one-way and round-trip delay, antenna pointing error.
- **C/N0** and the margin to the slowest link (10 bit/s).
- **Commands from Earth** («Команды с Земли»): getting through or not.
- **Science transmission** («Передача науки»): mode (whole or in parts), transmitter power draw, queue state, data rate,
  remaining volume and time, files with progress; Pause («Пауза») and Cancel («Отменить») buttons (see
  [[Science Transmission]]).
- **Antennas** («Антенны») on the vessel: type, band, gain, beam, current data rate and station.

## Link tab («Линия связи»)

The calculation step by step, showing where every decibel comes from:

- summary: antenna, frequency, power, bandwidth; route; data rate down and up; delay; system and scale (see
  [[System Scale]]); vessel control at this difficulty level; the bottleneck of the route;
- **Down: data and telemetry** («Вниз: данные и телеметрия»): each hop of the route with transmitter and EIRP, path
  (distance, free space, horizon, atmosphere, corona, elevation angle), reception (gain, losses, pointing, G/T), noise by
  component, signal, C/N0, margin, mode and data rate;
- **Up: commands from Earth** («Вверх: команды с Земли»): the same for the command link;
- **Direct stations** («Станции напрямую»): the stations that hear this antenna, with elevation angle, C/N0, margin and
  data rate, plus a summary of why the others do not (below the horizon, wrong band...).

If the vessel has several antennas of this mod, you can choose which one to examine, or the best one («Лучшая»).

## Map

Ground stations are marked on the map and in the Tracking Station; the name appears on mouse-over. A station below the
horizon is not drawn.

## Editor (VAB/SPH)

The parts list has two tabs:

- **Antennas: frequency bands** («Антенны: диапазоны частот»): antennas by matching band (an antenna wider than one band
  appears in each of them);
- **Antennas: link range** («Антенны: дальность связи»): where an antenna can reach home from at the working rate of
  1 kbit/s: low orbit, the Moon, Venus, Mars... The distance to a body is the largest possible (both bodies at apoapsis on
  opposite sides).

The part description lists frequency, gain, power, beam, bandwidth, power draw during science transmission and link
ranges (see [[Data Rate and Modulation]]).
