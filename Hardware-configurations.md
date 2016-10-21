TFC is designed to be run on three computers per end user. Due to the added cost, the transmitter and receiver programs were designed to support cheap hardware. The supported devices are either standard computers or Raspberry Pi [SoC](https://en.wikipedia.org/wiki/System_on_a_chip). Ultimately, the choice of hardware depends on budget and preference of the user.



### Raspberry Pi + laptop (example)
![](https://www.cs.helsinki.fi/u/oottela/tfcwiki/hwconf/1.png)
When TFC is run on RPi devices, Tx.py can query random bits from the HWRNG natively. **WARNING! Only use Raspberry Pi generations 1 and 2 as TxM and RxM. Raspberry Pi generation 3 can not be fully airgapped, as it is equipped with unremovable wireless inteface**

### Laptop configuration (example)
![](https://www.cs.helsinki.fi/u/oottela/tfcwiki/hwconf/2.png)
In the case of desktop computers and laptops no GPIO is available. In this case Tx.py can use SSH to remotely load entropy from a Raspberry Pi connected to TxM using a direct ethernet cable. 

Modern laptops are the epitome of connectability. To ensure hardware isolation, all wireless channels and mechanical devices must be removed: This includes mobile broadband modems, WLAN/Bluetooth/NFC interfaces, microphones, webcamera, speakers, mechanical hard drives and ROM drive. The laptop must be a fanless design.

### Choosing the data diode design

To guarantee exfiltration security, use of data diodes is highly recommended. The choice for data diode design depends on user's threat model and technical skills.

![](https://www.cs.helsinki.fi/u/oottela/tfcwiki/hwconf/3.png)

If user does not consider backdoors in serial interface a serious risk, they can construct a simple unidirectional adapter that has only ground and single Tx-Rx wire (leftmost). If user needs a simple and side-channel free data diode and does not mind the inconvenience of reduced uptime, the battery-operated point-to-point version (middle) is recommended. If user needs a data diode for long term usage with some risk of side-channels, the DC-powered perfboard version (rightmost) is the ideal choice.

### When to use a HWRNG
![](https://www.cs.helsinki.fi/u/oottela/tfcwiki/hwconf/4.png)

The HWRNG is not absolutely necessary, but as it provides additional entropy to key generation, use of it is highly recommended. The only situation where HWRNG is mandatory, is when Tx.py is run on live operating system that after boot has weak entropy pool.