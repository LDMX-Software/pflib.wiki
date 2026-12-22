This page is meant to list and summarize known issues with the Hcal HGCROC board hardware so others who have boards in hand are aware of them.

## Bias I2C Readback Failure
When connected to an HGCROC board via an lpGBT, we are unable to construct the necessary I2C command to get the current settings of the DAC values on the MAX5825 chips on the Hcal HGCROC boards due to how the lpGBT's I2C master is built.

**Context** (more detail): https://github.com/LDMX-Software/pflib/issues/443

**Fix** (untested): Solder some spare GPIO pins from the lpGBT to the I2C master outputs on the Hcal Backplane and manually construct the readback command we need in software.

**Design Change**: Switch away from MAX5825 on the HGCROC board or add traces that connect the spare GPIO pins to the I2C master like the "fix" on the Hcal Backplane.


## Pulse Signal Cross Talk
Specific channels on the board (every 4th index) observe low-amplitude pulses when a pulse is sent down the HDMI cable to trigger an LED flash.

**Context** (more detail): https://github.com/LDMX-Software/pflib/issues/472

**Fix**: Remove Pin 2 of the 4 pulse-sending chips (see context for images)

**Design Change**: Move the LED signal lines further away from the DAQ lines to avoid this cross talk.