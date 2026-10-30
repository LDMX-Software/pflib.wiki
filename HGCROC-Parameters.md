The HGCROC board setup has a lot of different parameters, which can be changed if one wants to try different setups. A few will be explained in the following. Feel free to add/correct it. 

# Switching on or off Multisampling
The ADC value (signal strength) of each triggered pulse can theoretically be read with a resolution of 25 ns. So far, single sampling has been used, which means that only one measurement value is read per triggered signal. To obtain multiple measurement values per signal (all at intervals of 1 bx = 25 ns), you must increase the Samples/ROR setting. Although multisampling has not yet been thoroughly tested, to enable it, proceed as follows:
```
DAQ.SETUP.CONFIG
```
Use the default value for all except **Samples/ROR**
This value is then saved in the firmware. To change it, is has to be changed like described here.

# L1OFFSET
In order to change the timing position of the signal, one can change the L1OFFSET by a number of bx with:
```
TRIG.SETUP
```
There, change the **L1Offset on HGCROC? [8]** to the value you want. Which value depends on the pflib version (written here: https://github.com/LDMX-Software/pflib/wiki/HGCROC-Setup#additional-setup-for-pflib-v3130-and-newer )

Another option of changing the L1OFFSET is
```
ROC.POKE.DIGITALHALF_0 # and DIGITALHALF_1
```
There one can change it by simply type in **L1OFFSET** and the new value. However, this approach is not recommended. While the value that was last entered (regardless of which of the two methods was used) is simply used for the next measurements, the values in the board are only overwritten by **TRIG.SETUP**. This also changes the default value for **ROC.POKE**, but not the other way around.
Using
```
DAQ.SETUP.STANDARD
```
resets the L1OFFSET value in **ROC.POKE** back to 8

# Pulse shaping
For changing the shape of pulses in the HGCROC, one can change several parameters at
```
ROC
PAGE
GLOBALANALOG_0   # and GLOBALANALOG_1 for the other half to the channels
```

Important for this are:
```
CD      # Capacitor between ground and Pre-Amplifier input      
CF      # Feedback capacitor of Pre-Amp
CF_COMP # Parallel to Cf
RF      # Feedback resistor of Pre-Amp
```
as shown in the following circuit diagram (page 8, H2GCROC3 Datasheet):


<img width="222" height="136" alt="PASchaltung" src="https://github.com/user-attachments/assets/927281cd-edaf-454c-9a14-ca94e3f5f393" />


To change one of this parameters, one has to type in:
```
ROC
POKE
GLOBALANALOG_0 # or GLOBALANALOG_1
RF             # the parameter you want to change
10             # The new value for it
```

The decimal input number, e.g. the 10 in this example for Rf, has to be transformed into binary (1010) to get the actual value.
With the lookup-table in the data sheet, one knows the physical value of the capacitor by adding the values together. These are just capacitors parallel to each other. The resistors are in parallel to each other as well, so in this case, the reciprocal of the total resistor is the sum of the single resistors out of the lookup table:

| Parameter | <3> | <2> | <1> | <0> | unit |
| --------- | --- | --- | --- | --- | --- |
| SW_RF | 25 | 50 | 66.66 | 100 | kΩ |
| SW_CF | 400 | 200 | 100 | 50 | fF |
| SW_CF_COMP | 400 | 200 | 100 | 50 | fF |
| SW_CD | - | 20 | 10 | 5 | pF |

E.g. for the capacitor, the value 10 stands in binary for 1010, which means (1 * 400 + 0 * 200 + 1 * 100 + 0 * 50) fF = 500 fF

The resistor is 1/R = (1/400 + 1/200) 1/kΩ = 3/400 1/kΩ, which means R = 133.33 kΩ

The default (and currenty used standard) values are:
* Cd = 2 (10 pF)
* Cf = 10 (500 fF)
* Cf_comp = 10 (500 fF)
* Rf = 8 (25 kΩ)

In the next chapters, there are a few examples for the change of the parameters based on the pulse of a charge injection scan with the following conditions:
* channel 17
* CALIB 128
* pflib version v3.14.3

## Feedback resistor Rf
This takes an important roll together with Cf and Cf_comp, to get a good decay constant of around 10 ns.
Here are a few examples of different Rf values with the other parameters still by default.

<img width="255" height="164" alt="R_f" src="https://github.com/user-attachments/assets/3a327083-146b-4e32-aedd-5d63e7100ee5" />


## Feedback capacitor (Cf and Cf_comp)
The Cf_comp is connected differently than the Cf to improve preamplifier stability. Cf and Cf_comp are considered to be parallel to each other. They are providing the gain of the preamplifier.
This two parameters together with Rf are responsible for the timing parameter t = Rf * (Cf + Cf_comp).
Changing the timing parameter by changing the capacitors looks like:

<img width="255" height="164" alt="TimingCfandCfcomp" src="https://github.com/user-attachments/assets/58a39826-a08c-4eb0-ab79-2283296d0389" />


Letting the timing constant at the default value of 25 ns and just playing around the parameters shows the following behaviour of pulse shapes:
<img width="255" height="164" alt="TimingconstantNew" src="https://github.com/user-attachments/assets/3b8a0500-5b7d-4a1e-9022-b4c887fbfc92" />


## Capacitor before the Pre-Amp (Cd)
This capacitor influences the linearity of the Time over Threshold measurement. A few examples of this 3-bit parameter can be seen in the following plot:

<img width="356" height="236" alt="TOT_linearity_channel_17" src="https://github.com/user-attachments/assets/68336ed2-921f-48be-9305-50ceedad73bc" />


# TOT and TOA parameters
If TOT or TOA measurement is not working properly, one can check the TOA_VREF to be higher than the pedestals. Otherwise TOA and TOT measurements cannot be triggered. Sometimes it can happen, that the TOA_VREF is just too low. To check the value:
```
ROC.PAGE
REFERENCEVOLTAGE_0 # or _1
```
To change the threshold for the TOA and the TOT measurement, one can change it by hand with

```
ROC.POKE
REFERENCEVOLTAGE_0 # or _1
TOT_VREF           # This is the threshold for the TOT measurement
432                # The new value for it
```

Or in the same way for TOA:
```
ROC.POKE
REFERENCEVOLTAGE_0 # or _1
TOA_VREF           # This is the threshold for the TOA measurement
175                # The new value for it
```

In principle, one don't need to do it by hand with a good scan:
```
TASKS.TOT_SCAN # or TOA_SCAN
```
