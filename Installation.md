This page contains important information about the race hazards present in installation. Make sure to read the page thoroughly before proceeding.

## Download installer

To download TFC installer, run

    wget https://raw.githubusercontent.com/maqp/tfc/master/setup.py


## Verify installer
When setup.py is run, it'll download the TFC PGP signature verification key and digital signature. User must themselves import the key, verify it's fingerprint, and finally, verify the installer using the signature. This is the only way to ensure setup.py was not compromised by a nation state with TLS-MITM. The root of trust is in having **prior knowledge** of the signing key's fingerprint. The fingerprint should be verified in face to face meeting with the developer, or via trustworthy Web-of-Trust. 

If user wishes to prioritize verification of installer over the race hazard of endpoint compromise, they must

Download the signature verification key

    wget https://cs.helsinki.fi/u/oottela/tfc-pubkey.asc

Download the digitally signed SHA256 hash of installer

    wget https://raw.githubusercontent.com/maqp/tfc/master/setup.py.asc

Import the signature verification key

    gpg --import tfc-pubkey.asc

Verify authenticity of signature verification key's fingerprint: View it with

    gpg --fingerprint TFC

If signature verification key's fingerprint matches the one user has prior knowledge about, hash is verified with

    gpg --verify setup.py.asc

The output should contain the following message

    gpg: Signature made <09/22/2016 00.32.21 EEST> using RSA key ID 5330514E
    gpg: Good signature from "Markus Ottela (TFC signing key) <oottela@cs.helsinki.fi>"

If the signature is good, verify the installer by comparing the hashes

    cat setup.py.asc
    sha256sum setup.py

This is not the ideal way to verify installer but it allows fully airgapped signing of setup.py.

## Launch installer
To launch interactive installer, run

    sudo python setup.py

Setup.py detects if OS is Raspbian or Ubuntu derivative, and allows user to choose between the four configurations. Tails live session is also recognized, and NH configuration will launch automatically: Do not run setup.py as sudo on Tails live. Unsupported operating systems exit the installer.

| Selection # | Raspbian |     Ubuntu    |
|:-----------:|:--------:|:-------------:|
|      1      |    TxM   |      TxM      |
|      2      |    RxM   |      RxM      |
|      3      |    NH    |       NH      |
|      4      |   HWRNG  | Local testing |


## Race hazard
As TFC is at it's most vulnerable state during installation, it's beneficial to speed up the setup procedure as much as possible. The fastest way to install TxM/RxM/HWRNG configuration is to automate installation process until the point where network interfaces can be automatically disabled. Automatic installation can be enabled with following commands:

  TxM:
  
    sudo echo && wget https://raw.githubusercontent.com/maqp/tfc/master/setup.py && sudo python setup.py 1

  RxM:
  
    sudo echo && wget https://raw.githubusercontent.com/maqp/tfc/master/setup.py && sudo python setup.py 2

  NH:
  
    sudo echo && wget https://raw.githubusercontent.com/maqp/tfc/master/setup.py && sudo python setup.py 3

  HWRNG (Raspbian) or Local testing (Ubuntu, has no end point security and thus race is lost regardless of speed)
  
    sudo echo && wget https://raw.githubusercontent.com/maqp/tfc/master/setup.py && sudo python setup.py 4

`sudo echo` allows user to enter sudo password before initializing race hazard that starts the second setup.py is being downloaded. While `sudo wget` would be equally fast, running wget as root is [not a good idea](https://www.cvedetails.com/vulnerability-list/vendor_id-72/product_id-332/GNU-Wget.html). setup.py should be run as sudo because that way it has the permission to run `sudo ifconfig # down` as subprocess for all network interfaces.

The race hazard means installer can not be verified before installation. The verification steps should be run immediately after the setup is complete. 


## TxM configuration

If TxM is installed without selection number as an argument, the installer will ask if user wishes to automatically disable all interfaces once all dependencies have been downloaded from network. If the selection number is provided as an argument, network will be killed automatically.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/1.png)

---

If user answered yes to previous question or ran setup with argument 1, setup.py will kill network interfaces as soon as dependencies have been downloaded. It then asks user to remove ethernet cables and to press `enter` to continue. If wireless network cards are still connected (**they should not**), they will be disabled as well.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/2.png)

