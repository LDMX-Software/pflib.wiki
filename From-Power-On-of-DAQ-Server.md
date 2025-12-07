Running notes on what needs to happen to go from power-on to collecting data.

---

# Establish Slow Control

## Update Firmware?
Changing firmware puts you here as if the DAQ Server just powered on.
Current firmware (12/07/2025):
```
eichl008@rdsrv436:/u1/eichl008/mpod_control$ cat /proc/datadev_2
PCIe[BUS:NUM:SLOT.FUNC] : 0000:46:00.0
---------- Firmware Axi Version -----------
     Firmware Version : 0xffffffff
           ScratchPad : 0x0
        Up Time Count : 82579
             Git Hash : a81c1dd073104e5bffc79b02178ab7b8019f5f80
            DNA Value : 0x00000000400200000170e6432cf0c105
         Build String : Esa25EcalBittware: Vivado v2024.1, ldmxlab-Precision-3660 (Ubuntu 22.04.5 LTS), Built Fri Dec  5 11:36:01 AM CST 2025 by jmmans
```
(same output for `datadev_1`)

<details>
<summary>If `cat /proc/datadev_*` fails...</summary>
Then the driver is not loaded.
```
cd /u1/aes-stream-driver/datadev/driver
sudo ./load
```
</details>

## Make Sure Clocks are Correct
The Ecal/Hcal Firmware for the Bittware needs to be connected to the Fast Control block so that its BX_CLK doesn't walk around.
The `OPTO.FULLSTATUS` output (in `pftool` or `pflpgbt`) should show
```
  BX_CLK               : 37.143 MHz (0x9117)               
```
This number is very stable and so if its different in any of the leading three digits something is wrong.
You can connect the Ecal/Hcal Firmware with the FC block by running `gui-less-pedestals.py` from `ldmx-firmware` (currently on `umn_dev` branch in `software/scripts`).

<details>
  <summary>Details on What gui-less-pedestals.py Does</summary>

This file just uses the rogue device tree to enable the correct parameters and then
attempts to collect a single event of pedestals. This output event at this stage will be junk,
but the parameters being set will be stored on the Bittware and we are all good.

Maybe in the future we can move this setting of the parameters into pflib/pftool somehow.

```
# subsystem is either root.EcalSubsystem or root.HcalSubsystem
subsystem.Bittware.FcReceiver.FcMini.enable.set(True)
subsystem.Bittware.FcReceiver.FcMini.FcMiniEnable.set(True)
subsystem.Bittware.FcReceiver.FcMini.FcTxLogic.FcState.setDisp('IDLE')
```

</details>

Once the clocks are all set, you can move on to optical link setup.

## Optical Link Set Up
See [the full wiki page](https://github.com/LDMX-Software/pflib/wiki/Bittware%E2%80%90lpGBT-Optical-Connection-Setup) for the details, but in short:


1. Power off front-end (or disconnect fiber)
2. Run `OPTO.RESET` (on **all** links -- Hcal only has one link, but Ecal has three)
3. Check `OPTO.FULLSTATUS` (on **all** links -- Hcal only has one link, but Ecal has three)
    - should see `BUFFBYPASS_DONE` is `1`
    - clocks look good except `LINK_ERROR` and `LINK_WORD` are both zero
4. Re-power front-end (or re-connect fiber)
5. Check `OPTO.FULLSTATUS` (on **all** links -- Hcal only has one link, but Ecal has three)
    - should see `READY` is `1`
    - `LINK_WORD` matching `BX_CLK`
    - `LINK_ERROR` is still zero

### A Good OPTO.FULLSTATUS
```
Polarity -- TX: 0  RX: 0
Optical status:
  BUFFBYPASS_DONE      : 0x0001 # should be 1, if not need a RESET with frontend off
  BUFFBYPASS_ERROR     : 0x0000 # should be 0, if not need a RESET with frontend off
  CDR_STABLE           : 0x0001
  READY                : 0x0001 # should be 1, if not frontend needs to be powered on
  RX_RESETDONE         : 0x0001
  TX_RESETDONE         : 0x0001
Optical rates:
  BX_CLK               : 37.143 MHz (0x9117)   # also very stable, go back to "FcMini" settings if bad
  LCLS2_CLK            : 185.718 MHz (0x2d576) # very stable, should be this number
  LINK_ERROR           : 0.000 MHz (0x0000)    # should be zero, if not maybe misconnected
  LINK_WORD            : 37.143 MHz (0x9117)   # should be BX_CLK
  REF_CLK              : 297.149 MHz (0x488bd)
  RX-LINK              : 297.149 MHz (0x488bd)
  S_AXI_ACLK           : 125.000 MHz (0x1e848)
  TX_CLK               : 297.149 MHz (0x488bd)
```

## Configure lpGBTs
This is done in `pftool` when the HcalBackplane or EcalSMM target is being constructed; however, as previously observe, it may fail. If you see the "failure to apply configuration" warning when opening `pftool`, go into `OPTO` and double check that `FULLSTATUS` looks good. If it does, just close and re-open `pftool` once or twice more.

## Test Talk to Boards
In `pftool`, `ECON.STATUS` does many I2C transactions showing that slow control with the ECON is functional. You can do `ROC.PAGE` to look at parameters of the ROC and `ROC.RUNMODE` to test if you can set parameters.

# Configuring to Prep for DAQ
DAQ preparation requires slow control access to both the ECON and ROC.

Current Notes: https://github.com/LDMX-Software/pflib/wiki/Bittware%E2%80%90lpGBT-Optical-Connection-Setup#configuring-the-frontend