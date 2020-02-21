### Connecting to LEDA Main Web GUI

Start an SSH tunnel:

        ssh -N -f -L 1234:ledaovro.lwa.ovro.caltech.edu:1234 leda@ledaovro.lwa.ovro.caltech.edu

Then open a browser and go to <HTTP://localhost:1234>

Alternatively, if you are on the on-site wired network, just browse to <http://ledaovro.lwa.ovro.caltech.edu:1234>

The gui should be running in a screen. If it's not, then to restart, reattach to the screen

        screen -x web_gui

if it is not running, run `screen -LS web_gui` to start a new screen. Once in the screen, cd to `~/leda_server/roachnest` and run `roachnest.py`

        ./roachnest.py

Press ctrl+A then D to disconnect from the screen.

### Connecting to Raritan

Start an SSH tunnel:

      ssh -N -f -L 8880:169.254.129.100:443 leda@ledaovro.lwa.ovro.caltech.edu

Then open a browser and go to <https://localhost:8880>

**username:** admin **pass:** project password

### Connecting to ZFS server

If offsite, you need to make a tunnel to your machine:

        ssh -N -f -L 8889:169.254.128.25:81 leda@ledaovro.lwa.ovro.caltech.edu

and then open a browser and head to <HTTP://localhost:8889> 


### Connecting to Mellanox

Start an SSH tunnel:

     ssh -N -f -L localhost:8881:169.254.128.125:443 leda@ledaovro.lwa.ovro.caltech.edu

then go to <HTTPS://localhost:8881> in browser (not chrome)

**username:** admin **pass:** project password

### Connecting to IPMI web interface

You can have a quick look by loading

     ssh leda@ledaovro.lwa.ovro.caltech.edu -L 8882:ledaovro1-ipmi:80

then go to <HTTP://localhost:8882> in browser. For a list of IPMI IP addresses, head over to [[IP Addresses]]. Note the the Java applet for control WILL NOT WORK over a tunnel. If you need a remote
console, you can try opening a browser in VNC and using the Web site from there. If that doesn't work, use IPMIVIew (below).

For a VNC session on the headnode, ssh in and run `vncserver :1 -geometry 1600x900` (alternative check if there is one running already with `ps aux | grep vnc`. Then you need to make an ssh tunnel from localhost:5901 to ledaovro:1 and connect using a VNC viewer to localhost:5901. On a Mac, <a href=https://sourceforge.net/projects/chicken/>Chicken</a> does all this for you. In Chicken, open a new connection and enter these settings:

```
host: localhost
port: 1
password: [leda password]
tunnel over ssh: Y
ssh host: leda@ledaovro.lwa.ovro.caltech.edu
```
It will create the ssh tunnel and the local connection. There is problem with recent versions of Chicken/SSH, see https://sourceforge.net/p/chicken/bugs/27/.

Finally, open up firefox in the VNC session and browse to `ledaovrox-ipmi`.

**username:** ADMIN **pass:** ADMIN

#### IPMIView

This is a stand-alone program that can be used to get a remote console to a node. The remote console in the Web page is buggy due to the need to use the ATEN KEVM64 Java library. The IPMView program is run as:
```
~/IPMIView_V2.11.0_bundleJRE_Linux_x64_20151223$ ./IPMIView20
```
This it what it looks like, running inside VNC:
<img src=https://i.imgur.com/xyYXyzQ.png>

I think it can be run using X-windows forwarding but it will be slow - better to do it inside VNC. When it runs, double click on the machine you want to connect to and login using ADMIN/ADMIN. Then select "KVM Console" and launch the console. The console in IPMIView is a bit flakey. After a short time it will freeze, but it is only the display that has frozen, the console is still being written to. If it has frozen, you can get back to a working console by restarting IPMIView and then the console.

### Connecting to iPython server

Start an SSH tunnel:

      ssh -N -f -L localhost:9999:localhost:7777 leda@ledaovro.lwa.ovro.caltech.edu

then go to <https://localhost:9999> in browser. You need to first start the iPython server on the headnode. You can use the command `ipy_server`, or run:
    
      nohup jupyter notebook  --no-browser --port=7777 &

from the server's command line.  Note:  `ipython notebook` has been= deprecated and support for --pylab on the command line has been removed.  Use `%pylab inline` or `%matplotlib inline` in the notebook instead.