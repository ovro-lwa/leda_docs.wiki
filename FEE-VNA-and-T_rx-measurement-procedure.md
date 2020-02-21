# LEDA FEE VNA Test Procedure

## VNA settings
Anritsu VNA Master MS2034B

```
Frequency range: 10 - 110 MHz
Num points: 500
IFBW: 100 Hz
Sweep: low-power (-25 dBm)
Averaging: 3x
```

### Calibration Notes

* 1.5m Anritsu N-type cables, 15NNF50-1.5C
* calibrated with K-type cal kit (male ended, TOSLK50A-20)
* During calibration, SMA M on Port 1, SMA F on port 2
* **No MS147** cable connected during calibration

### S-parameter measurements

#### S11 
* measured with RG316 MS147 M -> SMA F cable on Port 1
* Port 1 connected to FEE MS147 connector @ J2
* Port 2 connected via SMA M-M barrel to Port 2 @ J11 (SMA)

#### S21
* Measured setup as above for S11.
* Port power of -25 dBm is only 8 dBm below FEE 1dB compression point.
  As such, 40 dB pads added on port 1 between MS147 cable and SMA M.

#### S22

* Measured with Port 1 connected @ J11
* Port 2 connected via MS147 cable on Port 2 (probably not too important)

#### S12

* Better than measurement capacity (<-70 dB)

## File notes

* Files should be saved as touchstone (.s2p), not .mna
* Filenames should be `initials-brdid-sparam` e.g. `dcp-a1-s11.s2p`
* Filename for 40dB pads should be `dcp-a1-s21-40db` for differentiation


# LEDA FEE noise diode calibration procedure

## Spectrum Analyzer

Agilent CXA N9000A
```
Frequency range: 10-100 MHz
RBW: 100 kHz
VBW: 100 Hz
Number of points: 1001
Averaging: 4
```
## Noise source

* HP346C calibrated noise diode, SMA F output, 28V input
* ENR is 15.37 at 10 MHz, 15.43 at 100 MHz, 15.27 at 1 GHz.
* 6dB and 10 dB attenuators added inline to provide colder loads
* RG316 MS147 M -> SMA F cable connects 346C to to FEE @ J2
* Affect of cable and attenuators needs to be calibrated out.
* VNA measurements of cable and attenuators used for calibration.

![rx-temp-measurement](https://cloud.githubusercontent.com/assets/713251/12244758/0652ef72-b85a-11e5-8da3-1fc76e3dc014.jpg)