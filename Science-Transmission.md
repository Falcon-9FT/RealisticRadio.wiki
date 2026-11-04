# Science Transmission

Stock transmission counts its packets when you press the button, and notices neither a change in link speed nor a dropout.
RealisticRadio replaces it with its own queue.

## How data moves

- Data leaves at the rate of the route to Earth, which is the rate of its slowest hop (see [[CommNet and Routing]]).
- Time is game time: transmission continues at any time warp, and for vessels in the background, whether you are in flight,
  in the Tracking Station or at the Space Center.
- 1 Mit of science data is 1 megabit. A 10 Mit experiment over a 40 bit/s link takes about 70 hours.
- With no link, transmission pauses and resumes when the link returns.

Start a transmission as usual: with Transmit in the experiment window, or with the transmit button («Передать науку») in the
antenna menu, which sends all the vessel's data. Non-rerunnable instruments stop working after transmission until a scientist
resets them, and the mod asks for confirmation first.

## Whole or in parts

A button in the antenna menu sets this (one setting for the whole vessel):

- **Whole** («целиком»): science is credited when the entire file has arrived.
- **In parts** («по частям»): the file is split into 10 parts, and science for each is credited as soon as it arrives. On a
  slow link science arrives right away, and a dropout does not destroy what has already arrived.

The science value matches stock transmission: the instrument's transmission share and transmission bonus.

## Electric charge

The transmitter draws, while transmitting:

```
P = P_rf / 0.35 + 5 W,     1 unit of electric charge = 1 kJ
```

`P_rf` is the radiated power, 0.35 is the amplifier efficiency, and 5 W covers the receiver and electronics. A 10 W relay draws
about 34 W (0.034 units/s). If there is not enough charge, transmission proceeds only as far as the charge allows. The draw
applies only to loaded vessels.

## Window and controls

The mod window (Vessel tab, «Передача науки» section) shows the mode, transmitter power draw, state, data rate, remaining
volume and time, and each file with its progress. It also has:

- **Pause / Resume** («Пауза» / «Продолжить»): the vessel's whole queue (the antenna menu has the same button);
- **Cancel** («Отменить»): what has not arrived returns to a science container on board (loaded vessels only, and only if the
  container has room).

## Transmitter selection

KSP chooses the transmitter for science by rate and cost. This mod's antennas always win that choice, so data cannot leave
through a stock built-in antenna and bypass the link calculation. The stock check of whether science will arrive (based on the
range model) is replaced by the CommNet route.

## Limitations

- If a vessel crashes or is recovered, what has not arrived from its queue is lost.
- On docking, the queue moves to the new vessel along with the antenna.

How the rules depend on game difficulty is covered in [[Difficulty Levels]].
