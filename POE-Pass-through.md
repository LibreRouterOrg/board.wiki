To enable POE pass through run
```
    # echo "1" >  /sys/class/gpio/export
    # echo "out" >   /sys/class/gpio/gpio1/direction
    # echo "1" > /sys/class/gpio/gpio1/value
```

You will need to run this in every boot to activate it by default.