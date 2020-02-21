### LEDA

The correlator and spectrometer acquisition for mission data run independently.  Separate instructions for each are below.  For LEDA, the correlator runs continuously and writes to disk according to conditions listed in a schedule file.  (Note that ASTM and LEDA, for the time being, have different configurations bearing on frequency bands.) The spectrometer simply runs continuously.

### Looking in on the pipelines, are they active?


```
/home/ledaovro/home/leda$ screen -ls
```
The following is a sign of correlator health:
```
There are screens on:
	23048.schedule	(05/25/2016 04:08:39 PM)	(Detached)
	21289.outriggers	(05/25/2016 04:08:11 PM)	(Detached)
	14640.run_obs_leda	(05/25/2016 04:07:29 PM)	(Detached)
	14615.web_gui	(05/25/2016 04:07:08 PM)	(Detached)
	14609.rfi_monitor	(05/25/2016 04:06:45 PM)	(Detached)
	14602.site_monitor	(05/25/2016 04:06:24 PM)	(Detached)
	14265.redis	(05/25/2016 04:05:27 PM)	(Detached)
7 Sockets in /var/run/screen/S-leda.
```

Check whether the disk write threads are running on each server:
```
cd ~/leda_server/control/server_control you run:
fab diskmon_rx
```
For context, read on.

### Initial bringup after power failure

1. Restart servers
   ```
   leda@ledaovro:./power_on_servers.sh
   ```

2. reprogram roach boards
   ```
   leda@ledaovro:~/leda_server/control/roach_control$./l512_program.py leda && ./l512_configure.py leda
   ```

### Correlator bringup from scratch

In the case of a power outage, the correlator needs to be brought back up. Below are step-by-step details.

0. Start login-free shell

   ```
   leda@ledaovro:./start_loginfree_shell.sh
   ```


1. Reprogram roach boards:

    ```
    leda@ledaovro:~/leda_server/control/roach_control$ ./l512_program.py leda && ./l512_configure.py leda
    ```

2. Reprogram ARX boards:

    ```
    leda@ledaovro:~/leda_server/control/arx_control$ ./arx_apply_config.py config/config_current
    ```

3. Start redis server:

    ```
    leda@ledaovro:~/leda_server/redis$ screen -dmLS redis ./redis-server
    ```

4. Start site monitor script:

    ```
    leda@ledaovro:~/leda_server/redis$ screen -dmLS site_monitor ./site_monitor.py
    ```

5. Start RFI monitor script:

    ```
    leda@ledaovro:~/leda_server/control/spectrometer_control$ screen -dmLS rfi_monitor ./run_rfi_monitor.py
    ```

7. Start the Website GUI:

    ```
    leda@ledaovro:~/leda_server/roachnest$ screen -dmLS web_gui ./roachnest.py
    ```


8. Finally, start the xGPU pipeline up and running:

    ```
    screen -LS run_obs
    leda@ledaovro:~/leda_server/control/server_control$ ./go_leda.sh
    ```

## Restarting the correlator pipeline

0. Start login-free shell

   ```
   leda@ledaovro:./start_loginfree_shell.sh
   ```

Check the last-run pipeline has stopped, and if not, stop it

    ```
    screen -x run_obs
    press ctrl+C if you can connect, otherwise it should be stopped
    ```

Make sure the old pipeline is totally dead

     ```
     leda@ledaovro:~/leda_server/control/server_control$ fab stop_observation
     ```

And restart the pipeline

     ```
     leda@ledaovro:~/leda_server/control/server_control$ ./go_leda.sh
     ```


Reprogram roach boards (not always needed, only do this if you have trouble):

     leda@ledaovro:~/leda_server/control/roach_control$ ./l512_program.py leda && ./l512_configure.py leda

### Spectrometer

Check on the outrigger spectrometer script & restart it

    screen -x outriggers
    detach from screen with ctrl + A, then D

If this is not running:

     cd ~/leda_server/control/spectrometer_control/outrigger_ljg_apr_2016
     screen -dmLS outriggers python run_outriggers_2016.py


The spectrometer can be run at any time (if the correlator ROACH firmware is programmed).  Run:
```
leda@ledaovro:~/leda_server/control/spectrometer_control/run_antenna_report.py
```
Data will be saved to ~/observing_logs/ant_reports/ant_report.hkl, 
which can be opened with hickle (https://github.com/telegraphic/hickle/) or h5py.

#### Failure modes

If you obtain a run time error such as this:  

```
    Traceback (most recent call last):
      File "run_outrigger_report.py", line 123, in <module>
        plot_outriggers(pmin=50, pmax=90)
      File "run_outrigger_report.py", line 62, in plot_outriggers
        a0, sps = snap_outriggers(r16, 1)
      File "/home/leda/leda_server/control/spectrometer_control/ledaspec.py", line 98, in snap_outriggers
        acc_cnt = r16.wait_for_acc(acc_cnt)
      File "/home/leda/leda_server/control/spectrometer_control/ledaspec.py", line 77, in wait_for_acc
        raise RuntimeError("Acc timeout: acc_cnt %i" % acc_init)
    RuntimeError: Acc timeout: acc_cnt 1
```
then try one of these

* cd ~/leda_server/control/roach_control/
./l512_configure.py leda

* and if that fails
./l512_program.py leda && ./l512_configure.py leda

& and if that fails, power cycle the roaches


### Starting leda disk write and ASTM stream

The ASTM stream starts automatically when the pipeline is brought up.

The pipeline starts with disk write disabled. Disk write is enabled using 

```
leda@ledaovro:~/leda_server/control/server_control$ ./dbdisk_control.py start    [or stop to stop it]
```

### LEDA disk write scheduler 

To enable the scheduler, start a screen

```
screen -x sched
(if that doesn't work:)
screen -LS schedule

then 
cd ~/leda_server/control/server_control/schedules
./dbdisk_scheduler.py schedules/leda_schedule.txt
```
(Write your own schedule and put it in schedules).  The file noted above includes a nightly window of 4h, cal data collection on Cyg and Cas, and off-zenith observations of each.

This schedule is also on the bottom of the web page referenced below.  An SSH tunnel is required.

```
localhost$ ssh -N -f -L localhost:9999:localhost:80 leda@ledaovro.lwa.ovro.caltech.edu

http://localhost:9999/windows.php
```



### Move compressed data (.dadah5) from local server disks to ledastorage:/longterm

On each storage server:
```
./run_moveh5
```

### (OBSOLETE) Move data from local server disks to ledastorage node
```
screen -x move
fab move_data
ctrl+A then D to detach
```

### (OBSOLETE) Moving data from the ledastorage _acquisition_ to _longterm_ partition
```
cd ~/leda_server/control/storage_control
./move_to_longterm.py <prefix>   
```
where the <prefix> is the YYYY-MM-DD string used by to name dada files.
On ledastorage:
```
cd /tmp
chmod +x move_to_longterm.sh
sudo move_to_longterm.sh
```
