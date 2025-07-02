You can find detailed characterization measurements of your own boards [here](https://www.hep.lu.se/staff/osterman/ldmx/hgcrocinfo.php )

# Cabling

The SiPM and LED capacitor voltages are controlled per-CMB, so in groups of four channels. The different HDMI ports on the board are labeled J1 to J16 (in small print near the ports). If you look at the board from the front, you see them placed in this order:
![image](https://github.com/user-attachments/assets/fcc9c94a-a1f0-4245-8e92-127ad2d2f356)
In software, we have decided to used a zero-based indexing from 0 to 15 instead.

E.g. if you bias port J1 ("channel 0" in software), then the four HGCROC channels 0-3 will be biased. 

If your HGCROC board is in one of the lower two slots on the backplane, remember that it is mounted upside down, so the port numbering is reversed.  

# SiPM Bias

You can find the data sheet for the Hamamatsu S14160-3015PS [here](https://www.hamamatsu.com/eu/en/product/optical-sensors/mppc/mppc_mppc-array/S14160-3015PS.html). There we note that the breakdown voltage is at 38 +- 3 V, and a recommended operating voltage is V_BR + 4 V, i.e. 42+-3 V. As all our SiPMs (as of writing) come from the same reel, they should all have roughly the same breakdown voltage +- 0.1 V.

One informal measurement of the breakdown voltage gave the number: 37.6 V (But I'm not so sure about this /Erik)

You can also note in the datasheet that the gain is very linear with the voltage, and we might want to apply an overvoltage beyond the nominal for single-photon-spectrum studies. 

## Bias DACs

For each CMB there is DAC that controls the bias voltage (you can measure this between ground and the BIAS0-BIAS15 probe points on the HGCROC board, if you have a steady hand):

![image](https://github.com/user-attachments/assets/508ad80c-1d0e-4628-954e-5a39cefd401c)

The relationship isn't the same for every DAC, but they are quite close:

![image](https://github.com/user-attachments/assets/3e26560b-f093-4dda-850a-57e81bd2f26a)

## Inputdac

To complicate things slightly, note that the voltage between ground and the BIAS0-BIAS15 probe points is not exactly the voltage over the SiPM. It is not relative to ground, but to the DC offset at the input of the channel, notated V_DAC in this figure. So the actual SiPM bias is a bit less than what we would measure with the multimeter. 

![image](https://github.com/user-attachments/assets/07e3e4cb-c36e-408e-90c5-0f289a7260f5)

This offset is controllable on the HGCROC with the 6-bit inputdac (sometimes inputdacb) parameter. By _increasing_ inputdac, we _decrease_ this voltage offset, thus _increasing_ the voltage over the SiPM. 

If you have a CMB with exposed SiPM prongs, you can measure between them and ground to see this offset. One particular example of how inputdac relates to the offset is shown here:

![image](https://github.com/user-attachments/assets/b4015a1b-d230-48cf-b36b-4af822439046)

I assume that this curve looks similar for all channels, but I've only seen this one measurement. Something to study in the future. 

It is quite linear for the most part, except at the ends. The chip default for inputdac is set to 0, which the plot shows to be a very non-linear region, and by having it at 0 doesn't leave us any room to decrease it. In future default config files we would like to set this parameter to 32, but then we would have to adjust our recommended SiPM bias DAC values accordingly. Just something to remember.

Inputdac is a channel-wise parameter, so we do have some control over the individual SiPMs, unlike the bias DAC on the board which always controls a whole CMB. In CMS they tune this parameter to ensure that every SiPM has the same gain. 

## Recommended SiPM bias DAC values

For inputdacb = 0, a recommended SiPM DAC value is: ~3600

For inputdacb = 32 (hopefully the default), a recommended SiPM DAC value is: ~3520

(Based on a very informal study where we found the SiPM breakdown voltage to be 37.6 V) 

# LED Flashing

Here's the DAC to LED voltage relationship for one particular example channel:

![image](https://github.com/user-attachments/assets/1675cffb-fdb7-477d-a9a3-58846bb8d1fa)

But just like for the SiPM bias DAC, there is some variation between channels:

![image](https://github.com/user-attachments/assets/e62d6c5d-abb6-498f-bf60-aea3cf0bb793)

## Recommended LED DAC values

From 2000 to 3500. 