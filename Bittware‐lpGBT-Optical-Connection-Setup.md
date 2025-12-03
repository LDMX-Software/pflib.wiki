- have done this in `pflpgbt` often
- included in `pftool` (and fixed) by https://github.com/LDMX-Software/pflib/pull/295

To get the optical link to be `READY`, the general setup cycle is

1. Power off front-end (or disconnect fiber)
2. Run `OPTO.RESET`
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

## Bad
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

## Good
```
 > OPTO
 > FULLSTATUS 
Polarity -- TX: 0  RX: 0
Optical status:
  BUFFBYPASS_DONE      : 0x0001
  BUFFBYPASS_ERROR     : 0x0000
  CDR_STABLE           : 0x0001
  READY                : 0x0001
  RX_RESETDONE         : 0x0001
  TX_RESETDONE         : 0x0001
Optical rates:
  BX_CLK               : 37.143 MHz (0x9117)
  LCLS2_CLK            : 185.718 MHz (0x2d576)
  LINK_ERROR           : 0.000 MHz (0x0000)
  LINK_WORD            : 37.143 MHz (0x0000)
  REF_CLK              : 297.149 MHz (0x488bd)
  RX-LINK              : 297.149 MHz (0x488bd)
  S_AXI_ACLK           : 125.000 MHz (0x1e848)
  TX_CLK               : 297.149 MHz (0x488bd)
```

## Wrong Bittware (wrong Firmware)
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