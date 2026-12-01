The purpose of this page is to summarize the current learnings about the LED flashing procedure on the ESA26 teststand. As it is an active learning process, the information provided may be subject of change.

# How to set up LED flashing

This is a recipe that one can run manually, line by line. It is inspired by Tamas' recipe for cosmic runs. To make it run properly, it is advised to be in the pflib virtual environment, which is created using conda, on the srv-esa-nw01 server. It is also advised to wait for several seconds between the last few steps (after the hardreset). The system is somewhat unstable, and it was found that waiting between the steps helps with stabilisation and makes it more likely that the system throws no errors/warnings. If warnings are thrown, rerunning the same script usually helps. In the last few steps, we select single-sampling as the LED flashing script is currently not configured to handle multi-sampling, and because running at a 100 Hz readout filled up the buffer too quickly. Depending on the desired outcome, one can turn on/off the TOA and TOT. Note that when they are turned on, the first few ADC samples on the rising edge once the ADC saturates will be zero. These last few steps may be replaced by running dedicated scripts in the future as well:

```
There are two repositories we care mainly about: pflib and the power-supply-control. Clone them from github, and open them in two separate terminals.

# ===== SETUP =====
Open one terminal and do:
cd /u1/<username>/pflib

Then you open another terminal for the power supply control, where you can control both the LV (for the board, 12V) and the HV (for the LED and SiPM biases, 48V):
cd /u1/<username>/power-supply-control

# ===== HCal: LV, pfinit, SiPM and LED bias, and ROC resets =====
#turn the HV off
python3 hcal-ps-control.py --name hv --output off
#read back whether the output is on or off
python3 hcal-ps-control.py --name hv --read
python3 hcal-ps-control.py --name lv --output off
python3 hcal-ps-control.py --name lv --read

#in the pflib terminal run this below. This will wait until you turn the LV on again:
./build/pfinit-opto-fiber config/pftool/hcal-backplane-esa.yaml
# and in the power supply terminal
python3 hcal-ps-control.py --name lv --output on
python3 hcal-ps-control.py --name lv --read
# wait for 10-20 seconds
# now we can set the SiPM bias of 3600 on all the ROC's
./build/pftool -s scripts/hcal-bias-3600.pfl config/pftool/hcal-backplane-esa.yaml
# turn on the HV
python3 hcal-ps-control.py --name hv --output on
python3 hcal-ps-control.py --name hv --read

# wait around 10-20 seconds between each step below
# hardreset the boards
./build/pftool -s scripts/roc-hardreset.pfl config/pftool/hcal-backplane-esa.yaml
# apply pedestal, TOA and TOT trims
./build/pftool -s scripts/roc-apply-calib.pfl config/pftool/hcal-backplane-esa.yaml
# set RUNDMODE, DAQ, do PHASE_WORD_ALIGN and ALIGN_ECON_LPGBT
sleep(20)
./build/pftool -s scripts/align-hcal.pfl config/pftool/hcal-backplane-esa.yaml
# for the LED flashing, we also want to ensure that AXIS is disabled, and DAQ enabled
./build/pftool -s scripts/axis-off-daq-on.pfl config/pftool/hcal-backplane-esa.yaml
# check the pedestals
./build/pftool -s scripts/check-pedestal.pfl config/pftool/hcal-backplane-esa.yaml
# because check-pedestal.pfl enables the AXIS again, rerun this script again to turn it off
./build/pftool -s scripts/axis-off-daq-on.pfl config/pftool/hcal-backplane-esa.yaml

# ===== Set single sampling, 10 Hz readout, and turn off TOT and TOA =====
# then enter the menu with 
./build/pftool config/pftool/hcal-backplane-esa.yaml
# first, set single sampling
 > DAQ
 > SETUP
 > CONFIG
Contributor id for data:  [20]  20
ECON ID:  [0]  0
Samples/ROR:  [5]  1
Sample of interest:  [0]  0
 > EXIT
 > EXIT

# then set 10 Hz readout rate
 > DAQ
 > LED
How many events?  [100]
Readout rate? (Hz)  [100] 10
Filename (no extension):  [led_20261120_114800]
Should we decode the packet into CSV? (Y/N)  [Y]
 > EXIT

# turn off the TOA and TOT
 > ROC
 > POKE
Page: GLOBALANALOG_0
Parameter: ON_TOT
New value: 0
 > POKE
Page: GLOBALANALOG_1
Parameter: ON_TOT
New value: 0
 > POKE
Page: GLOBALANALOG_0
Parameter: ON_TOA
New value: 0
 > POKE
Page: GLOBALANALOG_1
Parameter: ON_TOA
New value: 0
 > EXIT

# initialise the bias for all four ROCs, otherwise, we noticed issues with pedestal data dropping to zero
 > BIAS
 > INIT

# now, everything is set up, and we can flash the LEDs!
 > TASKS
 > LED_BIAS_SCAN
```

