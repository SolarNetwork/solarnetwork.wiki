This guide describes how to deploy the SolarSSH server application. SolarSSH is
designed to be easily deployed into the cloud or onto private infrastructure. As
SolarSSH builds on top of the SolarNetwork API, it can be deployed outside
the core SolarNetwork infrastructure and customized to suit other needs.

# Requirements

The application is a Java web application, and requires a Servlet 3.1 or
higher servlet container to run in. It requires Java 8 or higher.

Additionally, any SolarNode that will work with SolarSSH must be configured to
support it. Recent standard SolarNode images are already configured to support
SolarSSH running on ssh.solarnetwork.net. See the [SolarNode SolarSSH
setup](Node-OS-SolarSSH) guide for more details.


# Runtime configuration

The runtime can be configured using properties provided in the following ways:

 1. JNDI servlet environment settings, available at `java:config/env`. In
    Tomcat this can be provided via a `context.xml` file. There is [an
    example][tomcat-env] of this in the <code>config/example</code> directory.
 2. JVM system properties, by passing on the command line. For example
    <code>-Dssh.host=ssh.example.com</code>.
 3. A classpath <code>application-test.properties</code> file, added to the
    build at compile time. This can be useful during development, to tweak
    the settings to suit the developer. This resource is not checked into
    source control, so it must be created by the developer.
 4. A classpath <code>application.properties</code> file, added to the build
    at compile time. This is [provided by default][app-props] and serves as
    the default runtime settings.


# Logging

Logging is handled by Logback, controlled via a classpath <code>logback.xml</code>
resource added to the build at compile time. The app maintains two log files:

 1. <code>logs/solarssh.log</code>
 2. <code>logs/solarssh-audit.log</code>

The first contains general log messages, while the <code>audit</code> log
contains just auditing information about sessions.

Both logs are configured to rotate based on a maximum size of 2MB, with
21 total log files persisted before deleting the oldest.

Another classpath resource, <code>logback-test.xml</code> can be added, which
will take precedence over the <code>logback.xml</code> file. That resource is
not checked into source control, so developers can create that resource to suit
their preferences.


# Building

The project uses [Gradle][gradle] for builds. From the command line, run
<code>./gradlew build</code> to perform a full build. That will produce a WAR
file like <code>build/libs/solarssh-X.war</code> where <code>X</code> is the
application version.

The project also supports the Eclipse IDE, as long as the [Buildship][buildship]
plugin is installed. Simply import the project into Eclipse, and you can then
deploy the app into a servlet 3.1 runtime, like Tomcat 8.5.


 [tomcat-env]: blob/develop/solarssh/config/example/context.xml
 [app-props]: blob/develop/solarssh/src/main/resources/application.properties
 [logback]: https://logback.qos.ch/
 [gradle]: https://gradle.org/docs
 [buildship]: https://projects.eclipse.org/projects/tools.buildship

