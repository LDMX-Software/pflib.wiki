This page is meant to detail known test stand configurations that pflib should support.

## Hardware Shortnames

### Hardware Groups
- **Ecal**: an Ecal Single Module Motherboard (EcalSMM) and a hexamodule with a pair of lpGBT mezzanines
- **Hcal**: an Hcal Backplane board with an ECON mezzanine, at least one HGCROC board, and a pair of lpGBT mezzanines
- **Hcal Fiberless**: an HGCROC board and a power mezzanine board connected to a ZCU

### Data Receivers
- **Bittware**: a Xilinx Bittware FPGA hosted by a computer that can act as a "DAQ Server"
- **ZCU**: AMD Zynq UltraScale ZCU102 board which has an FPGA subcomponent and a (low-power) CPU 
- **APx**: receiver for calorimeter trigger links in final system, ethernet connected to "DAQ Server"

This means there are 5 different hardware configurations that pflib should support: `Ecal Bittware`, `Ecal ZCU`, `Hcal Bittware`, `Hcal ZCU`, and `Hcal Fiberless`.

## Locations
- **UMN**: has all the hardware necessary to test all 5 different hardware configurations (although not at the same time)
- **Lund**: `Hcal Fiberless`
- **UVA**: `Hcal Bittware`
- **SLAC**: `Hcal Bittware` and `Ecal Bittware` on the same host, `Hcal APx` and `Ecal APx`
