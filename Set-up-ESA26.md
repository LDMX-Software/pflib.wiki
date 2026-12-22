# ESA26 ECal + HCal bring-up and test run (srv-esa-nw01)

This is an attempt to create a workflow to enable taking cosmic data at ESA. These instructions largely follow what Tamas provided, and this description should be seen as a complement to that description.
# Note
This is still very much a work in progress, and I do not have access to check and understand all the code parts in this.

Everything runs from /u1/ldmx:

| What | Where |
|---|---|
| pflib (pftool, pfinit, pflpgbt, rogue-decoder) | /u1/ldmx/pflib (build in build/) |
| MPOD (ECal LV/HV), HCal B&K supplies | /u1/ldmx/mpod_control |
| run control, APx trigger (HcalTrig.py) | /u1/ldmx/ldmx-firmware/software |
| readout prep, run scripts | /u1/ldmx/esa26-runs |
| software power cycle of one ECal layer | /u1/ldmx/esa26-runs/tools/swpc-layer.sh |
| logs, HV hold logs | /u1/ldmx/esa26-runs/logs-YYYYMMDD, /u1/ldmx/esa26-runs/hv |

ECal probe temperature: `tail -n 1 /u1/tamasvami/temp-measure/run-month.log`.
Below about 14 C the ECal layers drop to EBO / no data seconds after a good align (11-Nov):
leave the LV on and let it warm up instead of power cycling.

## Process
Depending on your accessibility you might need to adjust your ssh connection as such:
```bash
ssh -XY <your-ssh-shortcut-to-srv-esa-nw01>
```
`-X` makes it possible to use the Graphical User Interface, GUI, on processes that run on remote servers, but still display it on your local machine. Not clear what `-Y` does, but it is similar and does the same thing as `-X`.

First one needs to set up the environment, and we are here using the environment defined in `/u1/ldmx`.
The following section initializes the environment and creates a log file for storing everything that is happening.

### ===== 0. Setup (every new terminal) =====
```bash
cd /u1/ldmx/pflib
source /u1/ldmx/miniforge3/etc/profile.d/conda.sh && conda activate ldmx-env-base
LOG=/u1/ldmx/esa26-runs/logs-$(date +%Y%m%d)      # e.g. logs-20261112
mkdir -p $LOG
export $LOG
```
In order to save things, both ordinary output and error message,  to your log file you can append the following line to the end of each command:
```bash
2>&1 | tee -a "$LOG/your_log.log"
```

### ===== 1. ECal LV off, wait 60 s =====
ECal HV must be off first (no hold running): this must print nothing

# Q 
Runs on ldmx needs access to that still !!!

#### 1.a 
First verifying that the high voltage ramping is NOT running
```bash
pgrep -af "^python3 step_iv_multi.py" 
```
#### 1.
Then in one terminal go to:
```bash
cd /u1/ldmx/mpod_control
```
and run:
The ldmx group is needed for this:
```bash
python3 mpod_control.py disable lv-ecal.json 
sleep 60
```


### ===== 2. pfinit all four layers on ECal =====

This is similar to: `./build/pfinit-opto-fiber config/pftool/hcal-backplane-esa.yaml`


#### 2.a
The handling of the HGCROC boards is done through pflib.
```bash
cd /u1/ldmx/pflib
```
We first need to establish the fiber connections for all layers/links by providing a configuration file:
```bash
./build/pfinit-opto-fiber config/pftool/ecal-smm-esa-l{0,1,2,3}.yaml
```
The yaml files look like this:
```bash
#ecal-smm-esa-l0.yaml
target:
  type: "EcalSMMBittware"
  ilink: 0
  rocmask: 0x36 # ROC0 and ROC3 not present
  dev: "/dev/datadev_1"
  roc_i2c_khz: 200

```
layer 2 and 3 also have this row, but it is not really used in this context:
```bash
 calib: calib: config/calib/ecal-smm-esa-l2/2026-10-28.yaml
```

#### 2.b
##### In another terminal
Here you power up the boards during the opto-fiber connection
When it asks to re-power, switch the LV on in a SECOND terminal:
```bash
cd /u1/ldmx/mpod_control && python3 mpod_control.py enable lv-ecal.json
```
then answer y here and go back

Must print nothing; otherwise go back to step 1:
```bash
grep "not achieving optical link lock" $LOG/pfinit.log
sleep 10
```
Now you can go back to your original terminal



