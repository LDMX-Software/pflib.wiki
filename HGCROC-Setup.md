These notes are manually updated and are focused on outlining a procedure.
They might not work immediately, but hopefully they are a good starting point.

## Power, Establish Connection

## Align ELinks
```
EXPERT.ELINKS.AUTO
```
- aligns the elinks so data can be readout
- only needs to be done once per power cycle of the HGCROC
- must be done before `ROC.RUNMODE` so the trigger links are sending idle words instead of pedestals

## Setup DAQ
```
DAQ.SETUP.STANDARD
ROC.RUNMODE
```
- sets up L1A capture delay and widths
- informs HGCROC we are entering running mode
- needs to be done once per `ROC.HARD_RESET`
