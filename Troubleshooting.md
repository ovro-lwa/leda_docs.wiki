# Troubleshooting

### Servers, head node or other equipment intermitently lose power

**Symptoms:** Cannot ping server management addresses or IPMI interfaces.

**Past experiences:** The power plugs on the dumb power strips have been known to come loose. Clips were added to mitigate the issue; however, these have not been added to all sockets on the smart (vertical) Raritan power strip.

**Solutions:** Check that all power plugs are firmly seated and not loose.

### An IPMI interface gets stuck in a bad state

**Symptoms:** An IPMI interface refuses to allow remote access, citing 'privileges'

**Solutions:** As mentioned in the IPMI Configuration section of this page, issuing the command:

`sudo ipmitool bmc reset cold`

while logged in to the affected machine will reset the IPMI interface and should restore remote access.

### NFS mount / ls / df -h not working

If commands like `ls` and `df -h` are not working on the server nodes, ssh in and run:

     mount             # Note NFS mount name
     sudo unmount <NFS name>
     sudo mount <NFS name>

If that doesn't work, try restarting the storage server.

### Shutdown of headnode does not work

**Symptoms:** shutdown -r or -h or -H report the system is shutting down, but you maintain an active prompt.

**Solutions:** physically reset the node. ipmi might work, but this solution has not been tested. 

## Network Troubleshooting

### Denyhosts

The head node runs a service called 'denyhosts' that serves to block IP addresses when multiple failed (or root) ssh login attempts are detected.

Blocked IPs can be un-blocked using the following procedure (as root or with sudo):

    # service denyhosts stop
    Remove matching lines from /etc/hosts.deny
    Remove matching lines from /var/lib/denyhosts/hosts
    Remove matching lines from /var/lib/denyhosts/hosts-restricted
    Remove matching lines from /var/lib/denyhosts/hosts-root
    Remove matching lines from /var/lib/denyhosts/hosts-valid
    Remove matching lines from /var/lib/denyhosts/user-hosts
    (Carefully) consider adding IP(s) to /var/lib/denyhosts/allowed-hosts
    # service denyhosts start `

### IP Routes

If the head node is not publicly accessible, the IP routing table may not have been configured correctly. This can be fixed as follows (via an IPMI Console Redirection session):

    leda@ledaovro:~$ sudo /sbin/route add default eth7
    leda@ledaovro:~$ sudo /sbin/route add default gw 192.168.25.1 eth7
    leda@ledaovro:~$ ping google.com

### DNS Nameserver + resolv.conf

The DNS nameserver is set dynamically in /etc/resolv.conf by /etc/resolvconf.
resolvconf reads from /etc/network/interfaces, but the dns-nameservers line was not working.
Nameserver 8.8.8.8 (google) is now added to the end from /etc/resolvconf/resolv.conf.d/tail
`run resolvconf -u to update`

eth[0-7] set in /etc/udev/rules.d/70-persistent-net.rules
Internet connection sharing (IPTables)

See /etc/iptables.sav on the head node, which specifies forwarding between the internal and external interfacs.

### SSH delays

If the ssh command on a node takes a long time, either/both of these two things can often fix the problem:

On the local node, in `/etc/ssh/ssh_config`, change GSSAPIAuthentication from 'yes' to 'no'
On the remote node, add the local node to `/etc/hosts`, and/or add "UseDNS no" to `/etc/ssh/sshd_config`
