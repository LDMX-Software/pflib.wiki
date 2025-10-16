By "Direct ZCU" I mean connecting directly to the HGCROC from the ZCU.
By "ZCU->lpGBT->HGCROC" I mean connecting to the HGCROC via optical links from the lpGBT which is connected to the ZCU.

Original development done by Jeremy at UMN, follow up testing done by Cristina and UVA.

Using the `dualtarget-zcu102` firmware and working on the `v3.7.0` pflib.

### Set Up
Connect Hardware: enabling the SFP0 TX with a jumper in the ZCU
Get current `GTHCLK`:
```
./pflpgbt --do 0
 > OPTO
 > FULLSTATUS
```
Correct the clock:
```
python3 -m venv venv --prompt set_refclk_venv
. venv/bin/activate
pip install smbus2
python3 ../app/set_refclk.py --curclk 0x24413
# 0x24413 is the GTHCLK from above
```
Make sure both RX and TX Polarity are 0.
```
./pflpgbt --do 0
 > OPTO
 > POLARITY
```
And then do a reset and link trick.
```
 > RESET
 > LINKTRICK
```
Want to see a `1` in the `READY` row of `OTPO.FULLSTATUS` to continue.
```
$ ./pflpgbt --do 0
> OPTO
> FULLSTATUS
Polarity -- TX: 0  RX: 0
Optical status:
  BUFFBYPASS_DONE      : 0x0001
  BUFFBYPASS_ERROR     : 0x0000
  CDR_LOCK             : 0x0cda
  CDR_STABLE           : 0x0000
  LINK_ERRORS          : 0x0000
  NOT_IN_RESET         : 0x0001
  READY                : 0x0001
  RX_RESETDONE         : 0x0001
  TX_RESETDONE         : 0x0001
Optical rates:
  AXIS_clk             : 320.639 MHz (0x4e47f)
  CLOCK_40             : 40.080 MHz (0x9c90)
  DAQ_LINK_CLOCK       : 320.639 MHz (0x4e47f)
  DAQ_LINK_ERROR       : 0.000 MHz (0x0000)
  DAQ_LINK_WORD        : 40.080 MHz (0x9c90)
  EXT_REFCLK           : 0.000 MHz (0x0000)
  GTH_REFCLK           : 320.638 MHz (0x4e47e)
  RX00                 : 319.941 MHz (0x4e1c5)
  RX01                 : 320.424 MHz (0x4e3a8)
  RX02                 : 319.941 MHz (0x4e1c5)
  RX03                 : 320.712 MHz (0x4e4c8)
  RX04                 : 320.639 MHz (0x4e47f)
  RX05                 : 319.940 MHz (0x4e1c4)
  RX06                 : 320.467 MHz (0x4e3d3)
  RX07                 : 320.356 MHz (0x4e364)
  RX08                 : 320.639 MHz (0x4e47f)
  RX09                 : 319.941 MHz (0x4e1c5)
  RX10                 : 320.516 MHz (0x4e404)
  RX11                 : 320.468 MHz (0x4e3d4)
  S_AXI_ACLK           : 100.000 MHz (0x186a0)
  TRIG_LINK_CLOCK      : 0.000 MHz (0x0000)
  TRIG_LINK_ERROR      : 0.000 MHz (0x0000)
  TRIG_LINK_WORD       : 0.000 MHz (0x0000)
```

### DAQ
Then, to go to PUSM READY (lpGBT DAQ). It first reads as `PUSM PAUSE_FOR_DLL_CONFIG (14)` in GENERAL->STATUS. So, I used the direct access registers to change that. Both DLLCONFIGDONE and PLLCONFIGDONE need to be 1, so modify register `0xfb` to `6`
```
REG -> WRITE-> 0xfb -> 6 -> EXIT
```
```
> WRITE
Register [0x0] 0xfb
New value [0x2] 6
```
Now the status `GENERAL.STATUS` reads as
```
 > STATUS
 Communication by IC
 PUSM READY (19)
```
Finally, for the lpGBT DAQ I do:
```
GENERAL->EXPERT_STANDARD_HCAL_DAQ
```

### TRG
Now, I need to configure the lpGBT TRG, so changed the communication.
```
 > COMM
Use optical communication? (Y/N)  [Y] 
Talk to DAQ lpGBT? (Y/N)  [Y] n
```
and change the config pin so that the status is PUSM_READY
```
REG -> WRITE-> 0xfb -> 6 -> EXIT
```
then `general.status`
```
 > status
 Communication by EC
 PUSM READY (19)
```
Apply the standard configuration for lpGBT TRG (comm remains as lpGBT TRG)
```
 > EXPERT_STANDARD_HCAL_TRIG
 Applied standard HCAL TRIG configuration
```

### Verify
To verify the lpGBT TRG is in transmit only mode, I read the CONFIGPINS (as seen in the register map, with address `0x0150`).
```
 > READ
Register [0xfb] 0x150
Number of items [1] 
   150 : 92
```
This implies that LPGBTMODE = 9 (0b1001) -> 10 Gbps FEC5 Simplex TX

In `pftool` (currently), you need to change `IROC` so that the deduced I2C base address is correct.
```
ROC -> IROC -> 1
```
and then you should be able to interact with the ROC like normal.
```
$ ./pftool -z0
 > ROC 
 Active ROC: 0 (type_version = sipm_rocv3b)
 > IROC 
Which ROC to manage:  [0] 1
type_version of the HGCROC:  [sipm_rocv3b] 
 Active ROC: 1 (type_version = sipm_rocv3b)
```
Attempting to do a pedestal run caused a seg fault tho :/