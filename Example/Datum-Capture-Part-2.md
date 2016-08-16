# SolarNode Datum Capture Plug-in Example, Part 2

This guide explains how to integrate the [SolarNode plug-in from Part 1][part-one] into the SolarNode runtime, using the [Eclipse IDE][eclipse-ide]. If you haven't started from [the previous part][part-one] you'll want to go back and follow that first before continuing here.

The source for this part of the guide [is available as well][repo-tag] tag.

In this part we will:

 1. Add support for configuring our `DatumDataSource` via the SolarNode Settings API
 2. Add OSGi Blueprint configuration to wire up our `DatumDataSource` into the SolarNode runtime.

# SolarNode Settings API

The SolarNode application defines a way for plug-ins to describe themselves to the runtime, to support showing users what plug-ins are installed as well as allowing them to configure components within the plug-in. SolarNode provides a web-based GUI that makes it easy for users to configure those components using a web browser. For example, here is a picture of what we will end up with at the end of this guide:

![][gui-settings]

Clicking on the **Manage** button for the **Foobar Power** component then results in a screen like this (ignore the odd labels, those will be addressed in [part 3][part-three]):

![][setup-gui-foobar-component-no-18n]

The mechanism for bundles to describe themselves in this way is called the **Settings API**. Classes that wish to participate in this system expose metadata about their configurable properties, and then SolarNode displays a GUI based on that metadata. The process is similar to the built-in **Settings** app on iOS: iOS applications can publish configurable properties via an XML file and the Settings app displays a GUI that allows users to modify those properties.

There are a few interfaces defined in the Settings API, which we will detail next.

## The SettingSpecifierProvider API

The `net.solarnetwork.node.settings.SettingSpecifierProvider` interface defines the way a class can declare themselves as a configurable component. This API looks like this:

```java
public interface SettingSpecifierProvider {

	/**
	 * Get a unique, application-wide setting ID. This ID must be unique across all setting
	 * providers registered within the system.
	 *
	 * @return unique ID
	 */
	String getSettingUID();

	/**
	 * Get a non-localized display name.
	 *
	 * @return non-localized display name
	 */
	String getDisplayName();

	/**
	 * Get a MessageSource to localize the setting text. This method can return <em>null</em>
	 * if the provider does not have any localized resources.
	 *
	 * @return the MessageSource, or <em>null</em>
	 */
	MessageSource getMessageSource();

	/**
	 * Get a list of {@link SettingSpecifier} instances.
	 *
	 * @return list of {@link SettingSpecifier}
	 */
	List<SettingSpecifier> getSettingSpecifiers();
}
```

The `getSettingUID()` method defines a unique ID for the configurable component. By convention the class or package name of the component (or a derivative of it) is often used as the ID.

The `getSettingSpecifiers()` method performs the real work, by returning a list of all the configurable properties of the component, as a list of `SettingSpecifier` instances.

## The SettingSpecifier API

The `net.solarnetwork.node.settings.SettingSpecifier` API forms the basis of the metadata exposed for each configurable property in the Settings API. This API looks like this:

```java
public interface SettingSpecifier {

	/**
	 * Localizable text to display with the setting's content.
	 *
	 * @return the title
	 */
	String getTitle();

}
```

Wow, there isn't much there! In reality there are more specialized interfaces that extend that one. Here is a view of the class hierarchy that builds off of this interface:

![][ss-class-hier]

We will focus on just one of these interfaces for this guide: the `net.solarnetwork.node.settings.TextFieldSettingSpecifier`. That API looks like this (simplified for this guide):

```java
public interface TextFieldSettingSpecifier extends SettingsSpecifier {

	/**
	 * Get the key for this setting.
	 *
	 * @return the key to associate with this setting
	 */
	String getKey();

	/**
	 * Get the default value for this setting.
	 *
	 * @return the default value
	 */
	String getDefaultValue();

	/**
	 * Get transient flag. If a setting is transient, its associated value is never actually
	 * persisted and the {@link #getDefaultValue()} is treated as its "current" value.
	 *
	 * @return boolean
	 */
	boolean isTransient();

}
```

The `getKey()` method returns the name of a configurable key, which will map to a writable property on our configurable component. If you recall, the `FoobarDatumDataSource` class exposes a writable `sourceId` property that we want users to be able to configure:

