
The hardware data diode is a device that physically blocks covert return channels in compromised firmware of RS232 interfaces. The design in TFC is based on [a design by Douglas W. Jones et. al.](http://homepage.cs.uiowa.edu/~jones/voting/diode/RS232tech.pdf) This tutorial is about constructing a simple point-to-point connected data diode that is easy to audit and requires minimum number of parts.

The schematic of the Data diode is as follows:

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/1.png)


## Required parts (for two units)

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/2.png)

| PCS | Item                     |
|-----|--------------------------|
| 4   | 9-pin serial terminal    |
| 4   | CNY75A optocoupler       |
| 4   | Resistor (180Ω)          |
| 2   | Resistor (330 Ω)         |
| 2   | single AA battery casing |
| 4   | 476A 6V battery          |
| 2   | pieces of scrap metal    |
|     | jump wiring              |

As optocoupler is an integrated circuits the internal functionality of which is hard to audit, to have security against [compromise by a nation state](http://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/), the chips must not be ordered online, but bought inconspicuously on a list of random electronic components from a random local dealer.

## Building


The easiest way to connect the optocouplers (called IC for short) is to stack them. This requires prepping the pins of the ICs. [Refer to the pin layout for help](http://circuits.datasheetdir.com/142/CNY75A-pinout.jpg). From "upper" IC (left), straighten pins 1 and 5 horizontally, cut pins 3 and 6 off and leave pins 2 and 4 bent down. From "lower" IC (right), straighten pins 2 and 4, cut pins 3 and 6, and bend pins 1 and 5 upwards.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/3.jpg)

---

Next, using a [third hand](http://www.magnifysupply.com/images/products/ThirdHand_LG.jpg) press the ICs against each other so that the pins facing up and down overlap: Solder the pin 2 of upper IC to pin 1 of lower IC, and pin 4 of upper IC to pin 5 of lower IC.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/4.jpg)

---

After this, bend pin 1 of upper- and pin 2 of lower IC from their tip, and then twist them so that they face each other. Take the 330 ohm resistor and bend it from joint 90 degrees. Solder the resistor against pin 1 of upper and pin 2 of lower IC. Make sure that resistor is horizontally leveled with the lower IC. Cut the excess of soldered resistor lead.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/5.jpg)

---

Next, solder a jacketed wire to pin 2 of upper IC.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/6.jpg)

---

Solder the two 180 Ohm resistors to pin 5 of upper IC and pin 4 of lower IC, and bend them with the help of battery holder so, that the leads of resistors reach the connectors of battery casing (the resistor connecting to pin 5 of upper IC is connected to postive terminal of the battery case).

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/7.jpg)
![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/8.jpg)

---

Solder the receiver side Tx-lead to pin 4 of upper IC.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/9.jpg)

---

Cut a piece of conductive scrap metal (12mm wide) and and solder a jacketed wire to it's bottom horizontally.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/10.jpg)

---

Push the wire soldered to scrap metal through the hole in center of battery case (drill one if necessary).

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/11.jpg)
![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/12.jpg)

---

Using the RS232 connectors as a reference for measurement, trim the wires to appropriate length on both sides.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/13.jpg)

---

Cover the connectors of battery casing with glue.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/14.jpg)

Next, glue the connectors to ends of battery casing, the side with 5 pins facing up.

---

Before soldering the connectors you must decide if the data diode will do the crossover. If you're connecting the receiver side of data diode to computer or serial-to-USB adapter directly, you must have crossover. If on the other hand, you are using a null-modem extension cable that does the crossover internally, you must not make crossover inside data diode. When using the null-modem cable either use a male type RS232 connector on data diode's receiver side or a [separate null-modem gender changer with two male connectors](https://guideimg.alibaba.com/images/shop/87/11/13/3/insten-connectland-db9-male-to-female-m-f-null-modem-mini-gender-changer-adapter-converter_314803.jpg).

Data diode with internal crossover

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/15.jpg)

Data diode without internal crossover

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/16.jpg)

---

Before connecting batteries, use a multimeter to measure the resistance between battery case connector and the shield of RS232 connector on both sides and redo gluing if any conductivity occurs.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/17.jpg)

---

If you want to test or troubleshoot the data diode, connect the two probes of an oscilloscope to opposite sides of the data diode and run e.g. following simple test program that produces continuous output:

    import serial
    port = serial.Serial("/dev/ttyUSB0", 19200)  # Use /dev/ttyS0 with integrated interfaces
    while True:
        port.write('U')  # ord('U') = 85 = '0b1010101'

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/18.jpg)

At 19200 bauds per second, the reproduced signal on the output side should closely resemble the signal of the input side.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/19.jpg)

---

If everything works fine, the data diode is now complete:

![](https://cs.helsinki.fi/u/oottela/tfcwiki/p2pdd/20.jpg)

[The glitter nail polish isn't just for show](https://www.wired.com/2013/12/better-data-security-nail-polish/). Storing macro image of the pattern in a safe place makes physical swapping of device to backdoored one much more difficult.