# Building SolarNetwork applications

Since SolarNetwork applications are merely collections of OSGi bundles, building any one application
involves building the individual bundles that application requires and then deploying them into the
appropriate OSGi container environment. This guide will detail how individual bundles are built,
along with some details on specific SolarNetwork applications.

## Build requirements

In order to build SolarNetwork you need [Ant](http://ant.apache.org) and
[Java](http://www.java.com/) (Java 8 minimum).

## Git repository setup

To build the SolarNetwork bundles you must at a minimum clone the [solarnetwork-build][1],
[solarnetwork-common][2], and [solarnetwork-external][3] repositories. To build specific
SolarNetwork applications you must also clone their respective repository, for example
[solarnetwork-node][4] to build the SolarNode application. You must adhere to the following
filesystem directory structure for the various Git repositories, i.e. clone all the repositories
into a common parent directory and keep the repository directory named exactly as named on GitHub:

	<SolarNetwork build home>/
	|
	+-- solarnetwork-build/
	+-- solarnetwork-common/
	+-- solarnetwork-external/
	+-- solarnetwork-.../

> :warning: **Note** that the `solarnetwork-build` repository requires [Git LFS][lfs] support. On
> macOS this can be installed via Homebrew with `brew install git-lfs`. On Linux most distributions
> provide a `git-lfs` package you can install.

## Building an individual bundle JAR

To build a bundle JAR, `cd` into that bundle's project directory and execute

	ant jar

For example, to build the **net.solarnetwork.common** bundle, you'd do the following:

	$ cd solarnetwork-common/net.solarnetwork.common
	$ ant jar

	Buildfile: build.xml

	...

	jar.classes:
	     [echo] [====> Building JAR target/net.solarnetwork.common-1.10.0.jar <====]
	jar.no.classes:

	jar:

	BUILD SUCCESSFUL
	Total time: 1 second

From the build output, you can see the **target/net.solarnetwork.common-1.10.0.jar** bundle JAR was built.

## Unit tests

Most bundle projects have a companion unit test project that is configured as an OSGi fragment
on the bundle being tested. Generally the unit test projects have the same name as the main project, with
`.test` added to the end. For example, the **net.solarnetwork.common.web** project has a unit test
project named **net.solarnetwork.common.web.test**. The `MANIFEST.MF` for the unit test project declares
it as a fragment on the **net.solarnetwork.common.web** bundle:

```
Bundle-Name: SolarNetwork Common Web Test
Bundle-SymbolicName: net.solarnetwork.common.web.test
Bundle-Version: 1.3.1
Bundle-Vendor: SolarNetwork
Fragment-Host: net.solarnetwork.common.web;bundle-version="1.14.1"
```

Configuring the unit tests in fragment bundles like this has the advantages of keeping the unit test
code outside the host bundles and allows the unit tests to have full access to the imported
classpath of the host bundle.

### Running unit tests

Unit tests can be run inside Eclipse by simply right-clicking on any test or test project and choosing
**Run As > JUnit Test**. They can be run on the command line via the `test` Ant target (after running
the `jar` target). For example:

```sh
$ cd net.solarnetwork.common.web.test
$ ant jar test

Buildfile: build.xml

...

test.run:
    [mkdir] Created dir: target/reports

jacoco.init:

test.run.coverage:

test:

BUILD SUCCESSFUL
Total time: 2 seconds
```


## Running all SolarNetwork unit tests

You can run **all** available unit tests from all the main SolarNetwork repositories by running the
`test-all-clean` Ant task in the `/solarnetwork-build/solarnetwork-osgi-lib/test.xml` build script
(i.e. from the **solarnetwork-build** repository). Ant needs a fair bit of memory for the tests to
complete successfully, so you can pass `ANT_OPTS=-Xmx4g` to give Ant more memory:

```sh
$ cd solarnetwork-build/solarnetwork-osgi-lib
$ ANT_OPTS=-Xmx4g ant -f test.xml test-all-clean
```

Once the tests have completed a HTML report of the results will be available at
`reports/unittest/index.html`. Be aware that running all tests in this way can take a while to
complete!


## Building specific applications

See the [SolarNode Build Guide](SolarNode-Build-Guide) for more information on building the SolarNode application.

# Publishing to Maven Central

To publish SolarNetwork plugins to Maven Central, run the `stage` task, which will publish to a
Sonatype staging area. You can then use the [Sonatype UI][nexus-stage] to release the staged
artifacts.

## Sonatype credentials

The Sonatype credentials (which are your Sonatype JIRA credentials) are configured in
`~/.m2/settings.xml`:

```xml
<server>
	<id>ossrh</id>
	<username>username</username>
	<password>PASSWORD</password>
</server>
```

## GPG Configuration

GPG must be configured in `~/.m2/settings.xml` for signing the artifacts:

```xml
<profile>
	<id>gpg</id>
	<properties>
		<gpg.keyname>4BC94956</gpg.keyname>
		<gpg.passphrase>{GAHTJ...PHR6}</gpg.passphrase>
	</properties>
</profile>
```

The `gpg.passphrase` value must be the encrypted password for the GPG private key, which you
encrypt via

```sh
mvn --encrypt-password
```

See the [Maven Docs][mvn-enc] for more information.

[1]: https://github.com/SolarNetwork/solarnetwork-build
[2]: https://github.com/SolarNetwork/solarnetwork-common
[3]: https://github.com/SolarNetwork/solarnetwork-external
[4]: https://github.com/SolarNetwork/solarnetwork-node
[lfs]: https://git-lfs.github.com/
[mvn-enc]: https://maven.apache.org/guides/mini/guide-encryption.html
[nexus-stage]: https://oss.sonatype.org/#stagingRepositories