```java
	public void setSourceId(String sourceId) {
		this.sourceId = sourceId;
	}
```

Next, we will make that `sourceId` value configurable at runtime, via the SolarNode GUI.


# Implementation

To recap what we have learned, we know we want to:

 * update our `FoobarDatumDataSource` class to implement the `net.solarnetwork.node.settings.SettingSpecifierProvider` API
 * expose a `net.solarnetwork.node.settings.TextFieldSettingSpecifier` instance that allows the `sourceId` property to be configured by the user

## OSGi package imports

We'll need to import some additional packages to support the Settings API. Open the `META-INF/MANIFEST.MF` file in Eclipse and navigate to the **Dependencies** tap. Then add the following package imports:

* `net.solarnetwork.node.settings`
* `net.solarnetwork.node.settings.support`
* `org.springframework.context`

**Note** by convention for _non-SolarNetwork packages_ we usually define a _version range_ for the package import. In the case of the `org.springframework.context` package, the version range should be limited to >= 3.2 and < 4.0. If you click on the **Properties** button of that package in the Eclipse editor, you can change the version range:

![][spring-context-import-props]

## Implement `SettingSpecifierProvider`

Now open up the `FoobarDatumDataSource` class and add make it extend the `SettingSpecifierProvider` API:

```java
public class FoobarDatumDataSource
		implements DatumDataSource<GeneralNodePVEnergyDatum>, SettingSpecifierProvider {
```

Then we can add a minimal implementation of the required methods, along with a configurable `messageSource` property which we will be configuring later:

```java
private MessageSource messageSource;

@Override
public String getSettingUID() {
	return "net.solarnetwork.node.example.datum_capture.foobar";
}

@Override
public String getDisplayName() {
	return "Foobar Power";
}

@Override
public MessageSource getMessageSource() {
	return messageSource;
}

public void setMessageSource(MessageSource messageSource) {
	this.messageSource = messageSource;
}

@Override
public List<SettingSpecifier> getSettingSpecifiers() {
	FoobarDatumDataSource defaults = new FoobarDatumDataSource();
	List<SettingSpecifier> results = new ArrayList<SettingSpecifier>(1);
	results.add(new BasicTextFieldSettingSpecifier("sourceId", defaults.sourceId));
	return results;
}
```

# Configure OSGi Blueprint

