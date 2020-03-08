## Installation process overview

When obtaining software online, there is usually a long and complicated PGP verification process where the user needs to import keys, verify key fingerprints, download the software and its detached signature, verify the software with the signature, and then install the software if everything was okay.

TFC is installed with a one-liner, a kind of mini-program, that does all the complex steps above. It does everything except one thing: The signature verification key's SHA-256 fingerprint `33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69` used in the one-liner must be compared with a copy obtained from a trustworthy source, before executing the one-liner. The fingerprint is the root of trust for the entire project.

If the user does not have a way to verify the fingerprint, they should at least write it down for [TOFU](https://en.wikipedia.org/wiki/User:Dotdotike/Trust_Upon_First_Use), meaning they will detect an attack if the key fingerprint changes prematurely. The current signature verification key expires on `Jan 31, 2022`. Users are also protected by GitHub's TLS (which is [excellent](https://www.ssllabs.com/ssltest/analyze.html?d=github.com&s=192.30.255.112&hideResults=on) but not designed against nation-state actors).

For a complete explanation on what the one-liner does, see [this](https://github.com/maqp/tfc/wiki/Installer-One-Liner) wiki article.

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

The computer should be connected to the network with an Ethernet cable; If the computer has no Ethernet port, a USB-to-Ethernet adapter should be used. The OS installation must be fresh, and full-disk-encryption (not just encryption of home directory) must be enabled during installation.

## 1. Preparation of OS

<details>
  <summary><b>Debian 10 (add sudo privileges)</b> </summary>

If you're installing TFC on Debian, make sure the user has sudo privileges.

    $ su -
    # usermod -aG sudo <username>
    # reboot

After reboot, the user should be able to sudo. You can test this by running e.g.

    $ sudo echo test

If the the message `test` is echoed after you enter password, you now have sudo privileges.
</details>

<details>
  <summary><b>All (Update packages)</b> </summary>

**For Qubes**, you should [update](https://www.qubes-os.org/doc/updating-qubes-os/) both [Dom0](https://www.qubes-os.org/doc/software-update-dom0/) and all [Template VMs](https://www.qubes-os.org/doc/software-update-domu/#updating-software-in-templatevms) before installing TFC.

**For all other operation systems**, it's highly recommended you update the OS before installing TFC with

    $ sudo apt update && sudo apt upgrade -y

This prevents the installer from failing due to background update process with the following message:

    E: Could not get lock /var/lib/dpkg/lock-frontend - open (11: Resource temporarily unavailable)
    E: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), is another process using it?
</details>


<details>
  <summary><b>Enable Wayland</b></summary>

**Warning!** The X11 window manager [does not protect](https://theinvisiblethings.blogspot.com/2011/04/linux-security-circus-on-gui-isolation.html) inputs to e.g. TFC Transmitter Program from other user-level applications running in the background. Use of [Wayland is thus necessary](https://wiki.debian.org/Wayland).
</details>

---

## 2. Select configuration specific instructions

<details>
  <summary><b>Hardware-isolated configuration</b> </summary>

The `hardware-isolated configuration` should be selected when the communication must stay secure even if an organized crime group or nation state actor tried to remotely hack the devices of the user to steal the keys and messages from the endpoints. See full threat model [here](https://github.com/maqp/tfc/wiki/Threat-model#hardware-isolated-configuration).

### 3. Execute following one-liner in the terminal:

* Source/Destination Computer (Debian 10 / PureOS 9 / *buntu 19.10 / LMDE 4)

      c='tcb'; f='33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69'; p='pubkey.asc'; i='install.sh'; s=$i.asc; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && sudo torsocks apt install wget -y && cd $HOME && torsocks wget https://raw.githubusercontent.com/maqp/tfc/master/{$p,$i,$s} -q && sudo mv -f {$p,$i,$s} /opt/ && cd /opt/ && sudo chmod 644 {$p,$i,$s} && sudo chown root {$p,$i,$s} && if sha256sum $p | grep -Eo '^\w+' | cmp -s <(echo $f); then gpg --import $p && gpg --verify $s $i && bash $i $c; else echo "ERROR: $p has invalid SHA256 fingerprint"; fi;

* Networked Computer (Debian 10 / PureOS 9 / *buntu 19.10 / LMDE 4)

      c='relay'; f='33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69'; p='pubkey.asc'; i='install.sh'; s=$i.asc; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && sudo torsocks apt install wget -y && cd $HOME && torsocks wget https://raw.githubusercontent.com/maqp/tfc/master/{$p,$i,$s} -q && sudo mv -f {$p,$i,$s} /opt/ && cd /opt/ && sudo chmod 644 {$p,$i,$s} && sudo chown root {$p,$i,$s} && if sha256sum $p | grep -Eo '^\w+' | cmp -s <(echo $f); then gpg --import $p && gpg --verify $s $i && bash $i $c; else echo "ERROR: $p has invalid SHA256 fingerprint"; fi;

* Networked Computer (Tails 4.0)

      c='tails'; f='33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69'; p='pubkey.asc'; i='install.sh'; s=$i.asc; cd $HOME && torsocks wget https://raw.githubusercontent.com/maqp/tfc/master/{$p,$i,$s} -q && sudo mv -f {$p,$i,$s} /opt/ && cd /opt/ && sudo chmod 644 {$p,$i,$s} && sudo chown root {$p,$i,$s} && if sha256sum $p | grep -Eo '^\w+' | cmp -s <(echo $f); then gpg --import $p && gpg --verify $s $i && bash $i $c; else echo "ERROR: $p has invalid SHA256 fingerprint"; fi;

The installer is fully automatic. For TCB (Source and Destination Computer) configurations, once everything has been downloaded from the network, the installer will turn down the network interfaces of the system. TFC will notify the user about this and wait for the user to hit a key before continuing. The user can confirm their network connection goes down from the GNOME menu, where the network interface message `Wired Connected` disappears. To guarantee the system stays offline, the user should disconnect the Ethernet cable permanently at this point. Other installation configurations do not show this behavior as they are not supposed to be disconnected from the network.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/0.png)<br>
[Indication of disabled network interface](https://www.cs.helsinki.fi/u/oottela/wiki/installation/0.png)

----

For TCB and Relay configurations, the installer will prompt the user to insert the USB-to-serial/TTL adapter if they intend to use such for the computer. If the interface is not plugged at this point, serial permissions can not be set for the session, and the user must restart their computer before they can use their serial port. Note that in the case of Tails configuration, the user is already in the dialout group, thus no restart is required.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/1.png)<br>
[Indication of disabled network interface](https://www.cs.helsinki.fi/u/oottela/wiki/installation/1.png)

---

The installer will notify the user when the installation completes. The user can then close the installer by hitting any key.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/2.png)<br>
[Message about completed installation](https://www.cs.helsinki.fi/u/oottela/wiki/installation/2.png)

### 4. Launch Transmitter / Receiver / Relay Program

In the case of TCB configurations, TFC is launched from the `TFC-Transmitter` and `TFC-Receiver` launcher which is found in the OS specific app search system, or under the `Internet`, `Messaging`, or `Security` submenu of the OS's Applications menu.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/launchers_tcb.png)<br>
[Transmitter and Receiver Program launchers](https://www.cs.helsinki.fi/u/oottela/wiki/installation/launchers_tcb.png)

The launcher for Relay Program for Networked Computer is found the same way.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/launcher_relay.png)<br>
[Relay Program launcher](https://www.cs.helsinki.fi/u/oottela/wiki/installation/launcher_relay.png)


</details>

<details>
  <summary><b>Qubes-isolated configuration</b> </summary>

Running TFC on [Qubes](https://www.qubes-os.org/) allows [Xen hypervisor](https://xenproject.org/) based isolation for the TCBs. In `Qubes-isolated configuration`, each TFC program runs on a dedicated Debian 10 virtual machine (VM) called a Qube. The isolation from network and unidirectionality of UDP transmissions between the VMs are enforced with strict [iptables firewall](https://www.qubes-os.org/doc/firewall/) rules. In addition to Source, Destination, and Networker VMs' firewall rules, TFC uses Qubes' `sys-firewall` VM to enforce unidirectional forwarding between the VMs and to block other network connections to/from these VMs.

The `Qubes-isolated configuration` adds **some** protection against remote key/plaintext compromise. It is not (and will never be) as secure as the `hardware-isolated configuration`: If the Networked VM running the Relay Program and the hypervisor are compromised with a chain of exploits where one allows VM escape, the endpoint security Qubes provides will fail catastrophically. However, architecture-wise, the `Qubes-isolated configuration` is still much, much more secure than e.g. the `local testing configuration`, or any other E2EE messaging app on a single networked OS, whether that OS is running as host or in a Qubes VM.

The `Qubes-isolated configuration` should thus be used when the adversary is assumed to be in possession of some exploits, but not in possession of rare Xen VM escape exploits and the know-how on how to chain the two. 

To get started, [download](https://www.qubes-os.org/downloads/#qubes-release-4-0-3) the Qubes OS 4.0.3 ISO file, [authenticate](https://www.qubes-os.org/security/verifying-signatures/) it, and [install](https://www.qubes-os.org/doc/installation-guide/) Qubes on your computer. 

### 3. Update QubesOS

[Update](https://www.qubes-os.org/doc/updating-qubes-os/) the [dom0](https://www.qubes-os.org/doc/software-update-dom0/) system, and both the `debian-10` and the `fedora-30` [Template VM](https://www.qubes-os.org/doc/software-update-domu/#updating-software-in-templatevms) before installing TFC. 

This can be done by opening the `Qube Manager` by navigating to `Applications menu` > `System Tools` > `Qube Manager`...

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/2_qube_manager_location.png)
[Qube Manager location](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/2_qube_manager_location.png)

...and by right-clicking the `dom0`, `debian-10` Template VM, and the `fedora-30` Template VM, and by selecting `Update qube` from the context menu:

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/3_dom0_update_via_qube_manager.png)
[Qube Manager location](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/3_dom0_update_via_qube_manager.png)


![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/2_qube_manager_location.png)
[Qube Manager location](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/2_qube_manager_location.png)


### 4. Create TFC VMs

The VMs can be created by clicking on the `Applications` button (Qubes OS logo on the top-left corner of the screen), and by clicking the `Create Qubes VM` from the drop-down menu. 

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/23_create_qubes_vm_location.png)
[Creating new Qubes VMs](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/23_create_qubes_vm_location.png)

Create following VMs for TFC. It's highly recommend to follow the order below so that the local IP-addresses are assigned in ascending order.

<details>
  <summary><b>Standalone Source Computer VM</b> </summary>

1. **Name**: TFC-Source
2. **Label color**: blue
3. **Type**: Standalone qube copied from a template
4. **Template**: debian-10
5. **Networking**: sys-firewall

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/24_vm_parameters_source.png)

[TFC-Source VM creation](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/24_vm_parameters_source.png)

</details>

<details>
  <summary><b>Standalone Networked Computer VM</b> </summary>

1. **Name**: TFC-Networker
2. **Label color**: red
3. **Type**: Standalone qube copied from a template
4. **Template**: debian-10
5. **Networking**: sys-firewall

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/25_vm_parameters_networker.png)

[TFC-Networker VM creation](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/25_vm_parameters_networker.png)

</details>


<details>
  <summary><b>Standalone Destination Computer VM</b> </summary>

1. **Name**: TFC-Destination
2. **Label color**: yellow
3. **Type**: Standalone qube copied from a template
4. **Template**: debian-10
5. **Networking**: sys-firewall

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/26_vm_parameters_destination.png)

[TFC-Destination VM creation](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/26_vm_parameters_destination.png)

</details>

Advanced users should increase the amount of RAM and the number of available threads (`VCPUs no.`) for the Source and Destination VMs to allocate more resources for the Argon2 key derivation.

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/28_qube_memory_parameters.png)
[VM Memory/CPU settings](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/28_qube_memory_parameters.png)


### 5. Open the TFC wiki page anonymously
5.1. Launch the Tor Browser by navigating to `Applications` > `Domain: anon-whonix` > `anon-whonix: Tor Browser (AnonDist)`.

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/29_launch_tor_browser.png)
[Launching Tor Browser on Whonix domain](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/29_launch_tor_browser.png)

