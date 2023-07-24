A Loconet2Block decoder uses the Uhlenbrock LNCV programming method to configure its settings.

There are a number of tools that can read/Write LNCV
- [The Intellibox (1/2/Neo)](https://uhlenbrock.de/de_DE/service/download/handbook/en/INDEX.HTM) itself and its derivatives
- [Uhlenbrock Loconet-Tool](https://uhlenbrock.de/de_DE/service/download/software/I1F3665D-001.htm!ArcEntryInfo=0004.22.I1F3665D), works in conjunction with an Intellibox 
- [JMRI](https://www.jmri.org/help/en/package/jmri/jmrix/loconet/swing/lncvprog/LncvProgPane.shtml)
- [Rocrail](https://wiki.rocrail.net/doku.php?id=lncv-en)

To access a module you need the address (default 1) and the article number which is 15100 for the LN2Block. If the board does not respond you can search for the board by entering 65535 as the broadcast address.
Other remarks:
* press 'Detect' in Rocrail to search
* leave the last 0 off the aricle number in JMRI

Found the board? All set for the next step of programming the board