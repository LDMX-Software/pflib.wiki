Firmware available on [Google Drive](https://drive.google.com/drive/u/0/folders/1idyBC5C-T-S8Z0fHYMGeBwHsVo6OhXoj) hosted by Jeremy.

### 20250529_120007-10dbd92
Patched an issue with the data alignment causing nibbles of data to be shuffled within a word.

You can actually observe the bug on prior versions of the firmware.
After aligning the elinks, change the idle frame and then observe the elinks.
```
ELINKS
  AUTO
  EXIT
ROC
  POKE
    DIGITALHALF_0
    IDLEFRAME
    0x1234567
  EXIT
ELINKS
  SPY
    0
```
This last command would return `0xa5274163` instead of the expected `0xa1234567`.

### 20250520_140433-10dbd92
Patched an issue where the readout pointer was not always being advanced.

### 20250304_120635-a71f935
Original