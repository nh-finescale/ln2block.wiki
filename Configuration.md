## Hardware configuration

The board has a number of pins that can be set bij bridging the two pins. Those are:
* VIN_RS: Board is powered by Railsync on Loconet. Default configuration = ON
* 5V_SMF: If the board is internal to a SMF switchboard, it can take its power from the 5V line on the 6pin block next to the loconet connectors. Default = OFF, only for special cases
* Contact_EXT: hardware contact for a track detection, controlled by LNCV 3, bit 7
* OFF (J4): disables the Key Contact 

In V6 boards there are 3 contacts that could be accessed from the outside when the board is mounted in a Strapubox 2000. As of now the software recognizes:
* Pin 1. KEY Interface enabled. Externally available alternative to the J4
* Pin 2. KEY interface controlled buh board, not Loconet messages (see LNCV 3 bit 1 (this overrides the LNCV setting))
* Pin 3. Richtungsbetrieb. If set, directionall traffic is set (ONLY for incoming box)




## Software configuration
The LN2Block board is configured through LNCV protocol supported by Uhlenbrock and JMRI software.

The values in scope are described at [fremo-block](http://fremo-block.sourceforge.net/Loconet2Block/config.html) as SV messages, not LNCV. For practical purposes this is implemented as LNCV as programming a SMF switch board also requires LNCV programming.

A spreadsheet to calculate the appropriate values for each LNCV is found at https://github.com/nh-finescale/ln2block/tree/main/documentation

This sheet also contains a HEX explanation to translate HEX values shown on the OLED display back into which LNCV are on and off.

## LNCV configuration values

The LNCV consist of three groups:
* 0 to 19: configuration
* 20 - 29: addresses of messages sent **to** ln2block
* 30 - 47: addresses of messages sent **from** ln2block

A value of 0 for a LNCV means this message is not used and not sent onto Loconet

### General LNCV value interpretation 
Every LNCV that can contain a DCC decoder address (#20-#47) is composed the "Erbert" way:
The address is positioned (in decimal) x 10. The first decimal place is to signal what type of decoder message is used to trigger the LNCV.  
* 0 = Switch RED
* 1 = Switch GREEN
* 2 = Sensor LOW
* 3 = Sensor HIGH 

Some names of messages refer to German type of signalling, for an explanation see the links section

|  LNCV  |  Name of LNCV  |  Information, meaning when active  |  default  |
|  :-----:  |  -----  |  -----  |  :-----: |
|  0  |  LNCV_ADR_MODULE_ADRESS  |  address of this board, used for programming  |  0  |
|  1  |  LNCV_ADR_ARTIKEL_NUMMER  |  type of article to use in LNCV programming (read only)  |  1510  |
|  2  |  LNCV_ADR_VERSION_NUMBER  |  Version of the software (read only) |    |
|  3  |  LNCV_ADR_CONFIGURATION  |  see below  |  8  |
|  4  |  LNCV_ADR_SEND_STATE_OF_DEVICES	| send state at power on to all OUT (#30-#47) devices (switch msg LOW or HIGH |  0  |
|  5  |  LNCV_ADR_RESET	 | Address for reset of the board over LN (switch msg LOW or HIGH)|  0  |
|  6  | LNCV_ADR_BLOCK_ON_OFF	 | Address to set board operation of Block on/off (switch msg)|  0 (off) |
|  7  | LNCV_ADR_SHOW_ZN_ON_DISPLAY	 | Address to set ZN display info on/off (switch msg)|  0 (off) |
|  8  | free	 |   |  0  |
|  9  | LNCV_ADR_SEND_DELAY	 | Send delay timer |  0  |
|  10  | LNCV_ADR_TIMER_ENTRY_TIME	 |  Entry timer |  0  |
|  11 | LNCV_ADR_TIMER_EXIT_TIME	 |  Exit timer |  0  |
|  12 | LNCV_ADR_TIMER_CONTACT_TIME	 | Contact timer |  0  |
|  13 | free  |  |  0  |
|  14 | free  |  |  0  |
|  15  |  LNCV_ADR_TRAIN_NO_ENABLE |  enable train number operation with block (switch msg) |  0 (off) |
|  16  |  LNCV_ADR_TRAIN_NO_TRACK |  address of the train number display which shows the train actual on the track between two stations |  0  |
|  17  |  LNCV_ADR_TRAIN_NO_OFFER |  address of train number display with type OFFER (a train to be offered) |  0  |
|  18  |  LNCV_ADR_TRAIN_NO_ANNUNCIATOR_LOCAL |  address of train number display with type (a train to be announced) |  0  |
|  19  |  LNCV_ADR_TRAIN_NO_ANNUNCIATOR_REMOTE |  address of train number display with type (a train to be announced) |  0  |
|  20  |  LNCV_ADR_EINFAHR_SIGNAL  |  entry signal LN address  |  0  |
|  21  |  LNCV_ADR_AUSFAHR_SIGNAL  |  exit signal LN address  |  0  |
|  22  |  LNCV_ADR_EINFAHR_KONTAKT  |  detection on entry (and on exit if single track)  |  0  |
|  23  |  LNCV_ADR_AUSFAHR_KONTAKT  |  detection on exit  |  0  |
|  24  |  LNCV_ADR_BEDIENUNG_RUECKBLOCK  |  key RUECKBLOCK pressed  |  0  |
|  25  |  LNCV_ADR_BEDIENUNG_HILFSVORBLOCK  |  key (HILFS)VORBLOCK pressed  |  0  |
|  26  |  LNCV_ADR_BEDIENUNG_ERLAUBNISABGABE  |  key ERLAUBNISABGABE pressed  |  0  |
|  27  |  LNCV_ADR_BEDIENUNG_ANSCHALTER_EIN  |  enable detection when signal is defective  |  0  |
|  28  |  LNCV_ADR_BEDIENUNG_ANSCHALTER_AUS  |  disable detection when signal is defective  |  0  |
|  29  |  LNCV_ADR_KEY_RELEASED  |  key interface (ln2block v4 and up) message from switch board  |  0  |
|  30  |  LNCV_ADR_FAHRT_MOEGLICH  |  unlock for signals  |  0  |
|  31  |  LNCV_ADR_NICHT_ZWANGSHALT  |  no mandatory stop for signals   |  0  |
|  32  |  LNCV_ADR_ERLAUBNISWECHSELSPERRE  |  lock to prevent ERLAUBNISABGABE to be pressed  |  0  |
|  33  |  LNCV_ADR_PRUEFSCHLEIFE  |  connection with the ln2block is present  |  0  |
|  34  |  LNCV_ADR_SCHLUESSELENTNAHME_MOEGLICH  |  key released  |  0  |
|  35  |  LNCV_ADR_AUSFAHRSPERRMELDER_TF71  |  Lamp AUSFAHRSPERRMELDER on  |  0  |
|  36  |  LNCV_ADR_BLOCKMELDER_TF71  |  Lamp BLOCKMELDER on  |  0  |
|  37  |  LNCV_ADR_WIEDERHOLSPERRMELDER_RELAISBLOCK  |  Lamp WIEDERHOLSPERRMELDER on  |  0  |
|  38  |  LNCV_ADR_VORBLOCKMELDER_RELAISBLOCK  |  Lamp VORBLOCKMELDER on  |  0  |
|  39  |  LNCV_ADR_RUECKBLOCKMELDER_RELAISBLOCK  |  Lamp RUECKBLOCKMELDER on  |  0  |
|  40  |  LNCV_ADR_MELDER_ANSCHALTER  |  Lamp ANSCHALTER on  |  0  |
|  41  |  LNCV_ADR_MELDER_ERSTE_ACHSE  |  Lamp ERSTE_ACHSE on  |  0  |
|  42  |  LNCV_ADR_MELDER_GERAEUMT  |  Lamp GERAEUMT on  |  0  |
|  43  |  LNCV_ADR_MELDER_GERAEUMT_BLINKEN  |  Lamp GERAEUMT blinking  |  0  |
|  44  |  LNCV_ADR_UEBERTRAGUNGSSTOERUNG  |  No connection with other side of block |  0  |
|  45  |  LNCV_ADR_MELDER_ERLAUBNIS_ERHALTEN  |  Lamp ERLAUBNIS_ERHALTEN  |  0  |
|  46  |  LNCV_ADR_MELDER_ERLAUBNIS_ABGEGEBEN  |  Lamp ERLAUBNIS_ABGEGEBEN  |  0  |
|  47  |  LNCV_ADR_HUPE  |  Trigger to ring a (Block) sound to alert  |  0  |
|  48  |  free  |   |  0  |
|  49  |  free  |   |  0  |
|  50  |  block OFF  |  Internal storage to memorize if block is on or off, sending train numbers is on or off and display train numbers is on or off  |  0  |

### LNCV #3 settings (subject to change)

|  Bit  |   name              |explanation       |    default   |
|:-------:|---------------------|------------------|:-------:|
|   0   | KEY_INTERFACE       | DIN plug activated for key | 0 = off |
|   1   | KEY_BOX_DIREKT     | Key is controlled by LN2Block self instead of station | 0 = off |
|   2   | RICHTUNGSBETRIEB      | Directional block setting (only for inbound side) | 0 = off |
|   3   | CONTACT REMAINS ACTIVE | (see explanation below) | 0 |
|   4   | FELDERBLOCK | 1 = Blocktype = Felderblock | 0 = off |
|   5   | PRUEFSCHLEIFE OK | do not check station state at boot. Set this if your station logic does not respond to signal state requests | 0 = check|
|   6   | ANRUECKMELDER_FROM_LN2BLOCK| The board controls the sound for BLOCK. If set, 3 messages on LNCV 47 will be sent. If not set, only 1 message will be sent| 1 = on|
|   7   | CONTACT_INTERN      | LN2Block internal pins "contact" are used for track detection | 0 = off|
|   8   | DISPLAY_FLIP     | flips OLED display 180 degrees if needed | 0 = off|
|   9   | TIMER_ENTRY_RETRIGGER | Entry detection circuit retriggers clearing delay | 0 = off |
|   10  | TIMER_EXIT_ACTIVE	| Set timer to clear exit track | 0 = off |
|   11   | TIMER_EXIT_RETRIGGER	| Exit detection circuit retriggers clearing delay | 0 = off |
|   12   | SPLIT_PERMIT_INDICATOR_MSG | split Erlaubnis abgegeben and Erlaubnis erhalten messages | 0 = off|
|   13   | TRAIN_NUMBERS | enable train numbering over block | 0 = off |
|  14  |  ESTWGJ mode  |  Act as a block interface for ESTWGJ | 0 = off |
|  15   | FREE     | as yet unused | 0 = off|

### Contact Remains Active

The normal procedure when a train reaches a station is:
* Entry signal is GREEN
* The train triggers the entry detection
* Entry signal is switched to RED
* Station manager send "Rückblock" message

In the case that the entry detection is far behind the entry signal it is possible that the station manager switches the entry signal to RED before the train triggers the entry detection. But by switching the entry signal back to RED before the train tirggers the entry detection the entry detection is deactivated in the block logic. So you get a hang up of the block logic. To prevent this deactivating of the entry detection you can set the bit "Contact Remains Active" in the configuration.<br>
I hope this explanation is understandable.


### Pruefschleife OK
The ln2block starts to communicate after receiving an answer from E-Sig and A-Sig.
You can avoid this asking by setting the config bit. Then the box always assumes that it is connected to a Stellpult
and directly starts to communicate. In this case the box will not wait for a message from E-Sig and A-Sig.