NOTE: This synth isn't working very well right now, I do not recommend trying to use it

# Resources

# Known Issues

Lots of noise at output

Many keys don't output CV

Some keys don't output gates

Sliders/Knobs almost all noisy

VCO 1 & 2 sine modulation not attenuating/amplifying properly

LFO modulates VCO 1 & 2 even when not patched to them. Problem goes away in VCO 1 when KBD control is turned off

VCA not responding to envelopes

VCF Q slider seems loose


AUGUST 7th UPDATE:
sine LFO not working (LED not working either)
VCO2 not working

rlly noisy output




# Repair Log
July 21, 2023: fixed stuck key
Aug 7, 2023: cleaned all sliders. Found VCO2 and LFO sine wave are out, suspect bad ICs.
Aug 8, 2023: cleaned all boards.
Aug 10, 2023: Traced LFO sine output (which is actually a triangle wave!) and found it is fine before CA3080 but squared to power rails afterwards. I think theres a problem with the LFO delay circuit causing too high of an Iabc on the CA3080. The 555's leads look blackened, should replace it.