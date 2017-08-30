### Understanding security

Security is a process, not a product. It's also about economics. Briefly explained, each attacker has a set of capabilities, privileges, and a certain amount of budget, time and motivation. Given enough of these resources, security of any process will fail; The goal when securing a system is to make attacks too expensive. Nation state adversaries have massive budgets, and no single system can be made secure enough against targeted attacks. However, if widely deployed, systems that can not be compromised with automated attacks, increase attacker's cost linearly, and thus force the attacker to pick targets. This is the only way to make mass surveillance infeasibly expensive. This page aims to explain the full threat model TFC is designed against, so that you (the user) can make an informed decision on whether the tool and processes around it are secure enough **for your needs**.


### What TFC is secure against

#### 1. Passive eavesdropping
[Passive eavesdropping](https://en.wikipedia.org/wiki/Upstream_collection) 
of the backbone of the Internet is the most common form of surveillance. TFC is end-to-end encrypted with 256-bit XSalsa20-Poly1305, a state of the art symmetric cipher that will not be broken even by a 
[universal quantum computer](https://en.wikipedia.org/wiki/Quantum_Turing_machine) 
running 
[Grover's algorithm](https://en.wikipedia.org/wiki/Grover%27s_algorithm). 
The weak link is however the key exchange. Quantum computers running so called 
[Shor's algorithm](https://en.wikipedia.org/wiki/Shor%27s_algorithm) 
will eventually be able to break the key exchange, leading to retrospective decryption of conversations that make use of X25519. If such threats are part of the threat model, TFC also has support for password-protected pre-shared keys (PSK) that can not be broken by a quantum computer.

#### 2. Compromise of server-side logs
TFC is native software running on top of a native IM client that communicates via XMPP servers. Private keys or plaintexts are never uploaded to any third party in network.

#### 3. MITM attacks against end-to-end encryption
Man-in-the middle attacks against the end-to-end encryption can be detected by comparing the public key fingerprints via end-to-end encrypted out-of-band channel, preferably over [Signal call](https://whispersystems.org/) or face to face meeting that also allows exchanging the post-quantum secure pre-shared keys.

#### 4. Computer Network Exploitation (CNE) after setup
After setup TFC can not be remotely compromised, as the hardware data diode physically blocks either insertion of malware, or exfiltration of keys/plaintexts with inserted malware. TFC is currently the **only** tool that offers such protection. CNE might sound like a non-issue as it has traditionally been considered targeted surveillance, but it turns out nation states are rapidly automating it, meaning it will become the 
[mass](https://theintercept.com/2014/03/12/nsa-plans-infect-millions-computers-malware/) 
[surveillance](http://www.wired.co.uk/article/how-spies-will-circumvent-encryption-anyway) [of](https://theintercept.com/document/2015/06/11/sidtoday-interview-sid-hacker/) 
[tommorrow](https://www.washingtonpost.com/world/national-security/us-spy-agencies-mounted-231-offensive-cyber-operations-in-2011-documents-show/2013/08/30/d090a6ae-119e-11e3-b4cb-fd7ce041d814_story.html).

### What TFC is probably secure against

#### 1. TLS-MITM attack against installer using private keys of server / CA
As long as user has a way (face to face meeting with developer or 
[web of trust](https://en.wikipedia.org/wiki/Web_of_trust)) 
to obtain authentic fingerprint of the PGP key used to sign the installer, installation is mostly secure against MITM attacks: TFC is installed with a one-liner that authenticates both the PGP public signature verification key by it's SHA-1 fingerprint (OpenPGP Working Group is working on v5 fingerprints), and the installer with a 4096-bit PGP/RSA signature. If the attacker has a universal quantum computer that is capable of running Shor's algorithm, authenticity of installer can not be reliably guaranteed with PGP signatures. The installer `install.sh` comes with pinned SHA512 hashes of all files downloaded from GitHub repository. This includes the `requirements*.txt` files that contain the SHA512 hashes for dependencies downloaded over PIP (
[pycparser](https://github.com/eliben/pycparser), 
[cffi](https://pypi.python.org/pypi/cffi), 
[PyNaCl](https://github.com/pyca/pynacl), 
[Pyserial](https://github.com/pyserial/pyserial),
[six](https://github.com/benjaminp/six),
[argon2_cffi](https://github.com/hynek/argon2_cffi)
and
[virtualenv](https://github.com/pypa/virtualenv)). However, TFC requires dependencies (namely python3.6, python3.6-dev, python3-setuptools, python3-pip, python3-tk and libffi-dev) that are downloaded with APT, and while the related public signature verification key is pinned to the OS, security of private signing keys of third parties can not be guaranteed.

### What TFC is not secure against

#### 1. Key/plaintext exfiltration with malware installed remotely before/during setup
If the transmitter computer (TxM) is compromised before or during setup, it can later covertly transmit private keys through serial interface to malware on NH that forwards keys to adversary in the network. The risk is real, but in comparison, all other end-to-end encrypted protocols such as Signal protocol and OTR are vulnerable to key exfiltration attacks **all the time**, as operation of these tools requires that the TCB remains connected to the Internet. The length of window of opportunity to compromise keys of TFC is a groundbreaking improvement to **all** other secure communication tools.

#### 2. Compromise of receiver computer with 0-day exploit against serial interface drivers

Excluding public keys, Receiver program authenticates all received packets using Poly1305-AES MACs. Despite best efforts, it's impossible to guarantee receiver computer (RxM) can not be infected by a sophisticated attacker, who in such case will have the capability to

1. Destroy data: This is unavoidable because all messaging systems have to receive data from the network and because the [security problem](http://www.cs.bris.ac.uk/history/teaching/algorithms/chapter5.html) states that `Given a security scheme for an operating system, test whether it can be broken, just by using normal commands` is an unsolvable problem similar to [halting problem](https://en.wikipedia.org/wiki/Halting_problem).

2. Display arbitrary messages. This is also part of the security problem, but luckily it is extremely hard, as the attacker has no way to learn actual content of on-going conversation. Therefore, the displayed message is highly unlikely to be out of context. If the forged messages are logged, the attack can be detected by cross-comparing TxM side log of Alice with RxM side log of Bob and vice versa. Assurance against malware substituting content in displayed messages can be increased with an extended audit period during which displays of both devices are either recorded or observed simultaneously.

#### 3. Key / plaintext exfiltration over any covert channel user has not addressed. For example,

* User might reuse removable media used to deliver PSKs. In such case RxM could infect TxM, that could then exfiltrate sensitive data.

* User might forget to remove wireless interfaces from TxM / RxM. The interface could then be used to infiltrate malware or exfiltrate keys. This includes Wifi, Bluetooth and NFC. In addition to these channels, covert ones -- that could be used to exfiltrate keys from RxM -- have been found in wireless / optical / mechanical systems:

    * A nearby smart phone could listen to emitted FM signals 
([GSMem](https://www.usenix.org/node/190937), [AirHopper](https://www.youtube.com/watch?v=2OzTWiGl1rM))

    * A nearby smart phone could listen to TxM/RxM keyboards 
([(sp)iPhone](http://www.cc.gatech.edu/~traynor/papers/traynor-ccs11.pdf))

    * Heat emissions could leak data from RxM to a nearby device 
([BitWhisper](https://arxiv.org/pdf/1503.07919.pdf))

    * Fan sound pitch changes could transmit data from RxM to a nearby device 
([Fansmitter](https://arxiv.org/pdf/1606.05915.pdf))

    * All mechanical drives (HDD, CD-drive, floppy/zip/tape drive) could produce sounds 
([CDitter](https://www.anfractuosity.com/projects/cditter/), 
[DiskFiltration](http://arstechnica.com/security/2016/08/new-air-gap-jumper-covertly-transmits-data-in-hard-drive-sounds/))

    * Sounds could even be inaudible, e.g. speakers could produce ultrasound 
([O`Malley, Choo](http://aisel.aisnet.org/cgi/viewcontent.cgi?article=1168&context=amcis2014))

    * RxM screen / LEDs might blink to a camera of nearby networked device.
([Guri, Hasson, Kedma, Elovici](https://arxiv.org/pdf/1607.03946.pdf))

    * Scanners could read commands from blinking light 
([Shamir](http://www.databreachtoday.com/black-hat-keynoter-beware-air-gap-risks-a-7442))

    * USB HID devices could exfiltrate data from RxM 
([Veres-Szentkirályi](https://techblog.vsza.hu/posts/Leaking_data_using_DIY_USB_HID_device.html))

    * USB cable could be used as an antenna to exfiltrate data from RxM ([USBee](https://thehackernews.com/2016/09/usbee-airgap-computer.html))

    * Monitor's LED indicator could exfiltrate data from RxM 
([Sepetnitsky, Guri, Elovici](http://ieeexplore.ieee.org/document/6975588/))

    * HDD LEDs could exfiltrate RxM data by blinking 
([LED-it-GO](https://arxiv.org/pdf/1702.06715.pdf))

    * If RxM is connected to LAN, infected RxM could exfiltrate keys via router activity lights
([xLED](http://gestaltit.com/exclusive/rich/mind-air-gap-xled/))

#### 4. Close proximity surveillance and house intrusion
TFC is designed to protect against **remote** data exfiltration. It does not prevent someone from eavesdropping on unintended 
[RF-emissions of your monitor's / keyboard's cables](https://en.wikipedia.org/wiki/Tempest_(codename)) 
or 
[GPIO wiring](http://arstechnica.com/security/2015/08/funtenna-software-hack-turns-a-laser-printer-into-a-covert-radio/). 
It goes without saying, TFC also does not prevent anyone from installing key loggers or spy cameras in space TFC is operated in, nor from physically observing your screen/keyboard.

TFC encrypts personal data to prevent impersonation and simple forms of physical data exfiltration, but weak password and keyloggers remotely installed on RxM can still compromise persistent data if system is later physically compromised. 
Use of 
[full-disk-encryption (FDE)](https://en.wikipedia.org/wiki/Disk_encryption#Full_disk_encryption) 
is highly recommended, but protection against bootkits and 
[evil maid attacks](https://en.wikipedia.org/wiki/Rootkit#bootkit) 
are out of scope for TFC.

TFC can not heal keys automatically, thus if symmetric keys are stolen and master password is broken, all future conversations can be decrypted. To recover from such an attack (assuming the attack won't repeat), user has to replace the TxM (now assumed to be infected) and generate new keys. The risk of close-proximity implants might render future setups insecure, thus recovery while user is under targeted attack might be impossible.

#### 5. Interdiction of hardware
Nation state adversaries have been caught 
[installing malicious implants into hardware ordered online](http://arstechnica.com/tech-policy/2014/05/photos-of-an-nsa-upgrade-factory-show-cisco-router-getting-implant/). 
If hardware such as computers / optocouplers user has bought is pre-compromised to the point it actively undermines the security of user, TFC (or any other tool for that matter) is unable to provide security.

### Will TFC hide my metadata?

Not by default. Metadata reduction requires user to add more layers to IM client's network connection. Because this computer can be remotely compromised, no absolute guarantees regarding metadata can be made. Below is a table that shows how adding different layers helps user hide different types of metadata:

| Configuration | Data type | Geolocation of users | IP of users | Identity of user | Quantity of communication | Schedule of communication | Message length                  | The fact TFC is used | The fact XMPP-accounts communicate |
|---------------|-----------|----------------------|-------------|------------------|---------------------------|---------------------------|---------------------------------|----------------------|------------------------------------|
| TFC           | Maybe*    | No                   | No          | No               | No                        | No                        | Max-len rounded up to next 254B | No                   |No                                  |
| + OTR         | Maybe*    | No                   | No          | No               | No                        | No                        | Max-len rounded up to next 254B | Probably not***      |No                                  |
| + Tor         | Maybe*    | Yes                  | Yes         | Yes**            | No                        | No                        | Max-len rounded up to next 254B | Probably not***      |No                                  |
| + Traffic masking | Yes       | Yes                  | Yes         | Yes**            | Yes                       | Yes                       | Yes                             | No****               |No                                  |

*TFC makes it hard to distinguish between sent messages and files, but high density bursts of messages can be assumed to mean file transmission. TFC is unable to mask type of data when encrypted files are exported with separate `/fe` command.

**Keeping identity of user secret depends on user registering and exclusively using the XMPP-account through Tor, and not storing any identifying data on NH (preferably, user should run NH on Tails live CD, with no persistent hard drives installed). Additional layer of anonymity can be obtained by connecting to a random public access point using a long range parabolic/Yagi antenna.

***When OTR is enabled, the TFC packet and it's headers are tunneled inside OTR, but as OTR has insufficient padding, static ciphertext length of TFC most likely reveals TFC is being used.

****When traffic masking is enabled, the constant stream of traffic reveals TFC is being used despite OTR, as no other messaging tool yet provides such feature. The removal of other types of metadata might however be worth it.