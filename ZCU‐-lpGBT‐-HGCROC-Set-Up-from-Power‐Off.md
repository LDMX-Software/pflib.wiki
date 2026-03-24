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
Correct the clock (NOTE, this is only needed if the FPGA has been powered on/off - DO NOT do this unless necessary!!!):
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
  CDR_LOCK             : 0x0d5a
  CDR_STABLE           : 0x0000
  LINK_ERRORS          : 0x0002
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
  GTH_REFCLK           : 320.639 MHz (0x4e47f)
  RX-LINK              : 320.639 MHz (0x4e47f)
  S_AXI_ACLK           : 100.000 MHz (0x186a0)
  TRIG_LINK_CLOCK      : 320.639 MHz (0x4e47f)
  TRIG_LINK_ERROR      : 0.000 MHz (0x0000)
  TRIG_LINK_WORD       : 40.079 MHz (0x9c8f)
```

### DAQ
Do:
```
GENERAL->EXPERT_STANDARD_HCAL_DAQ
```
Now the status `GENERAL.STATUS` reads as
```
> STATUS
Communication by IC
PUSM READY (19)
```

### TRG
Now, I need to configure the lpGBT TRG, so changed the communication.

```
> COMM
Use optical communication? (Y/N)  [Y] 
Talk to DAQ lpGBT? (Y/N)  [Y] n
```
Apply the standard configuration for lpGBT TRG (comm remains as lpGBT TRG)
```
 > EXPERT_STANDARD_HCAL_TRIG
 Applied standard HCAL TRIG configuration
```
then `general.status`
```
 > status
 Communication by EC
 PUSM READY (19)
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

### Run pftool
```
$ ./pftool ../config/pftool/hcal-backplane-zcu.yaml
 > ROC 
 Active ROC: 0 (type_version = sipm_rocv3b)
 > IROC 
Which ROC to manage:  [0] 1
type_version of the HGCROC:  [sipm_rocv3b] 
 Active ROC: 1 (type_version = sipm_rocv3b)
```
