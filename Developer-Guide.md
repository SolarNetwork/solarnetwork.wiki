This page describes how to use the SolarNetwork API or view, modify, and contribute to the source
code powering the SolarNetwork platform.

# SolarNetwork API

The SolarNetwork API allows external applications to be built using the SolarNetwork platform.

 * [API Guide](API-Developer-Guide) is a good place to start for understanding the
   SolarNewtork API.
 * [API SDK Docs](https://solarnetwork.github.io/developers.html) are available for the
   SolarNetwork API SDK.
 * [Visualization Gallery](https://data.solarnetwork.net/dev/charts/) contains example
   visualizations of live data pulled from the SolarNetwork API.
 * Create your own [SolarNode dashboard](https://data.solarnetwork.net/node-dashboard/) to
   visualize your data.
 * Use the [SolarNode Stream Viewer](https://data.solarnetwork.net/sview/sv.html?nodeId=108)
   to view your node's most recent data quickly.

# SolarNode Devices

SolarNode is the distributed "edge" component of the SolarNetwork platform, and typically runs on
small, low-power computers. Here are some resources to help you deploy SolarNode on physical devices
(like a Raspberry Pi):

 * Deploy a new [SolarNodeOS](SolarNodeOS) device [using a prebuilt image](Node-Prebuilt-Images)
 * Get a SolarNode device to [join SolarNetwork](SolarNode-Associate) so it can start posting data
 * Learn to [debug SolarNode running on a device](SolarNode-Debugging)
 * Interact with the [OSGi shell](SolarNode-OSGi-Shell) to inspect OSGi services, install new
   plugins, and more
 * Create a [customized SolarNodeOS](SolarNodeOS-Managed-Deploy-Guide) image for your organization

> :star: We are working hard on a new [SolarNode Handbook][handbook], packed full of helpful
> information on how to get starting using SolarNode. It is an ongoing effort, but check it out
> for the most up-to-date information.


# SolarNetwork Platform Development

If you want to develop the SolarNetwork platform itself, there are many resources to help you get
started.

## Getting Started

* [Developer VM][dev-vm] is a good place to start if you're new to SolarNetwork. It will guide you
  through setting up a fully configured SolarNetwork development environment running in a virtual
  machine.
* Alternatively the [Build Guide](Build-Guide) will guide you through manually downloading the
  SolarNetwork code and setting up your developer environment for building the SolarNetwork
  applications.

## SolarNode Development

Once you have your development environment set up, here are some resources to help with developing
the SolarNode application:

* [SolarNode Development Guide][1] describes how to set up a development environment for the SolarNode application.
* [Building the SolarNode application][12] shows how to build the SolarNode application
* [Local data storage][local-storage] talks about how data is stored locally in SolarNode
* [Pushing data to SolarNet][push-data] discusses how data stored locally in SolarNode is pushed up to SolarNet
* [Receiving instructions from SolarNet][receive-instr] outlines how SolarNet can send instructions to SolarNode
* [Datum Capture Guide][13] is a tutorial for developing your first SolarNode OSGi bundle that captures data from a fictional power inverter
* [Custom SolarNode Settings UI][custom-webapp] is a guide showing how an OSGi bundle can hook into the SolarNode web GUI to provide custom widgets

## SolarNet Development

SolarNet is the "cloud" component of the SolarNetwork platform. Once you have your development
environment set up, here are some resources to help with developing SolarNet applications:

* [SolarNet Development Guide][6] describes how to set up a development environment for the SolarNet application.
* [Developer PKI Guide][7] describes how to set up the necessary public key infrastructure to enable SolarNode to SolarNet secure communication in a development environment.

# Supported by

SolarNetwork development has been supported by the following products (many thanks to the comapnies and people who created them!):

* The open-source [Eclipse IDE][eclipse-ide]
* An open-source license for Atlassian [Jira][jira] for our [issue tracking system][sn-jira]
* An open-source license for ej-technologies [JProfiler Java profiler][jprofiler]

[1]: SolarNode-Development-Guide
[6]: SolarNet-Development-Guide
[7]: Developer-PKI
[8]: SolarDRAS-Development-Guide
[12]: SolarNode-Build-Guide
[13]: Datum-Capture-Part-1
[dev-vm]: Developer-VM
[eclipse-ide]: https://eclipseide.org/
[eclipse-setup]: Eclipse-Setup-Guide
[handbook]: https://solarnetwork.github.io/solarnode-handbook/
[local-storage]: SolarNode-Local-Storage
[push-data]: SolarNode-Pushing-Data-To-SolarNet
[receive-instr]: SolarNode-Receive-Instructions-From-SolarNet
[custom-webapp]: SolarNode-Webapp-Customizing
[nim]: https://data.solarnetwork.net/nim/
[jprofiler]: https://www.ej-technologies.com/products/jprofiler/overview.html
[jira]: https://www.atlassian.com/software/jira/
[sn-jira]: https://dev.solarnetwork.net/jira/
