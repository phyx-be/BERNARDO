# BERNARDO

Development board for the BeagleBone that brings common interfaces out to connectors. It plugs onto the P8 and P9 headers and is meant as an engineer's help on the workbench.

![Top view](BERNARDO_01/3D_VIEW_TOP.PNG)

## Interfaces

| Interface | Details | BeagleBone |
|---|---|---|
| RS-485 | SN65HVD72 transceiver, 120 Ω termination by jumper | UART5, direction on P8 pin 31 |
| RS-232 | ST3232 transceiver, with RTS and CTS | UART4 |
| CAN 0 | 120 Ω termination by jumper | DCAN0, control on GPIO1_16 |
| CAN 1 | 120 Ω termination by jumper | DCAN1, control on GPIO3_21 |
| Logic | 14 channels through an SN74LVCH16T245 buffer, 3.3 V or 1.8 V set by a switch | GPIO2 pins on P8 |
| I²C | One 3.3 V and one 5 V header | I2C1 |
| SPI | 2x3 header | SPI1 |
| 1-Wire | 3-pin header with 4.7 kΩ pull-up | GPIO1_17 |
| Serial console | 6-pin header | UART0 |

Also on the board:
- BQ32000 real-time clock with backup battery, on I2C1
- M24256 EEPROM on I2C1, write protect on GPIO1_28
- User LED on GPIO1_12 and user button on GPIO1_13
- BOOT jumper, which connects logic channel 3 to ground

## Good to know
- The logic channels are inputs to the BeagleBone. R305 and R306 (0 Ω) set the direction of the buffer.
- Logic channels 13 and 14 share pins with MMC1. They only work when R204 and R205 are fitted, which they are not by default.
- The 3.3 V level headers for UART2, UART4 and UART5 are not fitted by default.

## Files

| Revision | Design files | Production files | PDF |
|---|---|---|---|
| 01 | [Altium](BERNARDO_01/Design_files) | [Production files](BERNARDO_01/Production_files) | [Schematic and PCB](BERNARDO_01/Bernardo_01.PDF) |

![Bottom view](BERNARDO_01/3D_VIEW_BOT.PNG)

## License
Released under the [MIT license](LICENSE).