#### ===== 3. Set the layers up =====
##### L2, L3, L1, L0: 
##### hard reset
##### calibration set
##### align
##### pedestal check 
##### L2
pftool stays at its menu when the script ends: type EXIT (or Ctrl-D) to leave.
L1 runs without ROC2 (and ROC5): config l1-roc0134, ECON-D eRx 0-3 off (10-Nov)

A short summary of how pftool works. You start pftool by `./build/pftool`, and `-s` means run the script that follows.

Then follows the commands that are used for the different tasks, like the hard reset, calibration and so on. You also have to provide configuration files for the different boards; here the configuration is based on what is happening when the bias voltage is set to 100 V. `config/pftool/ecal-smm-esa-l2-100v.yaml`, which uses this calibration file `/2026-11-03-100V.yaml`, which looks something like:
```yaml
base: config/hgcroc/ecal-hdfull-cms-mmts.yaml
fc:
  calib_delay: 17
masks:
  roc0:
    MASK_TOA: [19, 20]
roc0:
  REFERENCEVOLTAGE_0: {INV_VREF: 403, NOINV_VREF: 250, TOA_VREF: 179, TOT_VREF: 410}
  REFERENCEVOLTAGE_1: {INV_VREF: 402, NOINV_VREF: 250, TOA_VREF: 172, TOT_VREF: 406}
  CH_0: {TRIM_TOA: 57, TRIM_TOT: 44}
  CH_1: {TRIM_INV: 42, TRIM_TOA: 63, TRIM_TOT: 24}
  CH_2: {TRIM_INV: 24, TRIM_TOA: 43, TRIM_TOT: 31}
...
...
expected_pedestal:
  roc0: [109.0, 150.0, 149.0, 150.0, 153.0, 127.0, 149.0, 150.0, 149.0, 132.0, 151.0, 151.0, 150.0, 149.0, 149.0, 149.0, 149.0,
    149.0, 149.0, 149.0, 148.0, 149.0, 150.0, 140.0, 150.0, 150.0, 130.0, 149.0, 148.0, 149.0, 144.0, 149.0, 148.0, 149.0,
    150.0, 149.0, 147.0, 150.0, 150.0, 147.0, 149.0, 149.0, 186.0, 150.0, 149.0, 149.0, 149.0, 148.0, 149.0, 149.0, 175.0,
    149.0, 149.0, 149.0, 148.0, 127.0, 148.0, 148.0, 150.0, 150.0, 149.0, 130.0, 149.0, 148.0, 180.0, 138.0, 148.0, 150.0,
    148.0, 150.0, 134.0, 149.0]
```

###### L2 
Uses config file: `/config/pftool/ecal-smm-esa-l2-100v.yaml` 
-> with values from calib: 2026-11-03-100V.yaml

###### 3.a L2- HARDRESET
```bash
./build/pftool -s scripts/roc-hardreset.pfl config/pftool/ecal-smm-esa-l2-100v.yaml 2>&1 | tee -a $LOG/l2.log
```

###### 3.b L2 APPLY
Applies the values defined here: `2026-11-03-100V.yaml`
```bash
./build/pftool -s scripts/roc-apply-calib.pfl config/pftool/ecal-smm-esa-l2-100v.yaml 2>&1 | tee -a $LOG/l2.log
```
###### 3.c L2-PHASE_WORD_ALIGN AND ALIGN_ECON_LPGBT
Alignment between ECON-D and LPGBT and between ECON-D and the HGCROC
```bash
./build/pftool -s scripts/align-econd.pfl config/pftool/ecal-smm-esa-l2-100v.yaml 2>&1 | tee -a| tee $LOG/l2.log
```
###### 3.d L2-CHECK_PEDESTAL
Events 100
```bash
./build/pftool -s scripts/check-pedestal.pfl config/pftool/ecal-smm-esa-l2-100v.yaml 2>&1 | tee -a $LOG/l2.log
```

#### L3 ####
Same as for L2
Uses this file: config/calib/ecal-smm-esa-l3/2026-11-03-100V-roc023.yaml
-> with values in calib: 2026-11-03-100V-roc023.yaml
```bash
./build/pftool -s scripts/roc-hardreset.pfl config/pftool/l3-roc023-ecal-smm-esa-100v.yaml 
./build/pftool -s scripts/roc-apply-calib.pfl config/pftool/l3-roc023-ecal-smm-esa-100v.yaml 
./build/pftool -s scripts/align-econd-l3-roc023.pfl config/pftool/l3-roc023-ecal-smm-esa-100v.yaml 
./build/pftool -s scripts/check-pedestal.pfl config/pftool/l3-roc023-ecal-smm-esa-100v.yaml 
```