---

Installer will then ask if user intends to use USB-to-serial adapter (answering `no` will use integrated serial interface instead).

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/3.png)

---

Next, the installer will prompt user to enter the account that will be added to dialout group. This allows TFC to operate serial interface without sudo permissions. Pressing enter will select the user in square brackets (the user running installer as sudo).

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/4.png)

---

Next, installer asks user if they will connect to Raspberry Pi that will be used to sample GPIO-HWRNG.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/5.png)

If user answers yes, TxM will search until it finds at least one wired ethernet adapter, and then asks user to manually input the correct one. This interface will then be assigned static IP 192.168.1.3. Pressing `Enter` will refresh the list of available interfaces. The name of interfaces look intimidating but tab-complete is supported and should make typing it trivial.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/6.png)

---

Finally, when the setup is complete, reboot TxM to make group permissions effective.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/7.png)

## RxM configuration

If RxM is installed without selection number as argument, the installer will ask if user wishes to automatically disable all interfaces once all dependencies have been downloaded from network. If the selection number is provided as an argument, network will be killed automatically.


![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/8.png)

---
If user answered yes to previous question or ran setup with argument 2, setup.py will kill network interfaces as soon as dependencies have been downloaded. It then asks user to remove ethernet cables and to press `enter` to continue. If wireless network cards are still connected (**they should not**), they will be disabled as well.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/9.png)

---

Installer will then ask if user intends to use USB-to-serial adapter (answering `no` will use integrated serial interface instead).

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/10.png)

---

Next, the installer will prompt user to enter the account that will be added to dialout group. This allows TFC to operate serial interface without sudo permissions. Pressing enter will select the user in square brackets (the user running installer as sudo).


![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/11.png)

---

Finally, when the setup is complete, reboot RxM to make group permissions effective.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/12.png)

---

## NH Configuration
The selection for NH on Tails live distro happens automatically. Launching installer with selection number 3 as parameter only skips interactive configuration selector:

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/13.png)

---

Once dependencies have been installed, installer asks about what type of serial interface is used to connect to TxM and RxM.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/14.png)

---

Next, the installer will prompt user to enter the account that will be added to dialout group. This allows TFC to operate serial interface without sudo permissions. Pressing enter will select the user in square brackets (the user running installer as sudo).


![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/15.png)

---

Finally, when the setup is complete, reboot NH make group permissions effective. **DO NOT REBOOT AFTER INSTALLING TAILS CONFIGURATION**

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/16.png)

---

## HWRNG configuration

The installation of HWRNG configuration is fully automatic. Raspbian is configured to use static IP `192.168.1.2` and the device will be rebooted. When Raspberry reboots, user must disconnect any wireless devices and connect the RPi to TxM device with ethernet cable directly (or via USB-to-ethernet adapter if needed).

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/17.png)

## Local testing configuration
The chances are you want to try out the features of TFC before you buy the hardware. This might make you a target and the adversary might try [transmitter-side compromise](https://github.com/maqp/tfc/wiki/Threat-model#1-keyplaintext-exfiltration-with-malware-installed-remotely-beforeduring-setup), that defeats the security provided by TFC's hardware layout. If you accept the risk, you can download and install all three TFC-programs on *buntu or Linux Mint by running following command in terminal.

    wget https://raw.githubusercontent.com/maqp/tfc/master/setup.py && sudo python setup.py 4

The argument 4 is the automatic installation of local testing configuration and requires no user interaction. If on the other hand user installs local test configuration from interactive menu, they will be asked to confirm security warning about configuration insecurity.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/18.png)


---

The installer will then ask if user intends to load entropy from Raspberry Pi with GPIO HWRNG, over SSH.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/19.png)


---

If user answered yes to previous question, user is then asked if they wish to configure IP address and SSH user account for login (password is asked during first login).

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/20.png)

---

Once the installation is complete, following message is displayed:

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/21.png)

---

Navigate into the TFC's directory and launch TFC programs in Terminator by double-clicking on TFC or TFC DD launcher. The difference between the two is, TFC DD features data diode simulators that act as socket proxies. Their purpose is to graphically demonstrate when information passes through data diode between the programs running on different computers. Note that the animations deliberately slow down TFC so user can better grasp how the system works.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/22.png)