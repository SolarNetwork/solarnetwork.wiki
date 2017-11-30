# SolarNode Datum Capture Plug-in Example, Part 3

This guide explains how to add support for localized messages in the Settings API to your _Foobar Power_ SolarNode plug-in. If you haven't read [part two][part-two] you'll want to go back and follow that part first before continuing here.

The source for this part of the guide [is available as well][repo-tag].

In this part we will:

 1. Examine our Spring `MessageSource` configuration
 2. Add localized message properties

To see why this is useful, take a closer look at how the SolarNode GUI rendered our component in [part two][part-two] of our guide:

![][setup-gui-foobar-component-no-18n]

The label for our configurable `sourceId` property looks like a snippet of broken code. It would be better to display a friendly label instead, one that can also be localized to different languages.

# The Spring `MessageSource` API

The SolarNode Settings API makes use of the popular Spring Framework's [org.springframework.context.MessageSource][message-source] API to allow bundles a way to expose localized messages to the SolarNode application. You may recall there was a method in the `net.solarnetwork.node.settings.SettingSpecifierProvider` API that returned a `MessageSource`:

```java
/**
 * Get a MessageSource to localize the setting text. This method can return <em>null</em>
 * if the provider does not have any localized resources.
 *
 * @return the MessageSource, or <em>null</em>
 */
MessageSource getMessageSource();
```

In our _Foobar_ implementation we configured a class `messageSource` variable and returned it from that method, but we can instead return a Spring-supplied [ResourceBundleMessageSource][resource-bundle-message-source] which will allow us to add standard Java [java.util.ResourceBundle][resource-bundle] properties files containing our localized messages.

# Add MessageSource configuration for component title

You might have noticed that the SolarNode GUI already displays the name **Foobar Power** in many places. That name comes from the `SettingSpecifierProviderFactory` we configured in the bundle's OSGi Blueprint `module.xml` file, on line 3 here:

```xml
<service interface="net.solarnetwork.node.settings.SettingSpecifierProviderFactory">
	<bean class="net.solarnetwork.node.settings.support.BasicSettingSpecifierProviderFactory">
		<property name="displayName" value="Foobar Power"/>
		<property name="factoryUID" value="net.solarnetwork.node.example.datum_capture.foobar"/>
		<property name="messageSource" ref="messageSource"/>
	</bean>
</service>

<bean id="messageSource" class="org.springframework.context.support.ResourceBundleMessageSource">
	<property name="basenames" value="net.solarnetwork.node.example.datum_capture.FoobarDatumDataSource"/>
</bean>
```

