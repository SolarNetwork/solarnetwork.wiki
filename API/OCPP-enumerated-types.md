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
