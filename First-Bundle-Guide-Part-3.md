This guide explains how to add support for localized messages in the Settings API to your _Foobar Power_ SolarNode OSGi bundle. If you haven't read [part two][part-two] you'll want to go back and follow that part first before continuing here.

The source for this part of the guide is available in the [solarnetwork-example repository][repo], under the [First-Bundle-Part-3][repo-tag] tag.

In this part we will:

 1. Add Spring `MessageSource` configuration
 2. Add localized message properties
 
To see why this is useful, take a closer look at how the SolarNode GUI rendered our component in [part two][part-two] of our guide:

![][missing-i18n]

The label for our configurable `sourceId` property appears as just that: **sourceId**. Often the property name is not very meaningful to end users, the target audience of the GUI. It would be better to display a friendly label instead, one that can also be localized to different languages.

# The Spring `MessageSource` API

The SolarNode Settings API makes use of the popular Spring Framework's [org.springframework.context.MessageSource][message-source] API to allow bundles a way to expose localized messages to the SolarNode application. You man recall there was a method in the `net.solarnetwork.node.settings.SettingSpecifierProvider` API that returned a `MessageSource`:

```java
	/**
	 * Get a MessageSource to localize the setting text. This method can return <em>null</em> 
	 * if the provider does not have any localized resources.
	 * 
	 * @return the MessageSource, or <em>null</em>
	 */
	MessageSource getMessageSource();
```

In our _Foobar_ implementation we simply returned _null_, but we can instead return a Spring-supplied [org.springframework.context.support.ResourceBundleMessageSource][resource-bundle-message-source] which will allow us to add standard Java [java.util.ResourceBundle][resource-bundle] properties files containing our localized messages.

# OSGi package imports

We'll need to import some additional packages to use the `ResourceBundleMessageSource`. Open the **META-INF/MANIFEST.MF** file in Eclipse and navigate to the **Dependencies** tap. Then add the following package imports:

* `org.springframework.context.support` - version range >= 3.1 and < 4.0

# Add MessageSource configuration for component title

You might have been wondering how the SolarNode GUI already displays the name **Foobar Power** in many places. That name comes from the `SettingSpecifierProviderFactory` we configured in the bundle's OSGi Blueprint `module.xml` file:

```xml
	<bean id="settingsFactory" 
		class="net.solarnetwork.node.settings.support.BasicSettingSpecifierProviderFactory">
		<property name="displayName" value="Foobar Power"/>
		...
```
The **displayName** property value is what the SolarNode GUI uses in the absence of a `MessageSource`. Let's add a `MessageSource` now so we can provide a localized title for the component. Change the XML to look like this:

```xml
	<bean id="messageSource" class="org.springframework.context.support.ResourceBundleMessageSource">
		<property name="basenames" value="net.solarnetwork.node.power.foobar.FoobarDatumDataSource"/>
	</bean>

	<bean id="settingsFactory" 
		class="net.solarnetwork.node.settings.support.BasicSettingSpecifierProviderFactory">
		<property name="displayName" value="Foobar Power"/>
		<property name="messageSource" ref="messageSource"/>
	</bean>
```

Now we've configured our `MessageSoruce`, with a **basenames** value of `net.solarnetwork.node.power.foobar.FoobarDatumDataSource`. You'll notice that is the same value as our `DatumDataSource` class name, which is a conventional way of naming these localized resources. Let's provide a _default_ message property file (this guide won't go into details on how to create localized copies of this default file, read up on [ResourceBundle][resource-bundle] for that). The properties file must be named `FoobarDatumDataSource.properties` and located in the same directory (package) as our `FoobarDatumDataSource.java` file. Add the following contents:

	title = Foobar Awesome Solar Power Inverter

That's a much more exciting name for our fictional inverter! Now you can start up (or restart if still running) the **SolarNetwork** OSGi runtime in Eclipse, and then refresh the [settings screen][gui-settings] in your browser. You should now see the following:

![][i18n-title-list]

The SolarNode GUI uses the supplied `title` message in place of the one defined in the XML configuration. If you click on the **Manage** button to view the detail screen for this component, you should see the following:

![][i18n-title-detail]

If this doesn't reinforce the name of our inverter in user's minds I'm not sure what will.

# Add MessageSource configuration for component properties

We've provided a nice localizable title for our inverter, but now we must provide a localized name for our configurable **sourceId** property. Let's update our class to allow configuring a `MessageSource` via Blueprint. Add the following to `FoobarDatumDataSource`:

```java
	private MessageSource messageSource;

	@Override
	public MessageSource getMessageSource() {
		return messageSource;
	}

	public void setMessageSource(MessageSource messageSource) {
		this.messageSource = messageSource;
	}
```

Let's wire up that `MessageSource` in our Blueprint configuration, by changing our `FoobarDatumDataSource` definition to this:

```xml
		<bean class="net.solarnetwork.node.power.foobar.FoobarDatumDataSource">
			<property name="messageSource" ref="messageSource"/>
		</bean>
```

Notice we are re-using the same `ResourceBundleMessageSource` instance we configured earlier, for the component title. That means we can add our localized messages in the `FoobarDatumDataSource.properties` file we already created. Let's add some messages to that file now, to provide a name and description for the **sourceId** configurable property:

	sourceId.key = Source ID
	sourceId.desc = A unique name to give to this specific inverter. If you have more than \
		one inverter, you should give each of them a unique Source ID value, for example \
		<em>Main</em>, <em>Secondary</em>, <em>1</em>, <em>2</em>, etc.

We've added two properties here: **sourceId.key** and **sourceId.desc**. The SolarNode GUI expects all property message label keys to follow the pattern `<property>.key` and corresponding description keys to follow the pattern `<property>.desc`. The `.desc` message is used to give users a concise tip as to the purpose of the associated configurable property.

Now you can start up (or restart if still running) the **SolarNetwork** OSGi runtime in Eclipse, and then refresh the [detail screen][gui-settings-detail] in your browser. You should now see the following:

![][i18n-prop-detail]

That is much better indeed, as far as users will be concerned.

# Continue

The next guide (TODO) will show how to add an Apache Ant build script so the bundle can be built from the command line.

  [part-two]: First-Bundle-Guide-Part-2
  [repo]: https://github.com/SolarNetwork/solarnetwork-example
  [repo-tag]: https://github.com/SolarNetwork/solarnetwork-example/tree/First-Bundle-Part-3/SolarNode/net.solarnetwork.node.power.foobar
  [missing-i18n]: images/bundle-guide/solarnode-gui-label-sans-i18n.png
  [message-source]: http://docs.spring.io/spring/docs/3.1.x/javadoc-api/org/springframework/context/MessageSource.html
  [resource-bundle-message-source]: http://docs.spring.io/spring/docs/3.1.x/javadoc-api/org/springframework/context/support/ResourceBundleMessageSource.html
  [resource-bundle]: http://docs.oracle.com/javase/6/docs/api/java/util/ResourceBundle.html
  [gui-settings]: http://localhost:8080/setup/settings.do
  [i18n-title-list]: images/bundle-guide/i18n-title-components-list.png
  [i18n-title-detail]: images/bundle-guide/i18n-title-detail.png
  [gui-settings-detail]: http://localhost:8080/setup/settings/manage.do?uid=net.solarnetwork.node.power.foobar
  [i18n-prop-detail]: images/bundle-guide/i18n-property-detail.png