Notice line 5 of that snippet configures a `messageSource` property that refers to the `<bean id="messageSource">` definition at the end. There we have a `ResourceBundleMessageSource` with a **basenames** value of `net.solarnetwork.node.example.datum_capture.FoobarDatumDataSource`. You'll notice that is the same value as our `DatumDataSource` class name, which is a conventional way of naming these localized resources. Let's provide a _default_ message property file (this guide won't go into details on how to create localized copies of this default file, read up on [ResourceBundle][resource-bundle] for that). The properties file must be named `FoobarDatumDataSource.properties` and located in the same directory (package) as our `FoobarDatumDataSource.java` file.

![][i18n-resource-bundle]

Add the following contents:

	title = Amazing Foobar Power Inverter

That's a much more exciting name for our fictional inverter! Now you can start up (or restart if still running) the **SolarNetwork** OSGi runtime in Eclipse, and then refresh the [settings screen][gui-settings] in your browser. You should now see the following:

![][i18n-title-list]

The SolarNode GUI uses the supplied `title` message in place of the one defined in the XML configuration. If you click on the **Manage** button to view the detail screen for this component, you should see the following:

![][i18n-title-detail]

If this doesn't reinforce the name of our inverter in user's minds I'm not sure what will.

# Add MessageSource configuration for component properties

We've provided a nice localizable title for our inverter, but now we must provide a localized name for our configurable **sourceId** property. Recall that in our Blueprint definition for our `FoobarDatumDataSource` class we had the following:

```xml
<bean class="net.solarnetwork.node.example.datum_capture.FoobarDatumDataSource">
	<property name="messageSource" ref="jobMessageSource"/>
</bean>

<bean id="jobMessageSource" class="net.solarnetwork.node.util.PrefixedMessageSource">
	<property name="prefix" value="datumDataSource."/>
	<property name="delegate" ref="messageSource"/>
</bean>
```

We've configured the `FoobarDatumDataSource` class to use  the `jobMessageSource` bean as its `messageSource`. This is necessary because we are wrapping the data source within a periodic job (the `net.solarnetwork.node.job.SimpleManagedTriggerAndJobDetail` class). It is the `SimpleManagedTriggerAndJobDetail` object that actually appears at runtime to the SolarNode settings system, not `FoobarDatumDataSource`. Did you wonder where that **triggerCronExpression** setting came from, seeing as you never defined a setting for that yourself?

![][job-cron-no-i18n]

Well `SimpleManagedTriggerAndJobDetail` implements `SettingSpecifierProvider` as well, it turns out, and _it_ provided that property, which allows configuring the cron expression that defines when the job runs to collect data from our inverter. It _also_ looks at everything configured in the `jobDetailAsMap` property of the `jobDetail`, and if anything there implements `SettingSpecifierProvider` it will include _those_ settings as well, renaming those properties like `jobDetail.jobDataMap['X']` where `X` is the key of the associated map entry. Here's that XML again:

```xml
<property name="jobDetail">
	<bean class="org.springframework.scheduling.quartz.JobDetailFactoryBean">
		<property name="jobDataAsMap">
			<map>
				<entry key="datumDataSource">
					<bean class="net.solarnetwork.node.example.datum_capture.FoobarDatumDataSource">
```

If you then look on the settings GUI the label for the `FoobarDatumDataSource` looks like this:

	jobDetail.jobDataMap['datumDataSource'].sourceId

If you look closely back at that XML, it hopefully starts to make sense. Reading the label backwards, we have a `sourceId` property on a `FoobarDatumDataSource` object that is in a map (at key `datumDataSource`) that is a `jobDataAsMap` property on a `JobDetailFactoryBean` object that is a `jobDetail` property on that original `SimpleManagedTriggerAndJobDetail` object.

It can quickly get your head spinning if you are unfamiliar to all this stuff, so just trust that this setup allows us to configure _both_ our data source property messages _and_ that job cron expression in the `FoobarDatumDataSource.properties` file we already created. Let's add some messages to that file now, to provide a name and description for the **sourceId** configurable property:

	sourceId.key = Source ID
	sourceId.desc = A unique name to give to this specific inverter. If you have more than \
		one inverter, you should give each of them a unique Source ID value, for example \
		<em>Inverter1</em>, <em>Inverter2</em>, etc.

We've added two properties here: **sourceId.key** and **sourceId.desc**. The SolarNode GUI expects all property message label keys to follow the pattern `<property>.key` and corresponding description keys to follow the pattern `<property>.desc`. The `.desc` message is used to give users a concise tip as to the purpose of the associated configurable property.

To finish up, add some messages for that **triggerCronExpression** property as well:

	triggerCronExpression.key = Schedule
	triggerCronExpression.desc = A \
		<a href="{0}">\
		cron expression</a> representing the schedule to sample data at.

The `{0}` that you see there is a special property supported by the cron setting that will render as a [URL to a help page][cron-help] for writing cron expressions. Now you can start up (or restart if still running) the **SolarNetwork** OSGi runtime in Eclipse, and then refresh the [detail screen][gui-settings-detail] in your browser. You should now see the following:

![][i18n-prop-detail]

That is much better indeed, as far as users will be concerned.

# Continue

In [Part 4][part-four] we will show how to add an Apache Ant build script so the bundle can be built from the command line.

  [part-two]: Datum-Capture-Part-2
  [part-four]: Datum-Capture-Part-4
  [repo-tag]: https://github.com/SolarNetwork/solarnetwork-example/tree/Datum-Capture-Part-3/SolarNode/net.solarnetwork.node.example.datum-capture
  [setup-gui-foobar-component-no-18n]: images/datum-capture/solarnode-gui-settings-foobar-component-no-i18n.png
  [message-source]: http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/context/MessageSource.html
  [resource-bundle-message-source]: http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/context/support/ResourceBundleMessageSource.html
  [resource-bundle]: http://docs.oracle.com/javase/6/docs/api/java/util/ResourceBundle.html
  [i18n-resource-bundle]: images/datum-capture/i18n-resource-bundle.png
  [gui-settings]: http://localhost:8080/a/settings
  [i18n-title-list]: images/datum-capture/i18n-solarnode-setup-gui-components.png
  [i18n-title-detail]: images/datum-capture/i18n-solarnode-gui-settings-foobar-component-title.png
  [cron-help]: https://github.com/SolarNetwork/solarnetwork/wiki/SolarNode-Cron-Job-Syntax
  [gui-settings-detail]: http://localhost:8080/a/settings/manage?uid=net.solarnetwork.node.example.datum_capture.foobar
  [job-cron-no-i18n]: images/datum-capture/job-trigger-setting-no-i18n.png
  [i18n-prop-detail]: images/datum-capture/i18n-solarnode-gui-settings-foobar-component.png
