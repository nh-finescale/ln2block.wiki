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

Some names of messages refer to German type of signalling, for an explanation see the links section

|  LNCV  |  Name of LNCV  |  Information, meaning when active  |  default  |
|  -----  |  -----  |  -----  |  -----  |
|  0  |  LNCV_ADR_MODULE_ADRESS  |  address of this board, used for programming  |  0  |
|  1  |  LNCV_ADR_ARTIKEL_NUMMER  |  type of article to use in LNCV programming  |  1510  |
|  2  |  LNCV_ADR_VERSION_NUMBER  |  Version of the software  |    |
|  3  |  LNCV_ADR_CONFIGURATION  |  see below  |  8  |
|  4  |  LNCV_ADR_SEND_STATE_OF_DEVICES	| send state at power on |  0  |
|  5  |  LNCV_ADR_RESET	 | tbd |  0  |
|  6  | LNCV_ADR_BLOCK_ON_OFF	 | tbd |  0  |
|  7  | LNCV_ADR_SHOW_ZN_ON_DISPLAY	 | tbd |  0  |
|  8  | LNCV_ADR_FREE_1	 | unused lncv |  0  |
|  9  | LNCV_ADR_SEND_DELAY	 | tbd |  0  |
|  10  | LNCV_ADR_TIMER_ENTRY_TIME	 | tbd |  0  |
|  11 | LNCV_ADR_TIMER_EXIT_TIME	 | tbd |  0  |
|  12 | LNCV_ADR_TIMER_CONTACT_TIME	 | tbd |  0  |
|  13 | LNCV_FREE_2  | unused lncv |  0  |
|  14 | LNCV_FREE_3  | unused lncv |  0  |
|  15  |  LNCV_ADR_TRAIN_NO_ENABLE |  address of train number display with type TRACK (occupied with this number) |  0  |
|  16  |  LNCV_ADR_TRAIN_NO_TRACK |  address of the train number display which shows the train actual on the track between two stations |  0  |  17  |  LNCV_ADR_TRAIN_NO_OFFER |  address of train number display with type OFFER (a train to be offered) |  0  |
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
|  45  |  LNCV_ADR_MELDER_ERLAUBNIS_ERHALTEN  |  Lamp ERLAUBNIS_ERHALTEN blinking  |  0  |
|  46  |  LNCV_ADR_MELDER_ERLAUBNIS_ABGEGEBEN  |  Lamp ERLAUBNIS_ABGEGEBEN blinking  |  0  |
|  47  |  LNCV_ADR_HUPE  |  Trigger to ring a (Block) sound to alert  |  0  |
|  48  |  free  |   |  0  |
|  40  |  free  |   |  0  |
|  50  |  block OFF  |  Internal storage to memorize if block is on or off  |  0  |

### LNCV #3 settings (due to change)

|  Bit  |   name              |explanation       |    default   |
|-------|---------------------|------------------|--------------|
|   0   | KEY_INTERFACE       | DIN plug activated for key | 0 = off |
|   1   | KEY_BOX_DIREKT     | Key is controlled by LN2Block self instead of station | 0 = off |
|   2   | RICHTUNGSBLOCK      | Directional block setting (only for inbound side) | 0 = off |
|   3   | FREE | free config bit | 0 |
|   4   | FELDERBLOCK | Blocktype = Felderblock | 0 = off |
|   5   | PRUEFSCHLEIFE OK    | do not check station state at boot | 0 = off|
|   6   | ANRUECKMELDER_FROM_LN2BLOCK| The board controls the sound for BLOCK. If set, 3 messages on LNCV 47 will be sent. If not set, only 1 message will be sent| 1 = on|
|   7   | CONTACT_INTERN      | LN2Block internal pins "contact" are used for track detection | 0 = off|
|   8   | DISPLAY_FLIP     | flips OLED display 180 degrees if needed | 0 = off|
|   9   | TIMER_ENTRY_RETRIGGER | Entry detection circuit retriggers clearing delay | 0 = off |
|   10  | TIMER_EXIT_ACTIVE	| Set timer to clear exit track | 0 = off |
|   11   | TIMER_EXIT_RETRIGGER	| Exit detection circuit retriggers clearing delay | 0 = off |
|   12   | SPLIT_PERMIT_INDICATOR_MSG | split Erlaubnis abgegeben and Erlaubnis erhalten messages | 0 = off|
|   13   | TRAIN_NUMBERS | enable train numbering over block | 0 = off |
|  14-15   | FREE     | as yet unused | 0 = off|

