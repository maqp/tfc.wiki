The hardware data diode is a device that physically blocks covert return channels in compromised firmware of RS232 interfaces. The design in TFC is based on [a design by Douglas W. Jones et. al.](http://homepage.cs.uiowa.edu/~jones/voting/diode/RS232tech.pdf) This article is explains how to build a data diode on a perfboard that is less resistant against side channels but has no running cost (batteries).

## Required parts (for two units)

| PCS | Item                                        |
|-----|---------------------------------------------|
| 4   | 9-pin serial terminal (female, print model) |
| 1   | 9-pin serial terminal (male)                |
| 4   | CNY75A optocoupler                          |
| 4   | 6 pin IC socket                             |
| 4   | Resistor (180Ω)                             |
| 2   | Resistor (330 Ω)                            |
| 2   | Perfboard                                   |
| 4   | DC power connector (print model)            |
| 4   | 5V DC power supply                          |
|     | jump wiring                                 |

As optocoupler is an integrated circuits the internal functionality of which is hard to audit, to have security against [compromise by a nation state](http://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/), the chips must not be ordered online, but bought inconspicuously on a list of random electronic components from a random local dealer.

## Building

The schematic of the Data diode is as follows:

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/1.png)


Start by prepping the DC power connectors if necessary: Remove any extra leads.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/2.jpg)

---

Prep also the serial interfaces so that they can be easily connected to perfboard.


![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/3.jpg)

---

Ensure spacious fitting of components on perfboard, mark spots for power connector leads if they do not fit board. Drill holes if necessary. 

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/4.jpg)

---

Adjust the spacing of DC power connector leads if necessary.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/5.jpg)

---

Reattach components to perfboard. Make sure to leave one row between the IC sockets.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/6.jpg)

---

Bend IC socket pins to ensure they don't drop.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/7.jpg)

---

Next we will add the resistors

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/8.jpg)

---

Connect one of the 180 ohm resistors between pin 5 of upper IC socket and positive terminal of upper DC connector.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/9.jpg)

---

Connect the other 180 ohm resistor between pin 4 of lower IC socket and ground terminal of lower DC connector.
![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/10.jpg)

---

Connect the 330 ohm resistor between pin 1 of upper IC socket and Tx pin of Tx-side serial connector.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/11.jpg)



---

Use jump wiring to connect pin 2 of upper IC socket with pin 1 of lower IC socket.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/12.jpg)

---

Add another jump wire over the previous and connect pin 1 of upper IC socket with pin 2 of lower IC socket

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/13.jpg)

---

Attach next jump wire between ground of upper DC power connector and positive terminal of lower DC power connector. 

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/14.jpg)

---

Next jump wire goes between pin 4 of upper IC socket and pin 5 of lower IC socket

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/15.jpg)

---

Final jump wire goes between pin 4 of upper IC socket and Rx pin of Rx-side serial connector. If no cross over is desired, the jump wire is connected to Tx pin of the same connector instead.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/16.jpg)

---

Solder the leads as per the model. Make sure to add the bridge to GND of Tx-side serial connector (circled in red).

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/17.jpg)

---

Connect the CNY75 optocouplers to IC sockets. Add extension wiring to Rx and GND pin of the female serial terminal, connect it to Rx side of data diode. Connect the probe of the oscilloscope to ground and Tx/Rx pin (depending on crossover setting). Connect Tx side to test computer (preferrably NH) and run e.g. following minimalistic python test program

    import serial
    port = serial.Serial("/dev/ttyUSB0")  # Use /dev/ttyS0 with integrated interfaces
    while True:
        port.write('U')  # ord('U') = 85 = '0b1010101'

Ensure the output in oscilloscope displays a sharp square wave.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/pbdd/18.jpg)