# system to hang every N second

Usually gap caused by bad sensor in lm_sensors.
To solve problem you need ignore bad sensor in sensors config.
Something like create file `/etc/sensors.d/i8k`
```
chip "i8k-virtual-0"
    ignore fan1
```

# Error in `sensors` output

Errors like `ERROR: Can't get value of subfeature temp1_input: I/O error` can be caused by bad sensor in lm_sensors.
To solve problem you need ignore bad sensor in sensors config.
Something like create file `/etc/sensors.d/iwlwifi`
```
chip "iwlwifi-virtual-0"
    ignore temp1
```