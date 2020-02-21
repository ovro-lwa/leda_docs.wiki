The Orion server logs weather (wx) data from a station about 5' above the roof of the Mayer (old control) building.  Instantaneous data may be retrieved via download of XML. The download of full-day archives of data is readily done using a VNC session on the headnode.

## Running WX Digest on LEDAOVRO
At 5 minute intervals (via cron), Orion server data are captured and distilled to a list of time, wind, temperature, RH, and dewpoint.  These are stored at
```
/home/leda/observing_logs/cumulative.ovro.wx.dat    and
/home/leda/cumulative.ovro.wx.duplicate.backup.dat

~/fetch.wxdata.from.ovro.py  generates  most.recent.ovro.wx.read.dat
~/compile.wxdata.from.ovro.py  stores a digest in cumulative.ovro.wx.dat
```
As of 16October20, the first runs every 5 minutes at multiples of 5 minutes, and the second runs one minute later.


## Full-day archives
```
ledaovro: run vncserver :n -geometry 1600x900
localhost: ssh -L 590n:192.100.16.226:590n leda@192.100.16.226
localhost: <run a vnc-client>
```
Using firefox or epiphany on the head node:
```
http://wx.cm.pvt
username: admin
password: see Pearson memo
```
Click 'Data Logs' from the left navigation column.  Click on the file for the date of interest.  In the browser, use 'Save As' to store the data on ledaovro.  Done!
