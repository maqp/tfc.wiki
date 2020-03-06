### Overview

The TFC installer script can be used to both install TFC on its dedicated VMs, and to configure the firewalls of said VMs, with ease. Unfortunately, the Qubes `sys-firewall` VM does not allow Torifying the download of the installer script. Thus, such a method would unnecessarily deanonymize the user.

The current best solution is to copy the entire firewall configuration script from the GitHub Wiki article on installation, to the `sys-firewall` VM's terminal, by using Qubes' [inter-VM clipboard](https://www.qubes-os.org/doc/copy-paste/) feature. This way, if the Wiki-article containing the one-liner is opened using Tor Browser running on the Whonix VM, the `sys-firewall` VM can be configured anonymously.

In theory the Wiki article could contain only the `iptables` edit commands, but as the order of the rules matters and typos can really damage the security of the endpoint, it's better to do majority of the work for the user, including IP-address validation. This unfortunately means a more complicated and harder-to-read one-liner:

    add () { sudo ${1}; echo "${1}" | sudo tee -a /rw/config/qubes-firewall-user-script;} && valid_ip () { local ip=$1; local ok=1; if [[ ${ip} =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then OIFS=$IFS; IFS='.'; ip=(${ip}); IFS=${OIFS}; [[ ${ip[0]} -le 255 && ${ip[1]} -le 255 && ${ip[2]} -le 255 && ${ip[3]} -le 255 ]]; ok=$?; fi; return ${ok}; } && prompt () { ips=$(zenity --forms --title="TFC" --text="Enter TFC VM IPs" --add-entry="Source" --add-entry="Networker" --add-entry="Destination"); s=$(echo ${ips} | awk -F "|" '{print $1}'); n=$(echo ${ips} | awk -F "|" '{print $2}'); d=$(echo ${ips} | awk -F "|" '{print $3}'); if valid_ip ${s} && valid_ip ${n} && valid_ip ${d}; then echo ${ips}; return; else zenity --info --title='TFC installer' --text='Error: Invalid IP'; prompt; fi; } && sudo cp /rw/config/qubes-firewall-user-script{,.backup."$(date +%Y-%m-%d-%H_%M_%S)"}; ips=$(prompt); src=$(echo ${ips} | awk -F "|" '{print $1}'); net=$(echo ${ips} | awk -F "|" '{print $2}'); dst=$(echo ${ips} | awk -F "|" '{print $3}'); add "iptables -t filter -P FORWARD DROP"; add "iptables -I FORWARD -d ${dst} -p all -j DROP"; add "iptables -I FORWARD -s ${dst} -p all -j DROP"; add "iptables -I FORWARD -d ${src} -p all -j DROP"; add "iptables -I FORWARD -s ${src} -p all -j DROP"; add "iptables -I FORWARD -s ${net} -d ${dst} -p udp --dport 2064 -j ACCEPT"; add "iptables -I FORWARD -s ${src} -d ${net} -p udp --dport 2063 -j ACCEPT";

The users who want to understand what the one-liner does before running it, should refer to the dissection below.

---

### One-liner dissection

1. Define a function called `add` that adds an `iptables` firewall rule, and makes it persistent by writing it to `sys-firewall` VMs' configuration file `/rw/config/qubes-firewall-user-script`.

```console

add () {
    sudo ${1}
    echo "${1}" | sudo tee -a /rw/config/qubes-firewall-user-script
}
```

2. Define a function called `valid_ip` that checks that an IP-address is valid. This function is explained in detail [here](https://www.linuxjournal.com/content/validating-ip-address-bash-script).

```console

valid_ip () {
    local ip=$1
    local ok=1
    if [[ ${ip} =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then
        OIFS=$IFS
        IFS='.'
        ip=(${ip})
        IFS=${OIFS}
        [[ ${ip[0]} -le 255 && ${ip[1]} -le 255 && ${ip[2]} -le 255 && ${ip[3]} -le 255 ]]
        ok=$?
    fi
    return ${ok}
}
```

3. Define a function called `prompt` that asks for IP-addresses, validates them, and either returns three valid addresses or asks for new ones.

```console
prompt () {
    # Prompt IP-addresses from user.
    ips=$(zenity --forms --title="TFC" --text="Enter TFC VM IPs" --add-entry="Source" --add-entry="Networker" --add-entry="Destination")

    # Parse '|'-separated IP-addresses from zenity to individual variables [s]ource, [n]etworker, and [d]estination.
    s=$(echo ${ips} | awk -F "|" '{print $1}')
    n=$(echo ${ips} | awk -F "|" '{print $2}')
    d=$(echo ${ips} | awk -F "|" '{print $3}')

    # Validate the IP-addresses.
    if valid_ip ${s} && valid_ip ${n} && valid_ip ${d}; then
        # Deliver IP-addresses via STDOUT and return
        echo ${ips}
        return
    else
        # If validation fails, display error message and ask for a new set of IP-addresses
        zenity --info --title='TFC installer' --text='Error: Invalid IP'
        prompt
    fi
}
```

4. Create a backup of the current persistent firewall rules.

``` console

sudo cp /rw/config/qubes-firewall-user-script{,.backup."$(date +%Y-%m-%d-%H_%M_%S)"}
```

5. Get TFC VMs' IP addresses from the user.

``` console
ips=$(prompt)
src=$(echo ${ips} | awk -F "|" '{print $1}')
net=$(echo ${ips} | awk -F "|" '{print $2}')
dst=$(echo ${ips} | awk -F "|" '{print $3}')
```


6. Ensure that the default policy for forwarded packets is to block them.

``` console
add "iptables -t filter -P FORWARD DROP"
```

7. Use the IP-addresses to set new `iptables` rules to the `sys-firewall` VM.

Since we are are inserting, the following firewall rules need to 
be read in the reverse order.

``` console
# 6. If packet to Destination VM hasn't been accepted yet, drop it.
add "iptables -I FORWARD -d ${dst} -p all -j DROP"

# 5. Drop all packets from Destination VM
add "iptables -I FORWARD -s ${dst} -p all -j DROP"

# 4. Drop all packets to Source VM
add "iptables -I FORWARD -d ${src} -p all -j DROP"

# 3. If packet from Source VM hasn't been accepted yet, drop it.
add "iptables -I FORWARD -s ${src} -p all -j DROP"

# 2. Accept UDP packets from Networker VM to Destination VM's port 2064
add "iptables -I FORWARD -s ${net} -d ${dst} -p udp --dport 2064 -j ACCEPT"

# 1. Accept UDP packets from Source VM to Networker VM's port 2063
add "iptables -I FORWARD -s ${src} -d ${net} -p udp --dport 2063 -j ACCEPT"
```

