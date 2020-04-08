# delta calibration

[source](https://github.com/KevinOConnor/klipper/blob/master/docs/Delta_Calibrate.md)

First home 
```
G28
```
Automatic
```
DELTA_CALIBRATE
BED_MESH_CALIBRATE
```

Start manual calibration
```
DELTA_CALIBRATE METHOD=manual
```

The printer now calibrates severeal points. Per point do the papertest. Move the head down until the paper is touched. If too much, then slightly move up again. Move up and down:
```
TESTZ Z=-1
TESTZ Z=-.1
``` 
To bisect the last 2 values use either
```
TESTZ Z=+
TESTZ Z=-
```

Per point `accept` when ready.

When done 
```
SAVE_CONFIG
```

# PID calibration

Pick temperatures according the material you're using
```
PID_CALIBRATE HEATER=extruder TARGET=190
```
Followed by 
```
SAVE_CONFIG
```
```
PID_CALIBRATE HEATER=heater_bed TARGET=60
```
Followed by 
```
SAVE_CONFIG
```


# TODO
Further tuning: https://github.com/KevinOConnor/klipper/blob/master/docs/Overview.md

