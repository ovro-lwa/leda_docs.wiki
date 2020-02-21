# Command Art


Example 1
```
for i in `seq 1 11`; do ssh ledaovro$i df -h /data2; done
```
Generate disk space assessment.

Example 2
```
for i in `seq 1 11`; do ssh ledaovro$i "screen -ls"; done
for i in `seq 1 11`; do ssh ledaovro$i "echo 'ledaovro', $i  && screen -ls"; done
```
Generate a list of screens to ensure what should running is running.

Example 3
```
for i in `seq 1 11`; do ssh ledaovro$i "find /data? |grep dadabad | xargs -L1 rm"; done
```
Delete dada files w/o correct headers (.dadabad extensions).

Example 4
```
for i in `seq 1 11`; do ssh ledaovro$i "cd in_place; rm screenlog.0; sh run"; done
```
Run compression.

Example 5
```
for i in `seq 1 11`; do ssh ledaovro$i sh ./run_moveh5 ; done
```
Move data to longterm storage from active data acquisition disks on each node.
Double quotes are optional since there is only one command specified after ssh.
