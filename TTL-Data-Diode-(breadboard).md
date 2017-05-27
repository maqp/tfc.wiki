The hardware data diode is a device that physically blocks covert return channels in compromised firmware of serial interfaces. This document is based on [USB-TTL-USB Data Diode (version 16.10.a) by pseudonym Sancho_P](https://imgur.com/a/5Cv19), and material is used under GNU FDL v1.3.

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

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/0.jpg)

As optocoupler is an integrated circuit the internal functionality of which is hard to audit, to avoid [interdiction by nation states](http://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/), users should avoid buying components online.

## The Circuit

The circuit diagram for single direction data diode is as follows 

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/8_dd.png)

## Building

Start by cutting the pin connector strip into three pieces with five contact points each.
You can use optocouplers and breadboard to support the USB-TTL adapter when soldering.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/1.jpg)

Solder pin connector strip to TTL adapter. Also solder the voltage selector to 5V setting. Be careful not to bridge the 3.3V side with center (pointed in red).

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/2.jpg)

---

Start assembly of the data diode by placing the optocouplers on the bread board as depicted. Notice the orientation marks of optocouplers (highlighted in blue) point to opposite directions.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/3.jpg)

Ensure the width of capacitor leads is four pins.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/4.jpg)

Connect the capacitors and wires to breadboard as follows.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/5.jpg)

Connect the USB-to-TTL adapters to breadboard. The blue dots in image above represent the holes the adapter leads are connected to.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/6.jpg)

Connect the data diode to TxM, RxM and NH.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/9.jpg)
