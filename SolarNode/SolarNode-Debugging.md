# Debugging SolarNode devices

Sometimes its useful to debug the SolarNode service running on an actual device, [instead of locally in Eclipse][local-debugging]. This guide explains how you can enable remote debugging support on the SolarNode service and then use Eclipse to remotely debug it.

# Enable remote debugging

First remote debugging must be enabled for the SolarNode service itself. `ssh` to the node and then edit the `/lib/systemd/system/solarnode.service` file (you need to do this as root, so use `sudo`). Insert the following new line immediately after the one that starts with `ExecStart=`:

```
-Xdebug -Xnoagent -Xrunjdwp:server=y,transport=dt_socket,address=9142,suspend=n \
```

Save the change, then execute

```sh
sudo systemctl daemon-reload
sudo systemctl restart solarnode
```

That'll get the SolarNode service running with debugging enabled, with the debugging listening on port **9142**.

This change will be persisted across device reboots. If you want to turn off remote debugging at some point, just edit `/lib/systemd/system/solarnode.service` to remove the line you added, and then execute the same `systemctl daemon-reload` and `systemctl restart solarnode` commands as listed above.

# Remote debugging from Eclipse

Now to remotely debug the application first we need to create a TCP tunnel to the debug port 9142 on the node. For that, use the port forwarding support of `ssh` like this:

```sh
ssh -L9142:localhost:9142 solar@solarnode
```

Change `solarnode` to whatever IP address the node is available on, if necessary. That'll make the local port 9142 connect to the debugger running on the node. Leave the `ssh` connection alone, then return to Eclipse.

Go to **Run > Debug Configurations...** in Eclipse. Right-click on **Remote Java Application** and select **New** from the menu. Fill in the details including:

 * **Project**: net.solarnetwork.node
 * **Connection Type**: Standard (Socket Attach)
 * **Host**: localhost
 * **Port**: 9142

![][eclipse-debug-conf]

If you also click on the **Source** tab here, you can add more projects to the configuration's source lookup path. Add any projects that contain Java classes that you're trying to debug.

![][eclipse-debug-conf-src]

Finally, click the **Debug** button and Eclipse should connect to the SolarNode service and debugging will proceed normally, just like you were running the SolarNode application locally inside Eclipse.

  [local-debugging]: Debugging-In-Eclipse
  [eclipse-debug-conf]: images/eclipse-debug-conf-remote-node.png
  [eclipse-debug-conf-src]: images/eclipse-debug-conf-remote-node-source-path.png