5.2. Navigate to this very page (https://github.com/maqp/tfc/wiki/Installation) using the Tor Browser

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/30_navigate_to_tfc_wiki.png)
[TFC installer page open in Tor Browser](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/30_navigate_to_tfc_wiki.png)

### 6. Run the TFC installer one-liner in the TFC VM terminals
6.1. From the `Applications` menu, click on the `Terminal` under each TFC VM

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/31_tfc_source_terminal_location.png)
[Launching TFC VM's terminal](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/31_tfc_source_terminal_location.png)

6.2. [Copy and paste](https://www.qubes-os.org/doc/copy-paste/) the correct one-liner (below) from the Tor Browser window into the Terminal of the correct VM.

* Source Computer VM

      c='qsrc'; f='33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69'; p='pubkey.asc'; i='install.sh'; s=$i.asc; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && cd $HOME && torsocks wget https://raw.githubusercontent.com/maqp/tfc/master/{$p,$i,$s} -q && sudo mv -f {$p,$i,$s} /opt/ && cd /opt/ && sudo chmod 644 {$p,$i,$s} && sudo chown root {$p,$i,$s} && if sha256sum $p | grep -Eo '^\w+' | cmp -s <(echo $f); then gpg --import $p && gpg --verify $s $i && bash $i $c; else echo "ERROR: $p has invalid SHA256 fingerprint"; fi;

* Networked Computer VM

      c='qnet'; f='33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69'; p='pubkey.asc'; i='install.sh'; s=$i.asc; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && cd $HOME && torsocks wget https://raw.githubusercontent.com/maqp/tfc/master/{$p,$i,$s} -q && sudo mv -f {$p,$i,$s} /opt/ && cd /opt/ && sudo chmod 644 {$p,$i,$s} && sudo chown root {$p,$i,$s} && if sha256sum $p | grep -Eo '^\w+' | cmp -s <(echo $f); then gpg --import $p && gpg --verify $s $i && bash $i $c; else echo "ERROR: $p has invalid SHA256 fingerprint"; fi;


* Destination Computer VM

      c='qdst'; f='33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69'; p='pubkey.asc'; i='install.sh'; s=$i.asc; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && cd $HOME && torsocks wget https://raw.githubusercontent.com/maqp/tfc/master/{$p,$i,$s} -q && sudo mv -f {$p,$i,$s} /opt/ && cd /opt/ && sudo chmod 644 {$p,$i,$s} && sudo chown root {$p,$i,$s} && if sha256sum $p | grep -Eo '^\w+' | cmp -s <(echo $f); then gpg --import $p && gpg --verify $s $i && bash $i $c; else echo "ERROR: $p has invalid SHA256 fingerprint"; fi;

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/36_copied_tfc_installation_commands.png)
[Installer one-liners copied to TFC VMs](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/36_copied_tfc_installation_commands.png)


### 7. Open the Qube Manager 
While TFC is being installed on the three VMs, open the `Qube Manager` by navigating to `Applications menu` > `System Tools` > `Qube Manager`

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/2_qube_manager_location.png)
[Qube Manager location](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/2_qube_manager_location.png)


