There are 3 steps - tune ADC, tune quantization scale_fac/shift_fac, tune the equalization gains.

LEDA has the core antenna and the outriggers, the latter of which go through ROACH 16. However some CalTech expansion antennas go through this ROACH. Also, other expansion antennas will go though ROACHs that are processing core antennas. Although these antennas really need different gains, this can't be done with the current configuration.

## ADC Gains

$ cd /home/leda/leda_server/control/sax_control

Run hold_sky.py to put the spectrometer in the sky state for testing the ADC gains on the outriggers.

$ cd  ~/leda_server/control/health_check

Edit the `run_gains` script to your liking. Run `run_gains` and experiment with the gains to get the signal to a reasonable rms. Experimenting with the gains means: put the gains in roach_config_leda_obs.py, install the config file and reprogram (see config installation below). After running `run_gains`, a file called `ant.html` is produced, this has a list of antennas and the RMS value for each antenna.

The signal is raw voltage values, they are 8-bit and have values ranging from -127 to 127. They have a Gaussian distribution. A "reasonable rms" of these values would be about 20, 
as we wish to be conservative and ensure that the 
 values are well within the limits of -127,127. Changing the gains in the roach config will increase and decrease the rms of the distribution of the
voltage values. Here is a plot of a typical distribution of values, for antenna 6, obtained from the `run_gains` script:
<img src=Gains_Current_Current_Antenna_6.png>

There are 10 time snapshots plotted on top of each other.

## scale_fac/shift_fac

$ cd ~/leda_server/control/roach_control/

Run `l512_tune_save_4b_rms_all.sh` to get the scale_fac and shift_fac. These are put in a file with a name like l512.tune.scale.shift_2018-01-30T14_51_37.txt but the newly generated one will have a different date/time. This file name has to be put into roach_config_leda_obs.py, in the line "scale_shifts = ....". Uncomment that line so the values are available for the next step. Make sure doDigitalGains is False in the config file. Install the config file and reprogram (see config installation below). 

The scale_fac/shift_fac values operate on a per roach basis, so there are 16 of them.

The script aims to obtain an RMS of 2.3 in values that range from -7 to 7 (4-bit). This means that 0.34% of the values will be either -7 or 7. In a one second stream of data, which has 24000 samples, that means about 82 samples.

## Step equalization values

$ cd ~/leda_server/control/spectrometer_control

Run `run_antenna_report.py`. This generates a new antenna report that is used next.

$ cd ~/leda_server/control/roach_control/

Run `gen_equalizer_gains.py`. This produces equalizer_gains in a file with a name like equalizer_gains_2018-01-31T12_07_29.npy.  This file name has to be put into `roach_config_leda_obs.py` in the line "digitalGains = numpy.load ..." near "scale_shifts = ...". Make sure these lines are uncommented:

```
digitalGains = numpy.load("/home/leda/leda_server/control/roach_control/equalizer_gains_2018-01-31T12_07_29.npy")
digitalGains = numpy.roll(digitalGains, -5, axis=2)             # 5 element shift
scale_shifts = numpy.loadtxt("/home/leda/leda_server/control/roach_control/l512.tune.scale.shift_2018-01-31T11_39_16.txt")       # roach dependent
```

Set doDigitalGains = True. Install the config file and reprogram (see config installation below).

Now everything has been programmed and the correlator can be run. 

However I find that the values generated in the scale_fac/shift_fac may need to be further tuned by running [[Fast capture of voltage data]] and looking at the histograms of the values out of the quantizer. You may see
that the equalizer gains are reduced by a factor of 5 when they are loaded.

The digital gains affect the 4-bit values coming out of the quantizer. Those values have a Gaussian distribution and a range of -7 to 7, in every channel. We aim to set the gains so that the RMS of the distribution is 1.6. That means that 0.003% of the values will be -7 or 7. In a one second stream of data, which has 24000 samples, that means less than 1 sample.
Being conservative, we wish to allow for spikes such as RFI, or drifts of signal values over time. 
Here is a typical histogram of one channel:


<img src=hist_0_78MHz.png>

Although the histogram looks a bit "spikey", its is Gaussian - the spikeyness is due to having a low resolution along the x-axis.

The equalizer gains operate on each roach separately, but also on input groups of 4 within each roach. Therefore there are actually 16x4 = 64 sets of gains; a "set" of gains is an array of length 4096 that covers 4096 channels from 0 up to 98MHz.

### Config file installation

This step installs the config file in the Python libraries on the head node then reprograms the roaches.

$ cd ~/leda_server/leda_config/leda_config

Edit roach_config_leda_obs.py to change the necessary values.

$ cd ..

Run 
```
sudo python setup.py install
```

Now the config file is installed. The roaches have to be reprogrammed.

$ cd ~/leda_server/control/roach_control

```
./l512_program.py leda && ./l512_configure.py leda
```

# How to remove the step equalization from visibilities

This Python function indicates how to do it. It operates on one subband but can be generalized. The "data" array contains visibilities and is of shape (num channels, num baselines, 2, 2), where the last two dimensions are polarizations (i.e. 2x2=4). The "cfreq" parameter is the central frequency of the subband; this used to figure out channels numbers which become indexes into the gains array. The "eq_file" parameter is the Python file containing the equalization values.

One important thing in the logic is to figure out which roach groups were used for equalizing a particular baseline, and that means which roach groups operated on which stands. In the code, there is a "bl_to_stands" array that maps baselines to stands but will differ depending on baseline indexing (depending on DADA file format). Stands are numbered 0...255.
```
def equalize(data, cfreq, eq_file):
  # Load the gains that were used at quantization
  gains = numpy.load(eq_file)    
  gains = gains.reshape((64, 4096))

  # Figure out the bottom channel number for this subband
  bottom_ch_num = int(round(cfreq/CHANNEL_WIDTH-data.shape[0]/2))

  for bl in range(data.shape[1]):
    for p1 in[ 0, 1 ]:
      for p2 in [ 0, 1 ]:
        stands = bl_to_stands[bl]           # get stands from baselines
        roach_group1 = stands[0]/4          # get roach groups from stands
        roach_group2 = stands[1]/4
        for ch in range(data.shape[0]):
          data[ch, bl, p1, p2] /= gains[roach_group1, bottom_ch_num+ch]*gains[roach_group2, bottom_ch_num+ch]
```
There will still be discontinuities between subbands but if they are shifted slightly using some fitting algorithm, a smooth spectrum can be obtained.

TO DO: undo the scale/shift factors which is also roach dependent.

For TRIANGULAR DADA files, the baseline indexing is:
```
for i in range(256):
  for j in range(i+1):
    bl_idx = i*(i+1)//2+j
    bl_to_stands[bl_idx] = ( i, j ) 
```
where i, j, are stand numbers 0...255.