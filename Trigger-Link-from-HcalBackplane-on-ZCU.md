# Set Up
## Hardware
The DAQ link from the HcalBackplane is connected to SFP0 and the output from the TRG (trigger) link from the HcalBackplane is connected to the input of SFP1 (_below_ SFP0).

<img src="https://github.com/user-attachments/assets/7e2a9b40-f0e3-4b8d-8858-379e1b6c7c46" alt="Image of Hcal Backplane with optical fibers connected properly" width="40%" />

<img src="https://github.com/user-attachments/assets/7fa8e365-2a05-47ac-a9df-c6f0a80de25c" width="20%" alt="Image of ZCU Quad-SFP-Cage with the optical fibers connected properly" />

## Firmware
A small patch was necessary to the "dualtarget" ZCU firmware necessary in order to confirm that the trigger optical link clock was correctly shared with the daq optical link clock and in order to capture words from the trigger path. Make sure you are on the latest ZCU firmware listed on the [[firmware page|Firmware]].

## Software
Last updated using pflib v3.13.2

# Workflow

## Check Word Rates
Connecting via Link 0 with `pflpgbt`, you can see the "word rate" for the DAQ and TRIG links are the same (as well as the clocks).
```
$ ./build/pflpgbt --do 0
> OPTO
> FULLSTATUS
Olink: DAQ
Polarity -- TX: 0  RX: 0
Optical status:
  BUFFBYPASS_DONE      : 0x0001
  BUFFBYPASS_ERROR     : 0x0000
  CDR_LOCK             : 0x0deb
  CDR_STABLE           : 0x0000
  LINK_ERRORS          : 0x0003
  NOT_IN_RESET         : 0x0001
  READY                : 0x0001
  RX_RESETDONE         : 0x0001
  TX_RESETDONE         : 0x0001
Optical rates:
  AXIS_clk             : 297.148 MHz (0x488bc)
  CLOCK_40             : 37.144 MHz (0x9118)
  DAQ_LINK_CLOCK       : 297.148 MHz (0x488bc)
  DAQ_LINK_ERROR       : 0.000 MHz (0x0000)
  DAQ_LINK_WORD        : 37.143 MHz (0x9117)
  EXT_REFCLK           : 0.000 MHz (0x0000)
  GTH_REFCLK           : 297.148 MHz (0x488bc)
  RX-LINK              : 297.148 MHz (0x488bc)
  S_AXI_ACLK           : 100.000 MHz (0x186a0)
  TRIG_LINK_CLOCK      : 297.148 MHz (0x488bc)
  TRIG_LINK_ERROR      : 0.000 MHz (0x0000)
  TRIG_LINK_WORD       : 37.144 MHz (0x9118)
```
This is _after_
- using `OPTO.RESET` and `OPTO.LINKTRICK` in order to get the DAQ link `READY 1`
- applying `GENERAL.STANDARD_HCAL` to configure the lpGBTs appropriately
  - using a recent version of pflib is necessary here since the TRG lpGBT configuration needed to be updated! [PR 415](https://github.com/LDMX-Software/pflib/pull/415)
- `opto.linktrick` after using `opto.choose` to switch to the `TRG` link

## Initialize ECONs
The configurations stored in pflib are **examples** that show necessary parts.
- `config/pftool/hcal-backplane-zcu.yaml`: define the target (HcalBackplane on ZCU) and which ROCs are active
- `config/econ/econt_hcal_stc.yaml`: configure algorithm, formatter buffer, and invert eTx data
  - will need to update which eRx are active according to which ROCs are active
```
$ ./build/pftool config/pftool/hcal-backplane-zcu.yaml
> ECON
> IECON 0
> LOAD config/econ/econd_slac_lab1_init.yaml
> IECON 1 # switch to ECON-T that has a ROC connected
> LOAD config/econ/econt_hcal_stc.yaml
> RUNMODE
> IECON 2 # can also do the other ECON-T
> LOAD config/econ/econt_hcal_stc.yaml
> RUNMODE
> EXIT
```

> [!WARNING]
> The current trigger path firmware keeps the ECON-T streams separate and only ECON-T1 is being viewed by the software.
> Expanding the software to look at both ECON-Ts on the HcalBackplane is not impossible, just would require a more thoughtful design of the `pflib::TRIG` interface.

## Align ECON-T/ROC
The alignment block that handles tuning the connection between ECON-T and ROCs is the same as the ECON-D, so the task in software only needed to update [the mapping](https://github.com/LDMX-Software/pflib/pull/416).

> [!NOTE]
> I (Tom) have observed the ECON-T/ROC alignment to be more likely to fail if the ECON-D and the ROC aren't aligned,
> so make sure that the ECON-D/ROC alignment has been done **first**.

```
$ ./build/pftool config/pftool/hcal-backplane-zcu.yaml
> TASKS
> SETUP
> ALIGN_PHASE_WORD
# choose IECON=1 or IECON=2 for which ECON-T has ROCs connected
```

## Align ECON-T/lpGBT
Same comment here as above where the ECON-D/lpGBT should be aligned before attempting ECON-T/lpGBT alignment.
I have also observed that it sometimes takes multiple tries of the ECON-T/lpGBT alignment before it works.

```
$ ./build/pftool config/pftool/hcal-backplane-zcu.yaml
> TASKS
> SETUP
> ALIGN_ECON_LPGBT
# make sure to do the right IECON as before!
> EXIT
```

## View TRG Data Stream
The ECON-T outputs a known pattern of data when we send a `link_reset_econt` command to it.
The 32b words should contain two copies of the 16b idle word.
The 16b idle word is a 5b BX number followed by the 11b idle pattern we configure to be `0x526`.
The `TRIG.ALIGN.READ` command can decode for this pattern to make it easier for you to observe
by splitting the 32b words into the BX numbers (shown in decimal) and the idle pattern (shown in hex).

If everything is aligned properly you should see an output that looks like
```
00 : | 10 526 10 526 | 11 526 11 526 | 12 526 12 526 | 13 526 13 526 | 14 526 14 526 | 15 526 15 526 | 00 526 00 526 | 01 526 01 526
01 : | 10 526 10 526 | 11 526 11 526 | 12 526 12 526 | 13 526 13 526 | 14 526 14 526 | 15 526 15 526 | 00 526 00 526 | 01 526 01 526
02 : | 10 526 10 526 | 11 526 11 526 | 12 526 12 526 | 13 526 13 526 | 14 526 14 526 | 15 526 15 526 | 00 526 00 526 | 01 526 01 526
```
Key Features:
- Two copies of the same BX number in each 32b word (separated by `|`)
- BX numbers increment by one between 32b words and are modulo 16 (the special BX number of 31 is used to distinguish orbit boundaries)
- BX numbers are the same across links (rows)
- idle patterns are all uniformly equal to the expected pattern

```
> TRIG
> ALIGN
> READ
# view eTx streams output by ECON-T
```

## Capture TRG Path Data

> [!NOTE]
> Make sure to update the firmware to the latest version (20260723 or later), otherwise the capture will be buggy and the trigger algorithm non-existent!

First, make sure you are able to collect normal data (e.g. with a `DAQ.PEDESTAL` or something).
For example, my `DAQ.STATUS` looks like
```
          Enabled: true
     AXIS Enabled: false
          ECON ID: 42
  Samples per RoR: 8
              SoI: 2
  Event Occupancy: 0

   COUNT_IDLES: 0x5f371ad
   COUNT_IO_ADV: 0x0
   COUNT_NONIDLES: 0x0
   COUNT_SAMPLES_IN_BUFFER: 0x0
   COUNT_STARTS: 0x0
   COUNT_STOPS: 0x0
   COUNT_TLAST: 0x0
   COUNT_WORDS: 0x0
   QUICKSPY: 0x1277cc08
   STATE: 0x1
```

The default configuration of the firmware has many of these trigger firmware parameters set to zero.
You must update them before you can appropriately capture TRG path data.

- `trig.pipeline`: how many BX ago we should start the capture
- `trig.samples_per_l1a`: number of samples to capture on each L1A
  - This should be 1 in all cases except expert debugging. If you want more trig samples, you should also collect more daq samples in which case you should use `daq.setup.config` to update the number of samples.
- `trig.presamples`: index within the set of samples where the primary sample of interest is (i.e. where we expect "in time" to be)
  - This should be 0 for the same reasons as above.
- `trig.econid`: ID number to go with this ECON-T, stored in output header (see below)

The example below is with one ROC connected to one ECON-T that outputs three links.
The DAQ is configured to readout 8 samples per readout request.
There was pedestal subtraction being applied on the ROC (using the `CH_#.ADC_PEDESTAL` parameter) so the STC sums are all at their pedestal value of `4` (still have no idea why this is the minimum value).
```
 # in the TRIG menu
 > STATUS                                                  
settings                                                   
             pipeline: 5
              econ_id: 21
      samples_per_l1a: 1
           presamples: 0
        capture delay: 41
           0 bx delay: 0
           1 bx delay: 0
           2 bx delay: 0
status  
  DAQ event occupancy: 0
         COUNT_ALIGNS: 0
            COUNT_L1A: 0
   COUNT_SELF_TRIGGER: 0
        ECON_TDATA_DV: 1
         ELINK_TVALID: 1
    SINGLE_SHOT_FIRED: 0     
 > EXPERT
 > SW_ROR
 > EVENT_SPY
# omitting printout of raw data
BX STC0 STC1 STC2 STC3 STC4 STC5 STC6 STC7
 0    4    4    4    4    4    4    4    4
 1    4    4    4    4    4    4    4    4
 2    4    4    4    4    4    4    4    4
 3    4    4    4    4    4    4    4    4
 4    4    4    4    4    4    4    4    4
 5    4    4    4    4    4    4    4    4
 6    4    4    4    4    4    4    4    4
 7    4    4    4    4    4    4    4    4
 > EXIT
 > RESET # just to clear output buffer
```

## Time-In TRG Path Capture
The `trig.timein` command can help you deduce the necessary settings of the trigger capture and charge injection so that the TRG path data is captured at the same time as the pulse is passing through it. These timing parameters depend on the hardware setup and so you will need to determine a good set of them for your test stand.

At UMN, I found the following settings were reliably working well when only one sample was being captured per readout request.
- pipeline: 6
- samples_per_l1a: 8
- presamples: 1
- charge_to_l1a: 60
- roc.l1offset: 48

With multi-sample enabled (`daq.config` using more than one sample per ROR), then we only need one sample per L1A for the trigger path capture.

- pipeline: 8
- samples_per_l1a: 1
- presamples: 0
- charge_to_l1a: 72
- roc.l1offset: 62

A successful time-in looks like the following. The sample of interest labels the index with a `*` at the locations where the DAQ data is high above its pedestal and the TRG sum is also high and about the same amount as the difference between the pulse height and its pedestal value.

```
DAQ Data
     pedestal ->  charge
 i:  t-1   t  ->  t-1   t 
 0:  198  202 ->  201  202
 1:  202  201 ->  202  203
*2:  201  200 ->  203  515
 3:  200  200 ->  515  197
 4:  200  199 ->  197  202
 5:  199  197 ->  202  202
 6:  197  199 ->  202  202
 7:  199  200 ->  202  200
TRG Data
 i:  ped -> chrg
 0:    4 ->    4 (0x004)
 1:    4 ->    4 (0x004)
*2:    4 ->  280 (0x051)
 3:    4 ->    4 (0x004)
 4:    4 ->    4 (0x004)
 5:    4 ->    4 (0x004)
 6:    4 ->    4 (0x004)
 7:    4 ->    4 (0x004)
```

On the first attempt, the algo output will probably not be configured properly.
At UMN, we only have ROC0 connected and ROC0 gets directed into STC6 and STC7 of ECON-T1. Moreover, we are only using channels 0-8 of ROC0 which only end up in STC6, so the algo is configured to disable all of the other STCs (by leaving their thresholds at zero) and using a small threshold above the observed STC pedestal sum of 4.

```
# in TRIG.ALGO
> STATUS
veto mask for recent history: 0x00
thresholds (0 -> disable channel)
  0 : 0x00
  1 : 0x00
  2 : 0x00
  3 : 0x00
  4 : 0x00
  5 : 0x00
  6 : 0x10
  7 : 0x00
algo output available? no
```
You can use the `TRIG.ALGO.CONFIG` command to update the history veto mask and thresholds.
With the algorithm configured, we then see the output of the algorithm also in time with the DAQ and TRG data rerunning `TIMEIN` with the same timing parameters from before.

<details>

<summary>Another TIMEIN Example with ALGO Output</summary>

```
DAQ Data
     pedestal ->  charge
 i:  t-1   t  ->  t-1   t 
 0:  198  202 ->  201  202
 1:  202  201 ->  202  203
*2:  201  200 ->  203  515
 3:  200  200 ->  515  197
 4:  200  199 ->  197  202
 5:  199  197 ->  202  202
 6:  197  199 ->  202  202
 7:  199  200 ->  202  200
TRG Data
 i:  ped -> chrg
 0:    4 ->    4 (0x004)
 1:    4 ->    4 (0x004)
*2:    4 ->  280 (0x051)
 3:    4 ->    4 (0x004)
 4:    4 ->    4 (0x004)
 5:    4 ->    4 (0x004)
 6:    4 ->    4 (0x004)
 7:    4 ->    4 (0x004)
ALGO Output
 i: charge output
 0: { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
 1: { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
*2: { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
 3: { is_high_peak: 01000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
 4: { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 1, gated_trigger: 1 }
 5: { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
 6: { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
 7: { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }

```

</details>

## Self-Trigger on Calib Pulse
The `TRIG.SELF_TRIG` command tests to see if we can observe a charge pulse when using our rudimentary trigger algorithm as the trigger.
It does this by disabling the L1A that normally follows the calib pulse command and then enabling the external trigger (along with a "single shot" prevention mechanism to avoid saturating the buffer if the algo is poorly configured).

Make sure that the DAQ buffer is empty and reset before continuing.
```
> DAQ
> RESET
> DEBUG
> CLEAR
```

The trigger decision now needs to be routed through the FC block, so the `roc.l1offset` and the `pipeline` need to be increased to account for this extra time. At UMN, we found adding about 12 to both allowed you to observe the self-trigger calibration pulse. The `self_trigger` command in the `trig` menu allows you to test these settings until you find one that works.

- pipeline: 22
- roc.l1offset: 76

```
 > SELF_TRIG 
(2026-07-24 18:25:46) [pftool.trig.cxx]  info: setting up parameters for self-trigger test
(2026-07-24 18:25:47) [pftool.trig.cxx]  info: charge_to_l1a = 72 enable_l1a_follow = true
(2026-07-24 18:25:47) [pftool.trig.cxx]  info: l1a_enabled = true external_l1a = false
(2026-07-24 18:25:47) [pftool.trig.cxx]  info: event occupancy: 0
(2026-07-24 18:25:47) [pftool.trig.cxx]  info: disabling the L1A following the charge command
(2026-07-24 18:25:47) [pftool.trig.cxx]  info: enabling single-shot external L1A mode
(2026-07-24 18:25:47) [pftool.trig.cxx]  info: event occupancy: 0
L1Offset on HGCROC? [74] 76
pipeline:  [20] 22
(2026-08-07 19:36:49) [pftool.trig.self_trig]  info: self-trigger count: 63210
(2026-08-07 19:36:49) [pftool.trig.self_trig]  info: event occupancy: 0
(2026-08-07 19:36:49) [pftool.trig.self_trig]  info: reset single shot and then inject a charge pulse
(2026-08-07 19:36:49) [pftool.trig.self_trig]  info: single shot fired: true
(2026-08-07 19:36:49) [pftool.trig.self_trig]  info: self-trigger count: 63211
(2026-08-07 19:36:49) [pftool.trig.self_trig]  info: event occupancy: 1
DAQ Data
 i:  t-1   t 
 0:  203  202
 1:  202  203
 2:  203  516
 3:  516  196
 4:  196  202
 5:  202  205
 6:  205  201
 7:  201  199
TRG Data
 i: stc6
 0:    4
 1:    4
 2:  280
 3:    4
 4:    4
 5:    4
 6:    4
 7:    4
ALGO Output
 i: charge output
0 : { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
1 : { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
2 : { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
3 : { is_high_peak: 01000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
4 : { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 1, gated_trigger: 1 }
5 : { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
6 : { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
7 : { is_high_peak: 00000000, elink_valid: 1, econ_tdata_dv: 1, algo_trigger: 0, gated_trigger: 0 }
```

Notice that the self-trigger count and the event occupancy go up by one, but also notice how large the self-trigger count is. This is telling me the configuration of my trigger algorithm is not constrained enough and a lot of stuff is asking to be collected!

## Self-Trigger on Cosmics
The previous two tests temporarily apply the maximum pedestals and thresholds onto the ROC that is being studied in order to avoid triggering on normal electronics noise. In real data collection, the ROC should be pre-configured with these pedestals and thresholds.
The pedestals (`CH_##.ADC_PEDESTAL`) are subtracted from the observed value within the ROC on the TRG path while the thresholds (`DIGITALHALF_#.ADC_TH`) are used to suppress normal fluctuations of the pedestal. Additionally, you should use `CH_##.CHANNEL_OFF: 1` for all the ROC channels that are not being studies so they are always ignored no matter how noisy the electronics on those channels may be. An example of a ROC configuration that we use at UMN is in `config/hgcroc/umn-cosmic-init.yaml`. You should update it to align with your set up: namely which channels are actually being used and the pedestal/threshold values.

Moreover, the previous two tests did not include actual SiPMs connected to the HGCROC board (we were just injecting charge on the HGCROC itself). The timing parameters above may change once the hardware configuration is changed, so if you plug in CMBs at this point, you should re-do the timing tests above to make sure things are still aligned in time. With SiPMs connected, you will need to [bias the SiPMs](https://github.com/LDMX-Software/pflib/wiki/SiPM-and-LED-Biases) and use `daq.pedestal` to get an estimate of their pedestals in-situ (biased and in the dark). If these pedestals are very different from before, consider updating the ROC parameters `CH_##.ADC_PEDESTAL` and `DIGITALHALF_#.ADC_TH` to avoid overwhelming the trigger.

Once the pedestals/thresholds on the ROC have been updated, you can use the `TRIG.HISTO` menu to observe the distribution of the STC sums. The JSON written by those commands attempts to follow the [UHI Spec](https://uhi.readthedocs.io/en/latest/serialization.html#json) so they can be loaded by python plotters (for example, [`ana/plot-fw-histograms.py`](https://github.com/LDMX-Software/pflib/blob/main/ana/plot-fw-histograms.py) in this repo).

Here is a plot showing the live firmware histogram of the "high peak" for STC6. A "high peak" is the 3-BX rolling sum of the STC that is higher than rolling sums in adjacent BX (hence "peak") and is above the trigger threshold (hence "high"). The trigger threshold is drawn in gray. This plot was made with the linked script above and the arguments `path/to/hist.json --stc 6 --trigger-th 4`.
 
<img width="50%" alt="fwhist-dump-highpeak-2026-08-07-195313" src="https://github.com/user-attachments/assets/6aafe185-110a-4744-9452-caf7b5b99adf" />

You can do a cosmic run of data collection by "watching" the self-trigger and reading out an event whenever it says to read out the event. The `TRIG.WATCH_RUN` command does this after letting you select which ROC and which channels on that ROC should be written out. **Remember**, the software is only watching ECON-T1, so the current version of pflib (v3.14) will only be able to collect cosmics data from ROC0 or ROC1. Below is an example event "visualization" for the quadbar located at UMN. I'm using a specialized script [`umn_darkroom.py`](https://codeberg.org/tomeichlersmith/ldmx-hgcroc-ana-dump/src/branch/main/umn_darkroom.py) since it contains details specific to the UMN setup like geometry (which channels are connected to which bars/ends) and electronics (the pedestal values to subtract from the observed ADC).

<img width="50%" alt="event-view" src="https://github.com/user-attachments/assets/972b82c9-d5dd-4416-b3ad-c74416ea734c" />

A few features to look for to confirm that these are cosmic-like events:
- The samples form a pulse shape. A non-pulse shape (like uniformly-high or uniformly-low) would indicate that we collected some kind of noise (either electronic or light leak).
- The pulse appears in both ends of a bar.