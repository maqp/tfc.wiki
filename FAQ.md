### Why Python?

TFC attempts to be as easy to audit as possible, and readability is one of Python's core values. Python also ensures re-distribution of the program is always done as source code (yes, someone might distribute bytecode, but the decompilation is trivial). CPython is also [audited and found well written and secure](https://www.prnewswire.com/news-releases/coverity-finds-python-sets-new-level-of-quality-for-open-source-software-221629931.html). It's also the case "[the Python Software Foundation and the Python developer community take security vulnerabilities very seriously](https://www.python.org/news/security/)".


### Why data diodes instead of cutting opposing Tx-Rx pair from serial cables?

Limiting the direction of data flow with just one Tx-Rx pair and GND wire is certainly possible. It is, however, hard to guarantee the serial chip's behavior, i.e., that it cannot somehow read from Tx-pin or send from Rx-pin. Data diode limits direction of data flow with the fundamental laws of physics. This approach also eliminates [power analysis attacks](https://en.wikipedia.org/wiki/Power_analysis) of Source and Destination Computer from Networked Computer and protects the split TCB from voltage spikes.


### End-to-end encrypted apps are better because it is easier to get people use them. Why advocate something this complex?

End-to-end encryption on a networked system might be more usable, and it does increase the security of all users in a relative sense. However, unless the increased security stops the adversary, the benefit is inadequate. Security that stops determined attackers will always involve more rules, layers, and inconvenience.

TFC is a step back in usability and not a guaranteed solution, but its security architecture provides a level of security no app can ever provide. That being said, TFC is the most convenient tool for anyone who considers adversaries that hack endpoints part of their threat model.


### Why not offer TFC as a product users can buy?

Computers, accessories, and components ordered from manufacturers or subcontractors or the finished products shipped to customers or retailers made by a company might be subjected to 
[interdiction by nation-state actors](https://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/). 
Additionally, a company selling the products might be 
[coerced by the government](https://en.wikipedia.org/wiki/National_security_letter) to add a backdoor under the pretext of national security. Security-wise, it is better to distribute TFC design to users who can buy inconspicuous, commercial, off-the-shelf hardware of their choosing, and build the data diodes themselves. An ideal finished product is a well-written software and a guide on how to setup the hardware, install TFC, and use it securely.
