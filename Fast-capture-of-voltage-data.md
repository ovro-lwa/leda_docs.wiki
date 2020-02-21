The pipeline for this was developed by Ryan Monroe. Hugh Garsden put together a top level script: ledaovro:~/hgarsden/rmonroe/run_feng. The script automatically alters the gains and installs them, then calls Ryan's FAB script that runs the F engine and capture pipeline. The top level script is run as:

```
~/hgarsden/rmonroe$ ./run_feng gain1 gain2
```

where the two gains are put in place of the two gains in the /home/leda/leda_server/leda_config/leda_config/roach_config_leda_obs.py file:

```
gain = 4        # Default gain value  #### originally 4 as of june7/2017
...
gaindict['rofl16'] = 8
```

The script restores the old gains after capture. The automatic editing of the gains file by the script depends on the two gains being 4 and 8 as above, which are the defaults. The automatic editing (with sed) won't work if the gains are not as above (can make this more sophisticated).

The script takes a long time to run and KILLS the correlator. The correlator must be restarted afterwards.

30 seconds of data is captured, i.e. 30s for all channels, being 4-bit complex quantized values in the range -7 to 7. The output is in a DADA file but is a special fast capture format that is read by the scripts in ledaovro12:~/kurtosis and by Ryan's Matlab code  (<a href=http://mysupercomputerexperience.blogspot.com/2017/04/kurtosis-on-fast-capture.html>more info</a>). There are 30 files of 1 second each. The output data goes to the directories specified at the top of file fengineGrabber_gpuNodes_saveQuit.sh in the same directory as the `run_eng` script. These are date/time stamped so do not need to be altered unless you want to change the rest of the path.

Something that can go wrong: the script saves the existing roach_config_leda_obs.py so that it can put it back at the end of the run, after fast capture. The roach_config_leda_obs.py is restored, and then Python installation is run so that the file gets installed into Python as a library. Sometimes this installation fails, because Python seems to think there is nothing new to install. Therefore you should check the Python library /usr/local/lib/python2.7/dist-packages/leda_config/roach_config_leda_obs.py to make sure the old gains are put back.