# General procedure and pulse shapes
For now, it is fine to apply the same bias of 3600 DAC to all the SiPMs. In the future, I (Verena) want to do more tuning in this direction, with e.g. the parameter inputdacb. The led-bias-scan.cxx is the main characterization method. It is able to flash the LEDs with a varying LED bias (and technically also varying SiPM bias, but this is only needed in certain cases, and should be handled with care to not damage the SiPMs) over a range of CMBs on the same ROC, and it is also able to record the output on the other side of the scintillator bar. For the latter option, it applies a SiPM bias, but no LED bias.

In the following test, the scan was configured to do the following:

<img width="700" alt="Screenshot of cabling convention for ROC 0" src="https://github.com/user-attachments/assets/56322490-8d83-42ae-afbe-a651756b8a7a" />

These inputs were used:
```
LED_BIAS_SCAN
Which board?  [0]
Which LED DAC start value (set equal to end for constant)?  [2000] 2400
Which LED DAC end value?  [2500] 3400
What LED DAC stepsize?  [50] 200
Which SiPM DAC start value (set equal to end for constant)?  [3600]
Which SiPM DAC end value?  [3600]
What stepsize (choose random for constant)?  [20]
CMB port to start flashing LEDs on?  [0] 8
CMB port to end flashing LEDs on (if only one port, enter same as above)?  [0] 8
Do you want to record on another CMB (no LED flashing)[Y] or not [N]? (Y/N)  [N] Y
CMB port to start recording on (no LED bias)? [1] 0
CMB port to end recording on (if only one port enter same as above)? [1] 2
How many events per time point?  [1]
Starting BX?  [0]
Number of BX?  [10] 20
Calibration L1A offset for LED? (Hopefully 16-20) [20]
Filename:  [led-bias-scan_20261125_161400.csv]
```

The output of ROC 0 CMB 8 is shown below:

<img width="300" alt="channel_36_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/1fc52516-31b8-427d-9f11-5a5a566119ec" />
<img width="300" alt="channel_37_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/d80062a8-8518-4a64-9080-e8840eb972f7" />
<img width="300" alt="channel_38_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/1e75825e-8b8f-4380-8a2c-eecc55dae203" />
<img width="300" alt="channel_39_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/e196701d-b2be-473b-b0d3-e04a42ffc3d1" />

As one can see, the pulse heights vary sometimes significantly between the different channels for the same applied SiPM and LED bias. Whether this is more of an effect of the SiPMs or the LEDs will be studied in the future. The TOA and TOT were not turned off in this case. Hence, the first few samples once saturation is reached fall to zero. The large undershoot after these pulses has been observed more with the LED flashing than with the internal charge injections, and is also subject to potential further investigation.

The CMB on the opposite side, CMB 0, was configured to be recording the signal going through the quadbar (meaning only a SiPM bias was applied, but no LED bias). This is the output of that CMB:

<img width="300" alt="channel_0_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/c62182c9-df25-49f0-9aa9-d2b7068eb502" />
<img width="300" alt="channel_1_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/aa9f2bf4-496e-4f58-8339-b42ad5966059" />
<img width="300" alt="channel_2_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/d6e6db70-a3f9-45c4-bc5a-4f9676cf6b65" />
<img width="300" alt="channel_3_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/3b6c546c-60af-4a36-922d-f3f421e278e2" />

Part of the above study was also to look at the other two quadbars in the same layer that should technically have no pulses associated with them. However, we did observe some sort of pedestal fluctuation, which increases in size with increasing LED bias.
E.g. CMB 1 had the following output:

<img width="300" alt="channel_4_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/5e7b0558-7bdd-48ec-ac30-ebb6d46185a7" />
<img width="300" alt="channel_5_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/f61062d5-e824-41db-98bb-b0f018e75fae" />
<img width="300" alt="channel_6_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/c3264924-7f55-4bdc-ab06-0122dc98eb91" />
<img width="300" alt="channel_7_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/553e3fdb-d95f-43b8-82f1-8db636e69641" />

And CMB 2:

<img width="300" alt="channel_9_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/2508f940-c19d-44b0-aed3-33082d391388" />
<img width="300" alt="channel_10_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/dd7818ae-2a2a-41d2-a2e8-400a30cc4243" />
<img width="300" alt="channel_11_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/5c89687c-c14c-45a9-9a5d-5670f52e5844" />
<img width="300" alt="channel_12_sipmDAC_3600_record" src="https://github.com/user-attachments/assets/f374d82c-30e9-4d7e-859c-3ce67c9cdc7a" />

