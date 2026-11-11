To get the optical link to be `READY`, the general setup cycle is

1. Power off front-end (or disconnect fiber)
2. Run `OPTO.RESET` (on **all** links -- Hcal only has one link, but Ecal has up to four)
3. Check `OPTO.FULLSTATUS`
    - should see `BUFFBYPASS_DONE` is `1`
    - clocks look good except `LINK_ERROR` and `LINK_WORD` are both zero
4. Re-power front-end (or re-connect fiber)
5. Check `OPTO.FULLSTATUS`
    - should see `READY` is `1`
    - `LINK_WORD` matching `BX_CLK`
    - `LINK_ERROR` is still zero

I (Tom) have only seen this fail when there was an actual hardware issue.
For example, when I made the wrong wire connection and accidentally under-powered the lpGBT mezzanine on an Ecal motherboard (1.5V instead of the necessary 3.3V). If you are not seeing proper linking after following this procedure double check your cabling and hardware.

## `OPTO.FULLSTATUS` Output
### Bad
```
 > OPTO
 > FULLSTATUS 
Polarity -- TX: 0  RX: 0
Optical status:
  BUFFBYPASS_DONE      : 0x0000
  BUFFBYPASS_ERROR     : 0x0000
  CDR_STABLE           : 0x0001
  READY                : 0x0000
  RX_RESETDONE         : 0x0001
  TX_RESETDONE         : 0x0001
Optical rates:
  BX_CLK               : 37.143 MHz (0x9117)
  LCLS2_CLK            : 185.718 MHz (0x2d576)
  LINK_ERROR           : 0.000 MHz (0x0000)
  LINK_WORD            : 0.000 MHz (0x0000)
  REF_CLK              : 297.149 MHz (0x488bd)
  RX-LINK              : 297.149 MHz (0x488bd)
  S_AXI_ACLK           : 125.000 MHz (0x1e848)
  TX_CLK               : 297.149 MHz (0x488bd)
```

### Good
```
 > OPTO
 > FULLSTATUS 
Polarity -- TX: 0  RX: 0
Optical status:
  BUFFBYPASS_DONE      : 0x0001 # should be 1, if not need a RESET with frontend off
  BUFFBYPASS_ERROR     : 0x0000 # should be 0, if not need a RESET with frontend off
  CDR_STABLE           : 0x0001
  READY                : 0x0001 # should be 1, if not frontend needs to be powered on
  RX_RESETDONE         : 0x0001
  TX_RESETDONE         : 0x0001
Optical rates:
  BX_CLK               : 37.143 MHz (0x9117)   # very stable, go back to "FcMini" settings if bad
  LCLS2_CLK            : 185.718 MHz (0x2d576) # very stable, should be this number
  LINK_ERROR           : 0.000 MHz (0x0000)    # should be zero, if not maybe misconnected
  LINK_WORD            : 37.143 MHz (0x0000)   # should be BX_CLK
  REF_CLK              : 297.149 MHz (0x488bd)
  RX-LINK              : 297.149 MHz (0x488bd)
  S_AXI_ACLK           : 125.000 MHz (0x1e848)
  TX_CLK               : 297.149 MHz (0x488bd)
```

### Wrong Bittware (wrong Firmware)
```
 > FULLSTATUS 
Polarity -- TX: 0  RX: 0
Optical status:
  BUFFBYPASS_DONE      : 0x0000
  BUFFBYPASS_ERROR     : 0x0000
  CDR_STABLE           : 0x0000
  READY                : 0x0000
  RX_RESETDONE         : 0x0000
  TX_RESETDONE         : 0x0000
Optical rates:
  BX_CLK               : 0.000 MHz (0x0000)
  LCLS2_CLK            : 0.000 MHz (0x0000)
  LINK_ERROR           : 0.000 MHz (0x0000)
  LINK_WORD            : 0.000 MHz (0x0000)
  REF_CLK              : 0.000 MHz (0x0000)
  RX-LINK              : 0.000 MHz (0x0000)
  S_AXI_ACLK           : 0.000 MHz (0x0000)
  TX_CLK               : 0.000 MHz (0x0000)
```

