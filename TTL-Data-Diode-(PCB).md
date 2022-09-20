The hardware data diode is a device that allows transfer of data from one computer to another, while physically blocking transfer of data to the opposite direction. The data diode blocks all covert return channels of the link in question, even in the case where the serial interfaces (and their connected pins) are compromised, and re-programmed to send and receive data in the opposite direction.

The design of the data diode and this document are based on the [USB-TTL-USB Data Diode (version 16.10.a) by the pseudonym Sancho_P](https://imgur.com/a/5Cv19). The PCB and the 3D-printable case are designs by cxcorp. The designs are modified and used under the [GNU FDL v1.3](https://www.gnu.org/licenses/fdl-1.3.html).


## Required Parts

### Main board assembly

| PCS | Item                                                                                                                              |
|-----|-----------------------------------------------------------------------------------------------------------------------------------|
| 1   | Main board PCB                                                                                                                    |
| 9   | 5x1 male header (2.54mm)                                                                                                          |
| 9   | 5x1 female header (2.54mm)                                                                                                        |
| 2   | DIP8 socket                                                                                                                       |
| 2   | [HCPL-7723 optocoupler](https://eu.mouser.com/ProductDetail/Broadcom-Avago/HCPL-7723-000E?qs=s%252BgfxR24RQ7gIQcj6Xe%2F1Q==)      |
| 4   | 0.01-0.1μF 0603 SMD capacitor                                                                                                     |
| 3   | [TTL-232R-5V USB-to-TTL adapter](https://www.mouser.se/ProductDetail/FTDI/TTL-234X-5V/?qs=Mv7BduZupUgF3XwP6s6imA%3D%3D)           |
| 3   | USB 2.0 A - Mini-B cable                                                                                                          |
| 1   | 3D-printed case                                                                                                                   |
| 11  | M3x6 metal screw                                                                                                                  |
| 9   | [male-to-male jump wiring](https://www.amazon.de/YXPCARS-Drahtbr%C3%BCcken-Steckbr%C3%BCcken-Steckbrett-Raspberry/dp/B08GS81WYG/) |

### Optional LED board assembly

| PCS | Item                                          |
|-----|-----------------------------------------------|
| 1   | LED board PCB                                 |
| 2   | Green 0805 SMD LED                            |
| 2   | Red 0805 SMD LED                              |
| 2   | 150Ω* 0603 SMD resistor                       |
| 2   | 430Ω* 0603 SMD resistor                       |
| 1   | 7x1 male header (Straight, 2.54mm)            |
| 1   | 7x1 male header (Right angle, 2.54mm)         |
| 1   | 7x1-pin ribbon cable (~10cm long)             |

# IMPORTANT: 

As the original TTL-adapter is no longer available, the instructions below are informative only. Please refer to the [schematics](https://www.mouser.se/datasheet/2/163/DS_TTL234X%20SERIES%20RANGE%20OF%20CABLES-1100827.pdf) of the TTL-adapter to see how to connect the male-to-male jump wiring between the data diode and the TTL adapter.

The connections for the LED board are not available on the linked USB-to-TTL adapter.

---

\* The actual resistor value will depend on the forward voltage and the current requirement of the chosen LEDs. Use [this](http://led.linear1.org/1led.wiz) handy calculator if necessary.

As an optocoupler is an integrated circuit the internal functionality of which is hard to audit, to avoid [interdiction by nation states](https://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/), the user should avoid buying the component online. The main board PCB should be ordered without SMT assembly of optocouplers / FT232R circuits to distribute trust to different vendors and to mask the purpose of the optocouplers and the TTL adapters. However, capacitors, LEDs, resistors, and headers are most likely safe to order pre-assembled.

---

## The circuit diagram

The circuit diagrams for the data diode are as follows 

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/main-board_circuit_diagram.png" width=500>

[The main board circuit diagram](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/main-board_circuit_diagram.png)


<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/led-board_circuit_diagram.jpg" width=500>

[The LED board circuit diagram](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/led-board_circuit_diagram.jpg)

## PCB routing

The PCB routing schematics are as follows:

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/main_board_routing.jpg" width=500>

[Main board routing](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/main_board_routing.jpg)

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/led_board_routing.jpg" width=500>

[LED board routing](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/led_board_routing.jpg)

---

## The PCB

You can download the gerber files for the PCBs below. The ZIP-files containing the gerber-files can be uploaded to e.g. [JLCPCB](https://jlcpcb.com) or [OSH Park](https://oshpark.com/), from where the PCBs can then be ordered. For personal safety when assembling, strongly consider selecting lead-free HASL  (or other RoHS compliant finish such as ENIG) when ordering, despite its higher cost. The case has been designed to fit 1.6mm thick PCBs.

### Main board

[Download link](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/main_board_gerbers.zip)

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/0_main_board.JPG" width=500>

[Data diode main board](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/0_main_board.JPG)

### LED board

[Download link](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/led_board_gerbers.zip)

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/1_led_board.JPG" width=500>

[Data diode LED board](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/1_led_board.JPG)

---

## The Case

The STL-files for 3D-printing the data diode case can be downloaded from the links below:

* [Case (bottom)](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/tfc-printable-bottom.stl)
* [Case (top)](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/tfc-printable-top.stl)
* [Transparent LED covers for case top](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/tfc-printable-top-leds.stl)

    Note: If you have access to a printer with two extruders, you can align the LED covers with the top of the case and print them with transparent filament.

---

## Building

Solder the capacitors to positions C1..C4 of the main board. Refer to e.g. [this](https://www.youtube.com/watch?v=RODp8HSlFPA) handy video on how to solder surface mount components.

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/2_mainboard_capacitors.jpg" width=500>

[Capacitors on PCB](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/2_mainboard_capacitors.jpg)


---

Solder the female headers and the DIP8 sockets to the main board. Pay attention to the orientation of the DIP8 notches on the PCB. Also solder the straight 7-pin male header for the LED board if necessary.

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/3_main_board_components.jpg" width=500>

[Main board with all components](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/3_main_board_components.jpg)


---

Solder the 7-pin right angle male header, the LEDs and the resistors on the LED board. The green LEDs are placed to D2 and D4, the red LEDs to D1 and D3.

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/4_led_board_components2.jpg" width=500>

[Components on LED board](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/4_led_board_components2.jpg)

---

Solder the voltage selector of each FT232R to the 5V setting. Pay attention to the picture below to see which sections the solder covers. **Be careful not to bridge the V-shaped gap between the 3.3V source (pointed in red) with the center lead. Doing so will fry at least the TTL adapter once it's powered on.** Solder three 5-pin male headers to each FT232R adapter.

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/5_TTL_adapter3.jpg" width=500>

[FT232R adapter with male headers](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/5_TTL_adapter3.jpg)

---

Attach the data diode main board and the LED board to the case.

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/6_boards_to_case3.JPG" width=500>

[Data diode in its case](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/6_boards_to_case3.JPG)

---

Attach the optocouplers and the FT232Rs to the main board. Pay attention to the orientation marks of the optocouplers: they must match the PCB's (and if assembled correctly, the DIP8 sockets') notches.

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/8_TTL_adapters2.JPG" width=500>

[Data diode with optocouplers and FT232Rs](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/8_TTL_adapters2.JPG)

---

Attach the 7-pin ribbon cable between the two PCBs.

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/9_ribbon_cable4.JPG" width=500>

[Ribbon cable connects main board with LED board](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/9_ribbon_cable4.JPG)

If you want you can optionally create an [inspectable tamper barrier](https://media.ccc.de/v/36c3-10690-open_source_is_insufficient_to_solve_trust_problems_in_hardware#t=2848) for your data diode at this point.

---

Close the data diode case.

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/10_close_case2.JPG" width=500>

[Completed data diode](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/10_close_case2.JPG)

---

The data diode is now complete. Connect the data diode between Source, Destination, and Networked Computer.

<img src="https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/pcb_dd_layout.png" width=500>

[Hardware layout](https://www.cs.helsinki.fi/u/oottela/wiki/ttl_dd_pcb/pcb_dd_layout.png)