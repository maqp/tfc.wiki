### 4. Launch TFC on each computer

TFC is launched from one of the launchers in the dash, or from `Internet` submenu under Tails' application menu. The launcher(s) available depend on the one liner selected.

`TFC-Transmitter` is for the Source Computer, `TFC-Receiver` is for the Destination Computer, and `TFC-Relay` is for the Networked Computer. The `TFC-Local-Testing` is for local testing on a single computer. 

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/0.png)<br>
[TFC launchers available in dash](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/0.png)

#### Local testing launcher layouts

**Note that while the local testing layout is used throughout the wiki as it provides convenience during development and makes screenshot management easier. This does not mean users should run TFC in the local testing configuration!**

Right-clicking the `TFC-Local-Test` launcher allows selection of different layouts:
 
![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/1_1.png)<br>
[Right-clicking the TFC-LR allows layout selection](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/1_1.png)
  
 The default layout is `TFC-Local-Test-LR` that has the TCBs on the left, meaning data passes from left to right. `TFC-Local-Test-RL` is vice versa. These layouts can be used to simulate mirrored hardware setups similar to those in TFC's reference renderings. 
 
![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2_1.png)<br>
[Standard layout for local testing](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2_1.png)

#### Local testing layouts with Data diode simulators

The `TFC-Local-Test-DD-LR` and `TFC-Local-Test-DD-RL` layouts run additional programs that simulate data transmission through the data diode from the Source Computer to the Networked Computer, and from the Networked Computer to the Destination Computer. The data diode simulator configuration does not provide any of the endpoint security guarantees the hardware data diodes do.


![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3_1.png)<br>
[Layout for local testing with data diode simulators](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3_1.png)