#### L1 ####
Same as for L2
Uses this file: config/pftool/l1-roc0134-ecal-smm-esa-100v.yaml
-> with values from: 2026-11-07-100V-roc0134.yaml
```bash
./build/pftool -s scripts/roc-hardreset.pfl config/pftool/l1-roc0134-ecal-smm-esa-100v.yaml
./build/pftool -s scripts/roc-apply-calib.pfl config/pftool/l1-roc0134-ecal-smm-esa-100v.yaml
./build/pftool -s scripts/align-econd-l1-no-roc5.pfl config/pftool/l1-roc0134-ecal-smm-esa-100v.yaml
./build/pftool -s scripts/check-pedestal.pfl config/pftool/l1-roc0134-ecal-smm-esa-100v.yaml 
```

#### L0 ####
Same as for L2
Currently not updated


#### ===== 4. Wait 60 s =====
Check all three again (L1 often loses sync after a minute)  
Note that L0 is still not included

It's not clear if this is still needed.
```bash
sleep 60
./build/pftool -s scripts/check-pedestal.pfl config/pftool/l1-roc0134-ecal-smm-esa-100v.yaml
./build/pftool -s scripts/check-pedestal.pfl config/pftool/ecal-smm-esa-l2-100v.yaml 
./build/pftool -s scripts/check-pedestal.pfl config/pftool/l3-roc023-ecal-smm-esa-100v.yaml 2>&1 | tee -a check-l3.log
```

#### ===== 5. =====
##### ECal HV: L2 (u302), L3 (u304), L1 (u305) together to 100 V, hold 6 h 
Go to `mpod_control` and create a log directory
```bash
cd /u1/ldmx/mpod_control
H=/u1/ldmx/esa26-runs/hv/hold-$(date +%Y%m%d-%H%M)      # new name every time
mkdir -p $H
```
###### Screen session
In a separate terminal, through screen a ramp-up of voltage is started in ECal.
```bash
screen -dmS ecal-hold bash -c "python3 step_iv_multi.py u302 u304 u305 --ilimit 10e-6 10e-6 20e-6 --voltages 100 --vmax 100 --rate 0.5 --dv 10 --max-dv 5 --abs-tol 2e-8 --hold 21600 --output $H | tee $H.log"
```
where `-d` means start the session in the background, `-m` kills it if it already exists and starts a new one, and `-S` is the naming flag for the name 'ecal-hold'. The `-dmS` keeps the command open until the command has finished running, so no killing is needed.

Then create another screen session for monitoring how it goes. First check whether the above process is running using `pgrep`
```bash
sleep 4
P=$(pgrep -f "^python3 step_iv_multi.py u302"); echo "scan pid $P"
```
Then listen on that PID:
```bash
screen -dmS ecal-holdguard bash -c "python3 iv_guard.py $H.log --channels u302 u304 u305 --pid $P --ramp-excess 2e-6 --vdip 1.0 --knee-from 100 | tee $H-guard.log"
```

###### Watch
Watch it live (Ctrl-C only stops watching, not the ramp):
tail -f $H.log



#####################################################
## HCal and the HCal trigger                        #
#####################################################

#### ===== 6  =====
##### A. HCal: LV, pfinit, SiPM bias, HV, ROCs

#### 6.a
##### In first terminal
Note that using `/u1/ldmx/mpod_control` requires access to the ldmx group. Alternatively, you can clone the power-supply-control repository and run the `hcal-ps-control.py` script.
```bash
cd /u1/ldmx/mpod_control # or /u1/username/power-supply-control
python3 hcal-ps-control.py --name hv --output off
```
One can also provide the 'y' by default such that you don't need to provide it physically like:
```bash
printf 'y\n' | python3 hcal-ps-control.py --name hv --output off
```
`printf 'y\n' | ` provides the 'y' when prompted to do so at the end of the command.

