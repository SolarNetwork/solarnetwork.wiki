This guide explains how to setup a development environment for contributing to or modifying SolarNetwork code using the popular [Eclipse IDE][1]. Although Eclipse is not actually required to work with SolarNetwork code, it is a very good option and the remainder of this guide will describe setting up Eclipse for viewing and running the code for development purposes.

The SolarNetwork projects consists of many small [OSGi](http://en.wikipedia.org/wiki/OSGi) bundle projects that, when combined and run in an OSGi container, form a complete application such as SolarNode or SolarNet. Each OSGi bundle comes configured as an [Eclipse IDE][1] plug-in project (Eclipse refers to OSGi bundles as "plug-ins" and its OSGi development tools are collectively known as the Eclipse _Plugin Development Environment_ or just _PDE_.

# Eclipse Setup

Download a recent version of the Eclipse IDE from <http://www.eclipse.org/downloads/>. The **Eclipse IDE for Java EE Developers** edition is usually the best option.

Most likely you will want to start with a new workspace for SolarNetwork development. When you launch Eclipse it might ask you for a workspace location, at which time you can point it at a new directory, or once Eclipse is running you can choose **File > Switch Workspace > Other...** to create a new one.

## Eclipse Git support

Older versions of Eclipse (before Eclipse Mars) did not come with Git support by default. If you are using an older version, once you have Eclipse installed and running you'll need to install support for Git, via the **EGit** plug-in. Navigate to **Help > Eclipse Marketplace** and search for _egit_. Install the **EGit - Git Team Provider** plug-in.

![](images/eclipse-egit-install.png)

## Git LFS support

You'll need to install [Git LFS](https://git-lfs.github.com/) (large file support) as well. You can
install the **Java implementation of Git - optional LFS support** plug-in to support LFS within
Eclipse. You might also want to make sure to have LFS installed in your operating system if you want
to be able to use `git` from your command line. On macOS this can be done via Homebrew via `brew
install git-lfs`. On Linux most distributions provide a `git-lfs` package you can install.

# SSH setup

This guide will describe using SSH to access the Git repositories (it is possible to use HTTPS,
however this guide will not discuss that). You'll need to make sure you have your SSH keys set up
properly. On GitHub, make sure your public SSH key (`~/.ssh/id_rsa.pub` usually) has been uploaded
in your GitHub account.

If `~/.ssh/id_rsa.pub` SSH key doesn't yet exist you can generate via Eclipse in **Preferences >
General > Network Connections > SSH2 > Key management**. Click on **Generate RSA Key** and
enter/confirm a passphrase. Do not forget your passphrase as you'll need it later.

![](images/eclipse-ssh-keygen.png)

# Clone Git repositories

The SolarNetwork platform is broken up into multiple Git repositories. You will need to clone a few
of them to work on _any_ SolarNetwork application. You can clone a Git repository by going to
**Window > Open Perspective > Git Repository Exploring** (you may need to choose **Open 
Perspective > Other...** if Git does not appear there).

## Clone solarnetwork-build

First clone the `solarnetwork-build` repository. This repository is quite large (and uses Git LFS).
In the Git Repositories view, click on the **Clone a Git repository** icon, then select **ssh** as
the protocol and fill in the desired repository URI as
`git@github.com:SolarNetwork/solarnetwork-build.git`:

![](images/eclipse/eclipse-clone-repo-info.png)

Click the **Next** button and after a moment the **Branch Selection** screen will appear. The
`master` branch should already be selected for you. SolarNetwork follows the
[Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) model of
branching, so you should also select the `develop` branch. There may be other branches available,
and you can just ignore them for now.

![](images/eclipse/eclipse-clone-repo-branches.png)

Click the **Next** button to show the _Local Destination_ screen. Choose a directory to clone the
repository into. Select `develop` for the **Initial branch**. Do **not** check the option to
import all existing projects, we will import only a subset of projects laster on.

![](images/eclipse/eclipse-clone-repo-dest.png)

Click the **Finish** button to clone the repo.

## Gitflow configuration

If you want to configure Gitflow integration into git, the `.git/config` settings should look like
this:

```
[gitflow "branch"]
	master = master
	develop = develop
[gitflow "prefix"]
	feature = feature/
	release = release/
	hotfix = hotfix/
	support = support/
	versiontag =
```

## Import projects from solarnetwork-build

Once the clone completes, we can import the projects into Eclipse by selecting 
**File > Import > Git > Projects from Git**. Click **Next** and choose **Exisiting local repository**.
The `solarnetwork-build` repository you just cloned should be listed. Select that, then simply 
choose **Next** where it already has **Import existing Eclipse projects** selected:

![](images/eclipse/eclipse-import-git-wizard.png)

On the next project selection screen, you should **deselect** all projects **except** for:

 * `solarnetwork-osgi-lib`
 * `solarnetwork-osgi-target`

You can import the other projects if desired, **except** the
`net.solarnetwork.external.org.apache.log4j.config` project that appears (which is actually not an
Eclipse project).

![](images/eclipse/eclipse-import-git-solarnetwork-build-projects.png)

Click the **Finish** button to import the projects. 

# Clone common and external repositories

Next you need to clone a couple more repositories. The general steps are the same as in the previous
section, except that this time you'll want to import all projects after cloning. You can do either by
selecting the **Import existing Eclipse projects** option when cloning or by importing them 
afterwards like you did previously.

The list of repositories you must clone is:

 1. git@github.com:SolarNetwork/solarnetwork-common.git
 2. git@github.com:SolarNetwork/solarnetwork-external.git

![][11]

**Note** that Eclipse will report errors in most projects, which we will fix in the next step.

# Set up Eclipse Target Platform

Eclipse PDE provides you with an OSGi development environment based on the Equinox OSGi container
that allows you to write, compile, and run OSGi bundles in easily. SolarNetwork depends on a number
of 3rd-party OSGi bundles, and those bundles, combined with the SolarNetwork bundles, are combined
into what Eclipse calls a _Target Platform_. You must configure the Target Platform so that Eclipse
can compile and compile and run the SolarNetwork bundles.

Back in the Java EE perspective in Eclipse, open the **solarnetwork-osgi-target** project and then
the `defs/solarnetwork-gemini.target` file.

![][12]

Click on the **Set as Target Platform** link in the upper-right.

![][13]

This will create and activate the Eclipse target platform, and all Eclipse errors for all projects
should go away. If any errors remain, select those projects and choose **Project > Clean...** to
have Eclipse re-compile those projects again. Sometimes Eclipse incorrectly reports problems, and
cleaning those projects will resolve the errors. You will find references to this situation on the
web called _"the Eclipse dance."_

# Eclipse code templates and formatter

If you will be developing code to contribute to the SolarNetwork project, you should also import the
SolarNetwork Eclipse code templates and formatter configuration. The templates are located in the
`/solarnetwork-osgi-target/defs/solarnetwork-codetemplates.xml` file. To import them, open the
Eclipse preferences, go to **Java > Code Style > Code Templates** and click the **Import...**
button, and select the `solarnetwork-codetemplates.xml` file.

![][20]

To import the formatter configuration, open the Eclipse preferences, go to **Java > Code Style >
Formatter** and click the **Import...** button, and select the `solarnetwork-codeformat.xml` file.
The settings should look similar to this:

![][eclipse-code-formatting]

To ensure the formatting is consistent across all developers of the code, make the formatting
applied automatically when files are saved. Go to **Java > Editor > Save Actions** and click the
**Perform the selected actions on save** checkbox, then check **Format source code** and select
**Format all lines**. The settings should look similar to this:

![][eclipse-save-actions]


# Configure logging

The SolarNetwork code makes extensive use of logging to aid monitoring what the application is doing
while running. For development, all logging is configured in the
**net.solarnetwork.org.apache.log4j.config** bundle project, which is part of the
**solarnetwork-external** repository. Open that project up and **copy** the
`example/log4j.properties` file to the root of the project. Make any changes to the copied file in
the root of the project, as that file is ignored by Git.

![](images/logging-project.png)

You can then modify the root-level file, which is ignored by Git. Consult the [log4j][24]
documentation for help on configuring logging. The example file will log everything to the Eclipse
console.

# Configure runtime environment

In order to run the SolarNetwork platform within Eclipse, you must configure the OSGi runtime
environment. First, create the directory `/solarnetwork-osgi-target/config`. Then copy all the files
from `/solarnetwork-osgi-target/example/config` into that directory.

![OSGi runtime environment configuration directory](images/eclipse/eclipse-pde-target-env.png)

## Configuring plug-in properties

Some plug-ins expose properties that can be configured to suit different operating environments.
These plug-ins will always provide default values for the configurable properties, so you only need
to create custom properties files if the default values do not match your local environment.

The plug-in properties are configured via Java Properties files located in the
**/solarnetwork-osgi-target/configurations/services** directory. If a plug-in project exposes
configurable properties, it will have an example properties file in the **example/configuration**
directory within that project. These files will have particular names which _must not be changed_
because the plug-in will look for its properties file based on the pre-defined name. To customize
the properties for a plug-in, **copy** the desired `example/configuration/*.properties` file into
`/solarnetwork-osgi-target/configurations/services`, rename them to have a `.cfg` extension, and
then modify the copied file as necessary. The example files will contain all available configurable
properties, along with documentation on each property.

For example, the `net.solarnetwork.node.dao.jdbc` project exposes some configurable properties as
detailed in `example/configuration/net.solarnetwork.node.dao.jdbc.properties`. This plug-in
configures the JDBC connection used by the SolarNode for persisting data. If you want to customize
the JDBC connection in any way, copy this file to
`/solarnetwork-osgi-target/configurations/services/net.solarnetwork.node.dao.jdbc.cfg` and modify it
as desired.

![Plug-in custom configuration](images/example-configuration-properties.png)

# XML catalog

You can configure an XML Catalog to help speed up XML validation within Eclipse. In the Eclipse
preferences, navigate to _XML > XML Catalog_. Click on **Add...** and then **Next Catalog**. Fill
in `solarnetwork-osgi-lib/xml-catalog/catalog.xml` for the location and click **OK**.

![XML Catalog configuration](images/eclipse/eclipse-xml-catalog-configuration.png)

# Phew, you made it!

Now that you've got a basic Eclipse set up, you'll want to consult the setup guides for specific
SolartNetwork applications to get started working on what you're interested in:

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
  [19]: images/eclipse/eclipse-run-conf-exec-env.png
  [20]: images/import-code-templates.png
  [21]: SolarNode-Development-Guide
  [22]: SolarNet-Development-Guide
  [23]: SolarDRAS-Development-Guide
  [24]: http://logging.apache.org/log4j/1.2/apidocs/org/apache/log4j/PropertyConfigurator.html#doConfigure%28java.lang.String,%20org.apache.log4j.spi.LoggerRepository%29
  [eclipse-code-formatting]: images/eclipse-code-formatting.png
  [eclipse-save-actions]: images/eclipse-save-actions.png
  [eclipse-libra]: https://www.eclipse.org/libra/
