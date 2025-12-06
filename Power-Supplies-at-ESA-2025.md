
# HCal LV

NOTE: Always check that the HV supply output is OFF, before turning off LV! 

Read status with:
`python /u1/ewallin/HCalPSControl/ps_control.py -serial AL05K8T0 -vid_pid 0403:6001 --read`

Note that the voltage SHOULD read a bit more than 12 V, to compensate for losses in the cable.

To enable output:
`python /u1/ewallin/HCalPSControl/ps_control.py -serial AL05K8T0 -vid_pid 0403:6001 --output True`

To disable output:
`python /u1/ewallin/HCalPSControl/ps_control.py -serial AL05K8T0 -vid_pid 0403:6001 --output False` 

# HCal HV 

NOTE: Never enable the HV output before the LV! 

`python /u1/ewallin/HCalPSControl/ps_control.py -serial 0000:00:14.0 -vid_pid 067b:2303 --read`

To enable output:
`python /u1/ewallin/HCalPSControl/ps_control.py -serial 0000:00:14.0 -vid_pid 067b:2303 --output True`

To disable output:
`python /u1/ewallin/HCalPSControl/ps_control.py -serial 0000:00:14.0 -vid_pid 067b:2303 --output False`

