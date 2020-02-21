## Disk configuration

Looking at the front of the servers, the four drive bays are:

    sdb sdd
    sda sdc

The /etc/fstab file on each server is set up as follows:

    sdb (SATA 6G): Always mounted as /data1
    sda (SATA 6G): Always mounted as /data2
    sdd (SATA 3G): Always mounted as /data3
    sdc (SATA 3G): Not specifically mounted
    OS disk (labelled "0"): Always mounted as / (by UUID)

So the physical layout is:

    data1 data3
    data2 OSdsk

(where the OS disk could theoretically be placed into any slot).

The data disks are formatted with a single ext4 partition. As of 2015/02/17, the disks in /data1 and /data2 are 1TB while /data3 is 2TB.

## Formatting a new disk
Here we assume the new disk is in slot sdX.

    $ sudo fdisk /dev/sdX
    Enter command 'p' to see existing partitions (should be none).
    Enter command 'n' to create a new partition.
    The default settings provide what we want (single primary partition over whole disk), so you can just press Enter 4 times.
    Enter the command 'w' to actually write the new partition.
    $ sudo mkfs.ext4 /dev/sdX1 <-- Note the '1' on the end, indicating the new partition we just made 

Note: Deviations from default ext4 settings are not recommended, as some non-default settings have been found to cause disk I/O errors while writing correlator data.