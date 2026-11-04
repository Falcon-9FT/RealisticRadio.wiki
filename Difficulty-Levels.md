# Difficulty Levels

The mod's rules follow the game's difficulty level (Easy, Normal, Moderate, Hard, Custom).

## Control without a link

| Level | Without a link |
|---|---|
| Easy, Normal, Moderate | control remains; only science transmission is unavailable |
| Hard | manual control is disabled |
| Custom | like Hard if "Require Signal for Control" is on, otherwise like Normal |

When manual control is disabled, rotation, RCS translation, rover steering and rover throttle stop working. SAS with its modes
(prograde, target, maneuver...), engine throttle and staging keep working, and SAS stays on while there is no link. A crewed
vessel can always be controlled.

A link for control means both data down and commands up (see [[CommNet and Routing]]).

## Science transmission

| Level | Rate | Electric charge | Dropout |
|---|---|---|---|
| Easy | link rate × 10 | not used | pause, then resume from the same point |
| Normal (and Custom without "Require Signal") | link rate | by transmitter power | pause, then resume from the same point |
| Moderate, Hard (and Custom with "Require Signal") | link rate | by transmitter power | a "whole" file is sent again from the start; "in parts" restarts from the last part that arrived |

Resuming from the same point matches modern protocols with acknowledged delivery (CCSDS File Delivery Protocol): the spacecraft
resends only what did not arrive. Sending again matches early spacecraft without acknowledgement: the recording from the onboard
storage was transmitted again after a dropout.

For details on transmission, see [[Science Transmission]].
