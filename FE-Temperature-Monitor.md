# Frontend Board Temperature Monitor

Stands 255 and 256 have Dallas DS18B20-PAR thermal sensors thermo-epoxied to the boards with heat sensing via the ground leads.  

***
|Sensor |  Stand 255 Location  |  Sensor no.
|:---: | :------------------------- | :--------------------|
|1      |  Thermal bridge beside proportional heater set to ~ 59.7 C. |  8D  |
|2      | cold side of attenuators for cold diode path | 6F |
|3      | SP3T switch                | 55 |
|4      | hot side of attenuators for cold diode path | F5 |   
|5      | cold side of attenuators for hot diode path | 2B |


***
|Sensor |  Stand 256 Location                 |  Sensor no.
|:----: | :------------------------- | :--------------------|
|1      |  Thermal bridge beside proportional heater set to ~ 59.7 C. | 02   |
|2      | cold side of attenuators for cold diode path | C6 |
|3      | hot side of attenuators for cold diode path | C0 |
|4      | SP3T switch                | 80 |
|5      | cold side of attenuators for hot diode path | E2 |   
|6      | hot side of attenuators for hot diode path | 05 |


## Direct connection to the 1-wire server web page:

* localhost: ssh -L 5901:169.254.50.40:80 leda@192.100.16.226    or *.41:80

* goto http://localhost:5901

## Cumulative temperature records

Data from 10/16 to 10/18  are here:

* [FE 255A temperature sensor readings (10/25/16-10/22/18)](https://github.com/ledatelescope/leda_docs/commit/50601b738188c215d01e63bae18b6be273b7c02a)  

* [FE 256A temperature sensor readings (10/25/16-10/22/18)](https://github.com/ledatelescope/leda_docs/blob/master/cumulative.FE256.temperature.dat.gz)

* [Weather data from the Mayer Ctl Bldg station (10/21/16-10/22/18)](https://github.com/ledatelescope/leda_docs/blob/master/cumulative.ovro.wx.dat.gz)

***

Running digests of the temperature records are stored at 
```
/home/leda/observing_logs/cumulative.FE256.temperature.dat
/home/leda/observing_logs/cumulative.FE255.temperature.dat
```
Duplicates are also located on /home/leda under
```
/home/leda/cumulative.FE256.temperature.duplicate.backup.dat
/home/leda/cumulative.FE255.temperature.duplicate.backup.dat
```
The line format is:  
```
UT time, Nx{Sensor no. | Sensor health | temperation} .
```

## Details

The sensors are wired in parallel on each stand and connected to the buried twin line cables (COLEMAN 55269 12-2) that runs up the stands' posts and are secured to the NW corner of the LWA PVC headers. The shelter end of each twin line is soldered to the red and green leads of an RJ12 cable.  These are plugged into an EDS OW-Server-ENET2.  Owing to the 200m+ cable runs, each stand has a dedicated OW unit.  These are cabled to a NETGEAR GS108T switch running with factory defaults (i.e., as a hub) and thence to a Trendnet TF1000-MGA.  A 7m FC/APC - LC/UPC fiber patch (ecablemart) goes to the RF entry wall bulkhead.  A 3m FC/APC - FC/APC patch goes to the digital rack topside.  A 3m FC/APC - LC/UPC patch goes to a Trendnet TF1000-MGA and the HP2920-24G switch.

The 1-wire server addresses:  169.254.50.40 (stand 256, node onewire256), 169.254.50.41 (stand 255, node onewire255).  N.B. The choice of switch was forced.  The 2920-48G would not recognize the server if placed on the at 169.254.128.* subnet.

OW-Server time is in PST with no tracking of Daylight Savings time.  The programmed NTP server IP is 204.2.134.163.


