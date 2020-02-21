## Site todo list

* [X] Measure all FEE S-parameters in the lab
* [X] Consider replacing 2 db attenuators with 0 dB attenuators
* [X] Install SAX
* [X] Install FEEs on outriggers
* [X] Check all states working
* [X] VNA measurements at antenna
* [X] Measure all FEE S-parameters in the field (multiple days / temperatures).
* [X] Check SAX doesn't skip states anymore
* [X] Open/short cable @ J2 calibration 
* [X] Overnight run with spectrometer
* [X] Repair broken CRX channel
* [ ] Install new CRX balun

## Thursday 17th December

* FedEx shipment did not arrive until 6:15 pm, so activity on site was limited. 

## Friday 18th December

* Repaired broken CRX channel: first-stage amplifier was dead (ZFL-500-LN). This seems to be common, more than one ZFL was broken. Path 252A now has a ZFL-500-HLN, as we didn't have enough 500LNs. 
* Soldered 0 dB pads to FEE Y1 and Y2 attenuator paths, replacing 2 dB pads.
* Measured S-parameters in lab in the morning. 
* Installed SAX and Accopian PSU in shelter. 28V Accopian is much larger than old PSU, so shelf needed to be re-arranged. [Photo here.](https://goo.gl/photos/nErSSsC9iUrKqS3F9)

### New todos

* [ ] Order more ZFL500s
* [ ] Diagnose what is causing ZFL issues, and take action to stop.
* [ ] Earthquake-proof install SAX and Accopian.

## Saturday 19th December

* Tuned SAX voltages by measuring @ antennas and @ bias-Ts, solving for voltage drop over cables, and then tuning to 17V, 20V and 23V (@ antenna).
* Installed FEEs on antennas. Given the location of the heaters, we have to tighten SMA connectors before lowering board onto the antenna terminals. We suspect that this approach puts too much stress on the SMA connector. Four out of five boards are up and running; one board (255, board E) has stress fractures around SMA connector(?!), visible under microscope. 

[Board photo 1](https://goo.gl/photos/Q3a618S4TgRqnjEeA) | [Board photo 2](https://goo.gl/photos/VjTVhW4GfYRYqKL6A) | [Board photo 3](https://goo.gl/photos/VAN7WaVaZ1nYhBhr7)

### New todos

* [ ] Consider stress relief for SMA connector (cable extension?).
* [ ] [Buckets need replacing](https://goo.gl/photos/ih9mwGbLxbPvaTRaA). Does not scream "highly precise instrument".
* [ ] Install another frontend so that we have 5/5 antennas up and running.

## Sunday 20th December

* Ran VNA measurements on all antennas. Only one calibration was done -- more would have been better, but we were short on time. The MS147 connector required careful connection, but first-look at data seems to suggest the method works.
* Ran open cable calibration on all antennas. Again, time was short, so these tests were somewhat rushed.
* Encountered strange person with no shoes in building 7. Sheriff was called and the area searched, but he had left by this time. He is known to the police; they sent us his mug shot for identification.
* Packed up components for return shipping.

### New todos

* [ ] Redo VNA measurements, over a range of temperatures, with careful calibration.
* [ ] Redo cable calibration, with open, short and load. By using load as well we are giving ourselves a calibration standard of known temperature.
* [ ] Maybe try measuring noise diode output power in the field?