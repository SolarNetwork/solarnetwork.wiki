# SolarNode Development Guide

This guide explains how to setup a development environment for contributing or modifying the SolarNode application code.

The SolarNode project consists of a set of OSGi bundle projects that, when combined and run in an OSGi container, form a complete SolarNode application. Each OSGi bundle comes configured as an [Eclipse IDE][1] plug-in project (Eclipse refers to OSGi bundles as "plug-ins" and its OSGi development tools are collectively known as PDE). Although Eclipse is not actually required, the remainder of this guide will describe setting up Eclipse for viewing and running the code for development purposes.

## Eclipse Setup

If you haven't already set up your SolarNetwork development environment, go through the [Eclipse Setup Guide][2] first, and then return here.

## Clone Git repositories

The SolarNode project is contained in the **solarnetwork-node** repository. You can clone a Git repository by going to _Window > Open Perspective > Git Repository Exploring_ (you may need to choose "Other..." under _Open Perspective_ if Git does not appear there).

1. git@github.com:SolarNetwork/solarnetwork-node.git

**Note** this is in addition to the common repositories mentioned in the [Eclipse Setup Guide][2], which also describes in more detail how to clone repositories in Eclipse.

## Configuring your SolarNode development environment

To get started working in the <SolarNode> development environment, go to the [SolarNode Development Configuration Guide][3] page.

  [1]: http://www.eclipse.org/
  [2]: Eclipse-Setup-Guide
  [3]: SolarNodeDevGuideOsgiLocalEnvironment
