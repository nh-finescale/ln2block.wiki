The LN2Block board is configured through LNCV protocol supported by Uhlenbrock and JMRI software.

The values in scope are described at [fremo-block](http://fremo-block.sourceforge.net/Loconet2Block/config.html).
A spreadsheet to calculate the appropriate values for each LNCV is found at https://github.com/nh-finescale/ln2block/tree/main/documentation

This sheet also contains a HEX explanation to translate HEX values shown on the OLED display back into which LNCV are on and off.

## LNCV configuration values

### LNCV2 settings

|  Bit  |   name              |explanation       |    default   |
|-------|---------------------|------------------|--------------|
|   0   | Key Interface       | DIN plug activated for key | 0 = off |
|   1   | Key box direct      |Key is controlled by LN2Block self instead of station| 0 = off|
|   2   | CONTACT_INTERN      | LN2Block internal pins "contact" are used for track detection | 0 = off|
|   3   | ANRUECKMELDER_FROM_LN2BLOCK| The board controls the sound for BLOCK| 1 = on|
|   4   | PRUEFSCHLEIFE OK    | do not check signal state at boot | 0 = off|
|   5   | GARAEMUT_NACH_5_SEC  | delay before track detection is returend to free | 0 = 10 sec|
|   6   | DISPLAY_FLIP     | flips OLED display 180 degrees if needed | 0 = off|
|   7   | FELDERBLOCK      | disables automatic VORBLOCK | 0 = off|
|   8   | RICHTUNGSBETRIEB      | Track is only used in 1 direction| 0 = off|
|  9-15   | FREE     | as yet unused | 0 = off|

