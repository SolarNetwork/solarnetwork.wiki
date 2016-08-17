This guide explains how to setup a development environment for contributing to or modifying SolarNetwork code using the popular [Eclipse IDE][1]. Although Eclipse is not actually required to work with SolarNetwork code, it is a very good option and the remainder of this guide will describe setting up Eclipse for viewing and running the code for development purposes.

The SolarNetwork projects consists of many small [OSGi](http://en.wikipedia.org/wiki/OSGi) bundle projects that, when combined and run in an OSGi container, form a complete application such as SolarNode or SolarNet. Each OSGi bundle comes configured as an [Eclipse IDE][1] plug-in project (Eclipse refers to OSGi bundles as "plug-ins" and its OSGi development tools are collectively known as the Eclipse _Plugin Development Environment_ or just _PDE_.

# Eclipse Setup

Download a recent version of the Eclipse IDE from <http://www.eclipse.org/downloads/>. At a minimum you'll want the _Eclipse for RCP/Plug-in Developers_ package, but if you plan to also work on the SolarNet code you should get the _Eclipse IDE for Java EE Developers_.

Most likely you will want to start with a new workspace for SolarNetwork development. When you launch Eclipse it might ask you for a workspace location, at which time you can point it at a new directory, or once Eclipse is running you can choose _File > Switch Workspace > Other..._ to create a new one.

## Eclipse Git support

Once you have Eclipse installed and running, you'll need to install support for Git, via the EGit plug-in. Navigate to _Help > Eclipse Marketplace_ and search for "egit", and then install the **EGit - Git Team Provider** plug-in.

![](images/eclipse-egit-install.png)

## Eclipse Spring support (optional)

Another optional, but useful plug-in for SolarNetwork development in Eclipse is the [Spring IDE][4]. Navigate to _Help > Eclipse Marketplace_ and search for "spring", and then install the **Spring IDE** plug-in.

![](images/eclipse-springide-install.png)

# SSH setup

This guide will describe using SSH to access the Git repositories (it is possible to use HTTPS, however this guide will not discuss that). You'll need to make sure you have your SSH keys set up properly. On GitHub, make sure your public SSH key (`~/.ssh/id_rsa.pub` usually) has been uploaded in your GitHub account.

If `~/.ssh/id_rsa.pub` SSH key doesn't yet exist you can generate via Eclipse in _Preferences > General > Network Connections > SSH2 > Key management_. Click on **Generate RSA Key** and enter/confirm a passphrase. Do not forget
 your passphrase as you'll need it later.

![](images/eclipse-ssh-keygen.png)

# Clone Git repositories

The SolarNetwork platform is broken up into multiple Git repositories. You will need to clone a few of them to work on _any_ SolarNetwork application. You can clone a Git repository by going to _Window > Open Perspective > Git Repository Exploring_ (you may need to choose "Other..." under _Open Perspective_ if Git does not appear there).

You can only clone one repository at a time. These instructions will detail cloning just the first one, then you must repeat the steps for the others. The list of repositories you must clone is:

1. git@github.com:SolarNetwork/solarnetwork-build.git
2. git@github.com:SolarNetwork/solarnetwork-common.git
3. git@github.com:SolarNetwork/solarnetwork-external.git

In the Git Repositories view, click on the _Clone a Git repository_ icon, then fill in the desired repository URI and choose **ssh** from the protocol.

![](images/eclipse-clone-repo-info.png)

Click the _Next_ button and after a moment the _Branch Selection_ screen will appear. The **master** branch should already be selected for you. Click the _Next_ button to show the _Local Destination_ screen. Choose a directory to clone the repository into. Although you may not need to check out every project in the repository to work on SolarNode development, at this point it will be easiest to just check out everything listed by selecting the **Import all existing projects after clone finishes** checkbox.

![](images/eclipse-clone-repo-dest.png)

Click the _Finish_ button to check out the projects. It will take several more minutes for the projects to check out. After the check out completes, you can return to the Java, JEE, or Plug-In perspective in Eclipse and you will see the bundle projects, which should look similar to the following:

![][11]

**Note** that Eclipse will report errors in most projects, which we will fix in the next step.

# Set up Eclipse Target Platform

Eclipse PDE provides you with an OSGi development environment based on the Equinox OSGi container that allows you to write, compile, and run OSGi bundles in easily. SolarNetwork depends on a number of 3rd-party OSGi bundles, and those bundles, combined with the SolarNetwork bundles, are combined into what Eclipse calls a _Target Platform_. You must configure the Target Platform so that Eclipse can compile and compile and run the SolarNetwork bundles.

In Eclipse, open the **solarnetwork-osgi-target** project and then the **defs/solarnetwork-gemini.target** file.

![][12]

Click on the **Set as Target Platform** link in the upper-right.

![][13]

This will create and activate the Eclipse target platform, and all Eclipse errors for all projects should go away. If any errors remain, select those projects and choose **Project > Clean...** to have Eclipse re-compile those projects again. Sometimes Eclipse incorrectly reports problems, and cleaning those projects will resolve the errors (you will find references to this situation on the web called "_the Eclipse dance_").

Click on the **Environment** tab at the bottom, then under the _Arguments_ section select **VM**. Select this entire block of text and copy it, as you'll need to paste this into the runtime configuration, discussed in the next section.

![][14]

# Configure OSGi Runtime

In order to run the SolarNetwork platform within Eclipse, you must configure the OSGi runtime environment. First, create the directory **/solarnetwork-osgi-target/config**. Then copy all the files from **/solarnetwork-osgi-target/example/config** into that directory.

![][15]

Next, go to **Run > Run Configurations...** and right-click on the _OSGi Framework_ option and select **New**.

![][16]

Specify **SolarNetwork** as the runtime name.

![][17]

Next, you must change some of the start levels for a handful of bundles, to ensure the platform can start up correctly. Modify the start levels of the bundles to the following:

1. Change `derby` to **1**.
2. Change `org.apache.felix.eventadmin` to **1**.
3. Change `org.apache.felix.fileinstall` to **1**.
4. Change `org.eclipse.equinox.cm` to **1**.
5. Change `org.eclipse.gemini.web.extender` to **5**.


![][18]

Next, click on the **Arguments** tab and change the _Working directory_ to _Other_ and specify `${workspace_loc:solarnetwork-osgi-target}` as the path. In the _VM arguments_ section, paste in the arguments you copied from the target platform configuration in the previous section, which should look something like

	-Dderby.system.home=${workspace_loc:solarnetwork-osgi-target}/var/db
	-Dosgi.java.profile=file:config/java6-server.profile
	-Dorg.apache.felix.eventadmin.Timeout=120000
	-Dfelix.fileinstall.dir=configurations/services
	-Dfelix.fileinstall.filter=.*\.cfg
	-Dfelix.fileinstall.noInitialDelay=true

Next, click on the **Settings** tag and change the JRE to use the _Execution environment_ value of **JavaSE-1.6**.

![][19]

You can now click the **Close** button to dismiss the runtime configuration dialog.

# Eclipse code templates and formatter

If you will be developing code to contribute to the SolarNetwork project, you should also import the SolarNetwork Eclipse code templates and formatter configuration. The templates are located in the **/solarnetwork-osgi-target/defs/solarnetwork-codetemplates.xml** file. To import them, open the Eclipse preferences, go to **Java > Code Style > Code Templates** and click the **Import...** button, and select the _solarnetwork-codetemplates.xml_ file. To import the formatter configuration, open the Eclipse preferences, go to **Java > Code Style > Formatter** and click the **Import...** button, and select the _solarnetwork-codeformat.xml_ file.

![][20]

# Configure logging

The SolarNetwork code makes extensive use of logging to aid monitoring what the application is doing while running. For development, all logging is configured in the **net.solarnetwork.org.apache.log4j.config** bundle project, which is part of the **solarnetwork-external** repository. Open that project up and copy the `example/log4j.properties` file to the root of the project.

![](images/logging-project.png)

You can then modify the root-level file, which is ignored by Git. Consult the [log4j][24] documentation for help on configuring logging. The example file will log everything to the Eclipse console.

For unit tests, a different log configuration is used. In the **net.solarnetwork.node.test** project, copy the `environment/example/*.properties` files into `environment/local`. You can then edit the ones in `local` as needed.

# Phew, you made it!

Now that you've got Eclipse set up, you'll want to consult the setup guides for specific SolartNetwork applications to get started working on what you're interested in:

  1. For **SolarNode** development: go to the [SolarNode Development Guide][21]
  2. For **SolarNet** development: go to the [SolarNet Development Guide][22]
  3. For **SolarDRAS** development: go to the [SolarDRAS Development Guide][23]

  [1]: http://www.eclipse.org/
  [4]: http://springide.org/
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
  [21]: SolarNode-Development-Guide
  [22]: SolarNet-Development-Guide
  [23]: SolarDRAS-Development-Guide
  [24]: http://logging.apache.org/log4j/1.2/apidocs/org/apache/log4j/PropertyConfigurator.html#doConfigure%28java.lang.String,%20org.apache.log4j.spi.LoggerRepository%29

