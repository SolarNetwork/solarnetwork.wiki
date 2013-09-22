# SolarUser API enumerated types

This page lists the enumerated types used throughout the SolarUser API.

## Node instruction state type

These define the various processing states an instruction can be in. Instructions are processed asynchronously, and instructions proceed through these states over time as they are transmitted to the node, executed on the node, and finally reported as `Completed` or `Declined`.

  * `Unknown`
  * `Queued` - The instruction has been queued, but not acknowledged by the node yet.
  * `Received` - The instruction has been acknowledged, but has not been examined at yet.
  * `Executing` - The instruction has been acknowledged and is being executed currently.
  * `Declined` - The instruction was acknowledged but has been declined and will not be executed.
  * `Completed` - The instruction was acknowledged and has been executed.

