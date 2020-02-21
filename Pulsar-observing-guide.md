## Observation setup

Note that before trying to run any script that runs on multiple servers, run ~/start_loginfree_shell.sh
And if you ever get permission denied on a script that connects to multiple servers, 
```
~/start_loginfree_shell.sh
```

Firstly, you'll want to make sure that the gain levels in the analog systems (ARX), and the digital system are OK. To do so, first connect to the web GUI via an ssh tunnel:

        ssh -N -f -L 1234:ledaovro.lwa.ovro.caltech.edu:1234 leda@ledaovro.lwa.ovro.caltech.edu

Then open a browser and go to <HTTP://localhost:1234>.

First, check the ARX (analog systems). Go to <http://localhost:1234/adc_rms> and click 'refresh' under the colored grid. The average RMS should be close to 32, a light blue color.

Next, check the digital gain (on the same page). Click refresh and check the bit histogram has an RMS close to 3.

Next, check the antenna bandpasses look OK. Go to <http://localhost:1234/antenna_report> and refresh the plots.

## Cluster status

Next, we make sure all the GPU servers are up and running. Check they are on by pinging them:

```
  leda@ledaovro:~$ ./leda_server/control/health_check/ping_check.py
```

If all ledaovroX are down:
```
  $ ./power_on_servers.sh
```
and wait until they come up.

If any ledaovroX-ipmi are down:
```
  $ ssh ledaovroX
  $ sudo ipmitool mc reset cold
```

and try again after ~1 min. If it still doesn't respond, it may require manual power cycling. 
Rebooting a node while its ipmi is down presents a risk of not being able to boot the machine again without physical intervention.

Check local disk space:
Ensure NFS mounts are up:
```
  leda@ledaovro:~$ sudo mount -a
  leda@ledaovro:~$ df -h
```

### Running beam former after ASTM

If the correlator has been run in ASTM mode prior to running the beam former, then the frequencies will be shifted and have to be reset for the beam former.
```
  leda@ledaovro:leda_server/control/roach_control$ ./l512_configure.py leda 

  leda@ledaovro:leda_server/control/server_control$ fab regenerate_dada_headers && fab sync_correlator_scripts
```
### Stopping the correlator

Go to the screens called "run_obs_leda" and "outriggers", and Ctrl-C in them. To make sure everything is dead, go to ~/leda_server/control/server_control and run "fab stop_observation". Switch the outriggers to sky state by running "python ~/leda_server/control/sax_control/hold_sky.py". Normal switching can be resumed by running start_pps_switching.py in the same directory.

## Beamformer operation

The script ~/hgarsden/bf_run is an example script that runs the beam former in a (slightly) automated fashion. It runs track_source or scan_source in a screen, starts the beam former, and then waits for track/scan source to exit, then stops the pipeline (next section). Later in this section there is more detail about what the script does internally, what to do by hand if the script isn't used. The script is run as:
```
  leda@ledaovro:~/hgarsden$ ./bf_run scan|track SOURCE PULSAR_PERIOD (secs)
```
It can be run from crontab and/or in a screen so it can be run at night. The first argument indicates if scan_source.sh or track_source.sh is to be run. The SOURCE argument can be an object name as listed in scan_source.sh, or it can be an RA/DEC pair surrounded by quotes (the quotes are important). The PERIOD is optional but should be included for pulsars. Here are examples of ways of running the script:
```
  leda@ledaovro:~/hgarsden$ ./bf_run scan cyg
  leda@ledaovro:~/hgarsden$ ./bf_run track "23:23:27.8 57:18:34.000"      # source specified by location
  leda@ledaovro:~/hgarsden$ ./bf_run track B0329+54 0.7145       # pulsar

```

### Details of beam former operation

Beamformer output data:
  Currently written to `/data1/one/` and `/data1/two`
  Fold data (probably junk) written to `/data1/one` and `/data1/two`

Start the beamformer pointing updates (can be done before launching pipelines)
```
  leda@ledaovro:~/ben_bf/leda_dbbeam3$ ./track_source.sh ra dec
```
OR
```
leda@ledaovro:~/ben_bf/leda_dbbeam3$ ./track_source.sh [cyg|cas|vir|B0950+08|B1929+10]
```
Source tracking will continuously send weight updates to the remote beamformer pipeline processes.
You will get a 'resource unavailable ZMQError' until you start up the pipeline process "start_beamformer.sh"(note that PULSAR_PERIOD is optional):
```
  leda@ledaovro:~$ ./start_beamformer.sh PULSAR_NAME PULSAR_PERIOD (seconds)
```

If you are running scan_source.sh, then you are are liable to miss data for the first pointing, unless the beam former is started first, or scan_source.sh waits for a while (sleeps) so that the beam former is running.

Check pipeline process status
```
  leda@ledaovro:~$ ./dispatch_to_servers_cmd.sh "ps -ef | grep -i leda"
```

Start data flow from the roaches
```
  leda@ledaovro:~$ ./syncstart.py
```

View status of data capture
```
  leda@ledaovro:~$ ./dispatch_to_servers.sh tail_udpdb.sh
```

The output for ledaovro1-11 should ideally look like this:
```
  R=10.715 [Gb/s], D= 0.0 [MB/s], D=0 pkts, s_s=3695112
  R=10.715 [Gb/s], D= 0.0 [MB/s], D=0 pkts, s_s=3693279
  R=10.716 [Gb/s], D= 0.0 [MB/s], D=0 pkts, s_s=3697527
```

If not (e.g., R<10.7, or an error message), then stop/kill everything
and try again. If it still fails after 3 attempts, consider rebooting
the servers (su root, cd, ./dispatch_to_servers.sh reboot.sh).

