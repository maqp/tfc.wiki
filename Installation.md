Before you install TFC on TxM/RxM, make sure the devices have been stripped from all covert channels: 3G/LTE/WIFI/Bluetooth network cards, speakers (including the one in motherboard), microphones, webcams, mechanical fans (if possible), mechanical hard drives, ROM-drives, and that hardware LEDs are covered. Connect the computer to network with Ethernet cable; Use USB-to-Ethernet adapter if the computer has no Etherhet port. Make sure the Ubuntu/Mint installation is fresh and that full-disk-encryption (not just encryption of home directory) was enabled.

TFC is installed by executing one of the one-liners presented below. It is highly recommended that you obtain a trustworthy copy of the PGP public signature verification key's fingerprint before you execute the one-liner. The fingerprint is the root of trust for the entire project, and unless you can verify the PGP fingerprint, no assurance besides GitHub's TLS (which is excellent but not designed against nation state adversaries) can be provided. TFC has four different installation configurations

* TxM/RxM on Ubuntu/Mint (64-bit only)

      while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && gpg --keyserver pgp.mit.edu --recv A09C267DFAF98EBE11503718D26BABC80F8632F4 && wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q && gpg --verify install.sh{.asc,} && bash install.sh tcb

* NH on Ubuntu/Mint (64-bit only)
    
      while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && gpg --keyserver pgp.mit.edu --recv A09C267DFAF98EBE11503718D26BABC80F8632F4 && wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q && gpg --verify install.sh{.asc,} && bash install.sh nhu

* NH on Tails 3.0 and newer
    
      while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && gpg --keyserver pgp.mit.edu --recv A09C267DFAF98EBE11503718D26BABC80F8632F4 && wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q && gpg --verify install.sh{.asc,} && bash install.sh nht

* Local testing (TxM+RxM+NH on single computer) on Ubuntu/Mint (64-bit only)
    
      while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && gpg --keyserver pgp.mit.edu --recv A09C267DFAF98EBE11503718D26BABC80F8632F4 && wget https://raw.githubusercontent.com/maqp/tfc/master/install.sh{,.asc} -q && gpg --verify install.sh{.asc,} && bash install.sh lt

This one liner allows user to type sudo password before downloading anything (like the PGP key) from network. The `while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done` section checks and waits until APT releases lock before proceeding with key download. If the correct key was obtained, the one-liner will automatically download the installer and it's digital signature, and only if the signature verifies the installer is authentic, will the one-liner execute it with bash. The installer has been designed to offer maximum authentication with minimal user interaction.

For TxM/RxM configurations once everything has been downloaded from network, the installer will turn down network interfaces for the system. This will appear to user as `Disconnected - you are now offline` message in top right corner of Ubuntu. Disconnect the Ethernet cable at this point. NH and Local testing installation configurations do not show this warning and are not supposed to be disconnected.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/2_tcb_disconnected.png)

The installer will copy the icon and launchers to system files, so you can find the launchers by typing TFC to dash, or by scrolling through the menus for Internet/messaging/security applications if using different desktop environment.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/4_tcb_dash.png)

TxM/RxM and NH installations on Ubuntu require user to reboot the system so that user's access to dialout group and thus, serial devices becomes active. The default user in Tails 3 is already in dialout group, thus no restart is required.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/3_tcb_installed.png)

The local testing installation creates four launchers

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/5_lt_dash.png)

The TFC-LR and TFC-RL are for standard local testing with TxM, RxM and NH side programs.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/6_LT-RL.png)

The TFC-DD-LR and TFC-DD-RL run additional data diode socket simulators that display how data is carried between the devices.

![](https://cs.helsinki.fi/u/oottela/tfcwiki/install/7_LT-DD-RL2.png)