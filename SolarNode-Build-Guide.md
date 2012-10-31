# Building the SolarNode application

If you haven't read the [Building SolarNetwork applications](Build-Guide) page, please read that and then return here.

Some specialized build scripts exist to help build all the bundles necessary for a SolarNode application. These are located in the **solarnetwork-build/solarnode-deploy** directory.

## SolarNode base Equinox system

A SolarNode _base system_ is a package of bundles and configuration files organized in a way that forms a minimal SolarNode application. You must build a base system at least once, and afterwards you can skip this part when you just want to deploy new or updated feature bundles to your SolarNode system. The _Equinox base system_ is a SolarNode application that runs on the [Eclipse Equinox][equinox] OSGi container.

### Base system build properties

You can modify some of the settings in the generated base system by creating a **equinox/build.properties** file, using the following:

<table>
	<thead>
		<tr>
			<th>Property</th>
			<th>Value</th>
			<th>Default</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th><code>log.file</code></th>
			<td>Path to the SolarNode application log file.</td>
			<td><code>/dev/shm/solar/log/solarnode.log</code></td>
		</tr>
	</tbody>
</table>

### Running the base system build

To build the base system, run the `archive` task on the **equinox/build.xml** Ant script. For example:

	$ cd solarnetwork-build/solarnode-deploy/equinox
	$ ant archive
	
	Buildfile: build.xml
	
	assemble-prepare:
	
	app-boot:
	
	ivy-init:
	
	app-main:
	[ivy:resolve] :: Ivy 2.2.0 - 20100923230623 :: http://ant.apache.org/ivy/ ::
	...
	archive:
		  [tar] Building tar: build/base-equinox-node.tgz
	
	BUILD SUCCESSFUL
	Total time: 3 seconds

That produces the **equinox/build/base-equinox-node.tgz** archive, which you can then expand into the directory you want to run the SolarNode application from. For example:

	$ cd ~solar
	$ tar xzf /tmp/base-equinox-node.tgz
	
That will result in a base system directory structure like this:

	<SolarNode home>
	|
	+-- app/
	| |
	| +-- boot/
	| +-- core/
	| +-- main/
	|
	+-- conf/
	|  |
	|  +-- services/
	|
	+-- var/

The base system bundle JARs are found in the `app/boot` and `app/core` directories. These bundles are started first,
and then any bundle JARs added to `app/main` will be automatically deployed.

### Running the base system

You can start up the base system to verify it runs correctly. From the base system directory, execute:

	$ java -Xmx48m -Dsn.home=${PWD} -Dderby.system.home=${PWD} \
		-Dsolarnetwork.pidfile=/tmp/solarnode.pid -jar \
		app/org.eclipse.osgi_3.6.2.R36x_v20110210.jar \
		-configuration conf -console 4202
	Listening on port 4202 ... 
	PID file created: /tmp/solarnode.pid
	-> DEBUG: EventAdmin: org.apache.felix.eventadmin.CacheSize=30
	DEBUG: EventAdmin: org.apache.felix.eventadmin.ThreadPoolSize=10
	DEBUG: EventAdmin: org.apache.felix.eventadmin.Timeout=5000
	DEBUG: EventAdmin: org.apache.felix.eventadmin.RequireTopic=true
	Nov 1, 2012 10:48:10 AM org.apache.coyote.http11.Http11Protocol init
	INFO: Initializing Coyote HTTP/1.1 on http-8080
	Nov 1, 2012 10:48:10 AM org.apache.catalina.startup.Embedded start
	INFO: Starting tomcat server
	Nov 1, 2012 10:48:10 AM org.apache.catalina.core.StandardService start
	INFO: Starting service Catalina
	Nov 1, 2012 10:48:10 AM org.apache.catalina.core.StandardEngine start
	INFO: Starting Servlet Engine: Apache Tomcat/6.0.32
	Nov 1, 2012 10:48:10 AM org.apache.coyote.http11.Http11Protocol start
	INFO: Starting Coyote HTTP/1.1 on http-8080

Here you can see the base system started up. You can also inspect the system log file, which is located at the path specified by the `log.file` build property when you built the base system.

  [1]: https://github.com/SolarNetwork/solarnetwork-build
  [2]: https://github.com/SolarNetwork/solarnetwork-common
  [3]: https://github.com/SolarNetwork/solarnetwork-external
  [equinox]: http://www.eclipse.org/equinox/
  [4]: https://github.com/SolarNetwork/solarnetwork-node
