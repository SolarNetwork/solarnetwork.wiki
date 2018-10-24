This page describes how to view, modify, and contribute to the source code behind SolarNetwork.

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

# SolarNetwork Developer Guide

If you want to develop the SolarNetwork platform itself, there are many resources to help you get started.

## Getting Started

* [Developer VM][dev-vm] is a good place to start if you're new to SolarNetwork. It will guide you through setting up a fully configured SolarNetwork development environment running in a virtual machine. Alternatively, the [Eclipse Setup Guide][9] will guide you through manually configuring an Eclipse IDE development environment for working with the SolarNetwork code.
* [Debugging SolarNetwork with Eclipse][10] shows how to run and debug SolarNetwork applications inside Eclipse
* [Building SolarNetwork applications][11] describes how to build applications (without using Eclipse)

## SolarNode Devices

 * Deploy a new SolarNode device (e.g. Raspberry Pi) [using a prebuilt image](Node-Prebuilt-Images)
 * Customize a standard SolarNode OS image using [SolarNode Image Maker (NIM)][nim]
 * Get a SolarNode device to [join SolarNetwork](SolarNode-Associate) so it can start posting data
 * Learn to [debug SolarNode running on a device](SolarNode-Debugging)
 * Interact with the [OSGi shell](SolarNode-OSGi-Shell) to inspect OSGi services, install new plugins, and more

## SolarNode Development

SolarNode is the distributed component of the SolarNetwork platform, and typically runs on small, low-power computers.

* [SolarNode Development Guide][1] describes how to set up a development environment for the SolarNode application.
* [Building the SolarNode application][12] shows how to build the SolarNode application
* [Local data storage][local-storage] talks about how data is stored locally in SolarNode
* [Pushing data to SolarNet][push-data] discusses how data stored locally in SolarNode is pushed up to SolarNet
* [Receiving instructions from SolarNet][receive-instr] outlines how SolarNet can send instructions to SolarNode
* [Datum Capture Guide][13] is a tutorial for developing your first SolarNode OSGi bundle that captures data from a fictional power inverter
* [Custom SolarNode Settings UI][custom-webapp] is a guide showing how an OSGi bundle can hook into the SolarNode web GUI to provide custom widgets

## SolarNet Development

SolarNet is the centralized service component of the SolarNetwork platform.

* [SolarNet Development Guide][6] describes how to set up a development environment for the SolarNet application.
* [Developer PKI Guide][7] describes how to set up the necessary public key infrastructure to enable SolarNode to SolarNet secure communication in a development environment.

## SolarDRAS Development

SolarDRAS is a centralized demand-response application where SolarNodes can participate in grid demand events.

* [SolarDRAS Development Guide][8] describes how to set up a development environment for the SolarDRAS application.

  [1]: SolarNode-Development-Guide
  [6]: SolarNet-Development-Guide
  [7]: Developer-PKI
  [8]: SolarDRAS-Development-Guide
  [9]: Eclipse-Setup-Guide
  [10]: Debugging-In-Eclipse
  [11]: Build-Guide
  [12]: SolarNode-Build-Guide
  [13]: Datum-Capture-Part-1
  [dev-vm]: Developer-VM
  [local-storage]: SolarNode-Local-Storage
  [push-data]: SolarNode-Pushing-Data-To-SolarNet
  [receive-instr]: SolarNode-Receive-Instructions-From-SolarNet
  [custom-webapp]: SolarNode-Webapp-Customizing
  [nim]: https://data.solarnetwork.net/nim/
