This guide explains how to create your first SolarNetwork OSGi bundle, using the [Eclipse IDE][eclipse-ide]. It will guide you through:

 1. Creating a SolarNode OSGi bundle project for capturing power data (e.g. Wh generated) from a fake source
 2. Creating an associated JUnit unit test bundle project
 3. Adding support for the SolarNode web GUI configuration

# Eclipse Setup

If you haven't already set up your SolarNetwork development environment, go through the [SolarNode Developement Guide][solarnode-dev-guide] first, and then return here.

# Create new Eclipse Plug-in project for Foobar Power

Eclipse refers to OSGi bundles as "plug-ins" and its OSGi development tools are collectively known as Plug-in Development Environment, or PDE. Create a new _Plug-in project_ by selecting **File > New > Project...**. From the dialog window that appears, select **Plug-in Project** and click **Next**.

In the next screen, fill in some details for the new project. We'll be following SolarNode naming conventions to create a bundle that collects power generation data from a fictional Foobar solar inverter. The project name will mirror our OSGi bundle name: `net.solarnetwork.node.power.foobar`. Fill in the following details:

 * **Project name** - `net.solarnetwork.node.power.foobar`
 * **Output folder** - set to `build/eclipse` so we can support standard SolarNode Ant-based builds later on.
 * **Target Platform** - set to a _standard OSGi framework_
 
 ![][img-new-project]

 Click the **Next >** button and on the next screen, fill in the OSGi bundle information:
 
  * **ID** - the same as the project name
  * **Version** - can start as `1.0.0`
  * **Name** - something descriptive, e.g. `SolarNode Foobar Power`
  * **Vendor** - an appropriate vendor, or `SolarNetwork` for a SolarNetwork-sponsored bundle
  * **Execution Environment** - set to `JavaSE-1.6`
  
 ![][img-new-project-bundle-props]

That's all you need to configure to get started, so click **Finish** now.

# Add SolarNode supporting OSGi package imports

There are two main interfaces our Foobar SolarNode bundle could implement to support the collection of power data: 

 * `net.solarnetwork.node.DatumDataSource`
 * `net.solarnetwork.node.MultiDatumDataSource`
 
These APIs are very simple: they return the type of data they provide via some `net.solarnetwork.node.Datum` implementation, and they return instances of that `Datum` when asked. The general idea is that SolarNode will periodically query this _data source_ for new data, so all we need to do is provide that data when asked. To keep things simple, we'll implement just `net.solarnetwork.node.DatumDataSource`, which looks like this:

```java
public interface DatumDataSource<T extends Datum> {

	/**
	 * Get the class supported by this DataSource.
	 * 
	 * @return class
	 */
	Class<? extends T> getDatumType();

	/**
	 * Read the current value from the data source, returning as an unpersisted
	 * {@link Datum} object.
	 * 
	 * @return Datum
	 */
	T readCurrentDatum();

}
```

 `net.solarnetwork.node.power.PowerDatum` 

  [eclipse-ide]: http://www.eclipse.org/
  [solarnode-dev-guide]: SolarNode-Development-Guide 
  [img-new-project]: images/bundle-guide/eclipse-new-plugin-project.png
  [img-new-project-bundle-props]: images/bundle-guide/eclipse-new-plugin-project-bundle-props.png
