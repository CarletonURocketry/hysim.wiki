## NuttX Setup
Clone the [Raspberry Pi Pico SDK](https://github.com/raspberrypi/pico-sdk)

Download [this](https://github.com/georgerobotics/cyw43-driver/blob/195dfcc10bb6f379e3dea45147590db2203d3c7b/firmware/43439A0-7.95.49.00.combined) file and place it under `PICO_SDK_PATH/lib/cyw43-driver/firmware/` (create the `firmware` directory). If the file already exists, overwrite it. This step is related to [this issue](https://github.com/apache/nuttx/issues/13828)

Set PICO_SDK_PATH environment variable in `~/.bashrc`
```
export PICO_SDK_PATH=<absolute_path_to_pico-sdk_directory>
```
and also this one 
```
export CONFIG_CYW43439_FIRMWARE_BIN_PATH="${PICO_SDK_PATH}/lib/cyw43-driver/firmware/43439A0-7.95.49.00.combined"
```

Load the env variables
```
source ~/.bashrc
```

[Get Picotool](https://github.com/raspberrypi/picotool), follow the building instructions, ignore the udev rules, then from the `build` dir run 
```
sudo make install
```
Confirm that picotool is installed by running
```
picotool
```

[Get Nuttx](https://nuttx.apache.org/docs/latest/quickstart/install.html), install prerequisites. Then clone both nuttx and nuttx-apps from repo.

Clone the hysim nuttx-build branch to the `apps` directory
```
git clone -b nuttx-build git@github.com:CarletonURocketry/hysim.git
```

From the `nuttx` directory run
```
./tools/configure.sh -l raspberrypi-pico-w:telnet
```

Download the `defconfig` file
```
wget https://raw.githubusercontent.com/CarletonURocketry/hysim/refs/heads/nuttx_config/docs/defconfig -O defconfig
```

Run the KConfig frontend
```
make menuconfig
```

then press `o` (Load) -> `defconfig` -> 2 x Enter -> `s` (save) -> `.config` -> Enter -> `q` (quit)

and finally build nuttx 
```
make
```

to **delete** the whole config you can run
```
make distclean
```


To flash the pico connect it while holding the BOOTSEL button, the pico should appear as external storage. Then drag and drop the `nuttx.uf2` file to the pico, it should disappear right after.

## Getting shell
Run
```
sudo dmesg
```
you should see something the lines of `ttyACM0: USB ACM device`,  where `ttyACM0` is the device we will be connecting to.

Download a serial terminal such as minicom/picocom/tio

To connect to the pico run
```
tio /dev/ttyACM0
```

Press Enter 3 times, you should be greeted by `nsh>`

## How to connect to a wireless network
https://nuttx.apache.org/docs/latest/applications/wireless/wapi/wireless.html

https://nuttx.apache.org/docs/latest/platforms/xtensa/esp32/index.html#esp32-wi-fi-sta
##### From shell
Switch from wlan0 mode Ad-hoc to Managed
```
wapi mode wlan0 1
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

### Additional resources
https://nuttx.apache.org/docs/latest/platforms/arm/rp2040/index.html

https://nuttx.apache.org/docs/latest/platforms/arm/rp2040/boards/raspberrypi-pico-w/index.html
