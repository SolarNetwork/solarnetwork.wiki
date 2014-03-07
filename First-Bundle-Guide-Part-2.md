This guide explains how to integrate your first SolarNetwork OSGi bundle into the SolarNode application, using the [Eclipse IDE][eclipse-ide]. If you haven't started from [part one][part-one] you'll want to go back and follow that part first before continuing here. In this part we will:

 1. Add support for configuring our `DatumDataSource` via the SolarNode Settings API
 2. Add OSGi Blueprint configuration to wire up our `DatumDataSource` into the SolarNode application.

# SolarNode Settings API

The SolarNode application defines a way for bundles to describe themselves to the application, to support showing users of the application what bundles are installed as well as allowing users to configure components within the bundle. SolarNode provides a web-based GUI that makes it easy for users to configure those components using a web browser. For example, here is a picture of what we will end up with at the end of this guide:

**TODO: add picture**

The mechanism for bundles to describe themselves in this way is called the **Settings API**. Classes that wish to participate in this system expose metadata about their configurable properties, and then SolarNode displays a GUI based on that metadata. The process is similar to the built-in **Settings** app on iOS: iOS applications can publish configurable properties via an XML file and the Settings app displays a GUI that allows users to modify those properties.

There are a few interfaces defined in the Settings API, which we will detail next.

## The SettingSpecifierProvider API

The `net.solarnetwork.node.settings.SettingSpecifierProvider` interface defines the way a class can declare themselves as a configurable component. This API looks like this:

```java
public interface SettingSpecifierProvider {

	/**
	 * Get a unique, application-wide setting ID.
	 * 
	 * <p>
	 * This ID must be unique across all setting providers registered within the
	 * system.
	 * </p>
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
	 * Get a MessageSource to localize the setting text.
	 * 
	 * <p>
	 * This method can return <em>null</em> if the provider does not have any
	 * localized resources.
	 * </p>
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
```

The `getSettingUID()` method defines a unique ID for the configurable component. By convention the class name of the component (or a derivative of it) is often used as the ID.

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

The `getKey()` method returns the name of a configurable key, which will map to a writable JavaBean property on our configurable component. For example our `FoobarDatumDataSource` class exposes a writable **sourceId** JavaBean property that we want users to be able to configure.

# Implementation

To recap what we have learned, we know we want to:

 * update our `FoobarDatumDataSource` class to implement the `net.solarnetwork.node.settings.SettingSpecifierProvider` API
 * expose a `net.solarnetwork.node.settings.TextFieldSettingSpecifier` instance that allows the **sourceId** property to be configured by the user
 
## OSGi package imports

We'll need to import some additional packages to support the Settings API. Open the **META-INF/MANIFEST.MF** file in Eclipse and navigate to the **Dependencies** tap. Then add the following package imports:

* `net.solarnetwork.node.settings`
* `net.solarnetwork.node.settings.support`
* `org.springframework.context`

**Note** by convention for _non-SolarNetwork packages_ we usually define a _version range_ for the package import. In the case of the `org.springframework.context` package, the version range should be limited to >= 3.1 and < 4.0. If you click on the **Properties** button of that package in the Eclipse editor, you can change the version range:

![][eclipse-package-import-props]

## Implement SettingSpecifierProvider

Now open up the `FoobarDatumDataSource` class and add make it extend the `SettingSpecifierProvider` API:

```java
public class FoobarDatumDataSource implements DatumDataSource<PowerDatum>, SettingSpecifierProvider
```  

Then we can add a minimal implementation of the required methods:

```java
	@Override
	public String getSettingUID() {
		return "net.solarnetwork.node.power.foobar";
	}

	@Override
	public String getDisplayName() {
		return "Foobar Power";
	}

	@Override
	public MessageSource getMessageSource() {
		return null;
	}

	@Override
	public List<SettingSpecifier> getSettingSpecifiers() {
		FoobarDatumDataSource defaults = new FoobarDatumDataSource();
		List<SettingSpecifier> results = new ArrayList<SettingSpecifier>(1);
		results.add(new BasicTextFieldSettingSpecifier("sourceId", defaults.sourceId));
		return results;
	}
```

  [part-one]: First-Bundle-Guide
  [eclipse-ide]: http://www.eclipse.org/
  [ss-class-hier]: images/bundle-guide/setting-specifier-class-hierarchy.png
  [eclipse-package-import-props]: images/bundle-guide/eclipse-o-s-context-import-properties.png
