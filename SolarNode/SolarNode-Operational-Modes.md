SolarNode supports a concept called **operational modes**. Modes are simple names like `quiet` and
`hyper` that can be either _active_ or _inactive_. Any number of modes can be active at a given
time. In theory both `quiet` and `hyper` could be active simultaneously. Modes can be named anything
you like.

Modes can be used by SolarNode plugins to alter the state of the node dynamically. For example a
plugin might stop collecting data from a set of data sources if the `quiet` mode is active, or start
collecting data at an increased frequency if `hyper` is active. Some SolarNode plugins might require
specific names, which are described in their documentation. Plugins that allow configuring a
required operational mode setting can also invert the requirement by adding a `!` prefix to the mode
name, for example `!hyper` can be thought of as _"when `hyper` is **not** active"_. You can also
specify exactly `!` to match only when _no_ mode is active.

The SolarNode UI will show the list of active operational modes on the Settings page:

![SolarNode Operational Mode Service settings](images/solarnode/solarnode-op-modes-service-settings.png)

The [SolarUser Instruction API][add-instr] can be used to toggle operational modes on/off. The
[`EnableOperationalModes`][enable-instr] instruction activates modes and
[`DisableOperationalModes`][disable-instr] deactivates them.

[add-instr]: SolarUser-API#queue-instruction
[disable-instr]: SolarUser-API-enumerated-types#DisableOperationalModes
[enable-instr]: SolarUser-API-enumerated-types#EnableOperationalModes