This page lists the enumerated types used throughout the SolarUser OCPP API.

# Charge session end reason

When a charge session (transaction) stops, the charger can report a reason why. The possible reasons
are listed here:

| Value | Description |
|:------|:------------|
| `DeAuthorized` | The transaction was stopped because of the authorization status in a start transaction. |
| `EVDisconnected` | The disconnecting of a cable, or vehicle moved away from inductive charge unit. |
| `EmergencyStop` | Emergency stop button was used. |
| `HardReset` | A hard reset command was received. |
| `Local` | Stopped locally on request of the user at the Charge Point. This is a regular termination of a transaction. Examples: presenting an RFID tag, pressing a button to stop. |
| `Other` | Any other reason. |
| `PowerLoss` | Complete loss of power. |
| `Reboot` | A locally initiated reset/reboot occurred (for instance watchdog kicked in). |
| `Remote` | Stopped remotely on request of the user. This is a regular termination of a transaction. Examples: termination using a smartphone app, exceeding a (non local) prepaid credit. |
| `SoftReset` | A soft reset command was received. |
| `Unknown` | Unknown reason. |
| `UnlockCommand` | An unlock connector command was received. |

# Measurement location

The metering data captured by chargers includes a location qualifier that specifies where the
measurement was captured from:

| Value | Description |
|:------|:------------|
| `Body` | Measurement inside body of Charge Point (e.g. Temperature). |
| `Cable` | Measurement taken from cable between EV and Charge Point. |
| `EV` | Measurement taken by EV. |
| `Inlet` | Measurement at network (“grid”) inlet connection. |
| `Outlet` | Measurement at a Connector. This is the default value if no location is specified. |

# Phase

For AC metering data captured by chargers includes a phase qualifier:

| Value | Description |
|:------|:------------|
| `L1` | Measured on L1. |
| `L2` | Measured on L2. |
| `L3` | Measured on L3. |
| `N`  | Measured on Neutral. |
| `L1N` | Measured on L1 with respect to Neutral conductor. |
| `L2N` | Measured on L2 with respect to Neutral conductor. |
| `L3N` | Measured on L3 with respect to Neutral conductor. |
| `L1L2` | Measured between L1 and L2. |
| `L2L3` | Measured between L2 and L3. |
| `L3L1` | Measured between L3 and L1. |
