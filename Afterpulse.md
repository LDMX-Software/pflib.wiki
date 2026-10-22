# Afterpulse

During a CHARGE_TIMESCAN covering a large time range of bunch crossings, a small, additional pulse can be seen – the so-called afterpulse.

<img width="606" height="454" alt="charge-time-scan_20260930_085449" src="https://github.com/user-attachments/assets/b90c5d94-d62b-4e29-ac1a-607c14b2cd2e" />

This Plot was created with:
* pflib version v3.14.1
* channel 61
* Highrange
* CALIB = 64
* L1OFFSET = 8
* 75 bx (starting at bx = -1)

## Some more afterpulses

This afterpulse can be found in all the other channels studied. For example, same conditions, but only with pflib version v3.12.0 and only 50 bx, the pulse is still there:

<img width="580" height="454" alt="charge-time-scan_20260930_142053" src="https://github.com/user-attachments/assets/b7bc738c-ee4d-41c0-a470-91af178c2493" />


Other studies using Lowrange also show a barely visible afterpulse:
 
<img width="585" height="454" alt="charge-time-scan_20260930_142310" src="https://github.com/user-attachments/assets/c8718b55-fec4-4652-9072-aefb0a9e4848" />

With the conditions:
* pflib version v3.12.0
* channel 61
* Lowrange
* CALIB = 1024
* L1OFFSET = 8
* 50 bx (starting at bx = -1)



Pre-CC, on the other hand, shows a slight dip followed by slightly lower pedestals:

<img width="585" height="454" alt="charge-time-scan_20260930_142510" src="https://github.com/user-attachments/assets/29894b40-7436-448a-8267-d9d96131c943" />

* pflib version v3.12.0
* channel 61
* Pre-CC
* CALIB = 1024
* L1OFFSET = 8
* 50 bx (starting at bx = -1)

## Properties

Following a systematic analysis of various runs under varying conditions, the following results can be observed:
* The afterpulse occurs in every channel
* It's pulse height is:
    * independent of the CALIB value
    * For Highrange around 15 adc
    * For Lowrange around 4 adc
    * For pre-CC around -5 adc (Dip, not a peak)
* The baseline is around 1-3 adc lower after the after pulse
* The length of the afterpulse is around 50 ns (2 bx)
* In version v3.12.0 and earlier, the afterpulse starts at bx = 36 (t = 900 ns)
* For version v3.13.0 and newer, the afterpulse  starts at bx = 32 (t = 800 ns) due to the change in L1OFFSET from v3.13.0 onwards. (See [Link](https://github.com/LDMX-Software/pflib/wiki/HGCROC-Setup#additional-setup-for-pflib-v3130-and-newer) for more information)

## Where does it come from?

From page 81, H2gcroc: Design and performance of a dedicated very front-end asic for sipm readout of the cms high granularity calorimeter, J. Gonzales-Martinez:
> Table 4.8 describes the parameters necessary to configure each injection mode of the chip. Two fast commands enable internal or external injection : The ’CalPulseInt’ command sends the STROBE pulse to the internal calibration DAC with a length of 32 BX at 40 MHz (800 ns). To enable the external signal SiPM_calibration, the ’CalPulseExt’ fast command sends the STROBE pulse to the external pin with a duration of 100 ns. The phase of the STROBE pulse can be adjusted using slow control.

Accordingly, a measurable pulse for the charge injection scan is 32 bx long. This afterpulse appears to be a kind of amplification of a ‘end of the pulse being measured’ signal.

## Result
To avoid unintended measurements of this afterpulse, one simply need to ensure that the number of bx to be measured does not exceed 32 (provided that L1OFFSET is set correctly).