### Timing

Once the beam former is running, it is continually taking data. The track_source and scan_source scripts only change the pointing direction. Inside those scripts there is a loop that calls a Python script every X seconds, to adjust the direction. This means that the beam former will looking in the same direction for X seconds.


## Stopping / restarting pipeline 

Stop data flow from roaches
```
  leda@ledaovro:~$ ./stop_roach_flow.sh
```
Kill pipeline processes
```
  leda@ledaovro:~$ ./dispatch_to_servers.sh kill_udpdb_and_logs.sh
  leda@ledaovro:~$ ./dispatch_to_servers.sh killall_leda.sh
```

## Data analysis

Visualize the output of source scans using this script:
```
ledaovro$: ~/ben_bf/beam_power.py  FILE
```

One window will be displayed with two graphs inside it:  spectrum and scan in angle (time).

To get a listing of what files are available on the nodes, run 
```
ledaovro$ ~/hgarsden/find_bf_files 
```

Convert beamformer .dada file to filterbank .fil file (using europa1)
```
  leda@europa1:~$ ./beam_dada2fil.py scale DM outpath infile1 [infile2 ...]
```
Scale is necessary because this script writes 8-bit ints and they can be scaled to within -127, 127. However this needs to be done by trial and error. A typical scale value is 2.5. Using integers will still produce rounding errors. There is another version of the script called beam_dada2file32.py that generates floating point data. The resulting file will be much larger of course.

Merge filterbank files containing different subbands together into one file
```
  leda@europa1:~$ fil_merge.py outfile infile1 [infile2 ...]
```

## Beamformer calibration

There is a script ~hgarsden/run_bf_cal.sh that automates the process. It can be run as a cron job or scheduled using "at", so that calibration can be done during the night. For example the script can be scheduled using "at" with the following command, assuming it is supposed to run at 4.30am the next morning:
```
ledaovro:~/hgarsden$ at -f run_do_cal.sh  4.30am
```
The script has no arguments and can be run from the command line as:
```
ledaovro:~/hgarsden$ run_do_cal.sh
```

The script run_do_cal.sh creates a screen that runs do_bf_cal.sh. The screen will dump a log; the name of the screen is do_bf_cal. The script runs the commands listed below but does not run scan_source.sh at the end to check the calibration. 

This is the detail of what needs to be run for calibration:

Run a chandump observation (dumps 1 freq chan each second, cycling through all chans)
```
  leda@ledaovro:~$ ./start_chandump.sh
```

Start data flow from the roaches
```
  leda@ledaovro:~$ ./syncstart.py && sleep 119 && ./stop_roach_flow.sh
```

Convert .dada files from a chandump observation to calibration files (.npy) and sky images (.png). Delete the gains files in ~/ben_bf/gaincal/gains before running this, otherwise new ones won't be generated.
```
  leda@ledaovro:~/ben_bf/gaincal$ ./run_all_process_chandumps.sh 2015-08-26-02:20:38 1 11
```

For this, you need the file stamp (`2015-08-26-02:20:38` in the example). Find this by using
```
ls /nfs/data/ledaovro1/data2/one/ | grep <date yyyy-mm-dd>
```
./run_all_process_chandumps.sh generates gain values and sky_images in the directories ~/ben_bf/gaincal/{gains,sky_images}_DATE , where DATE is the date on which they were generated. To use this calibration data for an observation, the directories have to be renamed ~/ben_bf/gaincal/{gains,sky_images} i.e. the DATE is removed.

Check the generated sky images for each channel for quality and consistency. The script ~/ben_bf/make_bf_movies will make movies of the sky_images and the gains; it assumes the data is in the most recently created ~/ben_bf/gaincal/{gains,sky_images}_DATE directories. The output will be several MPG files with names like bf_movie_sky_image_DATE_xx.mpg.

Run a test scan across a strong source to confirm operation.  This takes ~ 2 minutes.
Before starting, control-C any ongoing tracking.
Data are written automatically to /data1/one and /data1/two on each server's local disk.  No other action is required.
```
  leda@ledaovro:~/ben_bf/leda_dbbeam3$ ./scan_source.sh ra dec
```
OR
```
leda@ledaovro:~/ben_bf/leda_dbbeam3$ ./scan_source.sh [cyg|cas|vir|B0950+08|B1929+10]
```

### Scheduled calibrations

There is a cron job available to run the calibration whenever CygA is 30deg in elevation and rising. The script that does this is ~hgarsden/trigger_bf_cal.py; it checks every hour to see if CygA is in the right position, and starts the calibration if it is. This schedule will not be needed all the time, and sometimes a different source may be wanted (like CasA). To stop the calibration from being run, edit the script ~hgarsden/trigger_bf_cal.py and comment out the line beginning with "subprocess.call". The crontab will still run, and a log file is written in ~hgarsden/trigger_bf_cal.log, so you can see when the calibration would be run - this is useful for testing. To use a different source, or different rules, the script will have to be modified.

## Cleanup Commands

Remove old chandump files from the local disks on the GPU servers
```
ledaovro$ ~/dispatch_to_servers_fast.sh delete_all_chandumps.sh
```
Move data to ZFS from server local disks
```
screen -x move
fab move_data
ctrl+A then D to detach
```
Move .dada files from the RAID0 partition (ledastorage) to the ZRAID2 partition (longterm).
```
cd ~/leda_server/control/storage_control
./move_to_longterm.py prefix   
```
where the prefix is the YYYY-MM-DD string used by to name dada files.

Login to ledastorage.
```
cd /tmp
chmod +x move_to_longterm.sh
sudo ./move_to_longterm.sh
```