### 8. Make note of the TFC VMs' local IP-addresses
Each VM's local IP-address can be seen in the `IP` column of the `Qube Manager`. They are most likely three consequtive addresses, e.g.

    TFC-Source      10.137.0.17
    TFC-Networker   10.137.0.18
    TFC-Destination 10.137.0.19

The IP-addresses will be needed in the next step.

**Tip**: The search box in the top bar of the `Qube Manager` allows filtering VMs by name.

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/37_qube_manager_filtered_tfc_vm_ip_addresses.png)
[Qube Manager filtered to show only TFC VMs](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/37_qube_manager_filtered_tfc_vm_ip_addresses.png)


### 9. Enter TFC VM IP-addresses
Each TFC installer will pop a GUI-prompt that asks for the local IP-addresses of the TFC VM(s) it is connected to. Entering the IP-address (obtained in the previous step) allows the installer to automatically configure the internal firewall of the VM.

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/41_tfc_vm_ip_address_prompts_filled.png)
[TFC installer IP-address prompts](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/41_tfc_vm_ip_address_prompts_filled.png)

The rest of the installation is fully automatic and the installer will notify the user when the installation completes. The user can then close the installer by hitting any key when the VM is focused.

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/43_completed_tfc_vm_installations.png)
[Completed TFC installers](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/43_completed_tfc_vm_installations.png)


