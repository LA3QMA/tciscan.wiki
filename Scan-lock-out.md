Scan lock out:

The internal memory file for SunSDR is limited. But we can use the COMMENT field to enable/disable scan lock out.
Edit the file mem_base.ini and add a * as a suffix for the channels you want to skip.
SunSDR is only saving changes in mem_base.ini when exiting.

##### Example lock out enabled
```
[4]
FREQ=145750000
MODE=NFM
COMMENT=Local repeater*
```

##### Example lock out disabled
```
[4]
FREQ=145750000
MODE=NFM
COMMENT=Local repeater
```