```bash
python3 hcal-ps-control.py --name lv --output off
python3 hcal-ps-control.py --name hv --read   # must be OFF before an LV cycle
python3 hcal-ps-control.py --name lv --read   # must be OFF before an LV cycle
```
If you would like to extract the output from the output so one can automate this:
```bash
state=$(python3 hcal-ps-control.py --name lv --read | awk ...)
```
`state=$()` runs the command inside the brackets, and whatever comes out of it is stored in state. ` awk '...'` reads line by line and performs what is inside the ''. 
```bash
state=$(python3 hcal-ps-control.py --name lv --read | awk '/^Output is currently /{print $4}')
echo "$state"
```
`\^` marks the start of the line, `$1=Output`, `$2=is`, `$3=currently` and `$4=state`


#### 6.b
##### In second terminal
Set up opto-fiber
Uses: calib: config/calib/hcal-backplane-esa/2026-11-18.yaml
```bash
cd /u1/ldmx/pflib
printf 'y\n' | ./build/pfinit-opto-fiber config/pftool/hcal-backplane-esa.yaml  | tee $LOG/pfinit-hcal.log
```
In order to make it work in a flow where any error in the optical connection will get errors further down the stream:
```bash
set -o pipefail
./build/pfinit-opto-fiber config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"
grep -q 'error: board not achieving optical link lock' "$LOG/pfinit-hcal.log" && { echo "link not locked — aborting"; exit 1; }
```


#### 6.c
##### In first terminal
Switch the LV on as soon as it says "waiting", in a second terminal:
```bash
printf 'y\n' | python3 hcal-ps-control.py --name lv --output on
```
Problems can occur, then one only needs to repeat point 6.b and 6.c but first turn the low voltage off and wait.
```bash
printf 'y\n' | python3 hcal-ps-control.py --name lv --output off
sleep 10
```
and then repeat 6.a and 6.b

#### 6.d
##### In second terminal
HCal SiPM bias: INIT (DACs to 0, 4.096 V ref) then all 16 SiPM ports to 3600, boards 0, 1, 2, 3
HV supply at 48 V; DACs reset at every LV cycle, so rerun after power-up. pftool uses the commands in `scripts/hcal-bias-3600.pfl` with configuration `config/pftool/hcal-backplane-esa.yaml`. 
```bash
./build/pftool -s scripts/hcal-bias-3600.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"

```



#### 6.e
##### In first terminal
Turn high voltage on
```bash
python3 hcal-ps-control.py --name hv --output on
```
or:
```bash
printf 'y\n' | python3 hcal-ps-control.py --name hv --output on
```
```bash
python3 hcal-ps-control.py --name hv --read                       # expect 48.00 V, ~60 mA
```

#### ===== 7  =====
##### In second terminal

#### 7.a
###### Hard reset
Make a hard reset
```bash
cd /u1/ldmx/pflib
./build/pftool -s scripts/roc-hardreset.pfl -s scripts/exit.pfl config/pftool/hcal-backplane-esa.yaml
```
```bash
-s scripts/exit.pfl 
```
is needed so one can exit the pftool menu. However if you stack several of these .pfl files after each other to streamline the process, you should not use it.

#### 7.b
###### Apply Calibration
Load the target calibration set (calib: in the target yaml) #Q Can't remember where
these files are produced that are used inside APPLY_CALIB
# Q Maybe missing EXIT
```bash
./build/pftool -s scripts/roc-apply-calib.pfl -s scripts/exit.pfl config/pftool/hcal-backplane-esa.yaml
```
#### 7.c
###### Align
Align HCal, loads config/econ/econd_hcal_esa.yaml which contains eRX and eTX settings
```bash
./build/pftool -s scripts/align-hcal.pfl -s scripts/exit.pfl config/pftool/hcal-backplane-esa.yaml
```


#### 7.d
###### Check
```bash
./build/pftool -s scripts/check-pedestal.pfl config/pftool/hcal-backplane-esa.yaml
```

#### 7.e
This is not applicable when running cosmics
For the LED flashing, we also want to ensure that AXIS is disabled, and DAQ enabled. The data becomes directed otherwise to the wrong location.
```bash
./build/pftool -s scripts/axis-off-daq-on.pfl config/pftool/hcal-backplane-esa.yaml
```


#########################################################
# ===== B. HCal trigger front end (ECON-Ts) =====       #
#########################################################
#### 8 
uses: config/econ/econt_hcal_stc.yaml # Sets eRX and eTX and the algorithm used for summing and triggering
config/esa26/trigped-roc0.yaml        # The pedestals are saved for later use
config/esa26/trigped-roc1.yaml        # The pedestals are saved 
config/esa26/trigped-roc2.yaml        # The pedestals are saved 
config/esa26/trigped-roc3.yaml        # The pedestals are saved 
config/esa26/adcth4.yaml              # The ADC value that should be triggered
```bash
./build/pftool -s scripts/esa26/econt-bringup.pfl -s scripts/exit.pfl config/pftool/hcal-backplane-esa.yaml  | tee $LOG/econt.log

```


