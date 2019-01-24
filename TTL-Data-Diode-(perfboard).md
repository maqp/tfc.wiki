The hardware data diode is a device that physically blocks covert return channels in compromised serial interfaces. The design of the data diode and this document are based on [USB-TTL-USB Data Diode (version 16.10.a) by pseudonym Sancho_P](https://imgur.com/a/5Cv19). The design is modified and used under [GNU FDL v1.3](https://www.gnu.org/licenses/fdl-1.3.html).


## Required parts

| PCS | Item                                          |
|-----|-----------------------------------------------|
| 1   | Socket connector strip with 15 contact points |
| 1   | Pin connector strip with 15 contact points    |
| 3   | USB-to-TTL adapter                            |
| 3   | USB 2.0 A - Mini-B cable                      |
| 2   | HCPL-7723 optocoupler                         |
| 2   | 8 Pin DIP socket                              |
| 4   | 0.01-0.1μF capacitor                          |
| 1   | Perfboard                                     |
|     | jump wiring                                   |

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/0.jpg)
[Required parts](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/0.jpg)

As optocoupler is an integrated circuit the internal functionality of which is hard to audit, to avoid [interdiction by nation states](https://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/), the user should avoid buying the component online.


## The circuit diagram

The circuit diagram for the data diode is as follows 

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/1.jpg)
[The circuit diagram](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/1.jpg)


## Building

Start by cutting the pin connector strip into three pieces with five contact points each. [Solder](https://www.youtube.com/watch?v=AqvHogekDI4) one pin connector strip to each USB-to-TTL adapter. You can use the DIP sockets and the perfboard to support the adapter when soldering. Blu-tack is helpful as a temporary adhesive but becomes slightly difficult to remove if it gets hot during soldering.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/2.jpg)
[Aligning TTL adapter with pin connector strip](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/2.jpg)

 After soldering the pins, solder the voltage selector to the 5V setting. Pay attention to the picture below to see which sections the solder covers. Be careful not to bridge the V-shaped gap between the 3.3V source (pointed in red) with the center lead.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/3.jpg)
[Pins to solder](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/3.jpg)

Ensure the width of the capacitor leads is four pins. Use needle nose pliers to bend the leads if necessary.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/4.jpg)
[Proper capacitor lead width](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/4.jpg)

Start the assembly by placing a jump-wire on the perfboard. Place the DIP sockets as depicted so that the jump wire goes under it. Pay attention to the orientation of the notches in the sockets: The notches should point in opposite directions to act as a guide for optocoupler orientation. Measuring and cutting the jump wiring takes a surprising amount of time. Use [this](https://www.youtube.com/watch?v=ver-Av8vr1Q) handy guide if necessary. You can also buy ready-made [kits](https://www.amazon.com/uxcell-Breadboard-Board-Jumper-Cable/dp/B00W8YFSPI/). 

Solder the jump wire to pin 1 of upper DIP socket and pin 8 of lower DIP socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/5.jpg)
[Assembly step 1](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/5.jpg)

Cut the socket connector strip into three pieces with five contact points each. Solder one of the pieces to the perfboard from the fifth pin that will not be connected to anything else.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/6.jpg)
[Assembly step 2](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/6.jpg)

Solder the two remaining socket connector strips on the opposite side of the perfboard from the pins that will not be connected to anything else.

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

Solder the 5V VCC wire between Networked Computer side socket connector strip and the lead of the nearest capacitor so that current can flow to pin 1 of upper DIP socket (and using the previous jump wire, to pin 8 of lower DIP socket).

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/12.jpg)
[Assembly step 8](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/12.jpg)

Solder the ground wire between the Networked Computer side socket connector strip and the hole between the DIP sockets. The placement makes it easy to bridge pin 4 of upper and pin 5 of lower DIP socket to Networked Computer side ground.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/13.jpg)
[Assembly step 9](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/13.jpg)

Solder the Networked Computer side Tx-wire between Networked Computer side socket connector strip and Pin 2 of upper DIP socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/14.jpg)
[Assembly step 10](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/14.jpg)

Solder the Networked Computer side Rx-wire between Networked Computer side socket connector strip and pin 6 of lower DIP socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/15.jpg)
[Assembly step 11](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/15.jpg)

Solder the Destination Computer side 5V VCC wire between Destination Computer side socket connector strip and the lead of the nearest capacitor so that current can flow to pin 8 of upper DIP socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/16.jpg)
[Assembly step 12](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/16.jpg)

Solder the Destination Computer side ground wire between the Destination Computer side socket connector strip and pin 5 of the upper DIP socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/17.jpg)
[Assembly step 13](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/17.jpg)

Solder the Destination Computer side Rx wire between the Destination Computer side socket connector strip and pin 6 of the upper DIP socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/18.jpg)
[Assembly step 14](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/18.jpg)

Solder the Source Computer side 5V VCC wire between Source Computer side socket connector strip and the lead of the nearest capacitor so that current can flow to pin 1 of lower DIP socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/19.jpg)
[Assembly step 15](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/19.jpg)

Solder the Source Computer side Tx wire between the Source Computer side socket connector strip and pin 2 of the lower DIP socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/20.jpg)
[Assembly step 16](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/20.jpg)

Solder the Source Computer side ground wire between the Source Computer side socket connector strip and pin 4 of the lower DIP socket.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/21.jpg)
[Assembly step 17](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/21.jpg)

Connect the optocouplers to the DIP sockets. Make sure that the orientation marks point to opposite directions (highlighted with blue circles). Connect the USB-to-TTL adapters to the data diode's socket connector strips.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/22.jpg)
[TTL-adapter placement](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/22.jpg)

Connect the data diode between Source, Destination, and Networked Computer.

![](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/23.png)
[Hardware layout](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_perfboard/23.png)