### 10. Configure the sys-firewall VM
**Warning! Do not proceed to this step until all installers have completed successfully.**

The TFC installers have automatically edited the firewall settings they can. However, they do not touch the `sys-firewall` VM. This must be done manually by opening the `sys-firewall` VM's terminal...

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/44_sys_firewall_terminal_location.png)
[The sys-firewall terminal location](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/44_sys_firewall_terminal_location.png)

...and by executing the following one-liner in it:

    add () { sudo ${1}; echo "${1}" | sudo tee -a /rw/config/qubes-firewall-user-script;} && valid_ip () { local ip=$1; local ok=1; if [[ ${ip} =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then OIFS=$IFS; IFS='.'; ip=(${ip}); IFS=${OIFS}; [[ ${ip[0]} -le 255 && ${ip[1]} -le 255 && ${ip[2]} -le 255 && ${ip[3]} -le 255 ]]; ok=$?; fi; return ${ok}; } && prompt () { ips=$(zenity --forms --title="TFC" --text="Enter TFC VM IPs" --add-entry="Source" --add-entry="Networker" --add-entry="Destination"); s=$(echo ${ips} | awk -F "|" '{print $1}'); n=$(echo ${ips} | awk -F "|" '{print $2}'); d=$(echo ${ips} | awk -F "|" '{print $3}'); if valid_ip ${s} && valid_ip ${n} && valid_ip ${d}; then echo ${ips}; return; else zenity --info --title='TFC installer' --text='Error: Invalid IP'; prompt; fi; } && sudo cp /rw/config/qubes-firewall-user-script{,.backup."$(date +%Y-%m-%d-%H_%M_%S)"}; ips=$(prompt); src=$(echo ${ips} | awk -F "|" '{print $1}'); net=$(echo ${ips} | awk -F "|" '{print $2}'); dst=$(echo ${ips} | awk -F "|" '{print $3}'); add "iptables -t filter -P FORWARD DROP"; add "iptables -I FORWARD -d ${dst} -p all -j DROP"; add "iptables -I FORWARD -s ${dst} -p all -j DROP"; add "iptables -I FORWARD -d ${src} -p all -j DROP"; add "iptables -I FORWARD -s ${src} -p all -j DROP"; add "iptables -I FORWARD -s ${net} -d ${dst} -p udp --dport 2064 -j ACCEPT"; add "iptables -I FORWARD -s ${src} -d ${net} -p udp --dport 2063 -j ACCEPT";

This one-liner opens a [zenity](https://en.wikipedia.org/wiki/Zenity) prompt that prompts for the IP-addresses of the three VMs. It validates the IPs and if they're OK, uses the IP-addresses to configure the firewall that isolates the Source and Destination VM from the Internet, and that allows the Source VM to send packets to the Networker VM and the Networker VM to send packets to the Destination VM. The one-liner also creates a backup of the original firewall script in case something goes wrong. For a more detailed dissection of the one-liner, see [this](https://github.com/maqp/tfc/wiki/One-liner-for-sys-firewall-VM) article.

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/47_firewall_ip_prompt_filled.png)
[Firewall VM configuration prompt](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/47_firewall_ip_prompt_filled.png)


### 11. Setup TFC Launchers

11.1. open the `Dom0 terminal` from the `Applications` menu...

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/49_dom0_launch_terminal.png)

[Dom0 terminal location](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/49_dom0_launch_terminal.png)

11.2. ...and enter the following commands

    qvm-sync-appmenus TFC-Source
    qvm-sync-appmenus TFC-Networker
    qvm-sync-appmenus TFC-Destination

**Tip:** You can chain these commands by adding a semicolon (`;`) after each command.

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/50_dom0_qvm_sync_appmenu_commands_chained.png)
[Qubes application menu sync commands chained](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/50_dom0_qvm_sync_appmenu_commands_chained.png)

