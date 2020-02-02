## 0. Preparation of hardware

Before the user installs TFC on Source/Destination Computer, they must make sure both computers have been stripped from all devices that malware might use to covertly leak data:

* 3G/LTE/WIFI/Bluetooth/NFC interfaces and antennas
* speakers (including the one on the motherboard)
* microphones
* webcams (covering with thick tape is enough)
* mechanical fans (if possible)
* vibration elements
* mechanical hard drives
* CD/DVD/BR-drives
* hardware LEDs (covering with thick tape is enough)

The computer should be connected to the network with an Ethernet cable; If the computer has no Ethernet port, a USB-to-Ethernet adapter should be used. The Ubuntu 19.10 (or preferably newer) installation must be fresh, and full-disk-encryption (not just encryption of home directory) must be enabled during installation.

The data diode should be plugged between the computers once the installation completes.

## 1. Preparation of OS

#### Debian
If you're installing TFC on Debian, make sure the user has sudo privileges.

    $ su -
    # usermod -aG sudo <username>
    # reboot

After reboot, the user should be able to sudo. You can test this by running e.g.

    $ sudo echo test

If the the message `test` is echoed after you enter your password, you now have sudo privileges.

#### Upgrade packets before installing TFC
For all operation systems, it's highly recommended you update the OS before installing TFC with

    $ sudo apt update && sudo apt upgrade -y

This prevents the installer from failing due to background update process with a message like

    E: Could not get lock /var/lib/dpkg/lock-frontend - open (11: Resource temporarily unavailable)
    E: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), is another process using it?



## 2. Installation

When obtaining software online, there is usually a long and complicated PGP-verification system where the user needs to import keys, verify key fingerprints, download software and signature, verify the software with the signature and then install the software if everything was ok.

TFC is installed with a one-liner, a kind of mini-program, that does all the complex steps above. It does everything except one thing: The signature verification key's SHA-256 fingerprint `33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69` used in the one-liner must be compared with a copy obtained from a trustworthy source, before executing the one-liner. The fingerprint is the root of trust for the entire project.

If the user does not have a way to verify the fingerprint, they should at least write it down for [TOFU](https://en.wikipedia.org/wiki/User:Dotdotike/Trust_Upon_First_Use), meaning they will detect an attack if the key fingerprint changes prematurely. The current signature verification key expires on `Jan 31, 2022`. Users are also protected by GitHub's TLS (which is [excellent](https://www.ssllabs.com/ssltest/analyze.html?d=github.com&s=192.30.255.112&hideResults=on) but not designed against nation-state actors).

TFC has four different installation configurations, each with a dedicated one-liner.

##### Source/Destination Computer running *buntu 19.10 / Debian 10 / PureOS 9

      c='tcb'; f='33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69'; p='pubkey.asc'; i='install.sh'; s=$i.asc; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && sudo torsocks apt install wget -y && cd $HOME && torsocks wget https://raw.githubusercontent.com/maqp/tfc/master/{$p,$i,$s} -q && sudo mv {$p,$i,$s} /opt/ && cd /opt/ && sudo chmod 644 {$p,$i,$s} && sudo chown root {$p,$i,$s} && if sha256sum $p | grep -Eo '^\w+' | cmp -s <(echo $f); then gpg --import $p && gpg --verify $s $i && bash $i $c; else echo "ERROR: $p has invalid SHA256 fingerprint"; fi;


##### Networked Computer running *buntu 19.10 / Debian 10 / PureOS 9
    
      c='relay'; f='33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69'; p='pubkey.asc'; i='install.sh'; s=$i.asc; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && sudo torsocks apt install wget -y && cd $HOME && torsocks wget https://raw.githubusercontent.com/maqp/tfc/master/{$p,$i,$s} -q && sudo mv {$p,$i,$s} /opt/ && cd /opt/ && sudo chmod 644 {$p,$i,$s} && sudo chown root {$p,$i,$s} && if sha256sum $p | grep -Eo '^\w+' | cmp -s <(echo $f); then gpg --import $p && gpg --verify $s $i && bash $i $c; else echo "ERROR: $p has invalid SHA256 fingerprint"; fi;

##### Networked Computer running Tails 4.0
    
      c='relay'; f='33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69'; p='pubkey.asc'; i='install.sh'; s=$i.asc; cd $HOME && torsocks wget https://raw.githubusercontent.com/maqp/tfc/master/{$p,$i,$s} -q && sudo mv -f {$p,$i,$s} /opt/ && cd /opt/ && sudo chmod 644 {$p,$i,$s} && sudo chown root {$p,$i,$s} && if sha256sum $p | grep -Eo '^\w+' | cmp -s <(echo $f); then gpg --import $p && gpg --verify $s $i && bash $i $c; else echo "ERROR: $p has invalid SHA256 fingerprint"; fi;

##### Local testing (on a single computer) on *buntu 19.10 / Debian 10 / PureOS 9

      c='local'; f='33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69'; p='pubkey.asc'; i='install.sh'; s=$i.asc; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && sudo torsocks apt install wget -y && cd $HOME && torsocks wget https://raw.githubusercontent.com/maqp/tfc/master/{$p,$i,$s} -q && sudo mv {$p,$i,$s} /opt/ && cd /opt/ && sudo chmod 644 {$p,$i,$s} && sudo chown root {$p,$i,$s} && if sha256sum $p | grep -Eo '^\w+' | cmp -s <(echo $f); then gpg --import $p && gpg --verify $s $i && bash $i $c; else echo "ERROR: $p has invalid SHA256 fingerprint"; fi;


##### What is local testing?

   Local testing configuration is an easy way to emulate a complete TFC system (software and hardware) with just software, on a single computer. It is intended for developers and users who want to try out and study the system before buying additional computers and building the hardware data diode. **Note that the local testing configuration does not provide endpoint security.** However, under less serious threat model (i.e. when adversary is not assumed to be attempting remote exploitation), the local testing configuration can be used as an alternative  to Signal/Ricochet.

For a complete explanation on what the one-liner does, see [this](https://github.com/maqp/tfc/wiki/Installer-One-Liner) wiki article.


## 3. Installation process

The installer is fully automatic. For TCB (Source and Destination Computer) configurations, once everything has been downloaded from the network, the installer will turn down network interfaces for the system. TFC will notify the user about this and wait for the user to hit a key before continuing. The user can confirm the network goes down from the GNOME menu, where the network interface message `Wired Connected` disappears. To guarantee system stays offline, the user should disconnect the Ethernet cable (and USB-to-Ethernet adapter iff used) permanently at this point. The Relay, local testing, and developer installation configurations do not show this behavior as they are not supposed to be disconnected from the network.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/0.png)<br>
[Indication of disabled network interface](https://www.cs.helsinki.fi/u/oottela/wiki/installation/0.png)

----

For TCB and Relay configurations, the installer will prompt the user to insert the USB-to-serial/TTL adapter if they intend to use such for the computer. If the interface is not plugged at this point, serial permissions can not be set for the session, and the user must restart their computer before they can use their serial interfaces. Note that in the case of Tails Relay Program installer configuration, the user `amnesia` is already in the dialout group, thus no restart is required.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/1.png)<br>
[Indication of disabled network interface](https://www.cs.helsinki.fi/u/oottela/wiki/installation/1.png)

---

The installer will notify the user when the installation completes. The user can then close the installer by hitting any key.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/2.png)<br>
[Message about completed installation](https://www.cs.helsinki.fi/u/oottela/wiki/installation/2.png)
