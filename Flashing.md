## Software
* `JLinkExe` - command line tool

## Build
Run whatever to generate a .bin file.

## Flash
* Run `JLinkExe`
* `connect`
* Enter info to connect
* Use `loadbin` to flash .bin file
```
loadbin firmware.bin
```
* To load after a bootloader, give offset
```
loadbin firmware.bin, 0x2000
```