## After `READY 1`: Configure lpGBTs
If see `READY` is `0x0001`, then attempt to read from the device.
`I2C.SCAN` does a bunch of back-and-forth, so its a good test.
If you see `--` and numbers instead of `??`, then it was able to do a scan.

Applying `STANDARD_HCAL` (or `STANDARD_ECAL`) may take a few tries.
For example,
```
# first try
 > STANDARD_HCAL 
Applied standard HCAL DAQ configuration
[2025-11-20 09:27:54.188428] [0x00007f40b4e46740] [info]    [ICEC_Timeout] : Read register 0x54 timeout
# chatted on slack for 30s
# second try
 > STANDARD_HCAL
Applied standard HCAL DAQ configuration
Applied standard HCAL TRIG configuration
```

After configuring the lpGBTs, you can then attempt to lock to the trigger optical fiber.
- do **not** do `opto.reset` since that affects all of the fibers
- use `opto.choose` to select the `TRG` fiber and then do `opto.linktrick`
- `opto.fullstatus` should then show READY `1` and a good `LINK_WORD`, `LINK_ERROR`

And then I could launch `pftool` and talk to the ECON (shown by setting `RUNMODE`):
```
$ ./pftool ../config/pftool/hcal-backplante-bittware-slac-lab1.yaml
... omitted because I forgot to copy it down ...
 > ECON
 > STATUS                                                                                                             
             LOCKED: 0                                                                                                
    CMD RX Inverted: 0                                                                                                
         LOCK_COUNT: 0                                                                                                
                BCR: 0                                                                                                
                OCR: 0                                                                                                
                L1A: 0                                                                                                
                NZS: 0                                                                                                
      CAL_PULSE_INT: 0                                                                                                
      CAL_PULSE_EXT: 0                                                                                                
                EBR: 0                                                                                                
                ECR: 0                                                                                                
   LINK_RESET_ROC_T: 0                                                                                                
   LINK_RESET_ROC_D: 0                                                                                                
  LINK_RESET_ECON_T: 0                                                                                                
  LINK_RESET_ECON_D: 0                                                                                                
         UNASSIGNED: 0                                                                                                
           FC_ERROR: 0                                                                                                
       PUSM Run Val: 0                                                                                                
     PUSM State Val: 1                                                                                                
           Run Mode: 0                                                                                                
 Active ECON: 0 (econd)                                                                                               
 > RUNMODE                                                                                                            
Set ECON runbit:  (Y/N)  [Y]                                                                                          
 Active ECON: 0 (econd)                                                                                               
 > STATUS                                                                                                             
             LOCKED: 1                                                                                                
    CMD RX Inverted: 0                                                                                                
         LOCK_COUNT: 1                                                                                                
                BCR: 222                                                                                              
                OCR: 0                                                                                                
                L1A: 0                                                                                                
                NZS: 0                                                                                                
      CAL_PULSE_INT: 0                                                                                                
      CAL_PULSE_EXT: 0                                                                                                
                EBR: 0                                                                                                
                ECR: 0                                                                                                
   LINK_RESET_ROC_T: 0                                                                                                
   LINK_RESET_ROC_D: 0                                                                                                
  LINK_RESET_ECON_T: 0                                                                                                
  LINK_RESET_ECON_D: 0                                                                                                
         UNASSIGNED: 0                                                                                                
           FC_ERROR: 0                                                                                                
       PUSM Run Val: 1                                                                                                
     PUSM State Val: 8
           Run Mode: 0
 Active ECON: 0 (econd)
```

# Configuring the frontend

After `STANDARD_HCAL`/ `STANDARD_ECAL` has been set, you can now talk to the ROC/ECON.

