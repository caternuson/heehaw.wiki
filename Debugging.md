## Software
* `JLinkGDBServerCLExe` - bridges hardware to gdb
* `arm-none-eabi-gdb` - the actual debugger

## Interaction
The [hardware]/{software} arrangement is generally like this:
```
[mcu]---swd---[jlink]===USB===[PC]{JLinkGDBServerCLExe}{arm-none-eabi-gbd}
```

## Command Line
Run `JLinkGDBServerCLExe` first. Can use the GUI version `JLinkGDBServerExe` to come up with CLI parameters. This is a specific example:
```
$ ./JLinkGDBServerCLExe -select USB -device ATSAMD21G18 -endian little -if SWD -speed 4000 -noir -noLocalhostOnly
SEGGER J-Link GDB Server V6.40 Command Line Version

JLinkARM.dll V6.40 (DLL compiled Oct 26 2018 15:08:28)

Command line: -select USB -device ATSAMD21G18 -endian little -if SWD -speed 4000 -noir -noLocalhostOnly
-----GDB Server start settings-----
GDBInit file:                  none
GDB Server Listening port:     2331
SWO raw output listening port: 2332
Terminal I/O port:             2333
Accept remote connection:      yes
Generate logfile:              off
Verify download:               off
Init regs on start:            off
Silent mode:                   off
Single run mode:               off
Target connection timeout:     0 ms
------J-Link related settings------
J-Link Host interface:         USB
J-Link script:                 none
J-Link settings file:          none
------Target related settings------
Target device:                 ATSAMD21G18
Target interface:              SWD
Target interface speed:        4000kHz
Target endian:                 little

Connecting to J-Link...
J-Link is connected.
Firmware: J-Link EDU Mini V1 compiled May 27 2019 15:50:07
Hardware: V1.00
S/N: 801001536
Feature(s): GDB, FlashBP
Checking target voltage...
Target voltage: 3.29 V
Listening on TCP/IP port 2331
Connecting to target...Connected to target
Waiting for GDB connection...
```

Then run `arm-none-eabi-gdb` and connect to target. Must specify the .elf file to be used:
```
$ arm-none-eabi-gdb seesaw-heehaw.elf
GNU gdb (GNU Tools for Arm Embedded Processors 7-2018-q3-update) 8.1.0.20180315-git
Copyright (C) 2018 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "--host=x86_64-pc-linux-gnu --target=arm-none-eabi".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
<http://www.gnu.org/software/gdb/documentation/>.
For help, type "help".
Type "apropos word" to search for commands related to "word"...
Reading symbols from seesaw-heehaw.elf...done.
(gdb) target extended-remote :2331
Remote debugging using :2331
0x00000438 in ?? ()
(gdb) 
```
In the `JLinkGDBServerCLExe` window, should see connect messages like:
```
Waiting for GDB connection...Connected to 127.0.0.1
Reading all registers
Read 4 bytes @ address 0x00000438 (Data = 0x68134919)
Read 2 bytes @ address 0x00000438 (Data = 0x4919)
```

## GUI
Launch the GUI version of JLink GDB server with `JLinkGDBServerExe`, make selections, hit OK. It will connect to the target and then just sit there showing various connect status and session messages.

GUI versions of `arm-none-eabi-gdb` are many.

## VSCode
* General info [here](https://code.visualstudio.com/docs/editor/debugging)
* Segger has some info [here](https://wiki.segger.com/J-Link:Visual_Studio_Code)
* Add [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
* Add [Cortex-Debug extension](https://marketplace.visualstudio.com/items?itemName=marus25.cortex-debug)
* A entry to `.vscode/launch.json` [ref](https://code.visualstudio.com/docs/cpp/launch-json-reference)
```
        {
            "name": "heehaw",
            "type": "cortex-debug",
            "request": "attach",
            "servertype": "jlink",
            "executable": "${workspaceFolder}/build/heehaw/seesaw-heehaw.elf",
            "device": "ATSAMD21G18",
            "interface": "swd"
        }
```
* Set `"cortex-debug.JLinkGDBServerPath"` in `.vscode/settings.json` to GDB location:
```
{
    "cortex-debug.JLinkGDBServerPath": "/opt/JLink_Linux_V640_x86_64/JLinkGDBServerCLExe"
}
```
* Launch debug session in VSCode