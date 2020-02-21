## Network overview

Subnet        | Description
--------------|---------------------------------------
[169.254.128.*](IP Addresses#main-network) | Primary GbE network, ledaovroX, roflX 
[169.254.129.*](IP Addresses#main-network) | Raritan-only network (connects to head node)
[169.254.50.*](IP Addresses#storage-network)  | ZFS storage network, HP 24-port 10/1GbE
[169.254.50.*](IP Addresses#all-sky-transient-monitor)  | All-sky transient monitor *(nb: IP's > .100+)*
[192.168.40.*](IP Addresses#4010gbe-network)  | Mellanox SX 1024 40/10GbE network
[192.168.25.*](rabbit-network)  | Rabbit network (ARX / SAX)   

* [[IP Addresses]]
* [Networking Hardware](LEDA Ovro Hardware#networking-hardware)

## Adding a new server: checklist

#### Setup networking
* [ ] On new server, find ethernet devices in `/etc/udev/rules.d/70-persistent-net.rules`. 
* [ ] On new server, note MAC addresses of interfaces.
* [ ] On new server, get an ethernet connection working so we can install stuff.
* [ ] On new server, edit `\etc\resolvconf\resolv.conf.d\head`, add `nameserver 208.67.222.222` and `nameserver 208.67.220.220` to get DNS working (do later if not at site yet).
* [ ] On new server, `sudo resolvconf -u`; or alternatively just edit `/etc/resolv.conf` (will be overwritten next restart).
* [ ] On new server, `apt-get install ipmitool`
* [ ] On new server, `ipmitool lan print status 1`. Note MAC address.
* [ ] On headnode, edit `/etc/dnsmasq.conf`. Add new MAC addresses for 1GbE / IPMI / storage.
* [ ] On headnode, edit `/etc/hosts`. Add new host IPs.
* [ ] From headnode, copy `/etc/hosts` to all servers (optional)
* [ ] On headnode, `/etc/init.d/dnsmasq restart`
* [ ] On new server, edit `/etc/network/interfaces`, set 1GbE to dhcp, 10/40GbE to static
* [ ] On new server, change hostname `sudo vim /etc/hostname`
* [ ] On new server, `sudo ifdown eth0 && sudo ifup eth0` (need to be local or on alt. interface).
* [ ] Likewise, ifdown/up all other ethernet interfaces

#### Setup IPMI
* [ ] Run the following, set password to ADMIN:

    ```
    sudo ipmitool lan set 1 ipsrc dhcp
    sudo ipmitool user set name 2 ADMIN
    sudo ipmitool user set password 
    sudo ipmitool user enable 2
    ```

#### Setup NFS / disks
* [ ] Copy NFS lines (for ledaovro and ledastorage-10g) from `/etc/fstab` on ledaovro1 to new server.
* [ ] On new server, run `sudo mount -a`
* [ ] If needed, format & mount new disks `sudo lshw -class disk`, `sudo fdisk /dev/sdb`, options `n, p, 1, (), (), w`, format `sudo mkfs -t ext4 /dev/sdb1`

#### Password-less inter-LEDA ssh access

* In sshd_config:
```
  HostbasedAuthentication yes
```

* In ssh_config:
```
  HostbasedAuthentication yes
  EnableSSHKeysign yes
```

* Public keys in /etc/ssh/ssh_known_hosts.
* Machine IPs listed in /etc/ssh/shosts.equiv
```
  service ssh reload
```

