Firmware available on [Google Drive](https://drive.google.com/drive/u/0/folders/1idyBC5C-T-S8Z0fHYMGeBwHsVo6OhXoj) hosted by Jeremy and developed in [slaclab/ldmx-firmware](https://github.com/slaclab/ldmx-firmware) where the more recent versions are posted as releases.

# Status Check

## On ZCU
You can make sure that the firmware compatible with the HGCROC is active by looking in `/opt/ldmx-firmware/`.
For example
```sh
[eichl008@umn-zcu102-ldmx ~]$ ls -l /opt/ldmx-firmware/
total 8
lrwxrwxrwx 1 root root   30 May 29 17:01 active -> /opt/ldmx-firmware/hcal-zcu102
drwxr-xr-x 3 root root 4096 May 29 17:01 hcal-zcu102
drwxr-xr-x 3 root root 4096 Apr 11 16:37 lpgbt-zcu102
```
You can check the version of this firmware by inspecting the name of the installed RPM.
```
[eichl008@umn-zcu102-ldmx ~]$ rpm -qa '*dualtarget-zcu102*'
ldmxfw-hcal-zcu102-20250529_120007-10dbd92.noarch
```

<details>
<summary>Loading Firmware</summary>

On the ZCU, Jeremy has been packaging the firmware within RPMs which we can "install" and then "load".
1. Copy the RPM from the Google Drive onto the ZCU somehow
2. Install the RPM onto the system: `sudo dnf install /full/path/to/ldmxfw-dualtarget-zcu102-YYYYMMDD_HHMMSS-XXXXXXX.noarch.rpm`
3. Load firmware: `sudo fw-loader reload`

</details>

## On Bittware Host
```
cat /proc/datadev_N # N is index of Bittware you are talking to
cat /proc/datadev_0 # eg
```

<details>
<summary>Loading Firmware</summary>

If a SLAC-based firmware is already loaded on the card, then we can use Rogue to interact with the card since the SLAC firmware enables this Rogue connection.

```
# needs an environment that has access to PyRogue
sudo python path/to/slaclab/axi-pcie-core/scripts/updatePcieFpga \
  --dev /dev/datadev_0 \ # change `0` if more than one Bittware card
  --path path/to/directory/of/firmware/images
```

If the card does not have SLAC firmware (or it seems to be broken for some reason), then we need to fallback to using Bittware's software toolkit. Below, I've copied a summary of what I've done at UMN. You may need to change the `--device` index if there are more than one Bittware card in the machine. You will need to create a Bittware account and share the Bittware card's serial number in order to get access to the `bwconfig` software.

```
# 1. clear old firmware
bwconfig --device=0 --type=fpga --index=0 --erase
# 2. load new firmware into boot space
bwconfig --device=0 --load=path/to/image.bit --type=flash --index=0
# 3. boot FPGA from flash
bwconfig --device=0 --type=flash --index=0 --start
```

Now that the FPGA is configured and booted (double check with `bwconfig --list --device=0` to make sure FPGA 0 is "Loaded"), we need to have the system re-enumerate the PCIe busses connected to the system. Technically, you can do this with writing to some `/sys` files but that was not working on the host at UMN[0]. Instead we needed to do a _soft_ reboot (`sudo reboot`). The _soft_ is important - when doing a hard reboot (full power cycle) on the host at UMN, it seemed like the PCI enumeration happened _before_ the FPGA is full powered up - only a soft reboot (where the FPGA is left powered on) allowed for the card to be observed by the kernel.

You can make sure the card is visible with `lspci` although this does not work if the firmware on the FPGA is broken in such a way to prevent it from communicating its headers to the kernel. Bittware provides some reference firmwares that are helpful for testing in case you are suspicious of the firmware you are attempting to load.

[0]: This amounts to doing three writes:
```
# 1. detach device from driver
echo <PCI-address> | sudo tee /sys/bus/pci/devices/<PCI-address>/driver/unbind
# 2. remove device from enumeration
echo 1 | sudo tee /sys/bus/pci/devices/<PCI-address>/remove
# 3. rescan the PCI busses
echo 1 | sudo tee /sys/bus/pci/rescan
```
where `<PCI-address>` looks like `NNNN:MM:XX.Y` and is what was presented in `lspci` as the Bittware or SLAC card (depending on the firmware that was loaded).

</details>

# Versions

## CaloBittware
For the Bittware card with focus on HcalBackplane or Ecal Single Module Motherboard (SMM).
Formerly developed under the name `Esa25EcalBittware` but updated to acknowledge that it can and should
be used for both calorimeters and evolve into a general enough block that can handle more fibers as the
detector grows in size.

### CaloBittware-0x01000300-20261218102510-eichl008-b4c6ca0a
- piles of patches and bug fixes from running with the cosmic test stand at SLAC ESA
- https://github.com/slaclab/ldmx-firmware/releases/tag/calo-bittware%2F2026.10.27

### CaloBittware-0x01000000-20261027091131-eichl008-86dd052f
- rename and re-organization to make shared development easier
- version _before_ rush of development during cosmic test stand at the end of 2026
- https://github.com/slaclab/ldmx-firmware/releases/tag/calo-bittware%2F2026.10.27

### Esa25EcalBittware-0xFFFFFFFF-20251214130420-jmmans-8fb766f2
Add an extra "soft" optical-link reset

### Esa25EcalBittware-0xFFFFFFFF-20251205113601-jmmans-a81c1dd0
Functional Fast Control and DAQ for single-link

### Esa25EcalBittware-0xFFFFFFFF-20251115110324-jmmans-308059f0
Update for EcalSMM and prep for Fast Control and DAQ

### Esa25EcalBittware-0xFFFFFFFF-20251117092124-jmmans-9f468f0b
Original, able to do basic Slow Control motions with an HcalBackplane

## dualtarget-zcu102
This firmware is for the ZCU102 optically connected to an HcalBackplane or Ecal Single Module Motherboard (SMM).

### dualtarget-zcu102-20261204_113819-250bb096
- bug patches to buffer handling to enable faster data collection
- https://github.com/slaclab/ldmx-firmware/releases/tag/zcu%2F2026.12.04

### dualtarget-zcu102-20261015_144517-8f131b1f
- refactor structure and clock domain of blocks intending to be shared with APx
- add trigpath support for second ECON-T2 within the decoding, firmware histograms, and trigger decision
- https://github.com/slaclab/ldmx-firmware/releases/tag/zcu%2F2026.10.15

### dualtarget-zcu102-20260819_091245-a1455424
- completely isolate trigger path to mimic final system where trig and data paths live on different chips
- requires small but very important change to software to function, requires v3.14.1 of pflib

### dualtarget-zcu102-20260807_141018-9f7b783e
- decode STC sums using a LUT configurable by software
- sum 3 adjacent BX to get an amplitude per STC, do peak finding and application of trigger threshold on this sum
- 2 more blocks of firmware histograms (raw stream of decoded STC sums, peaks that are causing a trigger)

### dualtarget-zcu102-20260803_103816-dabe35bd
- same functionalities as previous version but built off a commit without local changes fixing a syntax error

### dualtarget-zcu102-20260730_124842-9089bc19
- patched up decoding of ECON-T packet for live FW histograms

### dualtarget-zcu102-20260723_124555-4b78e8db
- patched up trigger data capture block
- inclusion of basic any-high-peak trigger algorithm
- inclusion of firmware histogram block
- second `trigpath-1` block for potential access to trig LpGBT connected to other pair of SFP (untested)

### dualtarget-zcu102-20260624_151622-d51056fa
- latest build of same commit, unsure if there were uncommitted fixes to this build

### dualtarget-zcu102-20260624_135405-d51056fa
- more attempts to get BER down to zero between TRG lpGBT and software (ended up being an lpGBT configuration issue)
- partial fix to optical fiber error counting (works on DAQ fibers, unsure if interpreting correctly on TRG fibers)

### dualtarget-zcu102-20260512_150830-b76d4c81
- Include capture of words from the the TRIG fiber and we can now observe ECON-T/lpGBT alignment: [notes](https://github.com/LDMX-Software/pflib/wiki/Trigger-Link-from-HcalBackplane-on-ZCU).
- Add `econd-buffer-1` to enable data capture from SFP2/3

### dualtarget-zcu102-20260311_102835-9ef579c1
Update to patch synchronizing clock between DAQ and TRG links. `TRIG_LINK_CLOCK` and `TRIG_LINK_WORD` now match the `DAQ_*` rates (assuming [appropriate setup procedures](https://github.com/LDMX-Software/pflib/wiki/Trigger-Link-from-HcalBackplane-on-ZCU) have been done).

### dualtarget-zcu102-20251111_151444-fc2ec52
Another update to fix shifting the readout pointer now that the ECOND and
HGCROC are aligned, we could observe non-empty data packets.

### dualtarget-zcu102-20241104_193423-f99670b
Update to the dual target firmware to read empty data packets
from the mounted ECOND.

### dualtarget-zcu102-20250916_140921-26bbd6c
Original "dual target" firmware supporting access to the
HGCROC via the Hcal backplane board and its lpGBTs.

## hcal-zcu102
For the ZCU and focused on fiberless connections where the HGCROC Board is connected directly to the ZCU.

### hcal-zcu102-20261221_123019-b9580251
- Updated major version to distinguish firmware with multi-sampling (this one) from firmware without (2025).
- Patched fast control block to avoid occasional double-signal
- https://github.com/slaclab/ldmx-firmware/releases/tag/fiberless%2F2026.12.21

### hcal-zcu102-20261015_140801-8f131b1f
- Patched handling of buffer and fast commands to enable multi-sampling.
- :warning: some suspicion that the queuing system enabled in this firmware is not collecting the correct event always
- :warning: I forgot to bump the version number of the firmware, so this image should not be used to avoid confusion in the software.
- https://github.com/slaclab/ldmx-firmware/releases/tag/zcu%2F2026.10.15

### hcal-zcu102-20250529_120007-10dbd92
Patched an issue with the data alignment causing nibbles of data to be shuffled within a word.

You can actually observe the bug on prior versions of the firmware.
After aligning the elinks, change the idle frame and then observe the elinks.
```
ELINKS
  AUTO
  EXIT
ROC
  POKE
    DIGITALHALF_0
    IDLEFRAME
    0x1234567
  EXIT
ELINKS
  SPY
    0
```
This last command would return `0xa5274163` instead of the expected `0xa1234567`.

### hcal-zcu102-20250520_140433-10dbd92
Patched an issue where the readout pointer was not always being advanced.

### hcal-zcu102-20250304_120635-a71f935
Original