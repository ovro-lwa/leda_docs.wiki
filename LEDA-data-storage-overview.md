## Data formats and compression

DADA data are converted to compressed HDF5 using bitshuffle and (lossless) LZ4, achieving 2.1-2.5x compression depending on the data.

Thoughts regarding further compression strategies not yet implemented (HG 17Jan20 T-1)
1. Delete the data belonging to the bottom two sub-bands.
2. Apply baseline-length dependent averaging.
3. Get rid of some time at the start and end of the LEDA observing window.
4. In a DADA file, zero out known bad stands, and these zeros will compress more. 

Re option 4:  The definition of “bad stands” is my current flag set, but not including the CalTech hyper outriggers, which are usually flagged.   LEDA outrigger data is zeroed in part of the DADA file in the TRIANGULAR format, because the outrigger data is now placed in a separate section (which increases the file size).  I experiment  with
zeroing 57 stands, and  use a DADA file with 10 correlator dumps in it that compresses to about half original size before zeroing the 57 stands. Then I decompress it, zero out the 57 stands, and recompress it. The sizes for these different states are:


Original file size: 1546094976
Compressed size: 747643986	Compression factor: 2.07
Compressed after zero out 57 stands size: 588747250		Compression factor: 2.63

##  Data Rate

For a 13h50m observation, on consecutive days, the following is a practical demonstration of how quickly correlator data accumulates 

``` 
$ df
ledastorage-10g:/longterm1920a 229774839936 199167885312 30606954624  87% /nfs/longterm1920a
ledastorage-10g:/longterm1920a 229774802432 206616512256 23158290176  90% /nfs/longterm1920a
```

Aggregate delta = 7,448,664,448 blocks x 1024 Bytes = 7.62743239 TB <br>
Aggregate rate  = 551.380655043 GB/hr = 153.161283 GB/s <br>

Per GPU server <br>
693.402944979 GB <br>
50.125514107 GB/hr <br>
13.923754 MB/s  or 111.390031 Mb/s <br>

The above refers to data that have been compressed by the scripts running on each GPU server.  See below.

```
leda@ledaovro6:~/in_place$ screen -x
There are several suitable screens on:
	3978.xgpu_screen	(12/20/2019 10:55:32 AM)	(Detached)
	3469.moveh5	(12/20/2019 10:55:00 AM)	(Detached)
	3023.compress_in_place	(12/20/2019 10:54:37 AM)	(Detached)
```
```leda@ledaovro6:~/in_place$ more run
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/nfs/home/leda/hgarsden/dada2cuwarp
cd ~/in_place
screen -d -m -LS compress_in_place sh compress_in_place
```




##  File Systems

### As of 19Dec15

* /longterm1920a/: striped, 40 disks, expansion chassis (23 front; 17 rear), 100 GB SSD cache, visible over nfs from the GPU servers.  Raidz2.  4 vdevs of 10 disks each.

### As of 18Dec20

* /longterm1819a/: striped, 36 disks, internal to server chassis (24 front; 12 rear), 100 GB SSD cache, visible over nfs from the GPU servers.  Raidz1.  7 vdevs of 5 disks each.

* /longterm1819b/: striped, 40 disks, expansion chassis (23 front; 17 rear), 100 GB SSD cache, visible over nfs from the GPU servers.  Raidz2.  4 vdevs of 10 disks each.

One spare disk resides in the server chassis.


### As of date ????

* /jbod00/zfs_jbod00: stripped, 18 disks, internal to server chassis (16 front; 2 rear), 100 GB SSD cache, visible over nfs from the GPU servers

* /jbod01/zfs_jbod00: stripped, 18 disks, internal to server chassis (8 front; 10 read), 100 GB SSD cache, visible over nfs from the GPU servers

* /mini/zfs_mini: raidz1, 3 disks, expansion chassis, visible from data processing servers (expansion chassis)

* /longterm/zfs_longterm: raidz2, 4 vdevs, 10 disks each (expansion chassis), write speed = 4x individual disk, read speed faster

One spare disk resides in the expansion chassis. It is intended for use with mini or longterm, write speed = 1x individual disk (150 MB/s demo'd), read speed faster

/sda3: OI 151a9 system disk, 100 GB SSD **(disused)**

/rpool: OI 2016.10 hipster system disk, 100 GB SSD

## Access

user and passwords: see original page.

IPMI interface 169.254.128.45

## NFS optimizations

Note: These have been added to fstab, and are left here for reference.

The nfs needs to be unmounted and remounted with the following options:

sudo mount -t nfs -o rsize=131072,wsize=131072,nfsvers=3,proto=tcp ledastorage-10g:/storage0/zfs_storage0 /nfs/ledastorage

To get the required write speed. I think it should be able to just throw this in the fstab and then it won't be a problem, but wanted to make sure you guys had the line in case you need it: DP or BB