11.3. In the `Qube Manager`, right-click each TFC VM and select `Qube Settings`

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/52_qube_setting_location.png)
[Qube settings location](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/52_qube_setting_location.png)

11.4. In the settings panel, go to the `Applications` tab, select the TFC application, and press the `>` button to add TFC to the `Selected` applications.

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/53_qube_settings_add_launcher.png)
[Adding TFC to the application menu of its VM](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/53_qube_settings_add_launcher.png)


### 12. Launch TFC
TFC can now by launched from the dedicated launcher under each TFC VM in the Qubes' `Applications` menu.

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/54_tfc_launcher_gui.png)
[TFC's VM specific launcher](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/54_tfc_launcher_gui.png)

TFC can alternatively be launched by entering

* `tfc-transmitter` into the `TFC-Source` VM's terminal
* `tfc-receiver`    into the `TFC-Destination` VM's terminal
* `tfc-relay`       into the `TFC-Networker` VM's terminal

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/55_tfc_launcher_terminal.png)
[Launching TFC application from VM's terminal](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/55_tfc_launcher_terminal.png)

### 13. Create master passwords and proceed with the use

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/56_launched_tfc_applications.png)
[TFC applications running on their dedicated VMs](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/56_launched_tfc_applications.png)

**Tip**: During the use, you can save time and effort by using the Qubes' 
[inter-VM clipboard](https://www.qubes-os.org/doc/copy-paste/) 
feature to copy values -- that you'd normally need to type by hand -- across VMs in a reasonably secure way:

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/57_local_key_copied.png)
[Copied local key decryption key](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/57_local_key_copied.png)

