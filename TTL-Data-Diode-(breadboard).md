The hardware data diode is a device that physically blocks covert return channels in compromised serial interfaces. The design of the data diode and this document are based on [USB-TTL-USB Data Diode (version 16.10.a) by pseudonym Sancho_P](https://imgur.com/a/5Cv19). The design is modified and used under [GNU FDL v1.3](https://www.gnu.org/licenses/fdl-1.3.html).


## Required parts

| PCS | Item                                        |
|-----|---------------------------------------------|
| 1   | Pin connector strip with 15 contact points  |
| 3   | USB-to-TTL adapter                          |
| 3   | USB 2.0 A - Mini-B cable                    |
| 2   | HCPL-7723 optocoupler                       |
| 4   | 0.01-0.1μF capacitor                        |
| 1   | Breadboard                                  |
|     | jump wiring                                 |

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/0.jpg)
[Required parts](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/0.jpg)

As optocoupler is an integrated circuit the internal functionality of which is hard to audit, to avoid [interdiction by nation states](https://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/), the user should avoid buying the component online.


## The circuit diagram

The circuit diagram for the data diode is as follows 

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/1.jpg)
[The circuit diagram](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/1.jpg)


## Building

Start by cutting the pin connector strip into three pieces with five contact points each. [Solder](https://www.youtube.com/watch?v=AqvHogekDI4) one pin connector strip to each USB-to-TTL adapter. You can use the optocouplers and breadboard to support the adapter and pins when soldering.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/2.jpg)
[Aligning TTL adapter with pin connector strip](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/2.jpg)

 After soldering the pins, solder the voltage selector to the 5V setting. Pay attention to the picture below to see which sections the solder covers. Be careful not to bridge the V-shaped gap between the 3.3V source (pointed in red) with the center lead.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/3.jpg)
[Pins to solder](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/3.jpg)

---

Start the assembly of the data diode by placing the optocouplers on the breadboard as depicted. Notice the orientation marks of the optocouplers (highlighted in blue) point to opposite directions.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/4.jpg)
[Optocoupler orientation](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/4.jpg)

Ensure the width of the capacitor leads is four pins. Use needle nose pliers to bend the leads if necessary.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/5.jpg)
[Proper capacitor lead width](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/5.jpg)

Connect the capacitors and wires to the breadboard as follows. Measuring and cutting the jump wiring takes a surprising amount of time. Use [this](https://www.youtube.com/watch?v=ver-Av8vr1Q) handy guide if necessary. You can also buy ready-made [kits](https://www.amazon.com/uxcell-Breadboard-Board-Jumper-Cable/dp/B00W8YFSPI/).

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/6.jpg)
[Component and wiring placement](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/6.jpg)

Connect the USB-to-TTL adapters to the breadboard. The blue dots of the previous image represent the holes the adapter leads are connected.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/7.jpg)
[TTL-adapter placement](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/7.jpg)

Connect the data diode between Source, Destination, and Networked Computer.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/8.png)
[Hardware layout](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/8.png)
