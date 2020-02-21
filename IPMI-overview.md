## IPMI for head node

The URL is https://192.100.16.227 (note https not http). You will get complaints that the security is invalid, the connection is not trusted, or some similar thing. You have to continue through that to visit the site. On the way through, you will be asked to add an exception for the site in your browser (Firefox) or modify your certificate list (Safari) or something else for other browsers. You have to go through that.

Once connected to the login page, which will come up after getting through the security issues, login with user:ADMIN, password:&lt;project password&gt;.

After logging you, you will be able to reboot the machine or shut it down, look at the console, and other things.

Storage machine: ledastorage-ipmi

There is an ethernet controlled power strip, see: [[Power management overview]]  and https://www.cfa.harvard.edu/twiki5/view/LEDA/LEDA512OwensValley

## Local command line access (i.e., from within node)
`$ sudo ipmitool power status`

## Remote command line access
`$ ipmitool -I lanplus -H ledaovro1-ipmi -U ADMIN -P ADMIN power status`

Note that ledaovro12 requires use of the `lanplus` interface rather than the default `lan` due to a bug that produces "Activate Session error: Invalid data field in request".

## Web GUI access
Access headnode via a tunnel to ledaovro:443 (HTTPS) with login "ADMIN" and the project password.

Access servers via a tunnel to ledaovroX-ipmi:80 (HTTP) with login "ADMIN" "ADMIN".

## Resetting a BMC that is in a bad state
`$ sudo ipmitool mc reset cold`

Note that "warm" may also be used, but tends to be less effective.

## Configuring a new server for LAN access
```
$ sudo ipmitool lan set 1 ipsrc dhcp
$ sudo ipmitool user set name 2 ADMIN
$ sudo ipmitool user set password 
$ sudo ipmitool user enable 2
```

In addition to this, the BMC network mode should be set to "dedicate" (not "share" or "failover") from the web GUI.