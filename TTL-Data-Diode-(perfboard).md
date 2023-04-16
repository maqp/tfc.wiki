The hardware data diode is a device that allows transfer of data from one computer to another, while physically blocking transfer of data to the opposite direction. The data diode blocks all covert return channels of the link in question, even in the case where the serial interfaces (and their connected pins) are compromised, and re-programmed to send and receive data in the opposite direction.

The design of the data diode and this document are based on [USB-TTL-USB Data Diode (version 16.10.a) by pseudonym Sancho_P](https://imgur.com/a/5Cv19). The design is modified and used under [GNU FDL v1.3](https://www.gnu.org/licenses/fdl-1.3.html).


## Required parts

| PCS | Item                                                                                                                              |
|-----|-----------------------------------------------------------------------------------------------------------------------------------|
| 1   | Perfboard                                                                                                                         |
| 3   | 5x1 male header (2.54mm)                                                                                                          |
| 3   | 5x1 female header (2.54mm)                                                                                                        |
| 2   | DIP8 socket                                                                                                                       |
| 2   | [HCPL-7723 optocoupler](https://eu.mouser.com/ProductDetail/Broadcom-Avago/HCPL-7723-000E?qs=s%252BgfxR24RQ7gIQcj6Xe%2F1Q==)      |
| 4   | 0.01-0.1μF capacitor                                                                                                              |
| 9   | [male-to-male jump wiring](https://www.amazon.de/YXPCARS-Drahtbr%C3%BCcken-Steckbr%C3%BCcken-Steckbrett-Raspberry/dp/B08GS81WYG/) |
| 3   | [TTL-232R-5V USB-to-TTL adapter](https://www.mouser.se/ProductDetail/FTDI/TTL-234X-5V/?qs=Mv7BduZupUgF3XwP6s6imA%3D%3D)           |
| 3   | USB 2.0 A - Mini-B cable                                                                                                          |
|     | jump wiring                                                                                                                       |

# IMPORTANT: 

As the original TTL-adapter is no longer available, the instructions below are informative only. Please refer to the [schematics](https://www.mouser.se/datasheet/2/163/DS_TTL234X%20SERIES%20RANGE%20OF%20CABLES-1100827.pdf) of the TTL-adapter to see how to connect the male-to-male jump wiring between the data diode and the TTL adapter.

---

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/0.jpg)
[Required parts](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/0.jpg)

As optocoupler is an integrated circuit the internal functionality of which is hard to audit, to avoid [interdiction by nation states](https://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/), the user should avoid buying the component online.


## The circuit diagram

The circuit diagram for the data diode is as follows 

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/1.jpg)
[The circuit diagram](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/1.jpg)


## Building

Start by cutting the male header strip into three pieces with five contact points each. [Solder](https://www.youtube.com/watch?v=AqvHogekDI4) one male header strip to each USB-to-TTL adapter. You can use the DIP8 sockets and the perfboard to support the adapter when soldering. Blu-tack is helpful as a temporary adhesive but becomes slightly difficult to remove if it gets hot during soldering.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/2.jpg)
[Aligning TTL adapter with pin connector strip](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/2.jpg)

 After soldering the headers, solder the voltage selector of each FT232R to the 5V setting. Pay attention to the picture below to see which sections the solder covers. **Be careful not to bridge the V-shaped gap between the 3.3V source (pointed in red) with the center lead. Doing so will fry at least the TTL adapter once it's powered on.** 

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/3.jpg)
[Pins to solder](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/3.jpg)

Ensure the width of the capacitor leads is four pins. Use needle nose pliers to bend the leads if necessary.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/4.jpg)
[Proper capacitor lead width](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/4.jpg)

Start the assembly by placing a jump-wire on the perfboard. Place the DIP8 sockets as depicted so that the jump wire goes under it. Pay attention to the orientation of the notches in the sockets: The notches should point in opposite directions to act as a guide for optocoupler orientation later. Measuring and cutting the jump wiring takes a surprising amount of time. Use [this](https://www.youtube.com/watch?v=ver-Av8vr1Q) handy guide if necessary. You can also buy ready-made [kits](https://www.amazon.com/uxcell-Breadboard-Board-Jumper-Cable/dp/B00W8YFSPI/). Note that the jump wire insulation might not be heat resistant.

Solder the jump wire to pin 1 of upper DIP8 socket and pin 8 of lower DIP8 socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/5.jpg)
[Assembly step 1](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/5.jpg)

Cut the female header strip into three pieces with five contact points each. Solder one of the pieces to the perfboard from the fifth pin that will not be soldered to anything else.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/6.jpg)
[Assembly step 2](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/6.jpg)

Solder the two remaining female header strips on the opposite side of the perfboard from the pins that will not be soldered to anything else.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/7.jpg)
[Assembly step 3](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/7.jpg)

Solder the capacitors one by one to the perfboard:

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/8.jpg)
[Assembly step 4](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/8.jpg)

