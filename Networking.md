Press Enter 3 times, you should be greeted by `nsh>`

## Connecting to a wireless network


**This assumes you followed the setup guide and have the correct network firmware**

Switch from wlan0 mode Ad-hoc to Managed
```
wapi mode wlan0 2
```

Set password
```
wapi psk wlan0 mypasswd 3
```

Set ssid
```
wapi essid wlan0 myssid 1
```

Apply config
```
renew wlan0
```
### Troubleshooting
If you get an error saying `ERROR: netlib_obtain_ipv4addr() failed` there are 2 possible reasons
1. The ssid or password are wrong
2. The custom wifi firmware wasn't integrated properly

To confirm the latest run the following from the `nuttx` directory
```
cat boards/arm/rp2040/common/src/cyw43439.firmware.image
```
If the result is "dummy" then the custom firmware wasn't installed correctly, refer to the the installation steps about a possible fix.
You can also monitor [this thread](https://github.com/apache/nuttx/issues/13828) in hope for an answer.


## Using multicast
As for now we only manged to make multicast work with the pico sending and a normal pc receiving, not the other way around.

The `defconfig` file you got in the setup includes the following 2 config options:
```
NET_ROUTE=y
NET_IGMP=y
```



### Additional resources
https://nuttx.apache.org/docs/latest/applications/wireless/wapi/wireless.html

https://nuttx.apache.org/docs/latest/platforms/xtensa/esp32/index.html#esp32-wi-fi-sta
