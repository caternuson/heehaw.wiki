Several separate projects were created to work through various baby steps. In order of general increasing complexity:
* `AtmelStart` - (no repo) used [Atmel Start](https://start.atmel.com/) to generate basic LED blink and I2C device.
  * goal = just blinking an LED
* [samsub](https://github.com/caternuson/samsub) - generate basic LED blink firmware using [ASF4](https://github.com/adafruit/asf4)  submodule in same vein as [circuitpython](https://github.com/adafruit/circuitpython/tree/main/ports/atmel-samd)
  * goal = blinking an LED more from scratch
* [samsee](https://github.com/caternuson/samsee) - same approach as above, but make basic I2C target device
  * goal = a basic I2C target device while blinking an LED
* [samqpc](https://github.com/caternuson/samqpc) - playing around with QPC
  * goal = learn QPC
* [heehaw blink](https://github.com/caternuson/heehaw/releases/tag/basic_blink) - basic blink using QPC
  * goal = blinking an LED using QPC framework