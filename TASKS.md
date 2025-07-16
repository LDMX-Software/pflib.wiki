More detail about some of the commands in the TASKS menu.

# SET_TOA
This function can be called upon in TASKS commands to set the TOA threshold of a given channel. Currently, this function works on the TOA calibration method as described in https://doi.org/10.1016/j.nima.2022.167863. However, other methods of calibration exist and should be analyzed (https://github.com/LDMX-Software/pflib/pull/177#issuecomment-3073984379). This function is meant as a baseline for implementing other, and more in-depth, calibrations.

Instead of using a writer for the daq runs, the function utilizes the pflib::DecodeAndBuffer class which keeps a buffer of event packets from the most recent run. This buffer can then be read out and analyzed between every run. The TOA threshold is set to the first threshold with TOA efficiency equal to 1.

## Inputs
- Target
 - Target class instance `tgt` that is used for charge injections.
- ROC
 - ROC class instance `roc` that is used to apply parameters.
- Channel
 - This is the channel where the charge injections take place.

## Returns
This function doesn't return anything, but applies the `TOA_VREF` (global TOA threshold) parameter to the ROC.

## Usage
This function is called with the following line:
set_toa(tgt, roc, channel);

# GEN_SCAN
This is an attempt to generalize the scanning infrastructure so that folks can avoid writing C++ if they are just testing out a different parameter scan.

> [!CAUTION]
> If you find yourself re-using a scan frequently or you expect a scan to be done on multiple HGCROCs,
> you should spend time translating it into its own C++ menu command to ease reproducibility.

The basic idea here is that the user supplies a "parameter points file" which is just a CSV containing the different parameter values to test.
The command then goes through the different rows of the CSV and does a data collection run for each of those "parameter points".

## Inputs
- Number of events per parameter point
  - Since the total number of rows in the output data file is the number of input rows times the number of events, it is a good idea to keep this number small when starting out.
- Channel to select
  - This is the channel whose samples will be written into the output file. All other channel data will be discarded.
- Trigger type
  - either PEDESTAL or CHARGE, choice of fast control command to send to the chip
- Scan Wide Parameters
  - The user can additionally set any number of "scan wide" parameters which will be applied for the all of the runs within the scan. The scan wide parameters along with the other inputs are written into the JSON header of the output CSV file.
- File of parameter points
  - The CSV file containing the parameter points to scan
  - The reason we use an intermediate file is so that you (the user) can construct the CSV file however you like. For example, a simple Python script could prepare a parameter points file containing arbitrary parameters and values for you.
- Output file path
  - path to output pflib CSV file

