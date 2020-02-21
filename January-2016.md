## Site todo list

#### CRX modifications

* [X] Fix ungrounded balun pins on ARJ45 connectors and solder SMA connectors
* [X] Test new balun board via pairing with an existing balun board (untested fab.)
* [X] Install new balun board
* [X] Replace LNA on 252A with ZFL500-LN model
* [X] Install DC blocks on inputs to LNAs
* [X] Install SHP-50 filters in lieu of one SLP-90 each
* [ ] Test all paths with VNA up to the TMO-2-1T (S11, S22, S12, S21)
* [X] Update FFT mapping in spectrometer readout software

#### FEE modifications

* [ ] Install cable extensions for stress relief
* [ ] Rocking test on peg blocks; check orientation
* [ ] Install new noise circuit covers
* [X] Saw off PVC post in top corner; add sharpie label for orientation
* [ ] Confirm noise diodes have 180 ohm resistors, install if required
* [ ] Add capton tape to circuits beneath heater wires
* [X] Choose attenuator settings for noise diode paths
* [ ] Measure noise diode output power in lab @ MS147 connectors before switch (if possible).

#### System tuning

* [ ] Confirm we have 5/5 boards working nominally
* [ ] Confirm RMS levels at digitizer OK
* [ ] Confirm bandpass shapes OK
* [ ] Resolve variable noise floor issues - common mode noise current?
* [ ] Tune FFT shift schedule
* [ ] Tune overall gain of outrigger antennas
* [ ] Confirm saturation / overflows are not occurring

#### Field measurements

* [ ] Measure S11 of all boards, over several days, recording temperatures.
* [ ] Redo cable calibration of LNA noise waves, with open, short and load. By using load as well we are giving ourselves a calibration standard of known temperature.
* [ ] Allan deviation test using load @ J2 in field.

#### Miscellaneous

* [ ] Free up space for new data; delete what is incomplete 
* [ ] Earthquake-proof install SAX and Accopian
* [ ] [Size up / report / replace buckets](https://goo.gl/photos/ih9mwGbLxbPvaTRaA).
* ~~[ ] Is it possible/insane to do hot-cold Y-factor tests using load placed in LN2? In the field?~~

#### Consultations to line up

* ~~[X] James re LN2~~
* [X] James re site keys (needed?)
* [ ] David re buckets
* [ ] Campus re RFI sources on site
* [X] Tarraneh re lab testing

## Wednesday 6th January

* Worked on the CRX boards, these are now fully installed and working. The SHP filters have been placed on the SAX instead due to space constraints. We currently have 7/10 paths switching -- will install another board tomorrow.

<img width="470" alt="outrigger_report" src="https://cloud.githubusercontent.com/assets/713251/12178102/8d451c96-b524-11e5-967a-68c01c57852d.png" style="margin: 0 auto;">

* We were concerned about an "elevated ADC noise floor" on the outrigger antennas. It turns out that this was likely out-of-band (OOB) amplifier noise from the first Gali-6 amplifier (4.5dB NF), amplified by the second Gali 6 (20 dB), then amplified by the CRX (~40 db). Installing the SHP-50 before the CRX means the OOB amplifier noise from the field is supressed, and OOB noise from the CRX first-stage amp (ZFL-500LN) is only amplified by the second (ZFL-500HLN). Here's an plt showing how the noise is affected:
<img width="530" alt="roach_comparison" src="https://cloud.githubusercontent.com/assets/713251/12178118/aa28daf0-b524-11e5-9b84-4daa62957872.png">

### New Todos

* [ ] Take spectrum analyzer data at the same time as spectrometer data (previous plot is separated by several hours).

## Thursday 7th Jan

* Attempted a setup to measure FEE receiver temperature in the lab, with a calibrated noise diode (HP346B, ENR about 15 dB). 

![y_factor](https://cloud.githubusercontent.com/assets/713251/12189073/c12ffb2a-b56f-11e5-9dd6-348a41c40bd3.png)
![boardy_rx_temp](https://cloud.githubusercontent.com/assets/713251/12189078/c6ddbd64-b56f-11e5-92e7-a64df558fd94.png)

Based on minicircuits spec sheets, we should have about 450 K, but it's coming out higher by about 100 K. We might be able to hone the measurement to bring this down a bit, but we're probably not that far off the truth. 

```
Component: GSWA-4-30  53.08K 	 -0.73dB 	 | Tsys: 53.08K 	 Gsys: -0.73 dB
Component: Gali-74    245.05K 	 25.06dB 	 | Tsys: 342.99K 	 Gsys: 24.33 dB
Component: LAT8       1539.78K 	 -8.00dB 	 | Tsys: 348.67K 	 Gsys: 16.33 dB
Component: BPF-C45+   25.06K 	 -0.36dB 	 | Tsys: 349.26K 	 Gsys: 15.97 dB
Component: LAT6       924.50K 	 -6.22dB 	 | Tsys: 372.64K 	 Gsys: 9.75 dB
Component: Gali-6     527.33K 	 18.20dB 	 | Tsys: 428.50K 	 Gsys: 27.95 dB
Component: Gali-6     527.33K 	 18.20dB 	 | Tsys: 429.34K 	 Gsys: 46.15 dB
Component: LAT3       274.15K 	 -2.89dB 	 | Tsys: 429.35K 	 Gsys: 43.26 dB
Component: coax       3901.78K 	 -11.60dB 	 | Tsys: 429.53K 	 Gsys: 31.66 dB
```
## Friday 8th Jan

* Installed delrin blocks over heaters

## Saturday 9th Jan

* Measured the amplifier 1dB compression of the FEE board. 1dB point is at about -17 dBm input power. We will be operating far under this point. Should also have data to compute IP2, but not IP3.

* Technique to measure system temperature has been honed, using Agilent spectrum analyzer instead of Anritsu handheld. 
* We've figure out a method for calibration of FEE reference states based on measured system temperature.

## Sunday 10th Jan

* Noise diode resistor value of 180 ohm was incorrect; correct value was 18 ohm. There are no 18 ohm resistors at site, so Lincoln is fabricating out of two resistors in parallel.

* Installed board Z on Antenna 256. Was not able to undo old stress-relief SMA cable extenders as connection was far down the central pole, so have not changed over to RG316 as anticipated. Nevertheless, stress on the board was low due to how far down the SMA connection was.
 
* Started an allan deviation test in the field, on antenna 256A, using a 50 ohm terminator instead of the sky. 

