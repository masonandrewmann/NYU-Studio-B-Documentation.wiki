NOTE: This synth isn't working right now, I do not recommend trying to use it

# Resources

# Known Issues

Does not turn on. 

# Repair Log
Aug 4, 2023: Power supply board not supplying voltages, 120V fuse is blown (according to rhodeschroma.com notes, pre-1983 units were installed with 1A fuses that would occasionally blow on power-on, they recommend replacing with a 1.2A fuse). Fuse that I removed labelled as BUSS MDV1 250V. Looks to be a 3AG, 1A fuse. Only annoying part about replacing it is that the fuse has no socket, it's just soldered in using axial legs.

Aug 10, 2023: Replaced bad fuse, it's holding okay! Disconnected load from power supply to test voltages. Digital 5V is reading as a weak 2.5V. Tapper voltage is a little high (27.5 rather than 24, but that's an unregulated supply so not entirely unexpected. Analog +5 and +/-12v is fine! Removed hot and noisy zener diode from top of capacitor, brought up 5v digital supply. Digital part seems to be working fine, programs can be selected etc, but just outputs hum. +/- 12v supplies drop to +/-9.5 when load attached.
Replaced two leaked AA batteries and cleaned the spillage.
