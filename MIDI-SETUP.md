To send MIDI to instruments we use our two MIDI distribution units, the MIDI Timepieces #3 and #4

The output channels are currently mislabeled in the computer however the following connections have been tested.


MIDI TIMEPIECE 3 OUT 3 goes to Proteus 2000 (currently labelled DX7)

MIDI TIMEPIECE 3 OUT 4 goes to K2500RS Sampler

MIDI TIMEPIECE 3 OUT 5 goes to Korg Wavestation A/D

MIDI TIMEPIECE 3 OUT 6 goes to Proteus 3

MIDI TIMEPIECE 3 OUT 7 goes to TG77 (currently labelled Roli Seaboard)

MIDI TIMEPIECE 4 OUT 5 goes to MOTM

MIDI TIMEPIECE 4 OUT 7 goes to DX7 (currently labelled TG77)








# MIDI to MOTM: Timepiece #4 Output #5 (Labelled as MOTM in some programs on computer)
The MIDI to CV module at the bottom left of the MOTM is our gateway to controlling our synths with MIDI. It has many features that you really need to just look at the manual to fully grasp but there are a few parts of the menu system that you may need to interact with.

The first thing you will want to do is connect your desired cable to the MIDI input of the module. You will need to connect a different cable whether you want to control it from the Roland Keyboard, or from the Studio computer through the MIDI timepiece. Both cables will be dangling in front of the module, just connect whichever one you plan on using.

One setting you will want to configure in the module's menu is its Voice Groups. The MOTM-650 has four MIDI output channels and the way MIDI input messages are routed to these depends on your voice group settings. The two most common modes we use are '4', where all output channel are in one group and '1/1/1/1' where each output channel has its own group. The 4 mode is most useful when your MIDI source is a keyboard. This will allow us to receive all messages on the same MIDI channel and distribute them to the outputs allowing up to four note polyphony. The '1/1/1/1' mode is most useful when using the MIDI module as a trigger source or when you are treating each channel as its own instrument. This mode allows you to have each voice group listen to a different MIDI channel so you can have four independent MIDI streams going on simultaneously.

To switch between voice group modes enter global options then press the inc/dec buttons until you navigate to the voice group setting you want. Once you have done this, you may want to verify what MIDI channel each voice group is listening to. By default, VGRP #1 should be listening to MIDI channel #1, VGRP #2 to MIDI channel 2, VGRP #3 to MIDI channel #3 and VGRP #4 to MIDI channel 4. You can change the channel by entering the Voice Group settings and pressing inc/dec to navigate to your desired channel 

If you are controlling the module using the Roland keyboard, you may want to change the Voice Group's allocation algorithm. This controls which outputs notes are sent to when you press multiple keys simultaneously on the keyboard.