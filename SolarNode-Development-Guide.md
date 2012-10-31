# SolarNode Development Guide

This guide explains how to setup a development environment for contributing or modifying the SolarNode application code.

The SolarNode project consists of a set of OSGi bundle projects that, when combined and run in an OSGi container, form a complete SolarNode application. Each OSGi bundle comes configured as an [Eclipse IDE][1] plug-in project (Eclipse refers to OSGi bundles as "plug-ins" and its OSGi development tools are collectively known as PDE). Although Eclipse is not actually required, the remainder of this guide will describe setting up Eclipse for viewing and running the code for development purposes.

## Eclipse Setup

If you haven't already set up your SolarNetwork development environment, go through the [Eclipse Setup Guide][2] first, and then return here.

## Clone Git repositories

The SolarNode project is contained in the **solarnetwork-node** repository. You can clone a Git repository by going to _Window > Open Perspective > Git Repository Exploring_ (you may need to choose "Other..." under _Open Perspective_ if Git does not appear there).

1. git@github.com:SolarNetwork/solarnetwork-node.git

**Note** this is in addition to the common repositories mentioned in the [Eclipse Setup Guide][2], which also describes in more detail how to clone repositories in Eclipse.

## Bundle project naming conventions

The SolarNode code is divided into many small projects which follow a Java package-like naming convention using periods between domain names, like _net.solarnetwork.node.power_. All SolarNode-specific projects start with _new.solarnetwork.node_ followed by a **feature name** and then optionally followed by other implementation specific names. Examples of features are: 

 * **consumption** - `net.solarnetwork.node.consumption*`
 * **power** - `net.solarnetwork.node.power*`
 * **price** - `net.solarnetwork.node.price*`
 * **weather** - `net.solarnetwork.node.weather*`
 
To illustrate the idea of SolarNode features, see the following illustration:

![][4]

SolarNode features have been grouped by colored rectangles, and the mock implementation project for each feature highlighted within each feature. If you are not interested in a particular feature, you can disable **all** projects whose name starts with that feature by closing them in Eclipse (right-click and choose **Close Project**.

## Configuring bundle properties

Some bundles expose properties that can be configured to suit different operating environments. These bundles will always provide default values for the configurable properties, so you only need to create custom properties files if the default values do not match your local environment.

The bundle properties are configured via Java Properties files located in the **/solarnetwork-osgi-target/configurations/services** directory. If a bundle project exposes configurable properties, it will have an example properties file in the **example/configuration** directory within that project. These files will have particular names which _must not be changed_ because the bundle will look for its properties file based on the pre-defined name. To customize the properties for a bundle, **copy** the desired _example/configuration/\*.properties_ file into _/solarnetwork-osgi-target/configurations/services_, rename it to have a **.cfg** extensions, and then modify the copied file as necessary. The example files will contain all available configurable properties, along with documentation on each property.

For example, the _net.solarnetwork.node.dao.jdbc_ project exposes some configurable properties as detailed in _/net.solarnetwork.node.dao.jdbc/example/configuration/net.solarnetwork.node.dao.jdbc.properties_. This bundle configures the JDBC connection used by the SolarNode for persisting data. If you want to customize the JDBC connection in any way, copy this file to _/solarnetwork-osgi-target/configurations/services/net.solarnetwork.node.dao.jdbc.cfg_ and modify it as desired.

![][5]

## Running or debugging the SolarNode application

See the [Debugging SolarNetwork with Eclipse][6] page for information on running SolarNetwork applications within Eclipse. You don't need to run the SolarNet application if you run the `.mock` versions of bundles like `net.solarnetwork.node.upload.mock`.

  [1]: http://www.eclipse.org/
  [2]: Eclipse-Setup-Guide
  [3]: SolarNodeDevGuideOsgiLocalEnvironment
  [4]: images/node-features-and-mock-implementations.png
  [5]: images/example-configuration-properties.png
  [6]: Debugging-In-Eclipse