This was observed on other layers as well. As the signal shape does not look like typical pulses, and is closer to the previously seen internal charge injection channel coupling pulses, as well as the issues documented in [#472](https://github.com/LDMX-Software/pflib/issues/472), it seemed like this is not a light-leaking issue between the quadbars (which is also more unlikely due to the reflective coating around the bars themselves). Hence, the test was also repeated by applying a zero LED bias on multiple CMBs and recording the output. This was done on ROC 0 for CMB 4, 5 and 6.


```
LED_BIAS_SCAN
Which board?  [0]
Which LED DAC start value (set equal to end for constant)?  [2000] 0
Which LED DAC end value?  [2500] 0
What LED DAC stepsize?  [50]
Which SiPM DAC start value (set equal to end for constant)?  [3600]
Which SiPM DAC end value?  [3600]
What stepsize (choose random for constant)?  [20]
CMB port to start flashing LEDs on?  [0] 4
CMB port to end flashing LEDs on (if only one port, enter same as above)?  [0] 6
Do you want to record on another CMB (no LED flashing)[Y] or not [N]? (Y/N)  [N]
How many events per time point?  [1]
Starting BX?  [0]
Number of BX?  [10]
Calibration L1A offset for LED? (Hopefully 16-20) [20]
Filename:  [led-bias-scan_20261125_170433.csv]
```

This is the output from e.g. CMB 4, though the "pattern" in the pedestal across the four channels looks pretty similar for all three tested CMBs:

<img width="300" alt="channel_18_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/54d86f69-7c8f-4cb8-ae7a-a9c485c77688" />
<img width="300" alt="channel_19_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/30ef15f7-3077-4e4b-b06f-8b4834c0055d" />
<img width="300" alt="channel_20_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/0d60498a-98f9-4637-ac0e-5f71af19d663" />
<img width="300" alt="channel_21_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/a54824e4-fc8e-4f04-84b2-47f28ba3f339" />

For comparison, here is CMB 5 as well:

<img width="300" alt="channel_22_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/c93a8205-419d-42a3-854a-c3553e472089" />
<img width="300" alt="channel_23_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/323ffb6c-269a-42a1-8595-a8d4518e3096" />
<img width="300" alt="channel_24_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/85bd44df-580d-4e10-80d3-434445412eef" />
<img width="300" alt="channel_25_sipmDAC_3600_flash" src="https://github.com/user-attachments/assets/562cfcc0-bd0a-41f7-b3b8-90fbb3c9873a" />

The "pattern" refers to the small visible effect of the first two channels looking like normal pedestal data with a 10-15 ADC count spread, and the third and fourth channels having a slightly larger spread of around 20-25 ADC counts, with the first looking like a slight oscillation and the latter more like a peak structure. This may look different for a larger dataset, but it has been observed in other datasets as well, so it was found to be noteworthy.


# Identifying misbehaving SiPMs and LEDs
Note that this section may be updated in the future, as this list was done by manually inspecting the data. An automated scan and analysis script to reliably identify misbehaving components (which can also be used at future test stands) is in the planning/making. The term "misbehaving" also refers to potentially fine-working components, which e.g. may be blocked by tape used to prevent light leakage into the CMBs. Nevertheless, this is a list of channels that may produce unreliable data during cosmic data taking and should be monitored.

The basic procedure goes as follows:
1. Flash the LEDs on CMB 1 (with an applied LED bias of 2800 DAC) and record the output of the SiPMs. 
2. Flash the LEDs on CMB 2 on the other side of the scintillator bar, and merely record that incoming signal with CMB 1, meaning only a SiPM bias is applied, but no LED bias.

- If all four SiPMs and LEDs on CMB 1 are behaving fine, we would expect clear pulses showing saturation or near-saturation for both step 1 and 2. 
- If an LED is misbehaving on CMB 1, we would not see a pulse in step 1 but would see one in step 2.
- If a SiPM is misbehaving on CMB 1, we would see no pulse in both step 1 and step 2.

This only works if CMB 2 is not showing any problems on the same channels as CMB 1, which has been encountered in a few cases. These will be put in a separate category called "Unidentifiable" for now. In other cases, pulses were smaller than expected. At an LED DAC of 2800 and SiPM DAC of 3600, the pulses should be in the saturation region (an example of pulses can be seen above). Cases were seen where the pulse was e.g. only 500 ADC counts high. These are, for now, put in the category of "Smaller pulses than expected" when the pulse height was below 600 ADC counts. This part of the list may be incomplete, as it is easy to miss, and an automated script would help.

* ROC 0:
    - Misbehaving SiPMs:
        - CH 40, 41 and 42 on CMB 9
    - Misbehaving LEDs:
        - CH25 on CMB 5
        - CH 43 on CMB 9
        - CH 54 - 57 on CMB 12
    - Unidentifiable: None
    - Smaller pulses than expected:
        - CH 56 and 57 on CMB 12 when recording (meaning SiPMs are somewhat misbehaving)
* ROC 1:
    - Misbehaving SiPMs:
        - All of CMB 8 (CH 36-39)
    - Misbehaving LEDs:
        - CH 6 on CMB 1
        - CH 48 on CMB 10
    - Unidentifiable: None
    - Smaller pulses than expected: Up to future investigations
* ROC 2:
    - Misbehaving SiPMs: None
    - Misbehaving LEDs:
        - CH 25 on CMB 5
        - CH 56 and 57 on CMB 12
    - Unidentifiable:
        - CH 27 on CMB 6 and CH 66 on CMB 14
    - Smaller pulses than expected:
        - CH 16 on CMB 3 and CH 52 on CMB 11 are on opposite sides, and both had smaller pulses than expected
* ROC 3:
    - Misbehaving SiPMs:
        - CH 65 on CMB 14
    - Misbehaving LEDs:
        - CH 27, 28 and 29 on CMB 6
        - CH 54 on CMB 12
    - Unidentifiable:
        - CH 30 on CMB 6 and CH 66 on CMB 14
    - Smaller pulses than expected:
        - CH 1 on CMB 0 when flashing
        - CH 43 on CMB 9 and CH 7 on CMB 1 (opposite side)
        - CH 52 on CMB 11 and CH 16 on CMB 3 (opposite side)

CH 46 on CMB 10, ROC 3 should be mentioned separately as it showed special behaviour. It did not go into undershoot and then back to the pedestal after saturation, but just slowly decreased in ADC counts.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/a49a4237-2d31-48d1-8135-9f1ce8c5d09b" />

