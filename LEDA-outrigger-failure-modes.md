Here are failure modes that have occured in the past, with some notes on how to diagnose and fix them. 

Be careful not to damage the boards when attempting to diagnose! Turn the power off (using script in `~/leda_server/control/sax_control`), and if working in the ARX rack turn off power by flipping the jumper in the fuse box (just inside the door of the shelter on the left).

### Switching failure / missing state

The first thing to check is to measure the voltages at the antenna: they should be 17, 20 and 23 V. If these are wrong, you'll need to retune them (on the switching assembly), so will need a very fine jeweller's screwdriver to turn the potentiometer, and also a small hex driver to remove the panels. 

### FEE failure

The most common are:

  1. Failed noise diode
  2. Failed amplifiers
  3. Damaged inductor @ L4

### Diagnostic tests

  1. Measure voltages across components with a multimeter. Look for discrepancy.
  2. Measure resistance across components with a multimeter. Again, look for discrepancy.
  3. Connect board up to spectrum analyzer, check switching by controlling DC voltage to 17, 20 and 23V
  4. Connect board up to VNA, measure S parameters.

### Previous issues

#### System temperature << 400 K

Broken/incorrect inductor at L4, allows RF through to output pin of all LNAs, resulting in non-linearity. 

#### Major bandpass problems or S11 > -20 dB @ J2

Broken Gail-74 amplifier. Can check by measuring voltage drop across bias resistors (i.e. between DC and the output pin), it should read about 6.7 V.

#### S22 > -25 dB at SMA output

Broken inductor @L4, or Gali-6 amplifiers after 

#### Noise diode: power levels low

Incorrect resistor in noise diode box -- should be 18 ohm, not 180 ohm.

#### Noise diode: complete failure

Unknown - possibly current regulator issue (IR). If voltage drop across IR is >> 2 V there's probably something wrong with the noise diode circuit.

Can check if the diode paths are switching properly by connecting a noise source or similar to the MS147 connectors looking in to the switch. 

### CRX failure

So far, only the first-stage amplifiers have been known to fail on the CRX. The solution is to replace them; the part is Minicircuits ZFL-500LN+.

### Bias-T failure

We identified one Bias-T (located on the switching assembly) with a S21 of between -1 to -3 dB. This may result in a peculiar bandpass.

### SAX failure

First attempt a power cycle. If that doesn't work, check the fuse, then the ethernet connection, and then abandon hope.
