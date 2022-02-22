## Overview

General notes on porting in Atmel's Advanced Software Framework (ASF) for low level ARM support.

* [ASF4 API Reference Manual](http://atmel-studio-doc.s3-website-us-east-1.amazonaws.com/webhelp/GUID-2A8AADED-413E-4021-AF0C-D99E61B8160D-en-US-3/index.html)
* The ASF4 driver architecture is built up of three layers:
    * **HAL** - Hardware Abstraction Layer **<-- use this**
    * **HPL** - Hardware Proxy Layer
    * **HRI** - Hardware Register Interface

## Installing Manually

* Use [atstart file](https://github.com/adafruit/asf4/blob/master/samd21/atmel_start_config.atstart) from ASF4 port used by CircuitPython as a starting point for SAMD21
* Open in [Atmel Start](https://start.atmel.com)
* Export Project as Makefile
* Copy everything to `asf4/samd21`
* reference Makefile `gcc/Makefile`

## Installing as Submodule

* Add submodle `git submodule add https://github.com/adafruit/asf4.git`
* Move `CMSIS/Core/Include` up one to just be `CMSIS/Include`
* Do **not** add `asf4/{CHIP_FAMILY}/config` to Makefile includes
* Add local `asf4_config/{CHIP_FAMILY}/` to Makefile (replaces above)
