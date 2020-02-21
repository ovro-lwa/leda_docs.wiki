Robbie should be running in a screen on ledagpu1. To start it:
```
hgarsden@ledagpu1$ screen -LS robbie bash robbie
```

It writes to a screen log. If you run it from your account then you will have the log in your directory. Instead, use <tt>sudo</tt> to change to account hgarsden (<tt>sudo su hgarsden</tt>), go to hgarsden's home directory, and run the above command.

It checks:
* If the headnode is accessible
* If the spectrometer has written a message in the last 5 mins
* If the GPU nodes can be pinged
* If at least half the GPU nodes are "ok"
* If the correlator has run "Checking pipeline health" in the last 45 minutes
* If jbod01 has 1GB free disk space (because the spectrometer writes there)

If not, an email is sent to the correlator lists.

Most of the above checks have to be done on the head node. Robbie achieves this by connecting to the head node via ssh and running scripts in <tt>~/leda_server/control/server_control</tt>. These scripts are all named ending in "_ok".
