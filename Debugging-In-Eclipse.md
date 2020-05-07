# Debugging SolarNetwork with Eclipse

This guide details some general points about developing with the SolarNode code within the SolarNode
Eclipse development environment. It assumes you have set up your Eclipse workspace as described on
[Eclipse IDE Setup Guide][1].

## Running or debugging

To run or debug the application after setting up the run configuration, simply use the _Run > Run
Configurations..._ menu, select the desired configuration under the **OSGi Framework** section, and
click the **Run** button. Similarly to debug, use the _Run > Debug Configurations..._ menu.

Eclipse will launch the OSGi platform in the background, and attach the OSGi console to the Eclipse
Console view. The various SolarNetwork applications all emit log messages, and you can watch the
messages to look for errors in your setup. For example if running the SolarNode application,
assuming all went well you should lines similar to the following in the Console:

	Feb-08 22:00:28 INFO  org.springframework.scheduling.quartz.SchedulerFactoryBean - Starting Quartz Scheduler now, after delay of 60 seconds
	Feb-08 22:00:28 INFO  org.quartz.core.QuartzScheduler - Scheduler Solar Node_$_NON_CLUSTERED started.

And after this various SolarNetwork jobs might start running, logging their own messages to the
console.

## Interacting with OSGi

You can interact with OSGi using standard OSGi commands on the console. If you don't see the
**osgi>** prompt, click on the conolse and hit the **enter** key.

![][7]

You can issue any standard OSGi command supported by Equinox, such as **ss** for a listing of
installed bundles or **refresh** to reload an active bundle.

## Shutting down OSGi

Usually it is OK to simply stop the Java process in Eclipse. To cleanly shut down the OSGi framework
once launched, use the Console to issue the **shutdown** command, followed by the **exit** command. 

  [1]: Eclipse-Setup-Guide
  [7]: images/osgi-prompt.png
