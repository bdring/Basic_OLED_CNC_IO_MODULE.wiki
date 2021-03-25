## Using the OLED Module

#### Connections

The module only uses 4 pins

- Gnd
- 5V (used to derive 3.3V for the module)
- GPIO_NUM_13 (Used for the I2C SCL signal)
- GPIO_NUM_14 (Used for the I2C SDA signal)

<img src="https://github.com/bdring/Basic_OLED_CNC_IO_MODULE/blob/main/images/pinout.png" width="300">

The use of these pins allow it to be used in any of the 6 Pack sockets. Module socket #4 also uses these pins for in the other positions, so you can't use socket #4 while using the OLED module in another socket. If that creates a problem, consider using the the OLED in module socket #4.

#### Firmware

You need to add this line to your machine definition file. There is an example in [this folder](https://github.com/bdring/Basic_OLED_CNC_IO_MODULE/tree/main/machine_defs).

```cpp
#define DISPLAY_CODE_FILENAME "Custom/oled_basic.cpp"
```

Due to the way custom files are used, you must compile this using PlatformIO. You may also need to add the library. The repo for the library is here. It has instructions on how to add it to PlatformIO.

https://github.com/ThingPulse/esp8266-oled-ssd1306

When compiling anything with custom code, like this, you must do a clean before each build.




