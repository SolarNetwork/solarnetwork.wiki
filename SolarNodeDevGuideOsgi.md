# SolarNode Development Guide

This guide explains how to setup a development environment for contributing or modifying the <SolarNode> application code.

The <SolarNode> project consists of a set of OSGi bundle projects that, when combined and run in an OSGi container, form a complete <SolarNode> application. Each OSGi bundle comes configured as an [Eclipse IDE][1] plug-in project (Eclipse refers to OSGi bundles as "plug-ins" and its OSGi development tools are collectively known as PDE). Although Eclipse is not actually required, the remainder of this guide will describe setting up Eclipse for viewing and running the code for development purposes.

## Eclipse Setup

Download a recent version of the Eclipse IDE from <http://www.eclipse.org/downloads/>. At a minimum you'll want the _Eclipse for RCP/Plug-in Developers_ package, but if you plan to also work on the <SolarNet> code you should get the _Eclipse IDE for Java EE Developers_.

Most likely you will want to start with a new workspace for <SolarNode> development. When you launch Eclipse it might ask you for a workspace location, at which time you can point it at a new directory, or once Eclipse is running you can choose _File > Switch Workspace > Other..._ to create a new one.

### Eclipse Subversion support

Once you have Eclipse installed and running, you'll need to install support for Subversion. There are two popular Subversion plug-ins for Eclipse, Subversive and Subclipse. This guide will describe using Subversive. To install Subversive, follow [this guide][2].

If you'd rather use Subclipse, there is a guide to installing that [here][3].

### Eclipse Spring support

Another useful plug-in for Eclipse is the [Spring IDE][4]. The Eclipse Update Site for this is !<http://dist.springframework.org/release/IDE>.

## Checkout SolarNode code from Subversion

In Eclipse, add a new Subversion repository by going to _Window > Open Perspective > SVN Repository Exploring_ (you may need to choose "Other..." under _Open Perspective_ if SVN does not appear there).

In the SVN Repositories view, right-click and choose _New > Repository Location..._ For the URL enter

https://solarnetwork.svn.sourceforge.net/svnroot/solarnetwork/modules

If you are an approved developer on the project, enter your SourceForge username and password. Otherwise leave these empty.

![][5]

On the **Advanced** tab, make sure the **Enable Structure Detection** checkbox is enabled, and that trunk, branches, and tags are used for the _Trunk_, _Branches_, and _Tags_ fields. These are the defaults so you probably don't need to change anything here.

![][6]

Click the _Finish_ button and after a moment the SVN repository will appear in the SVN Repositories view. Open up the repository by clicking on the arrow to the left of its name.

![][7]

The top level of the SVN tree contains several high-level modules. Under each module will be individual projects for each component within that module. For SolarNode development, you need to check out the projects within these modules:

1. common
2. external
3. node

For each module, expand the directory to reveal the **trunk** branch, then right-click on **trunk** and _Find/Check Out As..._.

![][8]

This will open a dialog where Eclipse can search for sub-projects for you to check out from SVN. Choose the **Find projects in the children of the selected resource** and then select **Recursively** for the _Depth_ option.

![][9]

It will take several minutes for the project scan to complete. Once this has finished, a dialog will appear to check out the projects it found. Although you may not need to check out every project listed to work on <SolarNode> development, at this point it will be easiest to just check out everything listed.

![][10]

Click the _Finish_ button to check out the projects. It will take several more minutes for the projects to check out. After the check out completes, you can return to the Java, JEE, or Plug-In perspective in Eclipse and you will see the bundle projects, which should look similar to the following (**Note** that Eclipse will report errors in most projects, which we will fix in the next step):

![][11]

## Set up Eclipse Target Platform

Eclipse PDE provides you with an OSGi development environment based on the Equinox OSGi container that allows you to write, compile, and run OSGi bundles in easily. <SolarNode> depends on a number of 3rd-party OSGi bundles, and those bundles, combined with the <SolarNode> bundles, are combined into what Eclipse calls a _Target Platform_. You must configure the Target Platform so that Eclipse can compile and run the <SolarNode> bundles.

In Eclipse, open the **solarnetwork-osgi-target** project and then the **defs/solarnetwork-gemini.target** file.

![][12]

Click on the **Set as Target Platform** link in the upper-right.

![][13]

This will create and activate the Eclipse target platform, and all Eclipse errors for all projects should go away. If any errors remain, select those projects and choose **Project > Clean...** to have Eclipse re-compile those projects again. Sometimes Eclipse incorrectly reports problems, and cleaning those projects will resolve the errors (you will find references to this situation on the web called "_the Eclipse dance_").

Click on the **Environment** tab at the bottom, then under the _Arguments_ section select **VM**. Select this entire block of text and copy it, as you'll need to paste this into the runtime configuration, discussed in the next section.

![][14]

## Configure OSGi Runtime

In order to run the SolarNetwork platform within Eclipse, you must configure the OSGi runtime environment. First, create the directory **/solarnetwork-osgi-target/config**. Then copy all the files from **/solarnetwork-osgi-target/example/config** into that directory.

![][15]

Next, go to **Run > Run Configurations...** and right-click on the _OSGi Framework_ option and select **New**.

![][16]

Specify **<SolarNetwork>** as the runtime name.

![][17]

Next, you must change some of the start levels for a handful of bundles, to ensure the platform can start up correctly. Modify the start levels of the bundles shown in the following screen shot:

![][18]

Next, click on the **Arguments** tab and change the _Working directory_ to _Other_ and specify **$\{workspace\_loc:solarnetwork-osgi-target\}** as the path. In the _VM arguments_ section, paste in the arguments you copied from the target platform configuration in the previous section.

Next, click on the **Settings** tag and change the JRE to use the _Execution environment_ value of **JavaSE-1.6**.

![][19]

You can now click the **Close** button to dismiss the runtime configuration dialog.

## Eclipse code templates

If you will be developing code to contribute to the SolarNetwork project, you should also import the SolarNetwork Eclipse code templates. The templates are located in the **/solarnetwork-osgi-target/defs/solarnetwork-codetemplates.xml** file. To import them, open the Eclipse preferences, go to **Java > Code Style > Code Templates** and click the **Import...** button, and select the _solarnetwork-codetemplates.xml_ file.

![][20]

## Configuring your SolarNode development environment

To get started working in the <SolarNode> development environment, go to the [SolarNode Development Configuration Guide][21] page.

  [1]: http://www.eclipse.org/
  [2]: http://benjchristensen.com/2009/06/24/eclipse-galileo-3-5-and-subversion/
  [3]: http://www.ibm.com/developerworks/opensource/library/os-ecl-subversion/
  [4]: http://springide.org/
  [5]: images/edit-repo-loc-general.png
  [6]: images/edit-repo-loc-advanced.png
  [7]: images/svn-browse-osgi.png
  [8]: images/svn-find-checkout.png
  [9]: images/svn-find-checkout-dialog.png
  [10]: images/svn-check-out-projects.png
  [11]: images/projects-checked-out.png
  [12]: images/solarnetwork-target-definition.png
  [13]: images/set-as-target-platform.png
  [14]: images/osgi-runtime-vmargs.png
  [15]: images/launch-config.png
  [16]: images/osgi-runtime-new.png
  [17]: images/osgi-runtime-name.png
  [18]: images/osgi-runtime-startlevels.png
  [19]: images/osgi-runtime-jre.png
  [20]: images/import-code-templates.png
  [21]: SolarNodeDevGuideOsgiLocalEnvironment