---

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/9.jpg)
[Assembly step 5](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/9.jpg)

---

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/10.jpg)
[Assembly step 6](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/10.jpg)

---

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/11.jpg)
[Assembly step 7](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/11.jpg)

Solder the 5V VCC wire between the Networked Computer side female header strip and the lead of the nearest capacitor so that current can flow to pin 1 of the upper DIP8 socket (and using the previous jump wire, to pin 8 of th elower DIP8 socket).

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/12.jpg)
[Assembly step 8](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/12.jpg)

Solder the ground wire between the Networked Computer side female header strip and the hole between the DIP8 sockets. The placement makes it easy to bridge pin 4 of the upper DIP8 socket and pin 5 of the lower DIP8 socket to the Networked Computer side ground.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/13.jpg)
[Assembly step 9](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/13.jpg)

Solder the Networked Computer side Tx-wire between the Networked Computer side female header strip and Pin 2 of the upper DIP8 socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/14.jpg)
[Assembly step 10](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/14.jpg)

Solder the Networked Computer side Rx-wire between the Networked Computer side female header strip and pin 6 of the lower DIP8 socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/15.jpg)
[Assembly step 11](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/15.jpg)

Solder the Destination Computer side 5V VCC wire between the Destination Computer side female header strip and the lead of the nearest capacitor so that current can flow to pin 8 of the upper DIP8 socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/16.jpg)
[Assembly step 12](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/16.jpg)

Solder the Destination Computer side ground wire between the Destination Computer side female header strip and pin 5 of the upper DIP8 socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/17.jpg)
[Assembly step 13](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/17.jpg)

Solder the Destination Computer side Rx wire between the Destination Computer side female header strip and pin 6 of the upper DIP8 socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/18.jpg)
[Assembly step 14](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/18.jpg)

Solder the Source Computer side 5V VCC wire between the Source Computer side female header strip and the lead of the nearest capacitor so that current can flow to pin 1 of the lower DIP8 socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/19.jpg)
[Assembly step 15](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/19.jpg)

Solder the Source Computer side Tx wire between the the Source Computer side female header strip and pin 2 of the lower DIP8 socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/20.jpg)
[Assembly step 16](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/20.jpg)

Solder the Source Computer side ground wire between the Source Computer side female header strip and pin 4 of the lower DIP8 socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/21.jpg)
[Assembly step 17](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/21.jpg)

Connect the optocouplers to the DIP8 sockets. Make sure that the orientation marks (highlighted with blue circles) point to opposite directions. Connect the USB-to-TTL adapters to the data diode's female header strips.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/22.jpg)
[TTL-adapter placement](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/22.jpg)

If you want you can optionally create an [inspectable tamper barrier](https://media.ccc.de/v/36c3-10690-open_source_is_insufficient_to_solve_trust_problems_in_hardware#t=2848) for your data diode at this point.

The data diode is now complete. Connect the data diode between Source, Destination, and Networked Computer.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/23.png)
[Hardware layout](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/23.png)