- Run tool:
```./pftool ../config/pftool/hcal-backplane-bittware-uva.yaml```
- Set ECONs and ROCs to run mode and configure ECON:
```
ECON.RUNMODE (check STATUS and it should say LOCKED)
ECON.LOAD Filename: ../config/econ/econd_umn_init.yaml, Update : N
ROC.IROC 1 (UVA has ROC 1)
ROC.RUNMODE
TASKS.PHASE_WORD_ALIGN (Debug Y, ROC 1, ECON 0, channels 6,7)
```
this is a good output:
```
Looking for special header pattern: 10760600711006082389, 0x95555555A5555555
Header match in Snapshot: 2506
(channel 6): 
snapshot_hex shifted >> 1bit: 0x155555569555555695555556955555565555555695555556
snapshot_hex: 0x2AAAAAAD2AAAAAAD2AAAAAAD2AAAAAACAAAAAAAD2AAAAAAD
 pattern_match = 1, 0x1
 select 6 = 35, 0x23
Shifted and masked: 0x95555555A5555555
Successful header match in Snapshot: 2506
```
- Align ECON-lpGBT:
```
TASKS.ALIGN_ECON_LPGBT (econ 0, do bit alignment Y, Invert Y
```
this is good:
```
 Group 0, Channel 0 BER = 0.000000 (0 errors in 262144 bits)
```
then:
```
Idle pattern [0x1277cc] 
 Found alignment at 0
```

The following depends on your firmware version.
I am operating with the firmware version at UMN:
```
PCIe[BUS:NUM:SLOT.FUNC] : 0000:01:00.0
---------- Firmware Axi Version -----------
     Firmware Version : 0xffffffff
           ScratchPad : 0x0
        Up Time Count : 14409
             Git Hash : a81c1dd073104e5bffc79b02178ab7b8019f5f80
            DNA Value : 0x0000000040020000016a6466257142c5
         Build String : Esa25EcalBittware: Vivado v2024.1, ldmxlab-Precision-3660 (Ubuntu 22.04.5 LTS), Built Fri Dec  5 11:36:01 AM CST 2025 by jmmans
```
This contains a few more tweaks that squash some potentially-scary bugs.

### DAQ
`DAQ.STATUS` (should see ECON0.QUICKSPY: 0x1277CC00)
`DAQ.FORMAT`
Toggle enable:
- `DAQ.ENABLE` (disable so we can re-enable)
- `DAQ.ENABLE` (re-enable to input parameters - both yes for getting data from Rogue GUI, both no for doing pftool DAQ.PEDESTAL runs)
  - Enable external/central L1A?  (Y/N)  [N] y
  - AXIS? [N] Y
- `DAQ.STATUS` should show enabled
- Now:
```
 > status
          Enabled: true
          ECON ID: 0
  Samples per RoR: 1
              SoI: 0
  Event Occupancy: 0

   AXIS.COUNT_TLAST: 0x0
   AXIS.COUNT_TREADY: 0x3BC83F5C
   AXIS.COUNT_TREADY_!TVALID: 0x0
   AXIS.COUNT_TVALID: 0x0
   AXIS.COUNT_TVALID_!TREADY: 0x0
   AXIS.COUNT_WORDS: 0x0
   ECON0.COUNT_IDLES: 0x64046D3
   ECON0.COUNT_IO_ADV: 0x0
   ECON0.COUNT_NONIDLES: 0x0
   ECON0.COUNT_STARTS: 0x0
   ECON0.COUNT_STOPS: 0x0
   ECON0.COUNT_TLAST: 0x0
   ECON0.COUNT_WORDS: 0x0
   ECON0.QUICKSPY: 0x1277CC00
   ECON0.STATE: 0x1
```
If you do STATUS again, the idle count (ECON0.COUNT_IDLES) should change

