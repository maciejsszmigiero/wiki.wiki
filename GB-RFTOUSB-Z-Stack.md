# GBAN GB-RFTOUSB as a ZigBee concentrator or router using Texas Instruments Z-STACK 3.0.2

[GBAN GB2530-S](http://www.gban.cn/en/product_show.asp?id=47) is a high-power, 2.4 GHz-band ZigBee module based on a Texas Instruments CC2530 µC and a RFaxis RFX2401 RF Frontend.

At least some versions of a [GBAN GB-RFTOUSB](http://www.gban.cn/en/product_show.asp?id=43) USB dongle integrate the aforementioned module,
two LEDs connected to its I/O port pins and a Silicon Labs CP2102 USB / serial converter.

On its PCB there is also a ready footprint (with holes pre-drilled) for installing a socket for connecting a TI CC debugger.
Sometimes, dongle sellers add the necessary connector (together with a proper adapter cable), either on their own or upon a specific request.

## Compiling

1. Download TI Z-STACK 3.0.2 from [here](https://www.ti.com/tool/Z-STACK) and install it,

1. Apply the patch located [here](https://gist.github.com/maciejsszmigiero/61643976756ca2d4389c8858b6ff9af4/raw/ea87dfc69fc99dfe05a42ce0f480c9c0c9969e90/znp.patch),

1. Open *\Projects\zstack\ZNP\CC253x\znp.eww*,

1. Select the *CC2530* project and the *ZNP-with-SBL* configuration and build it,

1. A message will pop up with the path to the built Intel HEX file.

The freshly built firmware file has all its 6 configuration pages empty.

### Using more than 22 devices in a network

The built firmware will have a limit of 22 devices in the network.

This limit is caused by static (compile-time) division of device RAM between stack, heap and global data structures,
including the ones needed for bookkeeping for each network device.

To increase the device limit:

1. Increase *-DNWK_MAX_DEVICE_LIST=* in *Projects\zstack\Tools\CC2530DB\f8wConfig.cfg* to the desired value,

1. Start a project rebuild,

1. The rebuild process will terminate with an error due to insufficient device RAM (*XDATA*).
   The message, however, will also include information how many more bytes are needed. Take a note of this value.

1. Adjust *-DMAXMEMHEAP=* in the same file to **decrease** the heap by the required number of bytes,
   Alternatively, the stack *XDATA* size can allegedly be reduced to 0x300 bytes in the project options.

   For more RAM optimizing strategies please refer to TI's *Optimizing CC2530 Z-Stack 3.0.2 Flash and RAM* (SWRA635) white paper available [here](https://www.ti.com/lit/wp/swra635/swra635.pdf).

Please note that reducing heap and / or stack size may have detrimental effect on device stability as the minimum required (or safe) values aren't really known
and running out of heap or stack will likely cause sudden device crashes or lockups.

The default value of *MAXMEMHEAP* is only slightly reduced from the stack default.

## <a name="flashing"></a>Flashing

Use [cc-tool](https://github.com/dashesy/cc-tool) or TI [SmartRF Flash Programmer](https://www.ti.com/tool/flash-programmer) (not tested).

If the flasher used complains about overlapping records in the provided Intel HEX file then either use an appropriate overriding option (like *--allow-overlapping-records* for cc-tool),
or convert the image to a raw binary file first using binutils:
```sh
objcopy -I ihex -O binary --gap-fill 0xff CC2530ZNP-with-SBL.hex CC2530ZNP-with-SBL.bin
```
And then try flashing such raw file instead.

## Upgrading device's firmware while keeping its configuration

1. Convert the new device firmware image to a raw binary file (for example using the binutils method described in the *[Flashing](#flashing)* section),

1. Read the existing device firmware, for example using cc-tool:
   ```sh
   cc-tool -r cur.bin
   ```

1. Copy all 6 configuration pages, starting from page 121 (zero-based numbering) from the existing device firmware to the new one.
   Each page is 2k bytes in length.

   An example using dd:
   ```sh
   dd if=cur.bin of=CC2530ZNP-with-SBL.bin conv=notrunc bs=2048 skip=121 seek=121 count=6
   ```

1. Flash the new firmware image onto the device.

## Configuring a new device

1. Launch TI Z-Tool (should get installed with Z-STACK),

1. In Z-Tool's settings change serial port baudrate to 115200 bps, set the 8-N-1 mode without handshake, then force a serial port rescan,

1. Change the following settings on the device (assuming an unconfigured device):

   1. Set the network PAN ID using *Util* -> *UTIL_SET_PANID* command.

      For a concentrator device this should be a new, random PAN ID.
      For a router device this should be the existing network PAN ID, which the device will try to join.

      Note: a Z-Tool command parameter input field can be toggled between decimal and hexadecimal modes by right clicking the parameter name.

   1. A router device has to be switched into the router mode using *System* -> *SYS_OSAL_NV_WRITE* command
      by setting parameter ID 0x87, offset 0, length 1 to 0x1,

 1. Restart the device using *System* -> *SYS_RESET* command (reset type doesn't matter),

1. When the device starts again (a startup notification will appear in Z-Tool's log window)
   start the ZigBee stack on it using *ZDO* -> *ZDO_STARTUP_FROM_APP* command (start delay parameter doesn't matter),

1. After few seconds, a concentrator device should reach its normal operational state 0x9 after generating a new network key and
selecting the best radio channel for the new network, while a router should reach its normal operational state 0x7 upon
successfully joining an existing network.

   The current device state can be queried using *Util* -> *UTIL_GET_DEVICE_INFO* command.
   In addition to this, when the state changes a notification will appear in Z-Tool's log window.

   If a router device seems unable to reach its normal operational state check whether the
   network concentrator is in range and whether joining of new devices is permitted on it.

## Operating the ZigBee stack

Every time a device is power cycled or reset the ZigBee stack on it has to be started again
using *ZDO* -> *ZDO_STARTUP_FROM_APP* Z-Tool command.

It might be sensible (especially on a router device) to make the stack start automatically
upon powerup by setting parameter ID 0x3, offset 0, length 1 to 0x4 using *System* -> *SYS_OSAL_NV_WRITE* command.
This way the device can be used autonomously, without a host computer (powered by an external USB power supply).

Mapping of the two LEDs present on GBAN GB-RFTOUSB:
* the first LED is mapped both to LED 1 and to LED 4,
* the second LED is mapped both to LED 2 and to LED 3.

By default, module TX power is set to the maximum possible setting, with LQI adjustment enabled.
All possible 2.4 GHz band channels are enabled.

No soldering of any of the module I/O port pins to either Vcc or GND is necessary for normal device operation.

### Using a concentrator device with a zigbee-shepherd based software (like zigbee2mqtt)

zigbee-shepherd based software unconditionally reconfigures the concentrator device that is uses with
few hardcoded parameters on startup.
The patch located [here](https://gist.github.com/maciejsszmigiero/61643976756ca2d4389c8858b6ff9af4/raw/ea87dfc69fc99dfe05a42ce0f480c9c0c9969e90/zs.patch)
has to be applied to zigbee-shepherd in order to prevent it from doing so.

The new device joining permission can be switched on and off on the concentrator device while
zigbee-shepherd is running by sending an appropriate command directly to the device serial port.
Once enabled, the new device joining permission will disable automatically in few minutes.

Enabling the new device joining permission with a concentrator device on */dev/ttyUSB0*:
```sh
echo -ne '\xfe\x03\x26\x08\xfc\xff\xff\xd1' >/dev/ttyUSB0
```

Disabling the new device joining permission with a concentrator device on */dev/ttyUSB0*:
```sh
echo -ne '\xfe\x03\x26\x08\xfc\xff\x00\x2e' >/dev/ttyUSB0
```

Restarting a concentrator or router device on */dev/ttyUSB0*:
```sh
echo -ne '\xfe\x01\x41\x00\x00\x40' >/dev/ttyUSB0
```

### Removing a router device from its current network

To remove a router device from the network use *ZDO* -> *ZDO_MGMT_LEAVE_REQ* Z-Tool command, with
*RemoveChildren_Rejoin* parameter set to 0x0.
The remaining required *DstAddr* and *DeviceAddress* parameters can be read from
the router *Util* -> *UTIL_GET_DEVICE_INFO* command response.

In principle, it should be possible to issue this command from either a concentrator or a different router and
use it to kick out any device from the network.
Neither operation has been tested, however.

It seems that after a router device with this firmware leaves its network it switches into some strange concentrator mode
and even setting configuration parameters to default values doesn't allow it to leave this mode.
In such case, to make it behave normally again reflash it with a plain firmware (that has its configuration pages empty).

## Known issues

* Upon receiving a *Rejoin* NWK request from a network node the coordinator firmware issues a *ZDO_LEAVE_IND* notification with *Rejoin* parameter
  set to false, then a *ZDO_END_DEVICE_ANNCE_IND* notification with the same short address.

  That is, the coordinator behaviour is the same as if the child node left the network, then joined it again, while keeping the same short address in the process.
