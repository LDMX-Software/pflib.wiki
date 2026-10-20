These notes are manually updated and are focused on outlining a procedure.
They might not work immediately, but hopefully they are a good starting point.

## Power, Establish Connection
- establishing physical/electronic connection would ideally only happen once during setup
- power to the ZCU can be confirmed by checking its lights and fan for operation
- you probably need to reload the firmware after a power-on as well: `sudo fw-loader load hcal-zcu102`

## Align ELinks
```
EXPERT.ELINKS.AUTO
```
- aligns the elinks so data can be readout
- only needs to be done once per power cycle of the HGCROC or loading of the firmware
- must be done before the HGCROC is put into run mode so the trigger links are sending idle words instead of pedestals

## Setup DAQ
```
DAQ.SETUP.STANDARD
ROC.RUNMODE # only needed for pflib v3.3.0 and before
```
- sets up L1A capture delay and widths, defines fast control commands
- informs HGCROC we are entering running mode and sets its L1OFFSET
- needs to be done after a hard reset of the HGCROC (`ROC.HARDRESET`) or after the elinks are aligned
- must be done before any data collection can be taken place

## Additional Setup for pflib v3.13.0 and newer
Due to the fact, that the L1OFFSET is shifted, one will not see a pulse in charge injection mode (CHARGE-TIMESCAN) anymore between bx 0 and 4.
To prevent this, the Offset has to be changed with: 
```
TRIG.SETUP
4 # for the correct L1OFFSET
```
This has to be selected after `DAQ.SETUP.STANDARD`, to make sure, the new L1OFFSET value is applied. Otherwise the value in the `STANDARD` configuration (L1OFFSET = 8) will be applied for the board

Another setup can be changed in order to switch on or off Multisampling:
```
DAQ.SETUP.CONFIG
# use the default for "Contributor id for data" this line
# default for "ECON ID" as well
Samples/ROR 1 # How many Readout Requests are used for one puls
```
Because Multisampling is currently not working, using Singlesamling with `1 Samples/ROR` is the best option

If one uses .yaml files like board_reset.yaml to go through all the steps described on this page here, one can use the following for the file:

```
ROC
HARDRESET
SOFTRESET
EXIT
EXPERT
ELINKS
AUTO
Y
EXIT
EXIT
ROC
RUNMODE
Y
EXIT
DAQ
SETUP
STANDARD
CONFIG


1

EXIT
EXIT
TRIG
SETUP
4


EXIT
```

## TOT and TOA Scan - Setup
For TOT and TOA Scans make sure, TOA and TOT are switched on. Currently it seems like, the standard config is switching it off.
Anyway, if needed, one can switch it on for the scans with:
```
ROC
POKE
GLOBALANALOG_0
ON_TOA
1
POKE
GLOBALANALOG_0
ON_TOT
1
POKE
GLOBALANALOG_1
ON_TOA
1
POKE
GLOBALANALOG_1
ON_TOT
1
```
Switching it off needs only a 0 instead of a 1.