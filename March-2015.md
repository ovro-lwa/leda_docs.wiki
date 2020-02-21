### Proposed activities

* [ ] Install storage server extension (see bottom)
* [X] Add storage server CPU
* [ ] Find and solve problem with switching assembly (SAX)
* [X] Recable: lone PPS > Ctl Assembly Rabbit; ROFL15/16 via T from distributor
* [ ] Deploy and test new frontend boards (FE)
* [ ] Install 750Ti GPUs into `ledaovro2-12` (CORR)
* ––– N.B. requires swapping chassis w/ `europa#'
* ––– ALT. defer work on ovro12 until ROFL17,18 & infrastructure are in place
* [x] ARX problem
* [ ] Cross-talk characterization of sampler on ARJ45-equipped paths (technique TBD)


Transient rack reconfig suggestion:
	30U in use.  CIT: need +14/15U LEDA: need +4U	

	2U PDU reverse rear mount -> 0U             : -2U
	3U switches & headnode -> reverse rear mount: -3U
	4U Storage chassis 1 -> drop to floor saving: -1.5U
	4U Storage chassis 2 -> shoved to roof      : -1.5U

### Saturday 4th May

* Recabled PPS so SAX receives its own dedicated PPS. rofl15 and rofl16 now share a split PPS.
* Transported storage expansion chassis to shelter and unboxed, with D. Hawkin's help. It is unclear
  how/where to install the expansion due to the location of the ASTM hardware.
* Monitoring of the SAX states suggests that the issue has not been resolved. Next step may be to get a
  scope onto the PPS and check that the pulse looks OK. 

### Sunday 5th May
* Installed CPU into `ledastorage`. Man that thing is heavy. Removed rails in prep for possible hardware
  reorganization.
* The current `ledastorage` expansion chassis is at the bottom of the rack, and I can't get it out. Unsure
  how we managed to squeeze this in, in the first place. This means that I can't drop the rack lower to
  regain the last 1U. 
* There are three options for installing the storage server
  
  1. Moving ASTM up. Cannot do this without Caltech.
  2. Moving ledastorage to top of rack. Would require moving power distribution; I am uncomfortable doing this
     while the 10-day ASTM is running. Also, I can't get the original expansion chassis out.
  3. Purchasing a longer SAS cable so that we can install the expansion at the top of the rack. My preferred option.
    [I think this is the right cable.](http://www.newegg.com/Product/Product.aspx?Item=9SIA5EM2KG7679&cm_re=supermicro_sas_cable-_-9SIA5EM2KG7679-_-Product). 

* SAX PPS input seems to be OK https://github.com/ledatelescope/leda_server/issues/4. Going to turn attention
  toward firmware of SAX. May also try monitoring at antenna? Problem here is logging time series, handheld 
  multimeter is not capable of this.

### Monday 6th June

* Looking at output of SAX switching data, there still appears to be something a little fishy going on. Haven't fully characterized it, but am slowly getting a better idea.
* Stopped the correlator in the afternoon, marking the end of the 10-day ASTM observation.
* Wrote script for deletion of a subset of the 3x 24-hour runs on the storage server.
* SAX firmware looks at first glance OK. I've uploaded the latest version to the [leda_firmware](https://github.com/ledatelescope/leda_firmware) repository. There are some bits that can probably be removed (e.g. button pressing), and it could be tidied up. Changing from TCP -> UDP would be good, but we would probably need John Test's help here.
* Also checked through the roach firmware to look for bugs. Nothing obvious, have also uploaded latest to [leda_firmware](https://github.com/ledatelescope/leda_firmware).
* Recompiled the roach firmware, with more aggressive state blanking. The first 0.1s is now blanked (2500 cycles), if we change integration time to 15000 cycles then have 0.1s blanking on either side.
* SAS cables are too short. Got a 3m SAS cable shipped from Silicon Mechanics for overnight delivery, before realizing we need 2x. Second cable will arrive a day later.

### Tuesday 7th June

* Planned power outage on site @ 9am went smoothly. Used outage time to move PDU in ASTM rack to reclaim the top 2U for the storage chassis.
* Installed storage chassis into to of ASTM rack (with help from site staff). Loaded drive bays with 33x 6TB HDDs. Some bays are still empty (unsure if the expansion can handle more disks at a later date).
* The first SAS cable arrived, and seems to be working. Will wait until we have 2x cables for pool creation

##### Todo Wed 8th

* [X] Create new disk pool for ZFS
* [X] Create new ZFS partition
* [ ] Mount new ZFS partition on servers

### Wednesday 8th June

* Second eSAS cable arrived & has been installed.
* Disk pool has been created in similar manner to `longterm`, called `longterm2`. This has
  two raidz-2 pools, and 3 spare drives:

```
pool: longterm2
 state: ONLINE
  scan: none requested
config:

	NAME                       STATE     READ WRITE CKSUM     CAP            Product
	longterm2                  ONLINE       0     0     0
	  raidz2-0                 ONLINE       0     0     0
	    c4t5000C500626E8BEFd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C50062920B73d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C5006296C1EFd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C5006296E293d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C5006296EB93d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C5006296EBCBd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C50062970077d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C50062970493d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C50062970AE7d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C50062976813d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C5006297776Fd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C5006297A0FBd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C5006297B923d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629851CBd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C50062985C87d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	  raidz2-1                 ONLINE       0     0     0
	    c4t5000C500629DAFD3d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629DC62Fd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629DE97Fd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629E12DBd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629E18F7d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629E3D2Bd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629E53C7d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629F4A93d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629F58E3d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629F5AFFd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629F617Bd0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629F6AC3d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629F73E7d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629F8BE3d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	    c4t5000C500629F8F47d0  ONLINE       0     0     0     6 TB           ST6000NM0034
	spares
	  c4t5000C50062A239A7d0    AVAIL        6 TB           ST6000NM0034
	  c4t5000C50062A323E7d0    AVAIL        6 TB           ST6000NM0034
	  c4t5000C50062A3801Bd0    AVAIL        6 TB           ST6000NM0034
```