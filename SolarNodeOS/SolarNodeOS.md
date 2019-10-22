# SolarNodeOS - The SolarNode Operating System

SolarNodeOS is a [Debian][debian]-based operating system tailored specifically for SolarNode
devices. SolarNetwork Foundation hosts a Debian package repository at 
https://debian.repo.solarnetwork.org.nz/ and a testing/bleeding-edge repository at
https://debian.repo.stage.solarnetwork.org.nz/ that contains many packages designed to make
using SolarNode easier.

# Packages

The following packages are available in SolarNodeOS:

| Package | Description |
|:--------|:------------|
| [solarnode-base](#solarnode-base) |  The base SolarNode runtime platform. |

## solarnode-base

This package contains the base SolarNode runtime platform. It contains the `solarnode` service
that starts/stops the runtime. The platform is organised in the following directories:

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


[debian]: https://www.debian.org/
