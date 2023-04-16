The hardware data diode is a device that allows transfer of data from one computer to another, while physically blocking transfer of data to the opposite direction. The data diode blocks all covert return channels of the link in question, even in the case where the serial interfaces (and their connected pins) are compromised, and re-programmed to send and receive data in the opposite direction.

The design of the data diode and this document are based on [USB-TTL-USB Data Diode (version 16.10.a) by pseudonym Sancho_P](https://imgur.com/a/5Cv19). The design is modified and used under [GNU FDL v1.3](https://www.gnu.org/licenses/fdl-1.3.html).


## Required parts

| PCS | Item                                                                                                                              |
|-----|-----------------------------------------------------------------------------------------------------------------------------------|
| 1   | Breadboard                                                                                                                        |
| 3   | 5x1 male header (2.54mm)                                                                                                          |
| 2   | [HCPL-7723 optocoupler](https://eu.mouser.com/ProductDetail/Broadcom-Avago/HCPL-7723-000E?qs=s%252BgfxR24RQ7gIQcj6Xe%2F1Q==)      |
| 4   | 0.01-0.1μF capacitor                                                                                                              |
| 9   | [male-to-male jump wiring](https://www.amazon.de/YXPCARS-Drahtbr%C3%BCcken-Steckbr%C3%BCcken-Steckbrett-Raspberry/dp/B08GS81WYG/) |
| 3   | [TTL-232R-5V USB-to-TTL adapter](https://www.mouser.se/ProductDetail/FTDI/TTL-234X-5V/?qs=Mv7BduZupUgF3XwP6s6imA%3D%3D)           |
| 3   | USB 2.0 A - Mini-B cable                                                                                                          |
|     | jump wiring                                                                                                                       |

# IMPORTANT: 

As the original TTL-adapter is no longer available, the instructions below are informative only. Please refer to the [schematics](https://www.mouser.se/datasheet/2/163/DS_TTL234X%20SERIES%20RANGE%20OF%20CABLES-1100827.pdf) of the TTL-adapter to see how to connect the male-to-male jump wiring between the data diode and the TTL adapter.

---

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/0.jpg)
[Required parts](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/0.jpg)

As optocoupler is an integrated circuit the internal functionality of which is hard to audit, to avoid [interdiction by nation states](https://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/), the user should avoid buying the component online.


## The circuit diagram

The circuit diagram for the data diode is as follows 

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/1.jpg)
[The circuit diagram](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/1.jpg)


## Building

Start by cutting the male header strip into three pieces with five contact points each. [Solder](https://www.youtube.com/watch?v=AqvHogekDI4) one male header strip to each USB-to-TTL adapter. You can use the optocouplers and breadboard to support the adapter and pins when soldering.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/2.jpg)
[Aligning TTL adapter with pin connector strip](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/2.jpg)

 After soldering the headers, solder the voltage selector of each FT232R to the 5V setting. Pay attention to the picture below to see which sections the solder covers. **Be careful not to bridge the V-shaped gap between the 3.3V source (pointed in red) with the center lead. Doing so will fry at least the TTL adapter once it's powered on.** 
 
![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/3.jpg)
[Pins to solder](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/3.jpg)

---

Start the assembly of the data diode by placing the optocouplers on the breadboard as depicted. Notice the orientation marks of the optocouplers (highlighted with blue circles) point to opposite directions.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/4.jpg)
[Optocoupler orientation](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/4.jpg)

---

Ensure the width of the capacitor leads is four pins. Use needle nose pliers to bend the leads if necessary.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/5.jpg)
[Proper capacitor lead width](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/5.jpg)

---

Connect the capacitors and wires to the breadboard as follows. Measuring and cutting the jump wiring takes a surprising amount of time. Use [this](https://www.youtube.com/watch?v=ver-Av8vr1Q) handy guide if necessary. You can also buy ready-made [kits](https://www.amazon.com/uxcell-Breadboard-Board-Jumper-Cable/dp/B00W8YFSPI/) to save a lot of time.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/6.jpg)
[Component and wiring placement](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/6.jpg)

---

Connect the USB-to-TTL adapters to the breadboard. The rows of blue dots in the previous image represent the holes the adapter leads are connected.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/7.jpg)
[TTL-adapter placement](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/7.jpg)

If you want you can optionally create an [inspectable tamper barrier](https://media.ccc.de/v/36c3-10690-open_source_is_insufficient_to_solve_trust_problems_in_hardware#t=2848) for your data diode at this point.

---

The data diode is now complete. Connect the data diode between Source, Destination, and Networked Computer.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/8.png)
[Hardware layout](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_breadboard/8.png)
