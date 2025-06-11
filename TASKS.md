More detail about some of the commands in the TASKS menu.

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

Example commands to enter into pftool:
```
TASKS
GEN_SCAN
# N events per parameter point
1
# Channel to select
0
# Trigger type
CHARGE
# Are there parameter to set constant for the whole scan?
Y
# Page:
REFERENCEVOLTAGE_0
# Parameter:
INTCTEST
# Value
1
# done adding more parameters?
N
# Page:
CH_0
# Parameter:
LOWRANGE
# Value
1
# done adding more parameters?
Y
# file of parameter points:
rough-calib-ampl-scan.csv
```