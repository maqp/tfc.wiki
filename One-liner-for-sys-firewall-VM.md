Configuring the Qubes `sys-firewall` VM with an installer script like the normal VMs is problematic, because `sys-firewall` does not allow routing connections via Tor with `torsocks`/`torify` applications. While smaller one-liner could be used to download the TFC installer script without anonymity, mandating use of such mechanism would break the anonymity of everyone who installs TFC on Qubes.

The current best solution for this is to copy the entire firewall configuration script from GitHub across VMs. This allows executing the commands anonymously when the one-liner is obtained from the TFC Wiki article using Tor Browser running in the Whonix VM.

In theory we could give the user the `iptables` edit commands directly, but as the order of commands matters and typos can really damage the security, it's better to do majority of the work for the user, including IP-address validation. This unfortunately means a more complicated and harder-to-read one-liner:

    add () { sudo ${1}; echo "${1}" | sudo tee -a /rw/config/qubes-firewall-user-script;} && valid_ip () { local ip=$1; local ok=1; if [[ ${ip} =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then OIFS=$IFS; IFS='.'; ip=(${ip}); IFS=${OIFS}; [[ ${ip[0]} -le 255 && ${ip[1]} -le 255 && ${ip[2]} -le 255 && ${ip[3]} -le 255 ]]; ok=$?; fi; return ${ok}; } && prompt () { ips=$(zenity --forms --title="TFC" --text="Enter TFC VM IPs" --add-entry="Source" --add-entry="Networker" --add-entry="Destination"); s=$(echo ${ips} | awk -F "|" '{print $1}'); n=$(echo ${ips} | awk -F "|" '{print $2}'); d=$(echo ${ips} | awk -F "|" '{print $3}'); if valid_ip ${s} && valid_ip ${n} && valid_ip ${d}; then echo ${ips}; return; else zenity --info --title='TFC installer' --text='Error: Invalid IP'; prompt; fi; } && sudo cp /rw/config/qubes-firewall-user-script{,.backup."$(date +%Y-%m-%d-%H_%M_%S)"}; ips=$(prompt); src=$(echo ${ips} | awk -F "|" '{print $1}'); net=$(echo ${ips} | awk -F "|" '{print $2}'); dst=$(echo ${ips} | awk -F "|" '{print $3}'); add "iptables -t filter -P FORWARD DROP"; add "iptables -I FORWARD -d ${dst} -p all -j DROP"; add "iptables -I FORWARD -s ${dst} -p all -j DROP"; add "iptables -I FORWARD -d ${src} -p all -j DROP"; add "iptables -I FORWARD -s ${src} -p all -j DROP"; add "iptables -I FORWARD -s ${net} -d ${dst} -p udp --dport 2064 -j ACCEPT"; add "iptables -I FORWARD -s ${src} -d ${net} -p udp --dport 2063 -j ACCEPT";

Users who want to understand what they're running should refer to below to understand what the script does.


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
