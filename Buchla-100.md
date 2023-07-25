# Resources:



# Known Issues:

Row 3 Column 4 (Sin/Saw generator): NOTE: middle banana jack input looks like it is tied to waveshape but it is a freq control input.

## Right Case:

Control voltage processor, left internal knob is really scratchy

Row 1 Column 2 (Resonant Filter): Not exactly sure what this module is supposed to do, DIY module built onto old reverb driver panel. 

Sequential Voltage Source: missing three red bulb caps.

Touch Controller: Finger pressure seems way too sensitive (not sure of cause, need to look at schematic)



## Left Case

Entire second row (Module Cluster Number 410) nonfunctional, issue with power supply

Row 1, Column 3 (Sharp Cutoff Filter): Need d-shaft knob for mode selection switch. Missing two bulbs, maybe tape over the sockets because they look like banana jacks.

Row 3, Column 3 (Portamento): DIY module. Seems like input 3 is getting sent to all outputs with a fixed portamento time. Input 3 knob seems to be attenuating the signal as turned clockwise, doesn't seem to have an effect on portamento time. Left switches are bypass, right do nothing. Looks like it's powered by the same power supply as the 410, which is why its having problems.

Row 3, Column 5 (Dual Square): Left oscillator no output

Touch Controlled Voltage Source: CV1 decay and offset not working

# Repair Notes

Top left case power distro (which comes from bottom box) tested: -15v note present, though it doesn't look like any of the modules use it. +24 volts labelled as +28 but measured as +24.5 which matches schematics. Power to bottom of case comes from same supply and seems to be getting there okay.

Top power supply box is not anchored to anything. It is only wired to the portamento and the weird middle panel, haven't tested voltages yet. Found blown 1.5A fuse on 120v input. Replaced fuse, power doesn't seem to be immediately returning, hopefully I can find any documentation of the 410 Module Cluster power supply box.

Row 3, Column 5 (Dual Square): Left oscillator still no output after shorting RCA cables removed, likely damaged that half of the circuit

Middle column is Buchla 410 Module Cluster: https://www.memsproject.info/410-module-cluster :: power supply box houses some of the circuitry including reverb driver. Is the portamento meant to be powered by it?


# Repair Log:

July 21, 2023: removed patch panel from top right of left case. None of the jacks were wired to anything and RCA cables were dangling from the back shorting out several other boards... DON'T DO THAT!

July 24, 2023: replaced blown fuse on 410 Module Cluster power supply box. Row 3 Column 5 (Dual attack generator) cleaned left attack knob which fixed rise-time problem. Row 2 column 1 (Octave filters): added ground jumper and reshaped bent jacks on 1kHz output. Cleaned Period knob on timing pulse generator, eliminated timing glitches. Cleaned model 112 touch controlled voltage source, it did not fix the sensitivity issue. Row 3 Column 4 (Sin/Saw generator): cleaned waveshape pots, no longer unbearably noisy. Resonant filter: chiseled down 0.01MF capacitor and resoldered to broken leg, module still doesn't seem to be doing what it is meant to do. On sharp cutoff filter: resoldered ground wire and cleaned mode switch, seemed to fix a lot of problems. Moved bulbs from sharp cutoff filter to 146 Sequential Voltage Source. Fit ICs back into socket on Portamento module. Row 3, Column 1 (Dual VC Gate) labelled no good, but the power just wasn't plugged in, I reconnected it to power bus and it seems to work perfectly! Reseated power on bottom left panel touch sequencer and sequential voltage, and they're working again!

July 25, 2023: replaced lowpass frequency control potentiometer on sharp cutoff filter with a working 10k linear pot. Adjusted rotation of step knob on model 123 sequential voltage source to match silkscreen. Cleaned all touch pads. Resoldered broken leg on Model 123 Step 1 transistor and resoldered step 8 sketchy jumper solders. Added ground connection between cases. Tested and cleaned both pots for Pad 1 on Model 114 touch controlled voltage source, they are working great and the problem with pad 1 remains.