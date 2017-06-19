This page lists the enumerated types used throughout the SolarUser API.

# Node instruction state type

These define the various processing states an instruction can be in.
Instructions are processed asynchronously, and instructions proceed through
these states over time as they are transmitted to the node, executed on the
node, and finally reported as `Completed` or `Declined`.

  * `Unknown`
  * `Queued` - The instruction has been queued, but not acknowledged by the node yet.
  * `Received` - The instruction has been acknowledged, but has not been examined at yet.
  * `Executing` - The instruction has been acknowledged and is being executed currently.
  * `Declined` - The instruction was acknowledged but has been declined and will not be executed.
  * `Completed` - The instruction was acknowledged and has been executed.


# Node instruction topics

SolarNet doesn't restrict the instruction topics that can be used as instruction
topics—it is up to the SolarNode receiving each instruction to determine how to
execute the topic specified by the instruction. Here are some well known topics
supported by standard SolarNode plugins.

## SetControlParameter

This instruction sets the value of a hardware control on the SolarNode to a
specific value. You must provide a single parameter where the *name* is the
control name to manipulate and the *value* is the value to set the control to.
For example, to set the `/power/switch/1` control to `1` you would include these
parameters:

<table>
	<tr>
		<th><code>parameters[0].name</code>
		<td>/power/switch/1</td>
	</tr>
	<tr>
		<th><code>parameters[0].value</code>
		<td>1</td>
	</tr>
</table>