## Output
The output file will look like a CSV except with the first line being JSON starting with a `#`.
This is keeping with the format of a "pflib CSV" that can be read with
[a Python function in pflib/ana](https://github.com/LDMX-Software/pflib/blob/main/ana/read.py)

## Example
You can use this infrastructure to do a rough calibration amplitude scan.

`rough-calib-ampl-scan.csv`:
```csv
referencevoltage_0.calib
64
128
256
512
1024
2048
```

Example pftool input/output view:
```
 > GEN_SCAN 
Number of events per parameter point:  [1] 
Channel to select:  [42] 0
Trigger type: CHARGE 
Are there parameters to set constant for the whole scan?  (Y/N)  [N] Y
Page: REFERENCEVOLTAGE_0
Parameter: INTCTEST 
Value: 1
Done?  (Y/N)  [N] 
Page: CH_0 
Parameter: LOWRANGE 
Value: 1
Done?  (Y/N)  [N] Y
File of parameter points: rough-calib-ampl-scan.csv 
(2025-06-11 20:07:20) [pftool.tasks]  info: loading parameter points file...
(2025-06-11 20:07:20) [pftool.tasks]  info: successfully loaded parameter points
Filename:  [../data/rough-calib-ampl-scan-2025-06-11-200720.csv] 
(2025-06-11 20:08:29) [pftool.tasks]  info: running test parameter point 0 / 6
(2025-06-11 20:08:29) [pftool.tasks]  info: running test parameter point 1 / 6
(2025-06-11 20:08:29) [pftool.tasks]  info: running test parameter point 2 / 6
(2025-06-11 20:08:29) [pftool.tasks]  info: running test parameter point 3 / 6
(2025-06-11 20:08:29) [pftool.tasks]  info: running test parameter point 4 / 6
(2025-06-11 20:08:29) [pftool.tasks]  info: running test parameter point 5 / 6
```
And the output file looks like
```
# {"parameter_points_file":"rough-calib-ampl-scan.csv","channel":0,"nevents_per_point":1,"trigger":"CHARGE","scan_wide_params":{"CH_0":{"LOWRANGE":1},"REFERENCEVOLTAGE_0":{"INTCTEST":1}}}
referencevoltage_0.calib,Tp,Tc,adc_tm1,adc,tot,toa
64,false,false,198,206,-1,0
128,false,false,199,211,-1,0
256,false,false,195,226,-1,0
512,false,false,199,251,-1,0
1024,false,false,198,305,-1,0
2048,false,false,199,410,-1,0
```

# PARAMETER_TIMESCAN
The user can do a timescan and see how the ADC is affected for a varying parameter. The timescan takes a sample once per pulse for a selected  BX offset relative to the start of the pulse (`charge_to_l1a`) and a selected phase (`phase_strobe`) within that BX.

## Inputs
- Number of events per parameter point
  - Since the total number of rows in the output data file is the number of input rows times the number of events, it is a good idea to keep this number small when starting out.
- preCC (pre-current conveyor)
  - The user can select if they want to do a charge injection with the pre-current conveyor capacitor.
- Highrange
  - The user can select between a highrange or lowrange charge injection, given that preCC is false.
- totscan
  - If the user would like to scan TOT, this option reduced the samples per BX to 1, to not reproduce multiple TOT triggers per BX.
- TOA threshold
  - The user can select a TOA threshold, keeping in mind that there are values of the TOA threshold where the TOT doesn't trigger, given that totscan is true.
- TOT threshold
  - The user can select a TOT threshold, given that totscan is true.
- Calib
  - Select pulse charge height.
- Channel to select
  - This is the channel whose samples will be written into the output file. All other channel data will be discarded.
- Start BX
  - The BX to start scanning in
- Number of BX
  - The number of BXs to scan.
- Output file path
  - path to output pflib CSV file.
- File of parameter points
  - The CSV file containing the parameter points to scan
  - The reason we use an intermediate file is so that you (the user) can construct the CSV file however you like. For example, a simple Python script could prepare a parameter points file containing arbitrary parameters and values for you.

## Output
The CSV output format is the standard pflib format as in GEN_SCAN.
The second row will contain information of the given parameter.

## Example


# VT50_SCAN
The purpose of this command is to scan the calib range for the V_t50 of the TOT. The V_t50 is the calib value when the tot efficiency is 50%.
To achieve this goal, the command checks the value of the TIT efficiency at selected calib values. The V_t50 is "honed in on" in with one of two methods: the **binary** and **bisectional** search methods. Both methods seem to provide the same results, and the reason why a second method was produced was to verify the other.

## Inputs
- Number of events per parameter point
  - This number determines the resolution of the TOT efficiency. A higher number gives better resolution.
- preCC (pre-current conveyor)
  - The user can select if they want to do a charge injection with the pre-current conveyor capacitor.
- Highrange
  - The user can select between a highrange or lowrange charge injection, given that preCC is false.
- Search method
  - The search method for honing in on the V_t50. Choose between binary and bisectional.
- Channel to select
  - This is the channel whose samples will be written into the output file. All other channel data will be discarded.
- TOA threshold
  - The user can select a TOA threshold, keeping in mind that there are values of the TOA threshold where the TOT doesn't trigger.
- Vref lower
  - The smallest TOT threshold value to scan.
- Vref upper
  - The largest TOT threshold value to scan.
- nsteps
  - The number of steps between TOT thresholds.
- Output file path
  - path to output pflib CSV file.


## Output
The CSV output format is the standard pflib format as in GEN_SCAN.
The second and third row will contain information of the TOT threshold and calib value, respectively.
Using vt50_scan.py in pflib/ana/charge/ the user can plot the tot efficiency curves for all scanned TOT thresholds.

## Example



