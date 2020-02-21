
# Normal Operations
## Calibrating ARX

Every time the ARX gains are changed, the digital gain must be as well if equalization is being performed prior to 4-bit (re)quantization.   (Note:  As of 17 June 02, gain equalization is not in use owing to production of spectral artifacts.  So long as sampler RMS values are ~10-30, the band-averaged digital gain factor (default=4) suffices.

cd /home/leda_server/control/sax_controller/
python hold_sky.py

cd /home/leda_server/control/arx_control/
python arx_cal.50-50AT12.py

N.B.  arx_cal.py modified to target RMS~14 w/ 50-50 split between AT1 and AT2.  Rational:  RMS << 20 needed to obtain clean spectra and noise floors w/ configs such as 14-14 and 22-6 as suggested by MWE grid.  First stage amp is only 25 dB, so the latter is impossible.    Output = config/config_current     Also can be found in /home/observing_logs/arx_settings/  with datetime stamp.

### Set library to point to config_current.

vi ~/leda_server/leda_config/leda_config/arx_config.py
set default for above file: config/config_current

~/leda_server/leda_config$ sudo python setup.py install

### Apply RF gains
leda@ledaovro:~/leda_server/control/arx_control$ ./arx_apply_config.py config/config_current

## Digital Gains

cd /home/leda/leda_server/control/spectrometer_control
python generate_digital_gain_coeffs.py

backup gainsSolved.mat to gainsSolved.mat.backup16nov03_0040Z 

# Control over individual ARX channels-pairs
## Classes

setAT1( <no. dB>, stand=__ )
setAT2( <no. dB>, stand=__ )
setATS( <no. dB>, stand=__ )    split-band filter attenuation in the lower half of the band
setFilter( <no.>, stand=__ ) 
powerFEE( <0/1>, <0/1>, stand=__ )   on=1; Xpol, Ypol
applySingle( <stand no.> )

### Filter Designations

splitFilter    = 0      (Normal operation mode)
fullFilter     = 1
reducedFilter  = 2      (Narrowband around 50 MHz)
signalChainOff = 3      (FEE remains on)

## Example

    from async import AsyncCaller
    import arx
    a = arx.ArxOVRO()
        a.setAT1(30, stand=129)
        a.setAT2(30, stand=129)
        a.setATS(15, stand=129)
        a.setfilter(1, stand=129)
        a.powerFEE(0, 1, stand=129)
     	a.applySingle(129)
    
Issue commands w/ about a second in between each.