#########################################################
# ===== C. APx trigger: alignment, LUT, thresholds =====#
#########################################################
#### 9
```bash
apx() { (source /u1/ldmx/ldmx-firmware/software/setup_env_esa.sh > /dev/null && python /u1/ldmx/ldmx-firmware/software/scripts/HcalTrig.py "$@"); }
apx status        # fcClk ~185720 kHz Checks the internal clock on the system and should agree with the external
apx align         # AlignPattern 0x526, AlignCaptureWait 41, ResetDecoders, ArmAligners
./build/pftool -s scripts/esa26/linkecon.pfl -s scripts/exit.pfl config/pftool/hcal-backplane-esa.yaml | tee $LOG/linkecon.log
apx check         # aligned True, fecErr 0, bc0 equal on all 6 eLinks
apx load-lut      # LUT + real data (run control does NOT do this)
apx thresholds
apx rate          # ~400 Hz
```


#### 10
ZS or pass-through (choose before the readout prep)

After an LV cycle the ECON-Ds of ECal and HCal come up in **pass-through** (all channels, all samples; ~40 GB/h at 400 Hz with L1-L3 + HCal).
For long runs use ZS (~3-5 GB/h). Do this at HV (ECal 100 V, HCal 48 V), after the 100 V pedestal check and before `prep.sh`
(the prep does not touch ZS). Each script takes fresh pass-through pedestals, writes c = pedestal + T with the known noisy-channel
masks, applies it and prints the kept channels per event of a 1000-event check (expect well below 1 per event).

```bash
# These scripts apply zero-suppression
# "Fresh pedestal measurement → per-channel thresholds = pedestal + T → apply known channel masks → verify with a 1000-event test → retry once if it looks broken."
bash /u1/ldmx/esa26-runs/tools/zs-ecal.sh l2      # T = 5, masks tools/zs/masks-l2.yaml
bash /u1/ldmx/esa26-runs/tools/zs-ecal.sh l3      # T = 5, masks-l3.yaml
bash /u1/ldmx/esa26-runs/tools/zs-ecal.sh l1      # T = 6 (ROC0/3) / 5 (ROC1/4), masks-l1.yaml
```
##### 10.b
```bash
bash /u1/ldmx/esa26-runs/tools/zs-hcal.sh         # c = pedestal + 10, 48 unmapped inputs masked
# back to pass-through: same scripts with "pt", e.g. bash /u1/ldmx/esa26-runs/tools/zs-ecal.sh l2 pt
```
An easy-to-read variant of zs-hcal.sh
```bash
#!/bin/bash
# Run with HCal HV on, before prep.sh.
# Usage: zs-hcal.sh [pt] — "pt" restores pass-through mode.

OUT=/u1/ldmx/esa26-runs/logs-$(date +%Y%m%d)-zs
HC=config/pftool/hcal-backplane-esa.yaml
mkdir -p "$OUT"

pgrep -f '[r]un_headless.py' >/dev/null && exit 1
pgrep -x pftool >/dev/null && exit 1

cd /u1/ldmx/pflib
source /u1/ldmx/miniforge3/etc/profile.d/conda.sh && conda activate ldmx-env-base

setzs() {
  printf 'TASKS\nSET_ZS_THRESHOLDS\nYAML\n%s\nEXIT\n' "$1"
}

# If arguemnt "pt" is provided which its not in this example
if [ "$1" = pt ]; then
  {
    setzs config/esa26/hcal-zs-defaults.yaml
    printf 'EXIT\n'
  } > "$OUT/pt-hcal.pfl"

  ./build/pftool -s "$OUT/pt-hcal.pfl" "$HC" \
    </dev/null > "$OUT/pt-hcal.log" 2>&1
  exit 0
fi

# Collect a 1000-event pass-through pedestal sample.
# It first produces a file hcal-pt.csv and then the file is 
# moved and renamed
./build/pftool -s scripts/esa26/zs-hcal-pt.pfl "$HC" \
  </dev/null > "$OUT/ped-hcal.log" 2>&1
mv -f hcal-pt.csv "$OUT/ped-hcal.csv"

# Generate thresholds at pedestal + 10 ADC; discard the generator's summary line.
python3 scripts/esa26/hcal_zs_yaml.py \
  "$OUT/ped-hcal.csv" 10 "$OUT/zs-hcal.yaml" >/dev/null

# Apply the thresholds and collect a 1000-event check run.
{
  setzs "$OUT/zs-hcal.yaml"
  cat <<'EOF'
DAQ
RESET
SETUP
FORMAT
CONFIG




DISABLE
ENABLE
N
N
EXIT
PEDESTAL
1000

zs-hcal-check
Y
SETUP
DISABLE
EXIT
EXIT
EXIT
EOF
} > "$OUT/zs-hcal.pfl"

./build/pftool -s "$OUT/zs-hcal.pfl" "$HC" \
  </dev/null > "$OUT/zs-hcal.log" 2>&1
mv -f zs-hcal-check.csv "$OUT/zs-hcal-check.csv"
```

