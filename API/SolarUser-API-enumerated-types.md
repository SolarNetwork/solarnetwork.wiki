This page lists the enumerated types used throughout the SolarUser API.

# Node instruction state type

These define the various processing states an instruction can be in. Instructions are processed
asynchronously, and instructions proceed through these states over time as instructions are
transmitted to the node, executed on the node, and finally reported as `Completed` or `Declined`.

  * `Unknown`
  * `Queuing` - The instruction is being queued, but not acknowledged by the node yet.
  * `Queued` - The instruction has been queued, but not acknowledged by the node yet.
  * `Received` - The instruction has been acknowledged, but has not been examined yet.
  * `Executing` - The instruction has been acknowledged and is being executed currently.
  * `Declined` - The instruction was acknowledged but has been declined and will not be executed.
  * `Completed` - The instruction was acknowledged and has been executed.


# Node instruction topics

SolarNet does not restrict the instruction topics that can be used as instruction topics—it is up to
the SolarNode receiving each instruction to determine how to execute the topic specified by the
instruction. Here are some well known topics supported by standard SolarNode plugins:

| Topic | Description |
|:------|:------------|
| [`CancelInstruction`](#cancelinstruction) | Cancel a deferred instruction |
| [`DisableOperationalModes`](#disableoperationalmodes) | Disable an Operational Mode |
| [`EnableOperationalModes`](#enableoperationalmodes) | Enable an Operational Mode |
| [`LoggingSetLevel`](#loggingsetlevel) | Set a logger level |
| [`RenewCertificate`](#renewcertificate) | Renew a node's certificate |
| [`SetControlParameter`](#setcontrolparameter) | Set a control value |
| [`SetOperatingState`](#setoperatingstate) | Set the operating state of a device |
| [`ShedLoad`](#shedload) | Request a device to reduce its power consumption |
| [`Signal`](#signal) | Send a "signal" message to a control or device component |
| [`StartRemoteSsh`](#startremotessh) | Start a SolarSSH remote management session |
| [`StopRemoteSsh`](#stopremotessh) | Stop a SolarSSH remote management session |
| [`SystemConfiguration`](#systemconfiguration) | Get configuration for a service. |
| [`SystemReboot`](#systemreboot) | Reboot the device SolarNode is running on |
| [`SystemRestart`](#systemrestart) | Restart the SolarNode service |
| [`UpdatePlatform`](#updateplatform) | Update the S3 Setup-based SolarNode platform |

## `CancelInstruction`

This instruction asks a node to cancel a previously-received instruction, by changing its state
from `Received` to `Declined`. This is designed to work with
[deferred instructions](SolarUser-API#deferred-instruction).

| Parameter | Description |
| :-- | :-- |
| `id` | The ID of the deferred instruction to cancel. |

For example, to set the state of instruction `12345` to `Declined`, you would include these parameters:

| Parameter | Value |
| :-- | :-- |
| `parameters[0].name` | `id` |
| `parameters[0].value` | `12345` |

## `DisableOperationalModes`

This instruction asks a node to activate one or more [operational modes][op-modes]. This
instruction takes the following parameters:

| Parameter | Description |
| :-- | :-- |
| `OpMode` | An operational mode to deactivate. Any number of `OpMode` parameters can be provided to deactivate multiple modes. |

For example, to disable an `inverters-off` mode, you would include these parameters:

| Parameter | Value |
| :-- | :-- |
| `parameters[0].name` | `OpMode` |
| `parameters[0].value` | `inverters-off` |

## `EnableOperationalModes`

This instruction asks a node to activate one or more [operational modes][op-modes]. This
instruction takes the following parameters:

This instruction takes the following parameters:

| Parameter | Description |
| :-- | :-- |
| `OpMode` | An operational mode to activate. Any number of `OpMode` parameters can be provided to activate multiple modes. |
| `Expiration` | An _optional_ date at which the modes should automatically be disabled, as milliseconds since the Unix epoch. If not provided the modes will remain active until deactivated via a `DisableOperationalModes` instruction. If an operational mode is already active, this value will **replace** any existing expiration date for that mode. |

For example, to enable an `inverters-off` mode that automatically expires on August 1, 2019 at
midnight UTC, you would include these parameters:

| Parameter | Value |
| :-- | :-- |
| `parameters[0].name` | `OpMode` |
| `parameters[0].value` | `inverters-off` |
| `parameters[1].name` | `Expiration` |
| `parameters[1].value` | `1564617600000` |

## `LoggingSetLevel`

This instruction updates a node's logging verbosity by adjusting the level of one or more loggers.
See [SolarNode Logging](SolarNode-Logging) for information about how SolarNode logging works.

This instruction takes the following parameters:

| Parameter | Description |
| :-- | :-- |
| `logger` | A comma-delimited list of logger names to update. More than one of this parameter can be provided; all loggers provided will be adjusted. |
| `level` | The logging verbosity. See [below](#loggingsetlevel-levels) for more information. |

### LoggingSetLevel levels

The following levels are supported for the `level` instruction parameter:

| Level | Description |
| :-- | :-- |
| `inherit` | Inherit the level from the logger's parent hierarchy. |
| `trace` | The highest level of verbosity for tracing messages. Includes all other levels. |
| `debug` | The 2nd highest level of verbosity for debugging messages. Includes `info`, `warn`, and `error` levels. |
| `info` | A "default" level of verbosity for informational messages. Includes `warn` and `error` levels. |
| `warn` | The 2nd most urgent level of verbosity for potential problems. Includes the `error` level. |
| `error` | The most urgent level of verbosity for error conditions. |
| `off` | No logging at all. |


### LoggingSetLevel examples

Here is an example using the JSON syntax to adjust the `net.solarnetwork.node.io.modbus` and
`net.solarnetwork.node.datum.modbus` loggers to `trace` level:

```
POST /solaruser/api/v1/sec/instr/add/LoggingSetLevel

{"nodeId":123,"params":{"logger":"net.solarnetwork.node.io.modbus,net.solarnetwork.node.datum.modbus","level":"trace"}}
```

## `RenewCertificate`

This instruction asks a node to install a renewed X.509 client certificate. It contains
the following parameters:

| Parameter | Description |
| :-- | :-- |
| `Certificate` | The PEM-encoded PKCS7 renewed certificate chain. |

Because instruction parameters have a limited supported length, the instruction might
split the certificate data into more than one `Certificate` parameter. The client must
join all returned `Certificate` parameters together, in the order received, to
access the certificate data.

## `SetControlParameter`

This instruction sets the value of a hardware control on the SolarNode to a
specific value. You must provide a single parameter where the *name* is the
control name to manipulate and the *value* is the value to set the control to.
For example, to set the `/power/switch/1` control to `1` you would include these
parameters:

| Parameter | Value |
| :-- | :-- |
| `parameters[0].name` | `/power/switch/1` |
| `parameters[0].value` | `1` |

## `SetOperatingState`

This instruction requests the node to update the [operating state](SolarNet-API-global-objects#standard-device-operating-states)
of a device. For example this can be used to turn a device on or off.

| Parameter | Description |
| :-- | :-- |
| _control ID_ | The parameter name is the ID of the control to set the operating state on. Typically this is the same as the _source ID_ if a device. The value should be a valid device [operating state](SolarNet-API-global-objects#standard-device-operating-states) **code** or **name**. |

For example, to set the state of `/power/inverter/1` to `Shutdown` (off), you'd include these parameters:

| Parameter | Value |
| :-- | :-- |
| `parameters[0].name` | `/power/inverter/1` |
| `parameters[0].value` | `Shutdown` |

## `ShedLoad`

This instruction requests the node to reduce the power of a device managed by a specific control by
a specific amount. The actual meaning of _reduce_ is flexible, in that in some systems a "reduction"
can be achieved via the extra _supply_ of the requested power.

| Parameter | Description |
| :-- | :-- |
| _control ID_ | The parameter name is the ID of the control to handle the instruction. The value should be the number of **watts** to reduce the power by. If a value of `0` is requested, then stop actively managing the load. |

For example, to shed **1 kW** from the `/power/1` control, you'd include these parameters:

| Parameter | Value |
| :-- | :-- |
| `parameters[0].name` | `/power/1` |
| `parameters[0].value` | `1000` |

## `Signal`

This instruction provides a way to send a named signal to a specific control. Signal names are
defined by the control that supports this instruction. At a minimum the following parameters are
expected:

| Parameter | Description |
| :-- | :-- |
| _control ID_ | The parameter name is the ID of the control to signal. Typically this is the same as the _source ID_ if a device. The value should be a the name of the signal to invoke. |

Individual signals are free to define additional parameter values to go along with the instruction.
Consult the documentation for the control that supports this instruction for more information. For
example, to request an image capture from the `/camera/1` control, you might include these parameters:

| Parameter | Value |
| :-- | :-- |
| `parameters[0].name` | `/camera/1` |
| `parameters[0].value` | `snapshot` |

## `StartRemoteSsh`

This instruction requests the node to establish a SSH connection to a specific
host for the purposes of system administration. It contains the following
parameters:

<table>
	<tr>
		<th><code>host</code>
		<td>The host to SSH to (hostname or IP address).</td>
	</tr>
	<tr>
		<th><code>user</code>
		<td>The username to connect as.</td>
	</tr>
	<tr>
		<th><code>port</code>
		<td>The port on <code>host</code> to connect on.</td>
	</tr>
	<tr>
		<th><code>rport</code>
		<td><p>The first of two reverse port forwarding ports
		the server will allow. The port provided here must be forwarded
		back to a SSH server on the node, typically port <code>22</code>.
		Using OpenSSH a command line argument like
		<code>-R 127.0.0.1:rport:localhost:22</code> would be used.</p>
		<p>A second reverse port is implied, as <code>rport + 1</code>, that
		must be forwarded back to the HTTP server on the node, typically port
		<code>8080</code>. Using OpenSSH a command line argument like
		<code>-R 127.0.0.1:rport+1:localhost:8080</code> would be used.</p></td>
	</tr>
</table>

## `StopRemoteSsh`

This instruction requests the node to disconnect a SSH connection, presumably
previously started via the <code>StartRemoteSsh</code> instruction. It contains
the same parameters as <code>StartRemoteSsh</code>, so the connection can be
uniquely identified by the parameters.

## `SystemConfiguration`

This instruction requests the node to get configuration for a service. The nature
of the returned configuration is service-specific. It supports the following
core parameters:

| Parameter | Description |
|:----------|:------------|
| `service` | The ID of the service to get the configuration of. |

### Standard system configuration services

The following `service` values represent some standard services supported in SolarNode:

| Service | Description |
|:--------|:------------|
| `net.solarnetwork.node.controls` | Will return a comma-delimited list of all available control IDs in a `result` parameter. An optional `filter` instruction parameter can be provided, as a [wildcard pattern](SolarNet-API-global-objects#wildcard-patterns) to restrict the returned control IDs to those that match the pattern. |

## `SystemReboot`

This instruction requests the node to reboot the device SolarNode is running on.

## `SystemRestart`

This instruction requests the node to restart the SolarNode service.

## `UpdatePlatform`

This instruction is supported by the [S3 Setup][s3-setup] SolarNode plugin, and can
be used to request a node to download and install either the latest or a specific version
of a S3 Setup package. It supports the following parameters:

<table>
	<tr>
		<th><code>Version</code>
		<td>The package version to install. If not specified, then the <i>latest</i>
		package should be installed.</td>
	</tr>
</table>

## `UpdateSetting`

This instruction requests the node to update a configurable runtime setting value. If the setting
does not exist, it should be added.

| Parameter | Description |
| :-- | :-- |
| `key` | The setting key to update. |
| `type` | The optional setting type to update. |
| `value` | The setting value. |
| `flags` | The optional setting flags, as a bitmask. |

Multiple settings can be set as long as there are an equal number of `key`/`type`/`value`
parameters. They will be formed into individual settings by parameter order. For example
a request with the following parameters:

| Parameter | Value |
| :-- | :-- |
| `parameters[0].name`  | `key` |
| `parameters[0].value` | `k1` |
| `parameters[1].name`  | `type` |
| `parameters[1].value` | `t1` |
| `parameters[2].name`  | `value` |
| `parameters[2].value` | `v1` |
| `parameters[3].name`  | `key` |
| `parameters[3].value` | `k2` |
| `parameters[4].name`  | `type` |
| `parameters[4].value` | `t2` |
| `parameters[5].name`  | `value` |
| `parameters[5].value` | `v2` |

would logically define two settings like:

| Key | Type | Value |
|:----|:-----|:------|
| k1  | t1   | v1    |
| k2  | t2   | v2    |


# Datum auxiliary type

This enumeration defines the possible types for datum auxiliary records.

| Name | Description |
| :--- | :---        |
| `Reset` | A device has been reset or replaced. This is used to transition a datum source when equipment is replaced or reset. |

# Datum export task state type

This enumeration defines the possible states a datum export task can be in. Each state has both a
name and key. Some APIs use the key values. Export tasks generally start in the `Queued` state, then
will transition to `Executing` and then finally `Completed`.

| Name        | Key | Description |
| :---        | :--- | :---        |
| `Unknown`   | `u` | The state is not known. |
| `Queued`    | `q` | The export job has been queued, but not started yet. |
| `Claimed`   | `p` | The export job as been _claimed_ for execution but has not started executing yet. |
| `Executing` | `e` | The export task is currently executing. |
| `Completed` | `c` | The export task has completed. |


# Datum import task state type

This enumeration defines the possible states a datum import task can be in. Each state has both a
name and key. Some APIs use the key values. Import tasks generally start in `Staged` or `Queued`
state, then will transition to `Executing` and then finally `Completed`.

| Name        | Key | Description |
| :---        | :--- | :---        |
| `Unknown`   | `u` | The state is not known. |
| `Staged`    | `s` | The import job has been submitted, but will not automatically transition out of this state. |
| `Retracted` | `r` | The import job has been cancelled after being in the `Staged` state. |
| `Queued`    | `q` | The import job has been queued, but not started yet. |
| `Claimed`   | `p` | The import job as been _claimed_ for execution but has not started executing yet. |
| `Executing` | `e` | The import task is currently executing. |
| `Completed` | `c` | The import task has completed. |


[op-modes]: SolarNode-Operational-Modes
[s3-setup]: https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.setup.s3
