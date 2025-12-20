# The interface type chooser dialog

![Interface Types](Images/Interface_Type_Dialog.png)

When you click "Add" in the [[Interface Control Dialog|Interface-Control]],
you will have to choose what sort of interface you're adding.

** Each of these needs its own setup documentation page, linked to
from here! **

* [[Serial TNC|Serial-TNC]]: a standard Terminal Node Controller in normal converse
  mode attached via a serial port. (Do not use this if your TNC is a
  KISS-mode TNC, we have a different interface type for those!)
* [[Serial TNC w/GPS on an HSP cable|Serial-TNC-HSP]]: Old TNC units had no connector for
  a serial GPS unit.  A simple two-transistor duplexor circuit (a
  [[Hardware Serial Port|HSP]] or HSP) could be built
  that allowed a single serial port on the Xastir computer to control
  both a serial TNC and a serial GPS.  If you have one of these
  set-ups then choose this option.  Xastir will toggle a pin on the
  serial port to multiplex the signals.
* [[Serial GPS|Serial-GPS]]:  A GPS unit with a basic serial port, connected all by
  itself to a PC serial port.
* [[Serial WX|Serial-WX]]:  A weather station connected to a serial port
* [[Internet Server|Internet-Server]]:  An APRS-IS server interface (like we set up in the
  [[Operating Quickstart|Operating-Quickstart]])
* [[AX25 TNC|AX25-Interface]]:  Applicable only to Linux systems, an AX.25 kernel
  networking interface set up for APRS.
* [[Networked GPS (via gpsd)|Networked-GPS]]:  You can connect a GPS to your system and
  have gpsd control it.  gpsd can then share this information with
  other programs, either on the same computer or over a local network.
  Xastir can connect to gpsd with this interface type.
* [[Networked WX|Networked-WX]]: You can set up a daemon to collect and distribute
  weather data over the network.  Xastir can collect that information
  and use it to populate its weather database for your station with
  this interface type.
* [[Serial TNC w/GPS on AUX port|Serial-TNC-Aux]]:  Some TNCs (such as the Kantronics
  KPC3+, or the Kenwood APRS-enabled radios like the D700 and D710)
  have two serial ports, one for connecting to a PC and another
  for connecting to a GPS.  This interface type is for those sorts of
  TNCs.
* **Serial KISS TNC**:  A serial TNC that has been set to (or only has)
  KISS mode ("Keep It Simple Stupid").
* **Networked Database (Not Implemented Yet)** but for some reason still
  available for selection.  Don't.
* **Networked AGWPE**:  For connecting to daemons that implement the AGW
  Packet Engine protocol.  This is a way of sharing TNCs across a
  network.
* **Serial Multi-Port KISS TNC**: These are TNCs with more than one radio
  output port.

