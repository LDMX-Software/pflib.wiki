
# ROC CALIBRATION
Make sure the firmware is loaded. If not: `sudo fw-loader load hcal-zcu102`.

Setup the ROC: `cd pflib/build/`, then `./pftool ../config/pftool/config_name.yaml`. Use the specific config for your setup. 

`DAQ.SETUP.STANDARD`
`EXPERT.ELINKS.AUTO`

Now you're ready to calibrate the H2GCROC. When running the following scripts, if asked whether or not to save the settings to the ROC, chose YES.

The calibration process follows these steps:
1. Local pedestal alignment (`LEVEL_PEDESTALS`)
2. Global pedestal alignment (`INV_VREF_SCAN_LUND`)
3. Second local pedestal alignment (`LEVEL_PEDESTALS`)
4. `TOA` alignment (`TOA_VREF_SCAN`)
5. `TRIM_TOA` alignment (Currently not working!)
5. `TOT` alignment (`TOT_SCAN`)

## Plot pedestals

Before changing any parameters, you might want to check the general state of each channel. Take pedestal data:
`DAQ/PEDESTAL

Open another terminal and 
`cd /pflib`
plot the produced `.csv`data with
```
python ana/pedestal/violinplot.py build/pedestal_{RUNNUMBER}.csv -o NAME_pedestal.png --ylim {lower} {upper}
```

You should see something like this:

<img width="450" height="450" alt="500948550-cf125980-e9de-475f-9895-fc6d96476d07" src="https://github.com/user-attachments/assets/ce5efa0b-b807-4848-ac58-6eaa15fc686b" />



## LEVEL_PEDESTALS

Aligns the pedestals over each link. Run 
```
TASKS
	LEVEL_PEDESTALS
```

Now the pedestal distribution should look something like this:

<img width="450" height="450" alt="500948611-a6d3a027-496d-4622-95b6-d966528d999a" src="https://github.com/user-attachments/assets/4111bdfe-b2f5-4211-a3da-8d476c4f444a" />


## INV_VREF_SCAN_LUND

Now we set the reference voltage over the ADCs. This means we align the average pedestal to some target value. Run
```
TASKS
	INV_VREF_SCAN_LUND
```

Now the pedestals should look something like this:

<img width="450" height="450" alt="500948665-b0e68d77-f058-484c-b8cd-3b243bd4331e" src="https://github.com/user-attachments/assets/67e224c6-150d-42d9-9723-bcd06002aded" />


given a target `ADC` of 100. 

You can also chose to plot the pedestal distributions. Plot with
```
python ana/pedestal/distributions.py build/pedestal_{RUNNUMBER}.csv
```
which should provide distributions for each link, looking something like this:

<img width="800" height="450" alt="pedestal_distribution" src="https://github.com/user-attachments/assets/09d2f9a9-116b-4f99-bb8f-087f36e0f802" /> 

==Note!== 
There are currently two versions of `INV_VREF_SCAN`. The second is [under development]{[https://github.com/LDMX-Software/pflib/tree/inv_vref_algo_2}](https://github.com/LDMX-Software/pflib/tree/inv_vref_algo_2%7D). 

## TOA_VREF_SCAN

Aligns the global `TOA` parameters. 
Run
```
TASKS
	TOA_VREF_SCAN
```

See Analysis section below for plotting.

## TRIM_TOA (Currently not working!)

This script is still under development!
Run
```
TASKS
	TRIM_TOA_SCAN
```

## TOT_SCAN

Aligns the global and local `TOT` parameters. 
Run
```
TASKS
	TOT_SCAN
```

# Analysis

## TOT and TOA s-curves
To analyze `TOA` and `TOT` results, first take data using
```
TASKS
	CHANNEL_WISE_CALIB_SCAN
```

Chose steps between calibs <= 10 for a precise analysis, but note that this will take some time. All other input parameters can be kept to default. Now you will have `TOA` and `TOT` data for each channel on the chip.
To analyze the data, run the following in your terminal
```
cd pflib
python ana/tot/s-curves.py build/channel-wise-calib-scan_{DATE}_{TIME}.csv 
```

This will produce the following figures:

<img width="800" height="450" alt="toa_s_curve" src="https://github.com/user-attachments/assets/b5efe128-a296-4235-9123-893c62562dcd" />

<img width="800" height="450" alt="tot_s_curve" src="https://github.com/user-attachments/assets/6220e25e-3507-4193-aa3a-22d5169b5d55" />




which shows the s-curves of the `TOT` and `TOA`. This figure:

<img width="800" height="450" alt="adc_linearity" src="https://github.com/user-attachments/assets/ef795a3e-4f02-4c33-9923-caf4ea82a255" />


shows the linearity of the `ADC` in the non-saturated regime. The line `max non-saturated` is an indicator of when the `TOT` is triggering, i.e. it is synonymous with the `TOT` threshold.

## TOA time walk

Using the same data as for the s-curves, run
```
python ana/toa/toa_time_walk.py build/channel-wise-calib-scan_{DATE}_{TIME}.csv 
```

which will produce the following figure:

<img width="800" height="450" alt="toa_time_walk" src="https://github.com/user-attachments/assets/abb8c9ee-5650-4594-8570-f62259839ca0" />



showing the time walk of the `TOA` on all channels.