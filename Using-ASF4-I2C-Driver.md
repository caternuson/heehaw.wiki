***
# NOTE

The lack of ability to register callbacks for address match (`AMATCH`) and stop (`PREC`) limit the usability of this driver API. It is essentially limited to single byte transfers.
***

* [ASF4 API Reference Manual](https://onlinedocs.microchip.com/pr/GUID-2A8AADED-413E-4021-AF0C-D99E61B8160D-en-US-4/index.html)
* [I2C device async driver](https://onlinedocs.microchip.com/pr/GUID-2A8AADED-413E-4021-AF0C-D99E61B8160D-en-US-4/GUID-578646D4-48A9-4D1C-8D23-DEA91B4FE755.html)

## I2C Async Driver API
* `i2c_s_async_init`
* `i2c_s_async_deinit`
* `i2c_s_async_set_addr`
* `i2c_s_async_register_callback`
* `i2c_s_async_enable`
* `i2c_s_async_disable`
* `i2c_s_async_get_io_descriptor`
* `i2c_s_async_get_bytes_received`
* `i2c_s_async_get_bytes_sent`
* `i2c_s_async_flush_rx_buffer`
* `i2c_s_async_abort_tx`
* `i2c_s_async_get_status`
* `i2c_s_async_get_version`

## Interrupts

The I2C has one common interrupt request line for all the interrupt sources.
There are four interrupt sources.
The user must read `INTFLAG` to determine which source produced the interrupt.

* Error (`ERROR`)
* Data Ready (`DRDY`)
* Address Match (`AMATCH`)
* Stop Received (`PREC`)

## API Callbacks for Interrupts

The API allows registering these callbacks:
* `I2C_S_ERROR` -> `cbs.error()`
* `I2C_S_TX_PENDING` -> `cbs.tx_pending()`
* `I2C_S_TX_COMPLETE` -> `cbs.tx()`
* `I2C_S_RX_COMPLETE` -> `cbs.rx()`

The `INTFLAG` is checked by `_sercom_i2c_s_irq_handler()` in `/hpl/sercom/hpl_sercom.c` to determine which handler to call for which I2C interrupt.
* `ERROR` -> `cb.error()`
* `DRDY` -> `cb.rx_done()` or `cb.tx()` depending on `STATUS.DIR` bit
* `AMATCH` -> **no callback**, `AMATCH` flag cleared
* `PREC` -> **no callback**, `PREC` flag cleared

These `cb` callbacks are mapped in `i2c_s_async_init()` in `/hal/src/hal_i2c_s_async.c`.
* `cb.error` -> `i2c_s_async_error` which calls `cbs.error()`
* `cb.tx` -> `i2c_s_async_tx` which calls `cbs.tx_pending()` and `cbs.tx()`
* `cb.rx_done` -> `i2c_s_async_byte_received` which calls `cbs.rx()`


