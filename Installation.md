## 0. Prepare hardware

Before you install TFC on TxM/RxM, make sure the devices have been stripped from all covert channels: 

* 3G/LTE/WIFI/Bluetooth network cards
* speakers (including the one in motherboard)
* microphones
* webcams (covering is enough)
* mechanical fans (if possible)
* vibration elements
* mechanical hard drives
* ROM-drives
* hardware LEDs (covering is enough)

Connect the computer to network with Ethernet cable; Use USB-to-Ethernet adapter if the computer has no Ethernet port. Make sure the Ubuntu 17.04 x64 installation is fresh and that full-disk-encryption (not just encryption of home directory) has been enabled.


## 1. Install TFC

TFC has three different installation configurations. The desired configuration is installed by executing one of the one-liners presented below. It is highly recommended that you obtain a trustworthy copy of the PGP public signature verification key's fingerprint before you execute the one-liner (or at least review what the installer script in GitHub does). The fingerprint is the root of trust for the entire project, and unless you can verify the PGP fingerprint, no assurance besides GitHub's TLS (which is [excellent](https://www.ssllabs.com/ssltest/analyze.html?d=github.com&s=192.30.255.112&hideResults=on) but not designed against nation state adversaries) can be provided.

* TxM/RxM on Ubuntu 17.04 (64-bit only)

      while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && gpg --keyserver pgp.mit.edu --recv A09C267DFAF98EBE11503718D26BABC80F8632F4 && wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q && gpg --verify install.sh{.asc,} && bash install.sh tcb

* NH on Ubuntu 17.04 64-bit / Tails 3.0+
    
      while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && gpg --keyserver pgp.mit.edu --recv A09C267DFAF98EBE11503718D26BABC80F8632F4 && wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q && gpg --verify install.sh{.asc,} && bash install.sh nh && sudo mv /etc/dbus-1/session.d/im.pidgin.purple.PurpleService.conf /etc/dbus-1/session.d/im.pidgin.purple.PurpleService.conf1 2>/dev/null

* Local testing (TxM+RxM+NH on single computer) on Ubuntu 17.04 (64-bit only)
    
      while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && gpg --keyserver pgp.mit.edu --recv A09C267DFAF98EBE11503718D26BABC80F8632F4 && wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q && gpg --verify install.sh{.asc,} && bash install.sh lt

#### Breakdown of the one-liner

Read this if you want further information about what the command does.

`while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done` allows user to enter the sudo password and wait until background installation processes of APT have completed before downloading the public key from network.

`&&` between each command means that the next command is executed only if running command did not encounter errors.

`gpg --keyserver pgp.mit.edu --recv A09C267DFAF98EBE11503718D26BABC80F8632F4` downloads ands imports the public signature verification key for TFC installer from PGP keyserver at pgp.mit.edu using `gpg`. Error is raised if key with matching fingerprint is not found.

`wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q` downloads the TFC installer `install.sh` and it's digital signature `install.sh.asc` from GitHub. `-q` means quiet mode. Error is raised if download fails.

`gpg --verify install.sh{.asc,}` verifies the installer using the digital signature and the imported signature verification key. Error is raised if installer is not authentic.

`bash install.sh lt` executes the installer for TFC using `bash`. The trailing `tcb`, `nh`, or `lt` is the installation configuration for TFC that is specified for the installer during launch.

In NH installation, `sudo mv /etc/dbus-1/im.pidgin.purple.PurpleService.conf /etc/dbus-1/im.pidgin.purple.PurpleService.conf1` is a workaround for [Tails blocking DBus for Pidgin](https://labs.riseup.net/code/issues/14612). `2>/dev/null` hides error messages displayed by Ubuntu (it doesn't have the policy file).

## 2. Installation process

The installer has been designed to offer maximum authentication with minimal user interaction.

For TxM/RxM configurations once everything has been downloaded from network, the installer will turn down network interfaces for the system. This will appear to user as `Disconnected - you are now offline` message in top right corner of Ubuntu. Disconnect the Ethernet cable at this point. NH and Local testing installation configurations do not show this warning and are not supposed to be disconnected.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/2_tcb_disconnected.png)

TxM/RxM and NH installations on Ubuntu require user to reboot the system so that user's access to dialout group and thus, serial devices becomes active. The default user in Tails 3 is already in dialout group, thus no restart is required.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/3_tcb_installed.png)

## 3. Launching TFC

TFC is launched from one of the launchers in dash / or in menu under `Internet` in Tails.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/5_desktop_icons.png)

`TFC-TxM`, `TFC-RxM` are for normal TCBs on Ubuntu, `TFC-NH` is for NH (Ubuntu and Tails). The `TFC-LR` is for local testing on Ubuntu. Dragging the `TFC-LR` desktop icon to launcher allows selection of different layouts by right-clicking the icon. 

`TFC-LR` and `TFC-RL` open the standard window:

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/6_LT-RL.png)

`TFC-DD-LR` and `TFC-DD-RL` run additional data diode socket simulators that display how data is carried between the devices:

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/7_LT-DD-RL2.png)