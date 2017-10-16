The [SolarNode Deploy Guide][deploy-guide] describes how to deploy the SolarNode platform
using a _base platform_ and _additional components_. This guide describes how to make
use of the [S3 Setup][s3-setup] and [S3 Backup][s3-backup] plugins to make management
of a set of similar nodes easier by storing the settings on Amazon S3.

# Deployment plan

The goal of this S3-based deployment strategy is to create a customized
SolarNode OS image that:

 1. At first boot will download and install the latest setup package available.
 2. Perform backup and restore operations to and from S3.
 3. Respond to a SolarNetwork instruction to update to, or rollback to,
    a specific setup package version.

To accomplish those goals, this guide will show how to setup a S3 bucket
with the necessary setup metadata and resources, and to customize a standard
SolarNode OS image so it supports using that S3 bucket from the start.

# S3 setup

TODO

# Customizing the OS image

This guide assumes you're starting from a SolarNode OS image, such as the
[Raspberry Pi SolarNode image][pi-image]. You will then make changes to that
image so you can then deploy as many nodes as you like using your specific
configuration.

For Linux based images, the easiest way to customize the image file is to
attach a loop device to the file, and then mount the `SOLARNODE` partition
from that device. In Debian derivatives, the `mount` package provides the
`losetup` tool for managing loop devices.

For example, if you are using the aforementioned [Raspberry Pi image][pi-image]
you'd have an image file named `solarnode-deb8-pi-1GB.img`. You can attach
a loop device like this:

	sudo losetup -P -f --show solarnode-deb8-pi-1GB.img

That will print out the name of the loop device that was attached, for
example `/dev/loop0`. That will also have created devices like `/dev/loop0p1`
for any partitions
found in the image file. In the case of the Raspberry Pi, there are two
partitions: a boot partition and a root (SOLARNODE) partition. The root
partition is the one you'll want to mount, like this:

	mkdir /mnt/SOLARNODE
	sudo mount /dev/loop0p2 /mnt/SOLARNODE

Those commands will mount the SolarNode image as `/mnt/SOLARNODE` and from
there you can start to modify the image. Once you've finished your changes,
you must both unmount the filesystem and disconnect the loop device:

	sudo umount /mnt/SOLARNODE
	sudo losetup -d /dev/loop0

At this point, your image file can be copied to the boot media (e.g. an
SD card). For example you can use a USB based SD card reader and copy
the image using `dd` along the lines of:

	sudo dd of=/dev/sdd conv=sync,noerror,notrunc bs=2M if=solarnode-deb8-pi-1GB.img

In that example, `dev/sdd` is the SD card device assigned when it was inserted
into a USB card reader. You would need to adjust that to match whatever device
is assigned on your system.


# Initial SolarNode configuration

The S3 credentials and other settings must be available when SolarNode starts up
if the initial update from S3 is to work properly. This can be accomplished by
adding a few of configuration files to your customized SolarNode OS image, so
SolarNode is configured properly when it first boots up.

First, the `conf/services/net.solarnetwork.node.backup.s3.S3BackupService.cfg` file
is where the S3 credentials, bucket name, and region settings are configured. A
typical file looks like this:

```
regionName = us-west-1
bucketName = mybucket
accessToken = ABABABABABABABABABAB
accessSecret = asdfjkl/asdfjk/asdfjkl/asdfjkl/asdfjkl/a
objectKeyPrefix = solarnode-backups/
```

Next, the `conf/services/net.solarnetwork.node.setup.s3.S3SetupManager.cfg` file
is where you can customize the S3 path that SolarNode will look for setup
package versions at. By default, it will look in `solarnode-backups/setup-meta/`
but if you need to manage different sets of nodes with different configuration needs,
then you can customize that in this file. For example you might need to manage
sets of nodes deployed on different types of hardware. In that scenario you could
create different configuration groups by adding a hardware name to the S3 path.
A typical file looks like this:

```
objectKeyPrefix = solarnode-backups/raspberry-pi/
```

**Note** that `setup-meta/` will automatically be appended to this value, so you
shouldn't add that here.

Finally, the `conf/services/net.solarnetwork.node.backup.DefaultBackupManager.cfg`
file is where you can configure SolarNode to use the [S3 Backup][s3-backup] service
by default, rather than the local file-based service. A typical file looks like this:

```
preferredBackupServiceKey = net.solarnetwork.node.backup.s3.S3BackupService
```



 [deploy-guide]: SolarNode-Deploy-Guide
 [pi-image]: https://sourceforge.net/projects/solarnetwork/files/solarnode/pi/
 [s3-backup]: https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.backup.s3/
 [s3-setup]: https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.setup.s3/
