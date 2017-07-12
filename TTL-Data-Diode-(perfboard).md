The hardware data diode is a device that physically blocks covert return channels in compromised firmware of serial interfaces. The design of the data diode and this document are based on [USB-TTL-USB Data Diode (version 16.10.a) by pseudonym Sancho_P](https://imgur.com/a/5Cv19). The design is modified and used under [GNU FDL v1.3](https://www.gnu.org/licenses/fdl-1.3.html).

## Required parts

| PCS | Item                                          |
|-----|-----------------------------------------------|
| 1   | Socket connector strip with 15 contact points |
| 1   | Pin connector strip with 15 contact points    |
| 3   | USB-to-TTL adapter                            |
| 3   | USB 2.0 A - Mini-B cable                      |
| 2   | HCPL-7723 optocoupler                         |
| 2   | 8 Pin IC socket                               |
| 4   | 0.01-0.1μF capacitor                          |
| 1   | Perfboard                                     |
|     | jump wiring                                   |

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/0.jpg)

As optocoupler is an integrated circuit the internal functionality of which is hard to audit, to avoid 
[interdiction by nation states](https://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/), 
users should avoid buying components online.

## The Circuit diagram

The circuit diagram for the data diode is as follows 

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_bb/7.png)

## Building

Start by cutting the pin connector strip into three pieces with five contact points each.
You can use IC sockets and perfboard to support the USB-TTL adapter when soldering. 
Blu-tack is helpful as a temporary adhesive but becomes slightly difficult to remove if it 
gets hot during soldering.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/2.jpg)

Ensure the width of capacitor leads is four pins.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/1.jpg)

Solder pin connector strip to TTL adapter, and solder the voltage selector to 5V setting. Be careful not to bridge the 3.3V source (pointed in red) with center.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/3.jpg)

Start by placing a jump wire on breadboard, place the IC sockets as depicted so that the jump wire goes under it. Solder the jump wire to pin 1 of upper IC socket and pin 8 of lower IC socket.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/4.jpg)

Cut the socket connector strip into three pieces with five contact points each. Solder one of the pieces to perfboard from the fifth pin that will not be connected to anything else.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/5.jpg)

Solder the two remaining socket connector strips on the opposite side of the perfboard from pins that will not be connected to anything else.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/6.jpg)

Solder the capacitors one by one to breadboard:

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/7.jpg)
---
![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/8.jpg)
---
![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/9.jpg)
---
![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/10.jpg)

Solder the 5V VCC wire between NH side socket strip and the lead of the nearest capacitor so that current can flow to pin 1 of upper IC socket (and using the previous jump wire, to pin 8 of lower IC socket).

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/11.jpg)

Solder the ground wire between the NH side socket strip and the hole between the IC sockets. This makes it easy to bridge pin 4 of upper and pin 5 of lower IC socket to NH side ground.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/12.jpg)

Solder the NH's Tx-wire between NH side socket strip and Pin 2 of upper IC socket.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/13.jpg)

Solder the NH's Rx-wire between NH side socket strip and pin 6 of lower IC socket.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/14.jpg)

Solder the RxM's 5V VCC wire between RxM side socket strip and the lead of the nearest capacitor so that current can flow to pin 8 of upper IC socket.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/15.jpg)

Solder the RxM's ground wire between the RxM side socket strip and pin 5 of the upper IC socket.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/16.jpg)

Solder the RxM's Rx wire between the RxM side socket strip and pin 6 of the upper IC socket.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/17.jpg)

Solder the TxM's 5V VCC wire between TxM side socket strip and the lead of the nearest capacitor so that current can flow to pin 1 of lower IC socket.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/18.jpg)

Solder the TxM's Tx wire between the TxM side socket strip and pin 2 of the lower IC socket.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/19.jpg)

Solder the TxM's ground wire between the TxM side socket strip and pin 4 of the lower IC socket.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/20.jpg)

Connect the optocouplers to the IC sockets. Make sure that the orientation marks point to opposite directions (highlighted with blue circles). Connect the USB-to-TTL adapters to the data diode.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/21.jpg)

Connect the data diode between TxM, RxM and NH.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/ttl_dd_pb/22.png)

