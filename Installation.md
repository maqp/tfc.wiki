## 0. Preparation of hardware

Before the user installs TFC on Source/Destination Computer, they must make sure both have been stripped from all devices that malware might use to covertly leak data:

* 3G/LTE/WIFI/Bluetooth/NFC interfaces and antennas
* speakers (including the one on the motherboard)
* microphones
* webcams (covering with thick tape is enough)
* mechanical fans (if possible)
* vibration elements
* mechanical hard drives
* CD/DVD/BR-drives
* hardware LEDs (covering with thick tape is enough)

The computer should be connected to the network with an Ethernet cable; If the computer has no Ethernet port, a USB-to-Ethernet adapter should be used. The Ubuntu 18.04 (or preferably newer) installation must be fresh, and full-disk-encryption (not just encryption of home directory) must be enabled during installation.


## 1. Installation

When obtaining software online, there is usually a long and complicated PGP-verification system where the user needs to import keys, verify key fingerprints, download software and signature, verify the software with the signature and then install the software if everything was ok.

TFC is installed with a one-liner, a kind of mini-program, that does all the complex steps above. It does everything except one thing: The signature verification key's SHA-1 fingerprint `EA8F38BA674B242E9944845C981370E9725A0FBA` or preferably the SHA256 fingerprint `20b51fc9aaea3a5493c7cf513a3c875764980ebd33eea2689748761ae697652f` used in the one-liner must be compared with a copy obtained from a trustworthy source, before executing the one-liner. The fingerprint is the root of trust for the entire project.

If the user does not have a way to verify the fingerprint, they should at least write it down for [TOFU](https://en.wikipedia.org/wiki/User:Dotdotike/Trust_Upon_First_Use), meaning they will detect an attack if the key fingerprint changes prematurely. Additionally, they are protected by GitHub's TLS (which is [excellent](https://www.ssllabs.com/ssltest/analyze.html?d=github.com&s=192.30.255.112&hideResults=on) but not designed against nation-state actors).

TFC has three different installation configurations, and each configuration has a dedicated one-liner, which is identical except for the first statement. 


* Source/Destination Computer running Ubuntu 18.04 (or newer)

      c='tcb'; h='20b51fc9aaea3a5493c7cf513a3c875764980ebd33eea2689748761ae697652f'; fp='EA8F38BA674B242E9944845C981370E9725A0FBA'; f='tfc_key.asc'; ks='hkp://jirk5u4osbsr34t5.onion'; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && gpg --keyserver $ks --recv $fp && gpg --export -a $fp > $f && if sha256sum $f | grep -Eo '^\w+' | cmp -s <(echo $h); then rm $f && torify wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q && gpg --verify install.sh{.asc,} && bash install.sh $c; else rm $f; echo "ERROR: Signing key had invalid SHA256 hash"; fi; 


* Networked Computer running Ubuntu 18.04 (or newer) / Tails Debian Buster (or newer)
    
      c='relay'; h='20b51fc9aaea3a5493c7cf513a3c875764980ebd33eea2689748761ae697652f'; fp='EA8F38BA674B242E9944845C981370E9725A0FBA'; f='tfc_key.asc'; ks='hkp://jirk5u4osbsr34t5.onion'; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && gpg --keyserver $ks --recv $fp && gpg --export -a $fp > $f && if sha256sum $f | grep -Eo '^\w+' | cmp -s <(echo $h); then rm $f && torify wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q && gpg --verify install.sh{.asc,} && bash install.sh $c; else rm $f; echo "ERROR: Signing key had invalid SHA256 hash"; fi; 


* Local testing (on a single computer) on Ubuntu 18.04 (or newer)

      c='local'; h='20b51fc9aaea3a5493c7cf513a3c875764980ebd33eea2689748761ae697652f'; fp='EA8F38BA674B242E9944845C981370E9725A0FBA'; f='tfc_key.asc'; ks='hkp://jirk5u4osbsr34t5.onion'; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && gpg --keyserver $ks --recv $fp && gpg --export -a $fp > $f && if sha256sum $f | grep -Eo '^\w+' | cmp -s <(echo $h); then rm $f && torify wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q && gpg --verify install.sh{.asc,} && bash install.sh $c; else rm $f; echo "ERROR: Signing key had invalid SHA256 hash"; fi; 


   **What is local testing?**

   Local testing configuration is an easy way to emulate a complete TFC system (software and hardware) with just software, on a single computer. It is intended for developers and users who want to try out and study the system before buying additional computers and building the data diode. **Note that this configuration does not provide endpoint security.** It can be used as a secure replacement for Signal/Ricochet however under similar threat model.

For a complete explanation on what the one-liner does, see [this](https://github.com/maqp/tfc/wiki/Installer-One-Liner) wiki article.


## 2. Installation process

The installer is fully automatic. For TCB (Source and Destination Computer) configurations, once everything has been downloaded from the network, the installer will turn down network interfaces for the system. TFC will notify the user about this and wait for the user to hit a key before continuing. The user can confirm network goes down from the GNOME menu, where the network interface message `Wired Connected` disappears. To guarantee system stays offline, the user should disconnect the Ethernet cable permanently at this point. Other installation configurations do not show this behavior as they are not supposed to be disconnected from the network.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/0.png)<br>
[Indication of disabled network interface](https://www.cs.helsinki.fi/u/oottela/wiki/installation/0.png)

----

For TCB and Relay configurations, the installer will prompt the user to insert the USB-to-serial/TTL adapter if they intend to use such for the computer. If the interface is not plugged at this point, serial permissions can not be set for the session, and the user must restart their computer before they can use their serial port. Note that in the case of Tails configuration, the user is already in the dialout group, thus no restart is required.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/1.png)<br>
[Indication of disabled network interface](https://www.cs.helsinki.fi/u/oottela/wiki/installation/1.png)

---

The installer will notify the user when the installation completes. The user can close the installer by hitting any key.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/2.png)<br>
[Message about completed installation](https://www.cs.helsinki.fi/u/oottela/wiki/installation/2.png)
