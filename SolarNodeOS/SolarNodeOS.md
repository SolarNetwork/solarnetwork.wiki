# SolarNodeOS - The SolarNode Operating System

SolarNodeOS is a [Debian][debian]-based operating system tailored specifically for SolarNode
devices. SolarNetwork Foundation hosts a Debian package repository at
https://debian.repo.solarnetwork.org.nz/ and a testing/bleeding-edge repository at
https://debian.repo.stage.solarnetwork.org.nz/ that contains many packages designed to make using
SolarNode easier.

You can get [pre-built SolarNodeOS images](Node-Prebuilt-Images) for various devices (like Raspberry
Pi) that come with the core set of SolarNodeOS packages already installed, and have the package
repository already configured so you can easily install additional SolarNodeOS packages as needed.

The following package groups are available in SolarNodeOS:

| Group | Description |
|:------|:------------|
| [Platform Packages](#platform-packages) | SolarNode runtime platform packages. |
| [Application Packages](#application-packages) | SolarNode application packages. |
| [System Packages](#system-packages) | Supporting system packages. |

# Platform Packages

The following packages make up the base platform (OSGi runtime environment) that the SolarNode
application runs within.

| Package | Description | |
|:--------|:------------|-|
| [solarnode-base](#solarnode-base) |  The base SolarNode runtime platform. | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-base/debian) |
| [solarnode-base-commons-lang3](#solarnode-base-commons-lang3) | Adds Apache Commons Lang3 to the platform. | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-base-commons-lang3/debian) |
| [solarnode-base-h2](#solarnode-base-h2) | Adds H2 Database to the platform. | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-base-h2/debian) |
| [solarnode-base-jackson](#solarnode-base-jackson) | Adds Jackson JSON to the platform. | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-base-jackson/debian) |
| [solarnode-base-jserialcomm](#solarnode-base-jserialcomm) | Adds jSerialComm to the platform. | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-base-jserialcomm/debian) |
| [solarnode-base-log4j2-extra](#solarnode-base-log4j2-extra) | Adds support for publishing logs to EventAdmin. | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-base-log4j2-extra/debian) |
| [solarnode-base-netty](#solarnode-base-netty) | Adds Netty to the platform. | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-base-netty/debian) |
| [solarnode-base-nifty-modbus-jsc](#solarnode-base-nifty-modbus-jsc) | Adds Nifty Modbus to the platform. | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-base-nifty-modbus-jsc/debian) |
| [solarnode-base-reactive-streams](#solarnode-base-reactive-streams) | Adds Reactive Streams to the platform. | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-base-reactive-streams/debian) |
| [solarnode-base-spring](#solarnode-base-spring) | Adds Spring Framework to the platform. | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-base-spring/debian) |
| [solarnode-base-spring-security](#solarnode-base-spring-security) | Adds Spring Security to the platform. | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-base-spring-security/debian) |

## solarnode-base

This package contains the base SolarNode runtime platform. It contains the `solarnode` service
that starts/stops the runtime. This package is typically installed along with with the
[solarnode-app-core](#solarnode-app-core) package to provide a full SolarNode application.

The platform is organised into the following directories:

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

## solarnode-base-commons-lang3

This package adds [Apache Commons Lang3](https://commons.apache.org/proper/commons-lang/) to the
SolarNode platform.

## solarnode-base-h2

This package adds [H2 Database](https://h2database.com/html/main.html) to the SolarNode platform.

## solarnode-base-jackson

This package adds [Jackson JSON](https://github.com/FasterXML/jackson) to the SolarNode platform.

## solarnode-base-jserialcomm

This package adds [jSerialComm](https://fazecast.github.io/jSerialComm/) to the SolarNode platform.

## solarnode-base-log4j2-extra

This package adds support for the [`EventAdmin`
Appender](https://github.com/SolarNetwork/solarnetwork-common/tree/develop/net.solarnetwork.common.log4j2#eventadmin-appender)
for publishing logs to the the platform `EventAdmin` service, so log
messages can then be processed by SolarNode plugins, such as publishing them as a [datum stream to
SolarFlux](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.upload.flux#eventadmin-log-datum-stream).

## solarnode-base-netty

This package adds [Netty](https://netty.io/) to the SolarNode platform.

## solarnode-base-nifty-modbus-jsc

This package adds [Nifty Modbus](https://github.com/SolarNetwork/nifty-modbus) to the SolarNode platform.

## solarnode-base-reactive-streams

This package adds [Reactive Streams](https://www.reactive-streams.org/) to the SolarNode platform.

## solarnode-base-spring

This package adds [Spring Framework](https://spring.io/projects/spring-framework) to the SolarNode platform.

## solarnode-base-spring-security

This package adds [Spring Security](https://spring.io/projects/spring-security) to the SolarNode platform.

# Application Packages

The following packages make up the SolarNode application. Not all packages are required for a basic
SolarNode. In general these packages install SolarNode plugins into the
`/var/lib/solarnode/app/main` directory.

| Package | Description | |
|:--------|:------------|-|
| [solarnode-app-core](#solarnode-app-core) |  Core SolarNode application | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-core/debian) |
| [solarnode-app-db-derby](#solarnode-app-db-derby) | Local database persistence using the Derby Database | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-db-derby/debian) |
| [solarnode-app-db-h2](#solarnode-app-db-h2) | Local database persistence using the H2 Database | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-db-h2/debian) |
| [solarnode-app-db-h2-nonvolatile](#solarnode-app-db-h2-nonvolatile) | Local database persistence using the H2 Database (non-volatile storage) | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-db-h2-nonvolatile/debian) |
| [solarnode-app-io-bacnet](#solarnode-app-io-bacnet) | SolarNode BACnet API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-bacnet/debian) |
| [solarnode-app-io-bacnet-bacnet4j](#solarnode-app-io-bacnet-bacnet4j) | BACnet4J implementation of the SolarNode BACnet API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-bacnet-bacnet4j/debian) |
| [solarnode-app-io-modbus](#solarnode-app-io-modbus) | SolarNode Modbus API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-modbus/debian) |
| [solarnode-app-io-modbus-jamod-pjc](#solarnode-app-io-modbus-jamod-pjc) | Jamod + PureJavaComm implementation of the SolarNode Modbus API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-modbus-jamod-pjc/debian) |
| [solarnode-app-io-modbus-jamod-rxtx](#solarnode-app-io-modbus-jamod-rxtx) | Jamod + RxTx implementation of the SolarNode Modbus API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-modbus-jamod-rxtx/debian) |
| [solarnode-app-io-modbus-nifty-jsc](#solarnode-app-io-modbus-nifty-jsc) | Nifty Modbus + jSerialComm implementation of the SolarNode Modbus API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-modbus-nifty-jsc/debian) |
| [solarnode-app-io-mqtt](#solarnode-app-io-mqtt) | SolarNetwork MQTT API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-mqtt/debian) |
| [solarnode-app-io-mqtt-netty](#solarnode-app-io-mqtt-netty) | Netty implementation of the SolarNetwork MQTT API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-mqtt-netty/debian) |
| [solarnode-app-io-pjc](#solarnode-app-io-pjc) | The PureJavaComm library for serial communication | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-pjc/debian) |
| [solarnode-app-io-serial](#solarnode-app-io-serial) | SolarNode Serial API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-serial/debian) |
| [solarnode-app-io-serial-jsc](#solarnode-app-io-serial-jsc) | jSerialComm implementation of the SolarNode Serial API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-serial-jsc/debian) |
| [solarnode-app-io-serial-pjc](#solarnode-app-io-serial-pjc) | PureJavaComm implementation of the SolarNode Serial API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-serial-pjc/debian) |
| [solarnode-app-io-serial-rxtx](#solarnode-app-io-serial-rxtx) | RxTx implementation of the SolarNode Serial API | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-io-serial-rxtx/debian) |
| [solarnode-app-protobuf](#solarnode-app-protobuf) | Protobuf support | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-protobuf/debian) |
| [solarnode-app-stomp-setup](#solarnode-app-stomp-setup) | STOMP setup server | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/develop/solarnode-app-stomp-setup/debian) |

## solarnode-app-core

This package provides the core SolarNode application, which consists of a set of SolarNode plugins
that most every SolarNode device needs.

## solarnode-app-db-derby

This package provides local persistence using the [Derby Database](https://db.apache.org/derby/).
This package can be replaced by the the [solarnode-app-db-h2](#solarnode-app-db-h2) package to use
the H2 Database instead.

## solarnode-app-db-h2

This package provides local persistence using the [H2
Database](https://h2database.com/html/main.html). This package can be replaced by the
[solarnode-app-db-derby](#solarnode-app-db-derby) package to use the Derby Database instead. It can
also be replaced by the [solarnode-app-db-h2-nonvolatile](#solarnode-app-db-h2-nonvolatile)
package.

## solarnode-app-db-h2-nonvolatile

This package provides an H2 database for SolarNode that lives directly on non-volatile storage,
instead of the default method of storing the database in RAM. This can be useful on devices with
smaller amounts of RAM, at the expense of more wear to the persistent storage medium.

This package can be replaced by the [solarnode-app-db-derby](#solarnode-app-db-derby) package to use
the Derby Database instead, or the [solarnode-app-db-h2](#solarnode-app-db-h2) package for RAM-based
storage.

## solarnode-app-io-bacnet

This package provides the [SolarNode BACnet API](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.io.bacnet)
to SolarNode.

## solarnode-app-io-bacnet-bacnet4j

This package provides a [BACnet4J](https://github.com/MangoAutomation/BACnet4J) implementation of
the SolarNode BACnet API.

## solarnode-app-io-modbus

This package provides the [SolarNode Modbus API](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.io.modbus)
to SolarNode.

## solarnode-app-io-modbus-jamod-pjc

This package provides a [Jamod](https://jamod.sourceforge.net/) implementation of the SolarNode
Modbus API using the [PureJavaComm](https://github.com/nyholku/purejavacomm) library for serial
communication.

## solarnode-app-io-modbus-jamod-rxtx

This package provides a [Jamod](https://jamod.sourceforge.net/) implementation of the SolarNode
Modbus API using the [RxTx](https://github.com/rxtx/rxtx) library for serial communication.

## solarnode-app-io-modbus-nifty-jsc

This package provides a [Nifty Modbus](https://github.com/SolarNetwork/nifty-modbus) implementation
of the SolarNode Modbus API using the [jSerialComm](https://fazecast.github.io/jSerialComm/) library
for serial communication.

## solarnode-app-io-mqtt

This package provides the [SolarNetwork MQTT API](https://github.com/SolarNetwork/solarnetwork-common/tree/develop/net.solarnetwork.common.mqtt)
to SolarNode.

## solarnode-app-io-mqtt-netty

This package provides a [Netty](https://netty.io/) implementation of the SolarNetwork MQTT API.

## solarnode-app-io-pjc

This package provides the [PureJavaComm](https://github.com/nyholku/purejavacomm) library for serial
communication support.

## solarnode-app-io-serial

This package provides the [SolarNode Serial API](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.io.serial)
to SolarNode.

## solarnode-app-io-serial-jsc

This provides a [jSerialComm](https://fazecast.github.io/jSerialComm/) implementation of the
SolarNode Serial API.

## solarnode-app-io-serial-pjc

This provides a [PureJavaComm](https://github.com/nyholku/purejavacomm) implementation of the
SolarNode Serial API.

# solarnode-app-io-serial-rxtx

This provides a [RxTx](https://github.com/rxtx/rxtx) implementation of the SolarNode Serial API.

## solarnode-app-protobuf

This package provides the Protobuf library, the
[SolarNetwork Protobuf API](https://github.com/SolarNetwork/solarnetwork-common/tree/develop/net.solarnetwork.common.protobuf),
[SolarNetwork JDT Compiler Service](https://github.com/SolarNetwork/solarnetwork-common/tree/develop/net.solarnetwork.common.jdt),
and [SolarNode Protobuf I/O](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.io.protobuf/) plugins.

## solarnode-app-stomp-setup

This package provides a [STOMP](http://jmesnil.net/stomp-websocket/doc/)-based setup server in
SolarNode.

# System Packages

The following packages provide system support to the SolarNode application:

| Package | Description | |
|:--------|:------------|-|
| [libmodbus](#libmodbus) | Shared library for Modbus communcation | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/libmodbus/debian) |
| [opendnp3](#opendnp3) | Shared library for DNP3 communication | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/opendnp3/debian) |
| [sn-heartbeat-log](#sn-heartbeat-log) | Audit SolarNode update with a simple date log | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/sn-heartbeat-log/debian) |
| [sn-i2c](#sn-i2c) | I2C hardware support |  [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/sn-i2c/debian) |
| [sn-iptables](#sn-iptables) | Firewall management service using `iptables` | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/iptables/debian) |
| [sn-mbpoll](#sn-mbpoll) | Utility for communicating with Modbus devices | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/mbpoll/debian) |
| [sn-motion](#sn-motion) | Support for integrating with the  `motion` service | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/motion/debian) |
| [sn-nftables](#sn-nftables) | Firewall management service using `nftables` | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/nftables/debian) |
| [sn-osstat](#sn-osstat) | SolarNode OS statistics support | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/osstat/debian) |
| [sn-pi](#sn-pi) | Raspberry Pi support | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/pi/debian) |
| [sn-pi-bluetooth](#sn-pi-bluetooth) | Bluetooth support on Raspberry Pi devices | [:link:](https://github.com/SolarNetwork/sn-pi-bluetooth/tree/master/pi/debian) |
| [sn-pi-can-mcp2515](#sn-pi-can-mcp2515) | Raspberry Pi MCP2515 CAN HAT support | [:link:](https://github.com/SolarNetwork/sn-pi-can-mcp2515/tree/master/pi/debian) |
| [sn-pi-mobile-shield-quectel](#sn-pi-mobile-shield-quectel) | Raspberry Pi Mobile Shield (Quectel) | [:link:](https://github.com/SolarNetwork/sn-pi-mobile-shield-quectel/tree/master/pi/debian) |
| [sn-pi-usb-support](#sn-pi-usb-support) | Raspberry Pi USB support | [:link:](https://github.com/SolarNetwork/sn-pi-usb-support/tree/master/pi/debian) |
| [sn-rfid-reader-tools](#sn-rfid-reader-tools) | RFID reader support | [:link:](https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.hw.rfid/def/rfid-reader) |
| [sn-rxtx](#sn-rxtx) | SolarNode Java serial port support | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/rxtx/debian) |
| [sn-socketcand](#sn-socketcand) | The socketcand server | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/sn-socketcand/debian) |
| [sn-solarbackup](#sn-solarbackup) | SolarNode backup support | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/sn-solarbackup/debian) |
| [sn-solarpkg](#sn-solarpkg) | SolarNode package management support | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/solarpkg/debian) |
| [sn-solarssh](#sn-solarssh) | SolarSSH support (remote management) | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/solarssh/debian) |
| [sn-system](#sn-system) | Core SolarNode system support | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/system/debian) |
| [sn-wifi](#sn-wifi) | WiFi networking support | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/wifi/debian) |
| [websocat](#websocat) | The websocat utility | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/websocat/debian) |
| [yasdi](#yasdi) |  Interactive shell for SMA inverters using libyasdi | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/yasdi/debian) |
| [yasdi4j](#yasdi4j) | The yasdi4j library | [:link:](https://github.com/SolarNetwork/solarnode-os-packages/tree/master/yasdi4j/debian) |

## libmodbus

This is a Debian package of the [libmodbus](https://github.com/stephane/libmodbus) library. A
`libmodbus-dev` package is also available that provides the development header files.

## opendnp3

This is a Debian package of the [OpenDNP3](https://github.com/automatak/dnp3) library. It includes
the  `libopendnp3java` Java native shared library. The `opendnp3-dev` package is also available
that provides the OpenDNP3 development header files.

This package also provides a way to open a port in the firewall, so the OpenDNP3 application can
be reached from outside the node if needed. Just run `dpkg-reconfigure opendnp3` to configure.

## sn-heartbeat-log

This package provides an up-time date log for auditing purposes.

## sn-i2c

This package provides I2C support.

## sn-iptables

This package provides a basic filewall configuration using the `iptables` package filter available
in Debian 9 or earlier systems. For Debian 10 or later systems see the [sn-nftables](#sn-nftables)
package. The firewall rules are maintained in  `/etc/iptables/iptables.rules`, which are loaded at
system boot time via `sn-iptables.service`. Port **22** is open to allow for SSH access. Ports
**80** and **8080** are open to allow for the SolarNode Setup web application.

A basic SSH brute-force mitigation script is integrated into the firewall configuration. A periodic
job is scheduled to run via `/etc/cron.d/drop-brute`, which invokes the
`/usr/share/solarnode/bin/drop-brute.sh` script.

## sn-mbpoll

This is a Debian package of the [mbpoll](https://github.com/epsilonrt/mbpoll) utility, which
provides the `mbpoll` command for communicating with Modbus devices.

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

## sn-pi-bluetooth

This package provides scripts used to enable Bluetooth support on Raspberry Pi devices.
It has been adapted from the [RPi-Distro/pi-bluetooth](https://github.com/RPi-Distro/pi-bluetooth)
package, to remove the dependency on the `raspberrypi-sys-mods` package.

## sn-pi-can-mcp2515

This package provides configuration and support for MCP2515 based CAN HATs. The goal of this package
is to configure the CAN HAT for use by SolarNode on a Raspberry Pi.

## sn-pi-mobile-shield-quectel

This package configuration and support for Quectel-based 3/4G shields. The goal of this package is
to configure, start, and maintain a mobile network connection on the shield's modem.

## sn-pi-usb-support

This package provides support for USB devices on Raspberry Pi devices.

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

## sn-socketcand

This package provides the [socketcand](https://github.com/linux-can/socketcand) server.

## sn-solarbackup

This package contains scripts to support OS-level backups in SolarNode. The
[SolarNode External Backup Provider plugin](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.backup.ext)
works with this package to integrate the backups into SolarNode.

This package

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

## websocat

This package provides the [websocat](https://github.com/vi/websocat) utility that enables CLI
websocket use, for example for testing OCPP connections.

## yasdi

Provides a Debian package of the [yasdi][yasdi-home] shell for interacting with SMA inverters,
including a `libyasdi` package that provides the shared YASDI communication library.

## yasdi4j

Provides the [yasdi4j](https://github.com/SolarNetwork/yasdi4j) library.

[debian]: https://www.debian.org/
[hw.rfid]: https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.hw.rfid/def/rfid-reader
[os.stats]: https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.datum.os.stat
[solarssh]: https://github.com/SolarNetwork/solarnetwork-mysolarnode/tree/master/solarssh
[system.ssh]: https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.system.ssh
[yasdi-home]: https://www.sma.de/en/products/monitoring-control/yasdi.html