The OSGi Blueprint service provides a way for OSGi bundles to declare and instantiate their services when deployed into an OSGi container, via an XML file deployed with the bundle. If you are familiar with the [Spring Framework's XML configuration][spring-xml-config], you will find Blueprint very similar. SolarNetwork uses the [Eclipse Gemini][eclipse-gemini-blueprint] implementation of that service.

What we'd like to provide is a way for users to manage instances of the `FoobarDatumDataSource` dynamically. They should be able to configure more than one instance and configure each with a different `sourceId` value. The SolarNode application provides support for this, in conjunction with another OSGi service called [Configuration Admin][config-admin]. Each component instance should also register a periodic job to call the `readCurrentDatum()` method for us.

We won't go into the details of how this all works, but this guide will show you how to get this done. Also note that strictly speaking, you don't have to use Blueprint to configure the bundle. We're using Blueprint here because it is very convenient and easy to configure.

## Create Blueprint XML

We'll need to import a few more packages to support configuring the periodic job to call our data source. Open the `META-INF/MANIFEST.MF` file again in Eclipse and navigate to the **Dependencies** tap. Then add the following package imports:

* `net.solarnetwork.node.dao`
* `net.solarnetwork.node.job`
* `net.solarnetwork.node.util`
* `net.solarnetwork.util`
* `org.quartz`
* `org.quartz.simpl`
* `org.springframework.beans`
* `org.springframework.context.support`
* `org.springframework.core`
* `org.springframework.scheduling.quartz`

Now, be warned there will be a lot of action coming up here. You don't have to understand all of it, just have faith and we'll try to point out only the most important things. The OSGi Blueprint service will look for XML files located in the `OSGI-INF/blueprint` path of the bundle. Create those directories in the `net.solarnetwork.node.example.datum-capture` project now, and then create a new file named `module.xml` with the following content:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<blueprint xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:ctx="http://www.springframework.org/schema/context"
	xmlns:osgix="http://www.eclipse.org/gemini/blueprint/schema/blueprint-compendium"
	xmlns:beans="http://www.springframework.org/schema/beans"
	xsi:schemaLocation="
		http://www.osgi.org/xmlns/blueprint/v1.0.0
		http://www.osgi.org/xmlns/blueprint/v1.0.0/blueprint.xsd
		http://www.eclipse.org/gemini/blueprint/schema/blueprint-compendium
		http://www.eclipse.org/gemini/blueprint/schema/blueprint-compendium/gemini-blueprint-compendium.xsd
		http://www.springframework.org/schema/beans
		http://www.springframework.org/schema/beans/spring-beans-3.2.xsd
		http://www.springframework.org/schema/context
		http://www.springframework.org/schema/context/spring-context-3.2.xsd">

	<!-- provides access to local database storage for our datum -->
	<bean id="generalNodeDatumDao" class="net.solarnetwork.util.DynamicServiceTracker">
		<property name="bundleContext" ref="bundleContext"/>
		<property name="serviceClassName" value="net.solarnetwork.node.dao.DatumDao"/>
		<property name="serviceFilter" value="(datumClassName=net.solarnetwork.node.domain.GeneralNodeDatum)"/>
	</bean>

	<!-- support localized strings for the settings in the GUI -->
	<bean id="messageSource" class="org.springframework.context.support.ResourceBundleMessageSource">
		<property name="basenames" value="net.solarnetwork.node.example.datum_capture.FoobarDatumDataSource"/>
	</bean>

	<!-- support localized strings for the periodic job settings in the GUI -->
	<bean id="jobMessageSource" class="net.solarnetwork.node.util.PrefixedMessageSource">
		<property name="prefix" value="datumDataSource."/>
		<property name="delegate" ref="messageSource"/>
	</bean>

	<!-- publish a "component factory" so our Foobar Inverter appears in the settings GUI -->
	<service interface="net.solarnetwork.node.settings.SettingSpecifierProviderFactory">
		<bean class="net.solarnetwork.node.settings.support.BasicSettingSpecifierProviderFactory">
			<property name="displayName" value="Foobar Power"/>
			<property name="factoryUID" value="net.solarnetwork.node.example.datum_capture.foobar"/>
			<property name="messageSource" ref="messageSource"/>
		</bean>
	</service>

	<!-- publish a "service factory" that each Foobar Inverter component instance can be
	     configured in the GUI, along with a periodic job to collect datum from it -->
	<osgix:managed-service-factory factory-pid="net.solarnetwork.node.example.datum_capture.foobar" autowire-on-update="true">
		<osgix:interfaces>
			<beans:value>net.solarnetwork.node.job.ManagedTriggerAndJobDetail</beans:value>
			<beans:value>net.solarnetwork.node.job.ServiceProvider</beans:value>
			<beans:value>net.solarnetwork.node.settings.SettingSpecifierProvider</beans:value>
		</osgix:interfaces>
		<osgix:service-properties>
			<beans:entry key="settingPid" value="net.solarnetwork.node.example.datum_capture.foobar"/>
		</osgix:service-properties>
		<bean class="net.solarnetwork.node.job.SimpleManagedTriggerAndJobDetail">

			<!-- the trigger defines when the periodic job runs; in this case
			     we define a cron style trigger, that by default runs once/minute -->
			<property name="trigger">
				<bean class="net.solarnetwork.node.job.RandomizedCronTriggerBean">
					<property name="name" value="foobarPowerDatumLoggerTrigger"/>
					<property name="jobName" value="foobarPowerDatumLoggerJob"/>
					<property name="cronExpression" value="5 * * * * ?"/>
					<property name="misfireInstructionName" value="MISFIRE_INSTRUCTION_DO_NOTHING"/>
					<property name="randomSecond" value="true"/>
				</bean>
			</property>

			<!-- we can also publish the FoobarDatumDataSource instance itself as a service
			     by configuring serviceProviderConfigurations here... this is optional but
			     generally a good idea -->
			<property name="serviceProviderConfigurations">
				<map>
					<entry key="datumDataSource">
						<bean class="net.solarnetwork.node.job.SimpleServiceProviderConfiguration">
							<property name="interfaces">
								<list>
									<value>net.solarnetwork.node.DatumDataSource</value>
								</list>
							</property>
							<property name="properties">
								<map>
									<entry key="datumClassName" value="net.solarnetwork.node.domain.EnergyDatum"/>
								</map>
							</property>
						</bean>
					</entry>
				</map>
			</property>

			<!-- the jobDetail defines what job should be executed periodically by the
			     trigger; here we define a  net.solarnetwork.node.job.DatumDataSourceManagedLoggerJob
			     job which will invoke the readCurrentDatum() method on a DatumDataSource, which
			     is what FoobarDatumDataSource is! -->
			<property name="jobDetail">
				<bean class="org.springframework.scheduling.quartz.JobDetailBean">
					<property name="name" value="foobarPowerDatumLoggerJob"/>
					<property name="jobClass" value="net.solarnetwork.node.job.DatumDataSourceManagedLoggerJob"/>
					<property name="jobDataAsMap">
						<map>
							<entry key="datumDao" value-ref="generalNodeDatumDao"/>
							<entry key="datumDataSource">
								<bean class="net.solarnetwork.node.example.datum_capture.FoobarDatumDataSource">
									<property name="messageSource" ref="jobMessageSource"/>
								</bean>
							</entry>
						</map>
					</property>
				</bean>
			</property>
		</bean>
	</osgix:managed-service-factory>

</blueprint>
```

Quite a lot of the start of the XML is simply declaring various namespaces used by the document. The interesting configuration starts with the `<service ... >` line. This declares an OSGi service of type `net.solarnetwork.node.settings.SettingSpecifierProviderFactory`, which will be implemented by the inner `<bean>` declared `net.solarnetwork.node.settings.support.BasicSettingSpecifierProviderFactory` class. Notice the `factoryUID` property of that bean:

```xml
<property name="factoryUID" value="net.solarnetwork.node.example.datum_capture.foobar"/>
```

The `SettingSpecifierProviderFactory` API informs the SolarNode application that we have a configurable component which allows any number of those components to be configured at runtime. Notice the `factoryUID` value is the same as declared in our `FoobarDatumDataSource` class:

```java
@Override
public String getSettingUID() {
	return "net.solarnetwork.node.example.datum_capture.foobar";
}
```

The final element is the `<osgix:managed-service-factory ...` declaration. This integrates our class with the OSGi Configuration Admin service we mentioned earlier, and basically allows the SolarNode GUI to let users add and remove any number of instances of the `FoobarDatumDataSource` class at runtime, and a periodic job that calls that `readCurrentDatum()` method for us.

Notice that there are two more references to that same UID value in this XML:

```xml
<osgix:managed-service-factory factory-pid="net.solarnetwork.node.example.datum_capture.foobar" ...>
```

and

```xml
<beans:entry key="settingPid" value="net.solarnetwork.node.example.datum_capture.foobar"/>
```

These are all required to make the runtime settings work properly.

# Start up SolarNode

Now we're ready to start up the SolarNode application in Eclipse. If you haven't read through the [Debuging in Eclipse][debug-in-eclipse] guide, read that now and then return here. To simplify things, close all `net.solarnetwork.node.*` projects in Eclipse _except_ the following:

 * `net.solarnetwork.node`
 * `net.solarnetwork.node.dao.jdbc`
 * `net.solarnetwork.node.dao.jdbc.derby`
 * `net.solarnetwork.node.dao.jdbc.derby.ext`
 * `net.solarnetwork.node.example.datum-capture`
 * `net.solarnetwork.node.settings.ca`
 * `net.solarnetwork.node.setup.developer`
 * `net.solarnetwork.node.setup.web`

You can also keep the following unit test projects open, as we're working with them:

 * `net.solarnetwork.node.example.datum_capture.test`
 * `net.solarnetwork.node.test`

In Eclipse you can hide closed projects from the Project Explorer, which can help you focus on what you're working on. After doing that, you would see something like this:

![][eclipse-project-explorer]

Now launch the _SolarNetwork_ OSGi platform (via **Run > Run Configurations...** for example) and in the Console you should see many messages logged, ending up with this:

	Mar-08 13:53:46 INFO  org.springframework.web.servlet.DispatcherServlet - FrameworkServlet 'setup': initialization completed in 22 ms
	Mar-08 13:53:58 INFO  org.springframework.scheduling.quartz.SchedulerFactoryBean - Starting Quartz Scheduler now, after delay of 60 seconds
	Mar-08 13:53:58 INFO  org.quartz.core.QuartzScheduler - Scheduler Solar Node_$_NON_CLUSTERED started.

# Configure a Foobar Power component

The SolarNode application is now running, but it won't be collecting any samples from the `FoobarDatumDataSource` yet because we haven't configured an instance of one yet. To do that, open a web browser and point it at [http://localhost:8080/](http://localhost:8080/).

**Note** that that is the default port configuration for the SolarNode web server. You may have configured this to something else. The Eclipse Console will have printed out messages regarding the port the server is listening on.

You should see a screen like this:

![][setup-gui-hello]

Click on the **Settings** link at the top, and you'll see a screen like the following (if prompted to login, and you are using the `net.solarnetwork.node.setup.develop` plugin, then the default login username is **-11** and password **solar**):

![][gui-settings]

Click on the **Manage** link next to **Foobar Power** and you'll come to the configuration screen for the `FoobarDatumDataSource`, which should look like this:

![][setup-gui-foobar-component-start]

Click on the **Add new Foobar Power configuration** button. The screen will refresh, and then it should look like this:

![][setup-gui-foobar-component-no-18n]

You've now deployed an instance of the `FoobarDatumDataSource` class into the SolarNode application. If you now return to the Eclipse console and watch for a little while, about once per minute you should see messages where SolarNode is reading samples from this data source, like this:

```
Aug-16 20:34:42 DEBUG Collecting [GeneralNodePVEnergyDatum] from [net.solarnetwork.node.example.datum_capture.FoobarDatumDataSource@550357e4]
Aug-16 20:34:42 INFO  Got Datum to persist: GeneralNodePVEnergyDatum{sourceId=Inverter1,samples={watts=182, wattHours=195}}
Aug-16 20:34:42 DEBUG Persisted Datum GeneralNodePVEnergyDatum{sourceId=Inverter1,samples={watts=182, wattHours=195}}
```

Your first SolarNode bundle is working, and emitting `GeneralNodePVEnergyDatum` datum as desired, well done! As per the design of the data source, you'll notice for each sample that the `watts` value collected is somewhat random, and the `wattHourReading` will be ever increasing.

Now go ahead and modify the `sourceId` from **Inverter1** to something else like **InverterA**. After you change the value, press tab to leave the text field and register the change, then you can tap the **Save** button:

![][setup-gui-settings-changing-sourceid]

Once saved, check back in the logs. You should see the `InverterA` appears now:

```
Aug-16 20:44:21 DEBUG Persisted Datum GeneralNodePVEnergyDatum{sourceId=InverterA,samples={watts=479, wattHours=257}}
```

# Continue

In [Part 3][part-three] we will refine the bundle to support localized messages and tips for the SolarNode GUI to display.

  [part-one]: Datum-Capture-Part-1
  [part-three]: Datum-Capture-Part-3
  [repo-tag]: https://github.com/SolarNetwork/solarnetwork-example/tree/Datum-Capture-Part-2/SolarNode/net.solarnetwork.node.example.datum-capture
  [eclipse-ide]: http://www.eclipse.org/
  [gui-settings]: images/datum-capture/solarnode-setup-gui-components.png
  [ss-class-hier]: images/datum-capture/setting-specifier-class-hierarchy.png
  [spring-context-import-props]: images/datum-capture/eclipse-spring-context-import-props.png
  [spring-xml-config]: http://docs.spring.io/spring/docs/3.2.0.RELEASE/spring-framework-reference/html/xsd-config.html
  [eclipse-gemini-blueprint]: https://eclipse.org/gemini/blueprint/
  [config-admin]: http://blog.osgi.org/2010/06/how-to-use-config-admin.html
  [debug-in-eclipse]: Debugging-In-Eclipse
  [eclipse-project-explorer]: images/datum-capture/eclipse-node-project-explorer.png
  [setup-gui-hello]: images/datum-capture/solarnode-setup-gui-hello.png
  [setup-gui-foobar-component-start]: images/datum-capture/solarnode-gui-settings-foobar-component-start.png
  [setup-gui-foobar-component-no-18n]: images/datum-capture/solarnode-gui-settings-foobar-component-no-i18n.png
  [setup-gui-settings-changing-sourceid]: images/datum-capture/solarnode-gui-settings-changing-sourceid.png