![](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/58_local_key_pasted.png)
[Pasted local key decryption key](https://www.cs.helsinki.fi/u/oottela/wiki/qubes/58_local_key_pasted.png)

To stay safe, pay attention to the message on the amount of data copied to the the clipboard. It should say

* 51 bytes for local key decryption key, or
* 56 bytes for TFC accounts, or
* 84 bytes for TFC X448 public keys

This is very important, because if malware would try to jump over the isolation, it is very likely the clipboard would contain different amount of data to fit some malicious payload.

---

Use of TFC is quite straightforward, but if you need further assistance, please refer to the `How to use` articles in the [TFC Wiki](https://github.com/maqp/tfc/wiki). Again, for the sake of privacy, it's best to access the wiki only using the Whonix VM's Tor Browser.
</details>

<details>
  <summary><b>Local testing configuration</b> </summary>

The `local testing configuration` is an easy way to emulate a complete TFC system (software and hardware) with just software, on a single Linux OS like Debian/PureOS/Ubuntu/LMDE. It is only intended for users who want to try out the features and study the system before buying additional computers and building the data diode (or before installing Qubes for the related TFC configuration). 

**Warning! The local testing configuration does not provide endpoint security.**


If however, the threat model does not include a scenario where someone is going to try to remotely hack the user, the `local testing configuration` still offers superior protection against adversaries in the network who would try to observe content and/or metadata of users' communication. The `local testing configuration` is thus an alternative to normal end-to-end encrypted apps like Signal (that does not anonymize the user with Tor by default), and Ricochet (that uses older generation Onion Services) under similar threat model.

### 3. Execute the following one-liner in the terminal:

* `Local testing configuration` (Debian 10 / PureOS 9 / *buntu 19.10 / LMDE 4)

      c='local'; f='33ddcdda770e080f9a511884a3c18c138cc9b5fbb2dac1d64c6e3a36599bac69'; p='pubkey.asc'; i='install.sh'; s=$i.asc; while sudo fuser /var/lib/dpkg/lock >/dev/null 2>&1; do sleep .5; echo -ne "\rAPT is busy"; done && sudo apt update && sudo apt install tor -y && sudo torsocks apt install wget -y && cd $HOME && torsocks wget https://raw.githubusercontent.com/maqp/tfc/master/{$p,$i,$s} -q && sudo mv -f {$p,$i,$s} /opt/ && cd /opt/ && sudo chmod 644 {$p,$i,$s} && sudo chown root {$p,$i,$s} && if sha256sum $p | grep -Eo '^\w+' | cmp -s <(echo $f); then gpg --import $p && gpg --verify $s $i && bash $i $c; else echo "ERROR: $p has invalid SHA256 fingerprint"; fi;

The installer is fully automatic and will notify the user when the installation completes. The user can then close the installer by hitting any key.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/2.png)<br>
[Message about completed installation](https://www.cs.helsinki.fi/u/oottela/wiki/installation/2.png)

### 4. Launch the Local testing configuration

The `local testing configuration` is launched with the `TFC-Local-Testing` launcher which is found in the OS specific app search system, or under the `Internet`, `Messaging`, or `Security` submenu of the OS's Applications menu.

![](https://www.cs.helsinki.fi/u/oottela/wiki/installation/launcher_local_test.png)<br>
[Local Testing configuration launcher](https://www.cs.helsinki.fi/u/oottela/wiki/installation/launcher_local_test.png)


### Local testing launcher layouts

Right-clicking the `TFC-Local-Test` launcher allows selection of different local testing layouts:
 
![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/1_1.png)<br>
[Right-clicking the TFC-LR allows layout selection](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/1_1.png)

#### The default layout

The default layout is `TFC-Local-Test-LR` that has the Transmitter and Receiver Programs on the left side of the Relay Program. The layout of `TFC-Local-Test-RL` is vice versa. These layouts can be used to simulate mirrored hardware setups similar to those in TFC's README rendering.

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2_1.png)<br>
[Default layout for local testing](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2_1.png)

The default local testing layout runs the three main programs that normally run on three separate computers, inside Terminator, a tiling terminal emulator. 

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2_2.png)<br>
[Comparison between normal operation and default local testing layout](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/2_2.png)

#### Data diode simulator layout

The `TFC-Local-Test-DD-LR` and `TFC-Local-Test-DD-RL` layouts run like the default layout, with the exception two additional programs called `data diode simulators` are launched. These two programs simulate and visualize data transmission through the data diode from the Source Computer to the Networked Computer, and from the Networked Computer to the Destination Computer. The tiling terminal emulator places the data diode simulators between Transmitter and Relay Program, and between Relay and Receiver Program. It automatically orients the direction of data diode simulator's Tx and Rx end depending on whether the user chooses the `LR` or `RL` configuration. The data diode simulators do not provide any of the endpoint security guarantees the hardware data diodes do.

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3_1.png)<br>
[Layout for local testing with data diode simulators](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3_1.png)

![](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3_2.png)<br>
[Comparison between normal operation and local testing layout with data diode simulators](https://cs.helsinki.fi/u/oottela/wiki/how_to_use/launch/3_2.png)

</details>