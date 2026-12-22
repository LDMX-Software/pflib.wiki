# Set Up HCal at ESA26

These instructions can be followed to set up what's needed to get to the point where you can start to take pedestals and create LED-flashes inside pftool.

## Requirements

You need a SLAC account and access to the s3df server as well.

The following script can be seen as a shorthand version of 'Set-up-ESA26':

```bash
#!/usr/bin/env bash
# esa_hcal_setup.sh
set -euo pipefail

# This gives you a log file with the date
LOG=/your/path/choise/to/store/logs-$(date +%Y%m%d)
export $LOG
mkdir -p "$LOG"

```

In order to be able to use `hcal-ps-control.py` one needs to clone the power-supply-control. First ssh into your home directory on srv-esa-nw01:

```bash
git clone https://github.com/LDMX-Software/power-supply-control.git
```

Then go to the repository:

```bash
cd /u1/username/power-supply-control

printf 'y\n' | python3 hcal-ps-control.py --name hv --output off 2>&1 \
  | tee -a "$LOG/power.log"
printf 'y\n' | python3 hcal-ps-control.py --name lv --output off 2>&1 \
  | tee -a "$LOG/power.log"
```

Where `printf 'y\n' |` means `y` "flows" into the script and automatically provides an answer when the user is prompted to decide. `2>&1` makes errors end up in the standard output, and ` | tee -a "$LOG/power.log"` puts the output on screen and appends (`-a`) to the provided log file.

```bash
sleep 10 # To give the system some time
```

Since one needs to configure the `opto-fiber`-link while turning the Low Voltage ON, one has to create a separate terminal so that one can do 2 things at the same time. Here this is done using screen.

```bash
screen -dmS lv_on bash -c '
  sleep 1
  cd /u1/username/power-supply-control || exit
  set -euo pipefail
  printf "y\n" | python3 hcal-ps-control.py --name lv --output on 2>&1 \
    | tee -a "$LOG/power.log"
'
```

where `-dmS` creates a session that is already detached and does not interfere with the current session. `lv_on` is just a name of the session, and `bash -c` tells it to run bash scripts inside this session, `sleep 1` is needed to make it possible to start `opto-fiber` first. `cd /u1/username/power-supply-control || exit` tries to move to the directory and stops if not possible. `set -euo pipefail` makes the script stop if any errors appear.

When the `hcal-ps-control.py` starts to power up, it is time to set up the `opto-fiber`-link.

This script sets up the fiber connections for all layers/links by providing a configuration file `config/pftool/hcal-backplane-esa.yaml`

```bash
cd /u1/username/pflib
printf 'y\n' | ./build/pfinit-opto-fiber config/pftool/hcal-backplane-esa.yaml 2>&1 \
  | tee "$LOG/pfinit-hcal.log"
```

HCal SiPM bias: INIT (DACs to 0, 4.096 V ref) then all 16 SiPM ports to 3600, boards 0, 1, 2, 3

HV supply at 48 V; DACs reset at every LV cycle, so rerun after power-up. pftools uses the commands in `scripts/hcal-bias-3600.pfl` with configuration `config/pftool/hcal-backplane-esa.yaml`.

```bash
./build/pftool -s scripts/hcal-bias-3600.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"
```

Turn the high voltage on:

```bash
cd /u1/username/power-supply-control
printf 'y\n' | python3 hcal-ps-control.py --name hv --output on
```

# Reset Apply Align

These scripts contain pftools commands that are applied in sequence to first make a hard reset, then apply the calibration values defined in `calib: config/calib/hcal-backplane-esa/2026-11-18.yaml`, and finally the ADSC values are aligned. Note also that the mini script `scripts/exit.pfl` is only there because the other scripts come from Tamas' recipe and are structured in a slightly different way, but in order to keep this guidance as close as possible to the recipe this mini script is needed to get out of pftools. This script needs to be added to your scripts folder:

```bash
# pflib/scripts/exit.pfl
# Just to exit the pftool menu
EXIT
```

Then one can run the following

```bash
cd /u1/username/pflib
./build/pftool -s scripts/roc-hardreset.pfl -s scripts/exit.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"
./build/pftool -s scripts/roc-apply-calib.pfl -s scripts/exit.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"
./build/pftool -s scripts/align-hcal.pfl -s scripts/exit.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"
```

# Check

Checking the pedestals

```bash
./build/pftool -s scripts/check-pedestal.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"
```

# For LED-Flashing

This is needed since by default the readout requires an L1A trigger in order to be read out. This script makes it possible to extract the values as we do in the lab setup.

```bash
./build/pftool -s scripts/axis-off-daq-on.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"
```

# For starting pftool

Then one can just start pftool as we do in our lab environment.

```bash
./build/pftool config/pftool/hcal-backplane-esa.yaml
```

It might happen that you get some warnings, but just give it a try one more time; cross your fingers and you will see that everything works out just fine.

