## Manually creating a cinder volume

Attaching a volume to an openstack instance via the dashboard is easy and self-explaining.
In Linux this volume is available as a device under /dev/sdb for example.

To make the volume available for kubernetes, it is recommended to create a filesystem on it, mount it once and then unmount it again
 
First you have to create a disk partition for this device using fdisk:
`fdisk /dev/sdb`
Then you get a menu where you can add a partition and then write the partition to the disk. The name of the partition is sdb1 (partition 1 on disk b).

Second you make a filesystem on the disk using mkfs: `mkfs.ext4 /dev/sdb1`

Finally you mount the filesystem as a subdirectory in the root filesystem: 
```
mkdir /my/own/datadir
mount -t ext4 /dev/sdb1 /my/own/datadir
```
As file system type typically ext4 is choosen, hence the ext4 extensions of mkfs and the -t option in mount

You can then reference the created directory in Kubernetes pods using a hostPath volume and in Docker Swarm using a local volume
