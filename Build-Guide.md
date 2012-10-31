# Building SolarNetwork applications

Since SolarNetwork applications are merely collections of OSGi bundles, building any one application involves building the individual bundles that application requires and then deploying them into the appropriate OSGi container environment. This guide will detail how individual bundles are built, along with some details on specific SolarNetwork applications.

## Build requirements

In order to build SolarNetwork you need [Ant](http://ant.apache.org) and [Java](http://www.java.com/) (Java 6 minimum).

## Git repository setup

To build the SolarNetwork bundles you must at a minimum clone the [solarnetwork-build][1], [solarnetwork-common][2], and [solarnetwork-external][3] repositories. To build specific SolarNetwork applications you must also clone their respective repository, for example [solarnetwork-node][4] to build the SolarNode application. You must adhere to the following filesystem directory structure for the various Git repositories, i.e. clone all the repositories into a common parent directory and keep the repository directory named exactly as named on GitHub:

	<SolarNetwork build home>/
	|
	+-- solarnetwork-build/
	+-- solarnetwork-common/
	+-- solarnetwork-external/
	+-- solarnetwork-.../

## Building an individual bundle JAR

To build a bundle JAR, `cd` into that bundle's project directory and execute

	ant jar
	
For example, to build the **net.solarnetwork.common** bundle, you'd do the following:

	$ cd solarnetwork-common/net.solarnetwork.common
	$ ant jar
	
	Buildfile: build.xml

	bh.init:
	
	read.manifest:
	
	compile.deps:
	
	ivy-init:
	
	lib-init:
	
	lib-resolve:
		 [echo] [====> Resolving dependencies net.solarnetwork.common <====]
	[ivy:resolve] :: Ivy 2.2.0 - 20100923230623 :: http://ant.apache.org/ivy/ ::
	...
	[ivy:resolve] :: resolution report :: resolve 1007ms :: artifacts dl 64ms
		---------------------------------------------------------------------
		|                  |            modules            ||   artifacts   |
		|       conf       | number| search|dwnlded|evicted|| number|dwnlded|
		---------------------------------------------------------------------
		|      default     |   43  |   0   |   0   |   1   ||  127  |   0   |
		---------------------------------------------------------------------
	
	compile:
		 [echo] [====> Compiling net.solarnetwork.common <====]
		[mkdir] Created dir: build/ant/deps
	
	resource-prep:
	
	jar.classes:
	     [echo] [====> Building JAR target/net.solarnetwork.common-1.10.0.jar <====]
	jar.no.classes:
	
	jar:
	
	BUILD SUCCESSFUL
	Total time: 1 second

From the build output, you can see the **target/net.solarnetwork.common-1.10.0.jar** bundle JAR was built.

## Building SolarNetwork applications

See the [SolarNode Build Guide](SolarNode-Build-Guide) for more information on building the SolarNode application.

  [1]: https://github.com/SolarNetwork/solarnetwork-build
  [2]: https://github.com/SolarNetwork/solarnetwork-common
  [3]: https://github.com/SolarNetwork/solarnetwork-external
  [4]: https://github.com/SolarNetwork/solarnetwork-node
