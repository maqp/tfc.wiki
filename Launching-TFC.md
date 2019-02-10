### 3. Launch TFC on each computer

TFC is launched from one of the launchers in the dash, or from `Internet` submenu under Tails' application menu. The launcher(s) available depend on the one liner selected.

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/0.png)<br>
[TFC launchers available in dash](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/0.png)

#### Local testing

`TFC-Transmitter` and `TFC-Receiver` are for normal TCBs on *buntu, `TFC-Relay` is for Networked Computer (*buntu and Tails). The `TFC-LR` is for local testing on *buntu. Right-clicking the launcher allows selection of different layouts:
 
![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/1.png)<br>
[Right-clicking the TFC-LR allows layout selection](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/1.png)
  
 LR has TCBs on left, meaning data passes from Left to Right. RL is vice versa. These can be used to simulate mirrored hardware setups similar to those in TFC's reference renderings. In fact, the local testing layout will be used throughout the wiki as it provides convenience during development and makes screenshot management easier. This does not mean users should run TFC in the local testing configuration.

`TFC-LR` and `TFC-RL` open the standard window:

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2.png)<br>
[Standard layout for local testing](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2.png)

#### Local testing with Data diode simulators

`TFC-DD-LR` and `TFC-DD-RL` run additional programs that simulate data transmission through the data diode from Source Computer to Networked Computer, and from Networked Computer to Destination Computer. The data diode simulator configuration does not provide any of the endpoint security guarantees the hardware data diodes do.


![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3.png)<br>
[Layout for local testing with data diode simulators](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3.png)
