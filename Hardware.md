ln2block started as a way to send block messages to and from a [SMF](https://smf-modelle.de) switch board between block enabled station. From those versions (1 and 2) it has evolved into a board that contains the entire [fremo-block](http://fremo-block.sourceforge.net/) logic stack and support a number of different switch panels

## Overview

|  Board  |  Image  | Main feature | link to board | AT Mega8 | Arduino Nano |ISP*|USB*|SMD|THT|I2C|DIN|
|  -----  |  ----   |  ----  |  --   |  --  |  --  |  --  |  --  |  --  |  --  |  --  | --  |
|  V6 |  ![V6](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/400px/v6-400px.jpg)  | newest documented PCB  |  [v6](https://github.com/nh-finescale/ln2block/tree/main/hw/ln2block/v6)  | | X | | X |  |  X | X | X |
|  V5 |  ![V5](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/400px/v5-400px.jpg)  | USB programmable |  [v5](https://github.com/nh-finescale/ln2block/tree/main/hw/ln2block/v5)  | | X | | X |  |  X | X | X |
|  V4 |  ![V4](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/400px/v4-400px.jpg)  | last SMD, ISP programming |  [v4](https://sourceforge.net/p/fremo-block/svn/HEAD/tree/Hardware/LN2Block/) |  X |  | X |  | X |   | X | X |
|  V3 |  ![V3](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/400px/v3-400px.jpg)  | no DIN |  [v3](https://sourceforge.net/p/fremo-block/svn/HEAD/tree/Hardware/LN2Block/)   | X | | X |  | X |   | X |  |
|  V1-2 |  ![V2](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/400px/v2-400px.png)  | no DIN |  [v2](https://sourceforge.net/p/fremo-block/svn/HEAD/tree/Hardware/LN2Block/) | X |  | X |  | X |  | X |  |

* ISP: Programming with Arduino and ISP programmer
* USB: Programming with Arduino and USB cable 

## Current versions

### V5
Since V5 the board has been redesigned so that is built mostly with THT parts, so that almost anybody can build the boards. Also, the processor has been changed from a ATMEGA chip to an Arduino Nano, thereby simplifying programming the processor.
The V5 contains a number of additional features from the basic hardware from v1-v4:

* Arduino Nano on 16MHz instead of 8MHz
* I2C interface for extra ports and a status OLED (supported in current software)
* additional SMF internal Loconet connector so it can be built in under a [SMF](smf-modelle.de) switch board
* board can be powered by railsync or 9-15V on Loconet cables or by 5V from the SMF lines
* DIN connector for key interface. See explanation at [Schlüsselsperre on fremo-block](http://fremo-block.sourceforge.net/SchluesselSperre/index.html)

![LN2Block version 5](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/ln2bv5-conn.png)

[Reichelt parts list](https://www.reichelt.de/my/1871884)


### V6
For V6 the board has been redesigned (again) to be able to fit in the Strapubox SP2000 housing again like all versions before V5. This has meant moving the DIN plug to the side of the board. Functionality has remained the same compared to V5, some small hw changes. Software written for V5 requires no changes.

![V6 hardware](https://github.com/nh-finescale/ln2block/blob/main/documentation/img/ln2bv6s.jpg)

[Reichelt parts list](https://www.reichelt.de/my/1992238)

### V7 firmware target
The current software also supports `PLATINE_VERSION 7`, targeting an Arduino Leonardo with an ATmega32U4 at 16MHz. The V7 firmware mapping supports a second, separately handled track contact for exit detection. The V7 PCB design, pinout, and assembly information are not documented on this page yet; do not use the V5/V6 hardware descriptions as a substitute for those details.

## Older Versions

Boards v1 and v2 were designed to send plain block messages. For an image see [here](http://fremo-block.sourceforge.net/Loconet2Block/aufgeschraubt.png).

V3-v4 were designed so that a full fremo-block logic stack could be run on the board. V4 also included the key interface and I2C. V4 is fully functional with the current software, but superseded by V5/6

[V4 Reichelt parts list](https://www.reichelt.de/my/1321891)