Go into `EXPERT.FAST_CONTROL`
- `CONFIG` to set number of samples.
- `SW_L1A`
  - check `EXPERT.FAST_CONTROL.STATUS` to see `INT_ROR` and `L1A` increase
  - check `DAQ.STATUS` to see `ECON0.COUNT_TLAST` and `Event occupancy` increase e.g.
```
 > status
          Enabled: true
          ECON ID: 0
  Samples per RoR: 1
              SoI: 0
  Event Occupancy: 5

   AXIS.COUNT_TLAST: 0x1
   AXIS.COUNT_TREADY: 0x592E028F
   AXIS.COUNT_TREADY_!TVALID: 0x0
   AXIS.COUNT_TVALID: 0x53
   AXIS.COUNT_TVALID_!TREADY: 0x0
   AXIS.COUNT_WORDS: 0x53
   ECON0.COUNT_IDLES: 0xA7D99FD5
   ECON0.COUNT_IO_ADV: 0x0
   ECON0.COUNT_NONIDLES: 0x51
   ECON0.COUNT_STARTS: 0x1
   ECON0.COUNT_STOPS: 0x1
   ECON0.COUNT_TLAST: 0x1
   ECON0.COUNT_WORDS: 0x51
   ECON0.QUICKSPY: 0x1277CC08
   ECON0.STATE: 0x1
```
now you should see words increase -> ECON counts words, AXIS counts words (0x50 is the length of the packet)

With `pflib v3.9.0-rc3-11-g2537d8f`, we can then do internal pedestals with `DAQ.PEDESTAL` (live decoding is **not** working, so do not decode the file). You need to go to `DAQ.ENABLE` and switch external and AXIS to no to do internal pedestals. External pedestals leave them both as yes.

For external pedestals, these are the motions I remember.
```
# needs to be run from this directory
cd ldmx-firmware/software/scripts
# I am reading out an HcalBackplane but I use the EcalSubsystem to do it
# I don't know if that can be remedied
# `--solo` is to specify to use /dev/datadev_0 like at UMN/UVA test stands
python3 Esa25Gui.py --no-tracker --no-ts --no-tdaq --no-hcal --no-generic --solo
```
In the GUI
- "Read" in the "FcReceiver" row, make sure "LinkUp" is True and "LinkNum" is 80
- "FcMini" -> "enable" and "FcMiniEnable" both True
- "SyntheticTrigger" -> "enable" is True and "EnableRoR" is False
- Run Control -> click "Exec" for "NextRcState" six times (Connect -> Configure -> RorLatency -> TriggerAlign -> PreStart -> OpenFile) which should all succeed
- "SyntheticTrigger" -> click "Exec" next to "UsrRoR"
  - should see an `EventHeader` output in the terminal you launched the GUI from
- click as many "UsrRoR" as you want
- exit GUI

> [!NOTE]
> There was a pile of `DAQ.RESET`, `FAST_CONTROL` clears/resets, and other stuff mixed up in here.
> This is what I remember and I hope we can clarify the procedure and put more of it into code as we develop.

I've been using the following Python file to skip past the config channel chunks.
It requires Rogue and pflib, run like:
```
PYTHONPATH=${PYTHONPATH}:/path/to/pflib/build python3 read.py file.dat
```

```python
import pyrogue.utilities.fileio
import sys
import numpy as np
import pypflib
print(pypflib.version.git_describe())
pypflib.logging.open(True)
#pypflib.logging.set(pypflib.logging.level.trace)

ep = pypflib.packing.ECONDEventPacket(1)

with pyrogue.utilities.fileio.FileReader(files=sys.argv[1], configChan = 255) as fd:
    for header, data in fd.records():
        if data[-1] == 0x0a:
            # fucking magic byte signaling config packet
            continue

        v = pypflib.packing.WordVector()
        words = data.view('uint32')
        v.extend(words[5:-2].tolist())
        ep.from_word_vector(v)
        print(ep.channel(0,10).adc)

pypflib.logging.close()
```