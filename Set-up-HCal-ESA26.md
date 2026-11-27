# Set Up HCal at ESA26
These instructions can be followed to set up whats needed to get to the point where you can start to take pedistals, create LED-flashes inside pftool.

## Requirements
You need a SLAC account and access to the s3df server as well.

The following script can be seen as shorthand version of 'Set-up-ESA26':

```bash
#!/usr/bin/env bash
# esa_hcal_setup.sh
set -euo pipefail

LOG=/your/path/choise/to/store/logs-$(date +%Y%m%d)
export LOG
mkdir -p "$LOG"

cd /u1/halin/power-supply-control

printf 'y\n' | python3 hcal-ps-control.py --name hv --output off 2>&1 \
  | tee -a "$LOG/power.log"
printf 'y\n' | python3 hcal-ps-control.py --name lv --output off 2>&1 \
  | tee -a "$LOG/power.log"

sleep 10

screen -dmS lv_on bash -c '
  sleep 1
  cd /u1/halin/power-supply-control || exit
  set -euo pipefail
  printf "y\n" | python3 hcal-ps-control.py --name lv --output on 2>&1 \
    | tee -a "$LOG/power.log"
'

cd /u1/halin/pflib
printf 'y\n' | ./build/pfinit-opto-fiber config/pftool/hcal-backplane-esa.yaml 2>&1 \
  | tee "$LOG/pfinit-hcal.log"

./build/pftool -s scripts/hcal-bias-3600.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"

cd /u1/halin/power-supply-control
printf 'y\n' | python3 hcal-ps-control.py --name hv --output on

cd /u1/halin/pflib
./build/pftool -s scripts/roc-hardreset.pfl -s scripts/exit.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"
./build/pftool -s scripts/roc-apply-calib.pfl -s scripts/exit.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"
./build/pftool -s scripts/align-hcal.pfl -s scripts/exit.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"
# Check
./build/pftool -s scripts/check-pedestal.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"

# For LED-Flashing
./build/pftool -s scripts/axis-off-daq-on.pfl config/pftool/hcal-backplane-esa.yaml | tee "$LOG/pfinit-hcal.log"

# For starting pftool
./build/pftool config/pftool/hcal-backplane-esa.yaml
```
It might happen so that you get some warnings but just give it a try one more time, cross your fingers and you will see that everything will works out just fine.

## Change the default storing path
It can be convinent to cahnge the path to where all the files produced during testing. That can be done in the config file:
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
by ading this:
```bash
pftool:
  default_output_directory: /your/path/choise/to/store/csv
```
the files becomes:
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







