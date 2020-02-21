*Primary mission:* determine what changes to the RF path a/o physical changes to outrigger stands change the phase or the damped stretched sinusoid residual, and what changes will reduce p-p amplitude. Consider whether stand elevation matters (254 vs others).

## Activities:
###One Pers. Possible
* [X] Install reworked FE cards on 252 and 253 ¢
* [X] set ctl. ass'y. voltages (jigsaw puzzle)
* [X] Modify ground potentials ¢
* [X] wire ground screen to post and post to FE electrical ground
* [X] Antenna balun card and antenna impedance measurements
* [X] Dual pol. stand
* [ ] Single pol. stand
* [X] Noise integration test - optimal config. TBD
* [ ] Determine occupancy of LAS DTV2 from data acquired during tests
* [X] Install new node
* [X] make into correlator node, pulling 128 GB DIMMs from present ledaovro12; name ledaovro12.
* [ ] Labels
* [ ] Pad FE output using SMA coaxial att. (3 & 6 dB), two biasT's, and a DC bridging wire. ¢
* [X] Documentation for site staff

###Two Pers. Required
* [X] 10x cable SOLT tests: S11 and S22 ( FE output to ctl assy output )
* [X] Modify extent of ground screen along one dipole axis ¢
* [ ] Scan horizon for RFI source; record spectra as fn of az. as desired
* [ ] Determine whether antenna polz can be rotated
* [ ] Raise ground screen perimeter w/ 3 PVC T's along edge runs. ¢
* [X] Pack hardware for return to CfA
¢ - change configuration and collect sufficent data to construct damped stretched sinusoid residuals and to compare these to those already established.

## Friday 30th January

#### Site log
* Installed `ledaovro12` and `europa2` to DSP rack. The Europa systems are now the bottom two servers. The `ledaovro12` node has 2x K40 GPUs in it, and has a slightly different case to ledaovro1-11.
* `europa1` and `ledaovro12` are now powered by the raritan.
* We have now run out of ports on the 48-port 1GbE switch!
* In order to get rails installed on lower rack, the raritan power strip needed to be reorganized. I am yet to update the labels in the web interface for this.
* Installed FEEs to antennas 252 and 253. The heater cover for FEE for 253 broke off, so needed to epoxy it back on. Epoxy is in main bldg, room closest to car park in LHS corner, middle shelf. Got new bolts from machine room, on left when entering doors (1/4" SS).
* Noticed that there is a potential difference of ~1.1V between the coax ground and the ground plane. 

##### New todos
* [X] Relabel raritan interfaces in the web server
* [X] Figure out why ground ground != coax ground.
* [ ] Get IPMI working on ledaovro12
* [ ] Recable ethernet for `europa2`. Need the right color cables!
* [X] Get NFS working for the new servers.

## Saturday 31st January

### Site log
* Still can't get IPMI working on `ledaovro12` :/
* Installed hdf5, fits2hdf etc. on `ledaovro12`
* Lincoln tested resistance on outrigger cables. 1V difference corresponds to 5 ohm on cable @ 0.3A which is what we see. Still need to ground together
* installed new FEE boards on 252 and 253
* checked output voltages on the SAX, which required taking it out and putting it back in (horrible job)
* labelled coax to/from SAX (required for reinstall)
* NFS mounted (to ledastorage only, no export) 
* Relabelled raritan in web interface
* updated documentation quite extensively

### New problems
* Odd behavior for antenna 252 is not switching and strange noisy oscillations appear. Need to figure out what is going on :grimacing: 

### New todos
* [X] make sure NFS mounts are correct, don't cause stall when rebooting
* [X] Check outrigger antennas are in correct order on ADCs
* [X] Solve 252A/B problems

## Sunday 1st Feb

### Site log
* Found problem with ant 252: loose SMA connection :smile_cat: 
* Current antenna mapping is incorrect for outriggers. Very glad we checked this. 
* Changed mapping so that it is correct. This is in `leda_config/spectrometer_config`, needs to be propagated into remapping scripts.
* Have now uncovered a problem with CRX chain 254B; it seems to be 8dB lower than it should be. Probably due to faulty first stage amplifier (we've ordered another one from minicircuits).
* Started VNA measurements on the antennas' S11. The new balun board is much better than the old one we tried previously, and is actually given reasonable-looking results.
* Balun board broke due to too much pressure on the SMA connector. Need to solder this tomorrow.
* Attempted to run residuals script on data taken in the daytime. Gives pretty terrible results. Have updated scripts to run on all 10 IFs. Running data overnight.

### New todos
* [X] Fix CRX 254B (need new amplifier)
* [X] resolder SMA connector on Balun boards

## Monday 2nd Feb
* Added IP address documentation to wiki
* Looked at residuals of data taken last night; all looks OK.
* Ran VNA measurements on Antennas 254 and 253. The S11 of both antennas is surprisingly similar (need to make up a memo describing this).
* Modified antennas 253 and 254 to ground coax outer to local ground. This was done using a stainless steel sponge shoved down the pipe (i.e. mast) and a steel pipe clamp with 4x short wires from the base of the mast to the ground screen. We are taking data overnight to see if this has made any difference.

### New todos
* [X] Check if residuals are better on 253 and 254 with grounding.
* [ ] Memoize the VNA tests on 253 and 254.
* [ ] Memoize the ground screen grounding work.

## Tuesday 3rd Feb
* Looking at residuals, the grounding has made no difference :rage: 
* Measured the S11 of ant 254 (quick check with mods) and ant 255
* Did SOLT on all 10x cables. 
* Thinking about it, we may the S11 for the FEE input (using passive balun) and output.
* Installed Kim's modified FEE with brighter noise diode to ant 254
* Installed a passive balun + load to ant 255 for testing long integrations

### New todos
* [ ] Look at long integration on load in field
* [X] Measure S11 for FEEs. Will require gathering and then reinstalling.

## Wednesday 4th Feb
* Pulled all FEEs from field.
* Measured S11 for FEE boards. Took a long time. S21 parameter will need to be retaken as port power too high.
* Installed on 255 a passive balun + load for long integration testing.

### New todos
* [X] Redo S21 measurement for FEEs.
* [X] Reinstall FEEs on antennas

## Thursday 5th Feb
* Remeasured S21 of FEEs. There is a glitch in the VNA where discontinuities between frequency bands occurs when input signal too high. 
* Reinstalled FEEs on antennas
* Removed faulty amplifier on 254 signal chain and replaced with new 
* Added more ground plane material to antenna 256. Have taken some data and need to compare it.
* removed grounding mods on 253 and 254 as we're worried about lightning
* Installed 2TB HDDs into all servers. A bit of a nightmare, but all are now installed. In order to have identical storage on all servers, we need to buy 4x 1TB HDD and 1x 2TB HDD. Currently, ledastorage12 is missing a 2x 1TB HDD, europa1 is missing 1x 1TB HDD and europa2 is missing 1x 1TB and 1x 2TB. [Don't buy Seagate!](http://www.pcworld.com/article/2089464/three-year-27-000-drive-study-reveals-the-most-reliable-hard-drive-makers.html)

### New todos
* [ ] Buy new HDDs to complete local server storage
