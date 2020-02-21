
```
/home/leda/leda_server/control/sax_control 
```
contains Py scripts for starting and stopping LEDA-outrigger FE switching, and for setting states.  The originally intended PPS trigger does not result in 100% certain synchronization of states across the 10 signal paths.  As a result, LEDA runs use 5s switching (15s cycle) and explicit setting of states: see 

```
/home/leda/leda_server/control/spectrometer_control/outrigger_ljg_apr_2016/run_outriggers_2016.py
```

The sax controller class in /home/leda/leda_server/control/sax_control supports the following functions:
```
import sax
s = sax.SaxController()
s.______()
```
* start()  --  print s.start()
* check_switching()
* read_pps_counter()
* off()
* hold_a()  -- same as sky
* hold_b()  -- same as cold
* hold_c()  -- same as hot
* hold_sky()
* hold_cold()
* hold_hot()
* check_state()  -- N.B. requires timesleep(3) following
* check_switching()
* set_switching_waits(#,#,#)

The ability to check what state was removed, as it seemed to mess up what state it was in (ben dubbed this the "Schrodingers instability").

