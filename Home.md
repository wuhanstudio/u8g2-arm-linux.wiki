# U8g2 on ARM Linux

<!-- TOC -->

- [U8g2 on ARM Linux](#u8g2-on-arm-linux)
    - [Todo list](#todo-list)
    - [Software I2C](#todo)
    - [Hardware I2C](#gallery)
    - [Software SPI](#how-to-compile)
    - [Hardware I2C](#how-to-run)
    - [GPIO & Delay](#limitations)
    - [Related Projects](#related-projects)
    - [Contact](#contact)

<!-- /TOC -->

## Todo List

[●] Hardware I2C  
[&nbsp;&nbsp;] Hardware SPI  
[●] Software I2C  
[&nbsp;&nbsp;] Software SPI  
[&nbsp;&nbsp;] GPIO & Delay  

## Software I2C

**[1] Linux Kernel**

Select following options:

    --> Device Drivers
        --> I2C Support
            <*> I2C device interface
            I2C Hardware Bus support  --->
                <*> GPIO-based bitbanging I2C

**[2] Modify device tree**: (eg: arch/csky/boot/dts/gx6605s.dts)
        
    #include <dt-bindings/gpio/gpio.h>
    i2c@0 {
        compatible = "i2c-gpio";
        sda-gpios = <&gpio0 14 (GPIO_ACTIVE_HIGH|GPIO_OPEN_DRAIN)>;
        scl-gpios = <&gpio0 15 (GPIO_ACTIVE_HIGH|GPIO_OPEN_DRAIN)>;
        i2c-gpio,delay-us = <2>;        /* ~100 kHz */
        #address-cells = <1>;
        #size-cells = <0>;
    };

**[3] Make sure i2c devices are accessible**

    $ls /dev/i2c-*

## Hardware I2C

**[1] Linux Kernel**

Select following options:

    --> Device Drivers
        --> I2C Support
            <*> I2C device interface

**[2] Modify device tree**: (eg: arch/csky/boot/dts/gx6605s.dts)
        
    &i2c0 {
        pinctrl-0 = <&i2c0_pins>;
        pinctrl-names = "default";
        status = "okay";
    };

**[3] Make sure i2c devices are accessible**

    $ls /dev/i2c-*

## Software SPI

    Coming Soon

## Hardware SPI

    Coming Soon

## GPIO & Delay

    Coming Soon

## Related Projects

- U8g2: https://github.com/olikraus/u8g2
- U8glib: https://github.com/olikraus/u8glib


## Contact

* Author：Wu Han
* Homepage：http://wuhanstudio.cc
* Email：wuhanstudio@hust.edu.cn