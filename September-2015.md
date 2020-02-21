### Proposed activities

* [X] Validate and stress-test new HDDs for pulsar work
* [X] Install v2.9 FEEs on antennas
* [ ] Retune v2.9 FEE voltages
* [ ] VNA measurements using new v2.9 FEEs.
* [ ] 24 hours of observations using new FEEs
* [X] Look into installing 750Ti GPUs.

### Friday 25th September 

* Installed FEEs on 252 and 253. One side does not seem to be receiving power. 
* Power levels are too low at antenna terminals, need to increase at SAX. 
* Installed stress-test HDDs into servers. Not showing up, will continue tomorrow

#### New todos

* [X] Retune SAX for new boards
* [X] Figure out why only one pol is receiving power
* [X] Find out if BIOS supports 4kn hard drives.

### Saturday 26th September

* The 4kn HDDs are not supported by our supermicro server BIOS :cry:
* SAX cannot supply enough power for new boards, with 17V 20V 23V nominal voltages. Will need to redesign the SAX once again. May be a good chance to fix switching issues in the lab & redesign for easier tuning. Alternatively, need to change resistor values on FEE 2.9 boards.
* Some design issues for the v2.9 board: it is no longer possible to torque wrench E side SMA due to heater location. 12V yellow leads come close to the bolt hole and can be clamped (bad). 
* Remapped FEEs (see below).
* 255 B had funny bandpass, but only when in antenna state. After some maintenance at the antenna (tightening screws), removing detritus, the bandpass is back to normal.
* 253 B is down, it appears to be CRX related. 
* We have started installing the 750 Ti cards. After rail headaches with `ledaovro4`, we're up to 6 installed.
* Charging the VNA for testing tomorrow.

##### Antenna remapping

Moved v2.9 FEEs to Antennas 256 and 255. Current board mapping:
```
256: FEE 2.9
255: FEE 2.9
254: No change
253: Now has 256 board
252: Now has 253 board (yes, you read correctly)
```

#### New todos

* [ ] LABEL POLARIZATIONS AT ANTENNA: put colored label on B polarization.
* [ ] Investigate CRX on 253B.
* [X] Install 750 Tis on ledaovro7-12
* [X] Change resistors on 2.9 FEEs so that we get three states switching

### Sunday 27th September

* Did VNA measurements on Ant 256 and ant 255, see below.
* Installed 750Tis into ledaovro7-12. 
* Uninstalled 256 FEE.
* Have noticed voltage discrepancy at antenna, where max volt state has larger V_drop than other 2 states (2.2V vs 1.5V). Peculiar, will investigate. Measured voltage at bulkhead (inside shelter), and not noticing the effect.


#### Inital VNA measurements

Before removal of FEE v2.9 boards, we made measurements of the top side of the FEE. The VNA was calibrated using the new K-type cal kit. Note an SMA M->F connector was needed to connect the cal kit, it would be nice to get the female version too if possible (no doubt expensive).

The placement of the 12V daughter board makes connection to the test points difficult. Bottom side is currently  impossible to connect to, even with SMA right angle connector. Board will have to be raised (ala old Frankenstein installation), and 12V board re-engineered, for future testing. A through hole for the 12V may actually help support the cable.

Inital measurements are looking reasonable:

![](https://github.com/ledatelescope/leda_docs/raw/master/memos/43.absolute-calibration/figures/antenna_s11_fee_29.png)

Note that antenna 256 has an extended ground plane, so would not expect identical results. 

![](https://github.com/ledatelescope/leda_docs/raw/master/memos/43.absolute-calibration/figures/lna_s11_fee_29.png)

LNA has curious S11 shape, not reading too far into this at this stage.

#### First light spectra

Replaced R18 and R21 resistors with 620 Ohm and 7.8k Ohm resistors on FEE v2.9 on Antenna 256, so that we could reach the required switching levels. And it works!

![](https://github.com/ledatelescope/leda_docs/raw/master/memos/43.absolute-calibration/figures/fee2.9-first-light.png)

Running an overnight test to see how stable it is etc.

### Monday 28th September

Attached coaxial cable to connector on Ant 256 so we could measure noise waves ala Rogers et. al. 2012:
![](https://github.com/ledatelescope/leda_docs/raw/master/memos/43.absolute-calibration/figures/coax-spectra.png)

This should be all the information we need to properly characterize the antenna. Looking forward to giving this a go. Will ship cable back with us.

### Trip Outcomes

* All servers now have 750Ti GPUs installed
* Identified some design issues for FEE v2.9 testing: daughter board need through hole for VNA connection to measure reflection coefficients, and needs standoffs that attach securely. To access board underside, boards will have to be raised so that we can access the ports.
* Shipped SAX back to SAO, for tuning and modifications. One issue that needs resolving is the resistor values on the FEE boards, R18 and R21, which need to be tuned lower.
* First light on the FEE v2.9 board (after surgery).
* Measured VNA data for one side of the FEE, and attached coaxial cable so we can characterize noise wave. 
