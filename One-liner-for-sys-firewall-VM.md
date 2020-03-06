The `sys-firewall` VM's one-liner allows easy configuration of the iptables firewall's rules.

The one-liner is however hard to read and thus hard to audit:

    add () { sudo ${1}; echo "${1}" | sudo tee -a /rw/config/qubes-firewall-user-script;} && valid_ip () { local ip=$1; local ok=1; if [[ ${ip} =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then OIFS=$IFS; IFS='.'; ip=(${ip}); IFS=${OIFS}; [[ ${ip[0]} -le 255 && ${ip[1]} -le 255 && ${ip[2]} -le 255 && ${ip[3]} -le 255 ]]; ok=$?; fi; return ${ok}; } && prompt () { ips=$(zenity --forms --title="TFC" --text="Enter TFC VM IPs" --add-entry="Source" --add-entry="Networker" --add-entry="Destination"); s=$(echo ${ips} | awk -F "|" '{print $1}'); n=$(echo ${ips} | awk -F "|" '{print $2}'); d=$(echo ${ips} | awk -F "|" '{print $3}'); if valid_ip ${s} && valid_ip ${n} && valid_ip ${d}; then echo ${ips}; return; else zenity --info --title='TFC installer' --text='Error: Invalid IP'; prompt; fi; } && sudo cp /rw/config/qubes-firewall-user-script{,.backup."$(date +%Y-%m-%d-%H_%M_%S)"}; ips=$(prompt); src=$(echo ${ips} | awk -F "|" '{print $1}'); net=$(echo ${ips} | awk -F "|" '{print $2}'); dst=$(echo ${ips} | awk -F "|" '{print $3}'); add "iptables -t filter -P FORWARD DROP"; add "iptables -I FORWARD -d ${dst} -p all -j DROP"; add "iptables -I FORWARD -s ${dst} -p all -j DROP"; add "iptables -I FORWARD -d ${src} -p all -j DROP"; add "iptables -I FORWARD -s ${src} -p all -j DROP"; add "iptables -I FORWARD -s ${net} -d ${dst} -p udp --dport 2064 -j ACCEPT"; add "iptables -I FORWARD -s ${src} -d ${net} -p udp --dport 2063 -j ACCEPT";

The following dissection of the formatted version of the one-liner explains in detail what each command of the one-liner does.

```console

# Define a method called 'add' that adds an iptables rule and makes it persistent by writing it to the qubes-firewall-user-script file.
add () {
    sudo ${1}
    echo "${1}" | sudo tee -a /rw/config/qubes-firewall-user-script
}

# Validate IP-address. Explained in detail here: https://www.linuxjournal.com/content/validating-ip-address-bash-script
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

# Define function that asks for IP-addresses, validates them,
# and either returns three valid addresses or asks for new ones.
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
        # If validation fails, display error message and ask for new set of IP-addresses
        zenity --info --title='TFC installer' --text='Error: Invalid IP'
        prompt
    fi
}

# Create backup of persistent rules
sudo cp /rw/config/qubes-firewall-user-script{,.backup."$(date +%Y-%m-%d-%H_%M_%S)"}

# Get IP addresses from the user
ips=$(prompt)
src=$(echo ${ips} | awk -F "|" '{print $1}')
net=$(echo ${ips} | awk -F "|" '{print $2}')
dst=$(echo ${ips} | awk -F "|" '{print $3}')

# We now have IP-addresses, so we can apply iptables rules to sys-firewall VM

# Ensure by default forwarded packets are dropped
add "iptables -t filter -P FORWARD DROP"

# Since we are are inserting, the following firewall rules need to be read in reverse order, so start from the bottom:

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
