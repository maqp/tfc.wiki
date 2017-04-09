The hardware data diode is a device that physically blocks covert return channels in compromised firmware of serial interfaces. This document is based on [USB-TTL-USB Data Diode (version 16.10.a) by pseudonym Sancho_P](https://imgur.com/a/5Cv19), and material is used under GNU FDL v1.3.

## Required parts (for two units)

| PCS | Item                                        |
|-----|---------------------------------------------|
| 3   | USB-to-TTL adapter                          |
| 2   | HCPL-7723 optocoupler                       |
| 4   | 0.01-0.1μF capacitor                        |
| 1   | Perfboard                                   |
|     | jump wiring                                 |

As optocoupler is an integrated circuit the internal functionality of which is hard to audit, to avoid [interdiction by nation states](http://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/), users should avoid buying components online.

## Building

The circuit diagram for single direction data diode is as follows 

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/8_dd.png)


Start by pressing the TTL board against bread board with pins and solder then to board.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/1_dd.JPG)

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/2_dd.JPG)

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/3_dd.JPG)

Solder the switch to 5V setting. Be careful not to bridge the 3.3V side with center

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/4_dd.JPG)

---

Assemble the components on data diode as follows. Note that the optocouplers' orientation marks point to opposite directions.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/5_dd.JPG)

Ensure that the capacitors only touch the pins 1 and 4 or 5 and 8 of the optocoupler.
![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/6_dd.JPG)

Connect the lower right TTL-adapter to TxM, upper right to RxM and the one on the left to NH.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/10_dd.png)