# Microcontrollers Used

| CHIP | Product |
|------|---------|
| ATSAMD09D14A | Dev Board, Joy Wing, miniTFT Wing, NeoTrellis |
| ATSAMD10D14A | Soil Sensor |
| ATSAMD21G18A | Crickit |

# Source Code Folder Layout
```
\
|- boards             board specific build configuration definitions
|- bsp                board support package 
|- build              build output goes here
|- Device_Startup     MCU specific `int main(void)`
|- include            application header files
|- lib                SAMD and QP             
|- scripts            loader scripts
|- source             application source files
```

# Registers
* Seesaw uses a 2 byte register scheme ([more info](https://learn.adafruit.com/adafruit-seesaw-atsamd09-breakout/reading-and-writing-data))
  * First byte (`highByte`) = **base register** address (ex, 0x0E = NeoPixel)
  * Second byte (`lowByte`) = **function register** address (ex, 0x01 = NeoPixel output pin)
* List of **base registers**
  * `0x00` - status
  * `0x01` - GPIO
  * `0x02`-`0x07` - sercom
  * `0x08` - timer
  * `0x09` - ADC
  * `0x0A` - DAC
  * `0x0B` - interrupts
  * `0x0C` - DAP
  * `0x0D` - EEPROM
  * `0x0E` - NeoPixel
  * `0x0F` - touch
  * `0x10` - keypad
  * `0x11` - encoder
* **Function registers** are specific within each **base register** group.
* Routing is done in `Delegate.cpp` with nested switch statements
  * see `Delegate::Started()`
* Constants are defined in `RegisterMap.h`

## I2C Device Implementation
* Uses sercom set with `CONFIG_I2C_SLAVE_SERCOM` in `board_config.h`
  * typically `SERCOM1`
  * passed in when creating `I2CSlave` instance [[ref](https://github.com/adafruit/seesaw/blob/c22f5b564a60885baaad7a1223e918559606b1e5/source/main.cpp#L52)]
  * saved to `I2CSlave.m_sercom` member variable [[ref](https://github.com/adafruit/seesaw/blob/c22f5b564a60885baaad7a1223e918559606b1e5/source/I2CSlave.cpp#L88)]
  * initialization call in `Stopped` (initial) state handler [[ref](https://github.com/adafruit/seesaw/blob/c22f5b564a60885baaad7a1223e918559606b1e5/source/I2CSlave.cpp#L218)]
  * actual initialization code in `bsp_sercom.cpp` [[ref](https://github.com/adafruit/seesaw/blob/c22f5b564a60885baaad7a1223e918559606b1e5/bsp/bsp_sercom.cpp#L166)]
    * clocks are initialized
    * sercom is configured for I2C slave mode
    * address set
* Single ARM core interrupt handled by `SERCOM1_Handler`
  * `#def`'d to `CONFIG_I2C_SLAVE_HANDLER` in `board_config.h`
  * Implemented in `I2CSlave.cpp` [[ref](https://github.com/adafruit/seesaw/blob/c22f5b564a60885baaad7a1223e918559606b1e5/source/I2CSlave.cpp#L427)]
    * bits in sercom's `INTFLAG` checked for (see ATSAMD datasheet):
      * `ERROR` (error), `DRDY` (data ready), `AMATCH` (address match), `PREC` (stop)
      * for case of `DRDY`, direction bit (`DIR`) is checked in sercom's `STATUS` register
    * lots of helper funcs defined in `bsp/bsp_sercom.h` [[ref](https://github.com/adafruit/seesaw/blob/master/bsp/bsp_sercom.h)]
      * basically just bit foo on the sercom registers
    * single callback to notify QPC framework `I2CSlave::ReceiveCallback` [[ref](https://github.com/adafruit/seesaw/blob/c22f5b564a60885baaad7a1223e918559606b1e5/source/I2CSlave.cpp#L419)]
* `I2CSlave::ReceiveCallback` publishes event `I2CSlaveReceive` with `high_byte`, `low_byte`, and `len` of aux data [[ref](https://github.com/adafruit/seesaw/blob/c22f5b564a60885baaad7a1223e918559606b1e5/source/I2CSlave.cpp#L419)]
  * `I2CSlaveReceive` event [[ref](https://github.com/adafruit/seesaw/blob/c22f5b564a60885baaad7a1223e918559606b1e5/include/event.h#L659)]
  * signal name is `I2C_SLAVE_RECEIVE`
  * the `I2CSlave` active object is the only subscriber (so it's notifying itself)
  * handled [here](https://github.com/adafruit/seesaw/blob/c22f5b564a60885baaad7a1223e918559606b1e5/source/I2CSlave.cpp#L333)
  * publishes a `DelegateProcessCommand` (signal name: `DELEGATE_PROCESS_COMMAND`)
  * the `Delegate` active object is the only subscriber
* The `Delegate` active object handles it [here](https://github.com/adafruit/seesaw/blob/c22f5b564a60885baaad7a1223e918559606b1e5/source/Delegate.cpp#L156)
