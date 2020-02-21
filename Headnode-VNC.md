SSH to the headnode and check if there is one running already.
```
ps aux | grep vnc. 
```
There may be multiple sessions running, appearing as  "Xvnc4 :n" in the process list. Choose one that is not in use.
```
vncserver :m -geometry 1600x900 
```

Create an SSH tunnel 
```
ssh -L 590m:ledaovro.lwa.ovro.caltech.edu:590m leda@ledaovro.lwa.ovro.caltech.edu
```
and connect using a VNC viewer to localhost:590m. 
Using chicken on a Mac, the settings are:
```
host: localhost
port: 1
password: [leda password]
```


***

Starting from scratch: Run
```
vncserver  -geometry 1600x900 
```
Then on you local machine run
```
ssh -L 5901:ledaovro.lwa.ovro.caltech.edu:5901 leda@ledaovro.lwa.ovro.caltech.edu
```
Note that m: n: above seems to refer to an extra digit on the port number.

Then run your local VNC viewer 