If a pedestal capture shows many EBO / bad-link lines, the layer is not aligned: fix it first (step 4 / HCal step A), then rerun its ZS.
Outputs: /u1/ldmx/esa26-runs/logs-YYYYMMDD-zs.

# Pedestals at HV, readout prep, test run

THIS IS NOT CLEAR
And you also need ldmx access
```bash
# ===== 0. Setup (if this is a new terminal) =====
cd /u1/ldmx/pflib
source /u1/ldmx/miniforge3/etc/profile.d/conda.sh && conda activate ldmx-env-base
LOG=/u1/ldmx/esa26-runs/logs-$(date +%Y%m%d); mkdir -p $LOG

# HV must be holding (newest hold log):
grep -E "RESULT|holding" $(ls -t /u1/ldmx/esa26-runs/hv/hold-*.log | grep -v guard | head -1)
```

#### ===== 11. =====
NOT CLEAR WHY THIS IS NEEDED
```bash
./build/pftool -s scripts/check-pedestal.pfl config/pftool/l1-roc0134-ecal-smm-esa-100v.yaml | tee $LOG/hv-l1.log
./build/pftool -s scripts/check-pedestal.pfl config/pftool/ecal-smm-esa-l2-100v.yaml | tee $LOG/hv-l2.log
./build/pftool -s scripts/check-pedestal.pfl config/pftool/l3-roc023-ecal-smm-esa-100v.yaml | tee $LOG/hv-l3.log
```
For the HCal
```bash
./build/pftool -s scripts/check-pedestal.pfl config/pftool/hcal-backplane-esa.yaml | tee $LOG/hv-hcal.log
grep "median offset" $LOG/hv-*.log
```



#### ===== 12.  =====
Readout prep: L1OFFSET (ECal 66, HCal 63), 5 samples, central L1As
And you also need ldmx access
After this, NO other pftool until the run is over (any pftool start switches the central L1As off).
```bash
bash /u1/ldmx/esa26-runs/prep.sh
```
Good: four lines "2 enabled (expect 2)". Full output of one: bash /u1/ldmx/esa26-runs/prep-one.sh l2

#### ===== 13. =====
NOT INVESTIGATED
2 min test run
```bash
cd /u1/ldmx/ldmx-firmware/software/scripts
source ../setup_env_esa.sh
python run_headless.py --config ../config/Esa26EcalHcalTrig.yml --hcal-trig --minutes 2 --every 30 | grep -v EventHeader | tee $LOG/run-test.log
```
with the TS:
```bash
python run_headless.py --config ../config/Esa26EcalHcalTrigTs15.yml --hcal-trig --ts --minutes 2 --every 30 | grep -v EventHeader | tee $LOG/run-ts.log
```
or N runs of M minutes with prep before each (stop after the current run: touch /u1/ldmx/esa26-runs/STOP_ALL):
     bash /u1/ldmx/esa26-runs/run-hcal-ecal.sh N M        # no TS
     bash /u1/ldmx/esa26-runs/run-ts-hcal-ecal.sh N M     # with TS

# or in the GUI:
```bash
python Esa26Gui.py --no-generic --no-ts --no-tracker --no-ecal
```
Meaning that HCal is used, and the HCal trigger.

Note that you need:
```bash
ssh -X srv-esa
```
in order for the GUI to appear on your local machine, and given that your shorthand for the ldmx server is `srv-esa`.