# Change the default storing path

It can be convenient to change the path to where all the files produced during testing are stored. That can be done in the config file:

```bash
config/pftool/hcal-backplane-esa.yaml
```

this is the file that is added such that pftool is configured to the current back-plane:

```bash
./build/pftool config/pftool/hcal-backplane-esa.yaml
```

The file typically looks like this:

```bash
target:
  type: "HcalBackplaneBittware"
  ilink: 0
  dev: "/dev/datadev_2"
  boardmask: 0b1111 # all four HGCROCs (HGCROC1 added 18-Nov)
calib: config/calib/hcal-backplane-esa/2026-11-18.yaml
```

by adding this:

```bash
pftool:
  default_output_directory: /your/path/choise/to/store/csv
```

the file becomes:

```bash
target:
  type: "HcalBackplaneBittware"
  ilink: 0
  dev: "/dev/datadev_2"
  boardmask: 0b1111 # all four HGCROCs (HGCROC1 added 18-Nov)
calib: config/calib/hcal-backplane-esa/2026-11-18.yaml
pftool:
  default_output_directory: /your/path/choise/to/store/csv
```

Then just:

```bash
./build/pftool config/pftool/hcal-backplane-esa.yaml
```

and you are good to go.

# All at ones
```bash
#!/usr/bin/env bash
# esa_hcal_setup.sh — Set Up HCal at ESA26, all commands in order.
# Run on srv-esa-nw01 (ssh into your home dir there first).
set -euo pipefail

# --- log file with the date --------------------------------------------------
LOG=/your/path/choise/to/store/logs-$(date +%Y%m%d)
export LOG
mkdir -p "$LOG"

# --- 1. clone power-supply-control ------------------------------------------
cd ~
git clone https://github.com/LDMX-Software/power-supply-control.git

# --- 2. power off HV, then LV ------------------------------------------------
cd /u1/username/power-supply-control
printf 'y\n' | python3 hcal-ps-control.py --name hv --output off 2>&1 \
  | tee -a "$LOG/power.log"
printf 'y\n' | python3 hcal-ps-control.py --name lv --output off 2>&1 \
  | tee -a "$LOG/power.log"

sleep 10 # To give the system some time

# --- 3. LV on in a detached screen session ----------------------------------
# (so the next step can do the opto-fiber link at the same time)
screen -dmS lv_on bash -c '
  sleep 1
  cd /u1/username/power-supply-control || exit
  set -euo pipefail
  printf "y\n" | python3 hcal-ps-control.py --name lv --output on 2>&1 \
    | tee -a "$LOG/power.log"
'

# --- 4. opto-fiber link, while LV is powering up ----------------------------
cd /u1/username/pflib
printf 'y\n' | ./build/pfinit-opto-fiber config/pftool/hcal-backplane-esa.yaml 2>&1 \
  | tee -a "$LOG/pfinit-hcal.log"

# --- 5. HCal SiPM bias: INIT, then all 16 ports to 3600 (boards 0-3) --------
./build/pftool -s scripts/hcal-bias-3600.pfl config/pftool/hcal-backplane-esa.yaml \
  | tee -a "$LOG/pfinit-hcal.log"

# --- 6. high voltage on (48 V) ----------------------------------------------
cd /u1/username/power-supply-control
printf 'y\n' | python3 hcal-ps-control.py --name hv --output on \
  | tee -a "$LOG/power.log"

# --- 7. scripts/exit.pfl — needed by the ROC scripts from Tamas' recipe -----
cd /u1/username/pflib
cat > scripts/exit.pfl <<'EOF'
# Just to exit the pftool menu
EXIT
EOF

# --- 8. reset, apply calib, align -------------------------------------------
./build/pftool -s scripts/roc-hardreset.pfl -s scripts/exit.pfl \
  config/pftool/hcal-backplane-esa.yaml | tee -a "$LOG/pfinit-hcal.log"
./build/pftool -s scripts/roc-apply-calib.pfl -s scripts/exit.pfl \
  config/pftool/hcal-backplane-esa.yaml | tee -a "$LOG/pfinit-hcal.log"
./build/pftool -s scripts/align-hcal.pfl -s scripts/exit.pfl \
  config/pftool/hcal-backplane-esa.yaml | tee -a "$LOG/pfinit-hcal.log"

# --- 9. check pedestals ------------------------------------------------------
./build/pftool -s scripts/check-pedestal.pfl config/pftool/hcal-backplane-esa.yaml \
  | tee -a "$LOG/pfinit-hcal.log"

# --- 10. for LED flashing (no L1A trigger required) -------------------------
./build/pftool -s scripts/axis-off-daq-on.pfl config/pftool/hcal-backplane-esa.yaml \
  | tee -a "$LOG/pfinit-hcal.log"

# --- 11. start pftool interactively -----------------------------------------
# ./build/pftool config/pftool/hcal-backplane-esa.yaml

```
