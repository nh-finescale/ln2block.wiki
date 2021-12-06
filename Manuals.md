## Board assembly

* For the assembly of the board it is a good practice to first solder the lowest components and then move to the higher ones. This makes it easier to keep the components in place.

* After having inserted the components into the holes of the board, bent the wires on the backside a little bit to the outside. This prevents the components from falling out, when turning the board for soldering. Do not bent to much!

* Place some components and solder them afterwards. Do not place to many components before soldering as the wires might become obstructive for soldering.

* Cut the wires after soldering a little bit above the solder point.

### Solder the Optocouplers
1. First, tin all the pads for the two optocouplers (4 pads each)

![LN2Block build tin pads](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/LN2Block_Build_02.jpg)

2. Place an optocoupler on the pads by the help of a pair of tweezers. Align the small notch on top to the outside of the board.

3. Solder on pin of the optocoupler. Note the device sinks down to the board when the tin gets fluid.

4. Make sure that all pins are still properly aligned on the pads. Correct if necessary!

5. Solder the remaining pins.

6. Repeat for the second optocoupler. Orientation of the notch is the same, towards the outside of the board.

![LN2Block build solder optocouplers](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/LN2Block_Build_03.jpg)

### Solder the diodes

1. Solder one diode 1N4148 top left. Black ring towards the inside of the board.

2. Solder two diodes ZF 4,7 top center. Black ring to the left.

3. Solder two diode 1N5819 top right. Grey ring to the left.

4. Cut the wires.

![LN2Block build solder diodes](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/LN2Block_Build_04.jpg)

### Solder the resistors

Solder the resistors to the marked positions. Orientation does not count. Bend the wires of the resistors directly at the package, otherwise they will not fit in the holes.

![LN2Block build solder resistors](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/LN2Block_Build_05.jpg)

### Solder the capacitors

1. Solder the ceramic capacitors (5x 100nF, 1x 1nF, 1x 47pF). Orientation does not count.

2. Cut the wires afterwards.

![LN2Block build solder ceramic capacitors](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/LN2Block_Build_06.jpg)

### Solder the transistor and the voltage regulator

1. Next, solder the transistor BC337, top center. To do so, bent the middle pin forward and then, one millimeter away down again so that the three pins form a triangle. 

2. Insert the transistor into the board (flat side to the left) and solder it.

3. Repeat for the voltage regulator LM2936Z-5.0, top right. Bend the pins as described above, insert it into the board (flat side left) and solder.

4. Cut the wires.

![LN2Block build solder transistor](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/LN2Block_Build_07.jpg)

### Solder the LEDs

The LEDs have to be oriented correctly. The two pins have different length. The longer pin is "+", the shorter pin is "-". On the board, the "+" pins are marked.

1. Insert a red LED at the position marked "key". The long pin is aligned towards the bottom. First solder one pin and make sure that the LED is oriented straight. If necessary, heated up the solder point and move the diode to the correct position with one finger while still heating the solder point. If the position is correct, remove the solder iron and the release the finger. Solder the second pin.

2. Solder a blue, yellow, red and green LED (from left to right) at the bottom. The long pin has to be oriented towards the outside of the board. Solder only on the of each LED and correct the orientation as described above, if necessary. If everything is fine, solder the seconds pins and cut the wires afterwards.

![LN2Block build solder LEDs](https://raw.githubusercontent.com/nh-finescale/ln2block/main/documentation/img/LN2Block_Build_08.jpg)

To be continued...

##  What do the LEDs mean?

| colour| explanation|
|----|----|
|Yellow/Gelb | Programming mode when blinking |
| red/rot | no block connected |
| green/grün | block occupied |
| blue/blau | LN2Block on|FF)
