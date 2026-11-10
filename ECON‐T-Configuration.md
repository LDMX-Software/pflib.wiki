The ECON-T has many different output modes and, after discussion with Jeremy and Cristina, we were able to deduce a good guess at what the output mode settings for the ECON-T should be for the Ecal and Hcal.

### Hcal
- 3 eTx: `FormatterBuffer.Global.active_etx = 0b111`
  - this is how the Hcal Backplane is wired, the three lowest eTx are connected to the lpGBT (0-2 for ECON-T1 and 4-6 for ECON-T2, skiping lpGBT eRx == 3 on the lpGBT mezzanine)
- 8 eRx: `erx.NN_enable` (exact `NN` set depend on indexing and which ROCs/channels are in use)
- select STC algorithm: `ConfigAlgo.Global.alg_type = 1`
- `FormatterBuffer.global.stc_type = 0` choose STC4 instead of the default STC16 (`stc_type = 1`)

### Ecal
- 12 eRx: `erx.NN_enable = 1` for all `NN`:6 ROCs each with 2 halves -> all 12 eRx in use (like the ECON-D)
- 6 eTx: `FormatterBuffer.Global.active_etx = 0b111111`
  - This is how the EcalSMM is wired, the 6 lowest eTx are connected to the lpGBT 0-6 (skipping lpGBT eRx==3 in the lpGBT mezzanine)
- "Best Choice" algorithm `ConfigAlgo.Global.alg_type = 2`
  - Returns sum over whole module (`FormatterBuffer.Global.use_sum = 1` is the default, `0` would sum over non-trasmitted TC) and the N highest TC where N is the maximum number given the active eTx
  - The module sum is in 5E+3M encoding
  - The TCs are still in 4E+3M encoding like from the ROCs
  - The address of the TCs are defined via a 48-bit channel map (the "high occupancy" format, used when more than 3 eTx are active)
- since we have HD modules, we'll want to select the high density version of the Best Choice algo: `ConfigAlgo.Global.alg_high_density = 1`