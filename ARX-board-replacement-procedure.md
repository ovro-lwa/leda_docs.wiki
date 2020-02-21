### Physical install

1. First step is to cut the power to the ARX rack. The breaker is located in the grey cabinet just inside the shielded door on the left. The breaker is labelled ARX / CB 10
2. The ARX rack is located in the corner farthest away from the entrance. To open the rack doors, slide the plastic cover up, and press the button. When turning the handle, be careful not to put too much torque on it (hold near the connector), and press the rack in with your other hand.
3. Find the faulty ARX board and replace it. You'll need to unplug the power on both sides, as well as the SPI ribbon cable.
4. Connect everything back up and reapply the power. Check that the boards are lit up again before leaving.

*Unless you power cycle the entire ARX rack, the newly installed board is very unlikely to respond to SPI requests*

### Reprogramming the ARX boards

1. There are a set of scripts in the [leda_server/scripts](https://github.com/ledatelescope/leda_server/tree/master/scripts) directory that will let you reprogram the ARX, check the RMS levels at the digitizers, and run a report on the antenna spectra. These scripts can be run on your local machine; you'll need to have the leda password in order to do this, and an install of python.
2. The script you're after is `arx_program_and_check.py`. Run it from the command line by
    ```
    python arx_program_and_check.py
    ````

3. The script will reprogram and then download diagnostic PDF files. Have a look, and if they appear OK then your job is done.

