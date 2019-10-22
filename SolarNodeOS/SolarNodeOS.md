# SolarNodeOS - The SolarNode Operating System

SolarNodeOS is a [Debian][debian]-based operating system tailored specifically for SolarNode
devices. SolarNetwork Foundation hosts a Debian package repository at
https://debian.repo.solarnetwork.org.nz/ and a testing/bleeding-edge repository at
https://debian.repo.stage.solarnetwork.org.nz/ that contains many packages designed to make using
SolarNode easier.

# Packages

The following packages are available in SolarNodeOS:

| Package | Description |
|:--------|:------------|
| [libmodbus](#libmodbus) | Shared library for Modbus communcation. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/libmodbus/debian) |
| [mbpoll](#mbpoll) | Utility for communicating with Modbus devices. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/mbpoll/debian)|
| [opendnp3](#opendnp3) | Shared library for DNP3 communication. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/opendnp3/debian)|
| [sn-iptables](#sn-iptables) | Firewall management service using `iptables`. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/iptables/debian) |
| [sn-motion](#sn-motion) | Support for integrating with the  `motion` service. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/motion/debian) |
| [sn-nftables](#sn-nftables) | Firewall management service using `nftables`. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/nftables/debian) |
| [sn-osstat](#sn-osstat) | SolarNode OS statistics support. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/osstat/debian) |
| [sn-pi](#sn-pi) | Raspberry Pi support. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/pi/debian) |
| [sn-rfid-reader-tools](#sn-rfid-reader-tools) | RFID reader support. [:link:](https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.hw.rfid/def/rfid-reader) |
| [sn-rxtx](#sn-rxtx) | SolarNode Java serial port support. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/rxtx/debian) |
| [sn-solarpkg](#sn-solarpkg) | SolarNode package management support. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/solarpkg/debian) |
| [sn-solarssh](#sn-solarssh) | SolarSSH support (remote management). [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/solarssh/debian) |
| [sn-system](#sn-system) | Core SolarNode system support. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/system/debian) |
| [sn-wifi](#sn-wifi) | WiFi networking support. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/wifi/debian) |
| [solarnode-app-core](#solarnode-app-core) |  The core SolarNode application. [:link:](https://github.com/SolarNetwork/solarnetwork-build/tree/master/solarnode-deploy/generic/deb/core) |
| [solarnode-base](#solarnode-base) |  The base SolarNode runtime platform. [:link:](https://github.com/SolarNetwork/solarnetwork-build/tree/master/solarnode-deploy/equinox/deb) |
| [yasdi](#yasdi) |  Interactive shell for SMA inverters using libyasdi. [:link:](https://github.com/SolarNetworkFoundation/solarnetwork-ops/tree/master/packages/yasdi/debian) |

## libmodbus

This is a Debian package of the [libmodbus](https://github.com/stephane/libmodbus) library. A 
`libmodbus-dev` package is also available that provides the development header files.

## mbpoll

This is a Debian package of the [mbpoll](https://github.com/epsilonrt/mbpoll) utility, which
provides the `mbpoll` command for communicating with Modbus devices.

## opendnp3

Thisi s a Debian package of the [OpenDNP3](https://github.com/automatak/dnp3) library. It includes
the  `libopendnp3java` Java native shared library. The `opendnp3-dev` package is also available
that provides the OpenDNP3 development header files.

This package also provides a way to open a port in the firewall, so the OpenDNP3 application can
be reached from outside the node if needed. Just run `dpkg-reconfigure opendnp3` to configure.

## sn-iptables

This package provides a basic filewall configuration using the `iptables` package filter available
in Debian 9 or earlier systems. For Debian 10 or later systems see the [sn-nftables](#sn-nftables)
package. The firewall rules are maintained in  `/etc/iptables/iptables.rules`, which are loaded at
system boot time via `sn-iptables.service`. Port **22** is open to allow for SSH access. Ports
**80** and **8080** are open to allow for the SolarNode Setup web application.

A basic SSH brute-force mitigation script is integrated into the firewall configuration. A periodic
job is scheduled to run via `/etc/cron.d/drop-brute`, which invokes the
`/usr/share/solarnode/bin/drop-brute.sh` script.

## sn-motion

This package supports the [motion](https://motion-project.github.io/) service by providing a
`sn-motion-cleaner` periodic job that runs to clean out old media files captured by `motion`. The
`/etc/default/sn-motion` file configures how many days of media should be retained. The 
`/usr/share/solarnode/bin/clean-motion-oldmedia.sh` script is then executed by the 
`sn-motion-cleaner` service to remove files older than the configured threshold.

## sn-nftables

This package provides a basic filewall configuration using the `nftables` package filter available
in Debian 10 or later systems. For Debian 9 or earlier systems see the [sn-iptables](#sn-iptables)
package. The firewall rules are maintained in `/etc/nftables.conf`, which are loaded at
system boot time via `nftables.service`. Port **22** is open to allow for SSH access. Ports
**80** and **8080** are open to allow for the SolarNode Setup web application.

A basic SSH brute-force mitigation script is integrated into the firewall configuration. A periodic
job is scheduled to run via `/etc/cron.d/nftables-drop-brute`, which invokes the
`/usr/share/solarnode/bin/nftables-drop-brute.sh` script.

This package also provides the `/usr/share/solarnode/bin/nft-firewall.sh` script to help manage
the firewall.

## sn-osstat

This package contains the `/usr/share/solarnode/bin/solarstat.sh` script, which can be used to
collect OS statistics as SolarNetwork datum via the [SolarNode OS Statistics Datum Source][os.stats]
plugin.

## sn-pi

This package provides some Raspberry Pi-specific configuration.

First, the hardware watchdog is enabled in `/boot/config.txt`, and configured to restart the device
after 14 seconds of no response from the operating system.

Second, it provides a [sn-osstat](#sn-osstat) statistic plugin for `cpu-temp` so that the CPU
temperature can be collected.

Third, it configures some `udev` rules in `/etc/modprobe.d` and `sysctl` configuration in `/etc/sysctl.d` that have been adapted from Raspbian but don't require pulling in all the various
package dependencies the Raspbian versions require.

## sn-rfid-reader-tools

Provides the `sn-rfid-reader` and `sn-rfid-server` tools, and a `sn-rfid-server@` service to
manage a `sn-rfid-server` daemon per connected RFID reader. These tools are used by the 
[RFID Reader][hw.rfid] SolarNode plugin to integrate with RFID readers. Note that this package does
not install the `udev` rules shown at that link: appropriate rules should be installed manually 
based on your specific needs.

## sn-rxtx

This package manages a symbolic link in the JRE `lib/ext` directory to the `RXTXcomm.jar` file
included with the `librxtx-java` package, so that the SolarNode application can use serial ports
on the device.

## sn-solarpkg

This package provides the `/usr/share/solarnode/bin/solarpkg.sh` script, which provides support
for SolarNode to download/install OS packages.

## sn-solarssh

This package provides support for the [SolarSSH][solarssh] remote management service hosted by
SolarNetwork Foundation. It provides the `solarssh@` template service that can establish SSH
connections to the SolarSSH proxy and the `solarssh-cleaner` service to shut down stale SSH
connections. The `/usr/share/solarnode/bin/solarssh.sh` script is used by the
[System SSH Support][system.ssh] SolarNode plugin to manage the SolarSSH sessions.

## sn-system

This package contains a lot of core system support for SolarNode.

 * The `sn-expandfs` service provides a way to expand the root filesystem when started, to take
 advantage of the whole disk it is installed on, by looking for a `/boot/sn-expandfs` marker file.
 This service calls the `/usr/share/solarnode/bin/expandfs.sh` script.
 * The `sn-sshdgenkeys` service makes sure SSH server keys are generated if they don't already 
 exist, which usually the situation when a SolarNodeOS device boots up the first time.
 * The `/etc/systemd/network/eth.network` configuration enables DHCP on the standard `eth0` device.
 * The `/usr/share/solarnode/bin/netctl.sh` script provides helper functions to manage the device
 network connection.
 
 ## sn-wifi
 
 This package provides the `/etc/systemd/network/wlan.network` configuration that enables DHCP on
 the `wlan0` device. A `sn-wifi-bootconf` service looks for a `/boot/wpa_supplicant.conf` file
 when started, and moves that to `/etc/wpa_supplicant/wpa_supplicant-wlan0.conf`. The 
 `sn-wifi-conf@` service monitors for `wpa_supplicant-X.conf` file changes and restarts the 
 `sn-wifi` service appropriately.
 
## solarnode-app-core

This package provides the core SolarNode application, which consists of a set of SolarNode plugins
that most every SolarNode device needs. These plugins are stored in the
`/var/lib/solarnode/app/main` directory.

## solarnode-base

This package contains the base SolarNode runtime platform. It contains the `solarnode` service
that starts/stops the runtime. This package is typically installed along with with the 
[solarnode-app-core](#solarnode-app-core) package to provide a full SolarNode application.

The platform is organised in the following directories:

| Directory | Description |
|:----------|:------------|
| `/etc/solarnode` | The main runtime configuration directory. |
| `/usr/share/solarnode/app` | The main runtime platform. |
| `/usr/share/solarnode/bin` | Helper scripts and shell functions. |
| `/var/lib/solarnode` | The SolarNode runtime "home" directory. |

The integrated shell functions provide several utilities:

| Function | Description |
|:---------|:------------|
| `sn-ctl` | Shortcut for managing the SolarNode service. Pass the service command as an argument, for example `sn-ctl restart` to restart SolarNode. |
| `sn-home` | Prints out the SolarNode home path. |
| `sn-log-path` | Prints out the path to the main SolarNode log file. |
| `sn-log-tail` | Runs the `tail` command on the SolarNode log file. |
| `sn-restart` | Restart the SolarNode service. |
| `sn-start` | Start the SolarNode service. |
| `sn-status` | Print out status on the SolarNode service. |
| `sn-stop` | Stop the SolarNode service. |

## yasdi

Provides a Debian package of the [yasdi][yasdi-home] shell for interacting with SMA inverters,
including a `libyasdi` package that provides the shared YASDI communication library.

[debian]: https://www.debian.org/
[hw.rfid]: https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.hw.rfid/def/rfid-reader
[os.stats]: https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.datum.os.stat
[solarssh]: https://github.com/SolarNetwork/solarnetwork-mysolarnode/tree/master/solarssh
[system.ssh]: https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.system.ssh
[yasdi-home]: https://www.sma.de/en/products/monitoring-control/yasdi.html
