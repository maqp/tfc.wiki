## 4. Launch TFC on each computer

TFC is launched from one of the launchers in the dash, or from `Internet` submenu under Tails' application menu. The launcher(s) available depend on the installation configuration selected.

`TFC-Transmitter` is for the Source Computer, `TFC-Receiver` is for the Destination Computer, and `TFC-Relay` is for the Networked Computer. The `TFC-Local-Testing` is for local testing on a single computer. 

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/0.png)<br>
[TFC launchers available in dash](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/0.png)


### Local testing

Local testing mode runs all TFC programs on the Networked Computer. It allows the user to try out features, and makes developing the software side of TFC easier. It also makes it easier to take screenshots that capture the state of all three programs at the same time. This does not mean users should run TFC in the local testing configuration!**

**Warning! The local testing mode does not provide endpoint security.**

### Local testing launcher layouts

Right-clicking the `TFC-Local-Test` launcher allows selection of different local testing layouts:
 
![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/1_1.png)<br>
[Right-clicking the TFC-LR allows layout selection](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/1_1.png)

#### Default layout

The default layout is `TFC-Local-Test-LR` that has the Transmitter and Receiver Programs on the left side of the Relay Program. They layout of `TFC-Local-Test-RL` is vice versa. These layouts can be used to simulate mirrored hardware setups similar to those in TFC's README rendering.

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2_1.png)<br>
[Default layout for local testing](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2_1.png)

The default local testing layout runs the three main programs that normally run on three separate computers, inside Terminator, a tiling terminal emulator. 

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2_2.png)<br>
[Comparison between normal operation and default local testing layout](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2_2.png)

#### Data diode simulator layout

The `TFC-Local-Test-DD-LR` and `TFC-Local-Test-DD-RL` layouts run like the default layout, with the exception two additional programs called data diode simulators are launched. These two programs simulate data transmission through the data diode from the Source Computer to the Networked Computer, and from the Networked Computer to the Destination Computer. The terminal emulator places the data diode simulators between Transmitter and Relay Program, and between Relay and Receiver Program. It automatically orients the direction of data diode simulator's Tx and Rx end depending on whether the user chooses the `LR` or `RL` configuration. The data diode simulators do not provide any of the endpoint security guarantees the hardware data diodes do.

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3_1.png)<br>
[Layout for local testing with data diode simulators](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3_1.png)

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3_2.png)<br>
[Comparison between normal operation and local testing layout with data diode simulators](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3_2.png)