# SolarNode Prebuilt OS Images

The fastest way to get started with a SolarNode device is to use one of the prebuilt OS images. If your hardware is supported, then getting a SolarNode up and running using one of those images is the easiest way to get started.

The standard SolarNode images are available for download [on SourceForge][images].

 * [Raspberry Pi][pi]
 * [Orange Pi][orange-pi]
 * [eBox 3300][ebox] (or generic i386)
 * [Beagle Bone][bbone]
 * [Android Mini PC][minipc]

# Copying an image to a SD card

The images files are compressed using `xz`. This is available on most U*nx systems. The `dd` tool can copy the uncompressed image data to a SD card.

## Insert SD card

Insert the SD card into your computer. If your computer does not have an SD card reader, then use something like a USB SD card adapter. Once inserted, find the OS device name for the card. For example on Linux it might be `/dev/sdb`. If your OS automatically mounts any existing partition(s) from the card, **unmount the partition(s)** because the copy process will be writing over them. For example:

```sh
$ umount /dev/sdb1
```

## Copy image to SD card

Copy the image to the SD card, using a command like this:

```sh
$ xz -cd solarnode-XYZ.img.xz |dd of=/dev/sdb bs=4M
$ sync
```

Substitute `solarnode-XYZ.img.xz` for the actual name of the image file you have, of course.

# Boot SolarNode

Insert the SD card into your device and power the device on. SolarNode will boot up, and eventually a login prompt will be available. The default login is `solar` and password `solar`.

The node will also attempt to acquire an IP address via DHCP, using a hostname of `solarnode`. After a few minutes (the first boot especially takes longer than others), depending on your network setup the SolarNode web GUI will be available at <http://solarnode/>. If that doesn't work, use the IP address of the node, e.g. <http://192.168.1.5/> (substituting the node's actual IP address).

If you don't know the node's IP address, you can log into the node and run `ip addr` to show it.

To continue, you will want to [associate your SolarNode with SolarNet][associate].

  [images]: http://sourceforge.net/projects/solarnetwork/files/solarnode
  [pi]: https://sourceforge.net/projects/solarnetwork/files/solarnode/pi/
  [orange-pi]: https://sourceforge.net/projects/solarnetwork/files/solarnode/orange-pi/
  [ebox]: https://sourceforge.net/projects/solarnetwork/files/solarnode/ebox/
  [bbone]: https://sourceforge.net/projects/solarnetwork/files/solarnode/bbone/
  [minipc]: https://sourceforge.net/projects/solarnetwork/files/solarnode/minipc/
  [associate]: SolarNode-Associate
