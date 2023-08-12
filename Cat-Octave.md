# Resources

# Known Issues

Intermittent noise at output
LFO sine wave output is a square


# Repair Log
July 21, 2023: fixed stuck key

Aug 7, 2023: cleaned all sliders. Found VCO2 and LFO sine wave are out, suspect bad ICs.

Aug 8, 2023: cleaned all boards.

Aug 10, 2023: Traced LFO sine output (which is actually a triangle wave!) and found it is fine before CA3080 but squared to power rails afterwards. I think theres a problem with the LFO delay circuit causing too high of an Iabc on the CA3080. The 555's leads look blackened, should replace it. Traced VCO2 signal path, found a broken trace and repaired it, VCO2 works now!

Aug 11, 2023: VCO2 went out again, fixed a dry solder joint and it came back. Investigated LFO Delay a lot, replaced 555 and transistors. Many inconsistencies with schematic there and in power supply, seems like a 6.2V reference is 12. No correct schematics online so I gave up on tracing. I just bypassed the LFO delay and sent sine waveform straight to output. Added DIY paddles to keys missing them and now they all work.