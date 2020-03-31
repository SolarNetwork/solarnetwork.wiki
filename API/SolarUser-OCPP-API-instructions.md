The SolarUser OCPP API supports sending OCPP messages to connected chargers via the 
[SolarUser /instr/add](SolarUser-API##queue-instruction) instruction API. This document details
which instructions are supported.

# OCPP v1.6

For OCPP 1.6, the instruction topic must be `OCPP_v16`, e.g. the endpoint to use is 
`/instr/add/OCPP_v16`. The following request properties are common to all requests:

| Property | Type | Description |
| :---     | :--- | :---        |
| `topic`  | string | Must be `OCPP_v16`. |
| `nodeId` | number | The node ID the charger is associated with. |
| `params` | object | The message parameters object. **Note** that all values must be provided as strings. |
| `params.action` | string | The OCPP v1.6 message name. The supported values are outlined later in this document.  |
| `params.chargePointId` | string | The `id` of the [charger entity](SolarUser-OCPP-API#chargers-save) to send the message to. Either this **or** `params.chargerIdentifier` should be provided. |
| `params.chargerIdentifier` | string | The `info.id` charger identity value of the [charger entity](SolarUser-OCPP-API#chargers-save) to send the message to. Either this **or** `params.chargePointId` should be provided. |

Each supported OCPP v1.6 message requires a specific `params.action` value and often additional
parameters, which are outlined next. The additional parameters follow the OCPP v1.6 JSON property
names for each message, with all property values expressed as strings.

## ChangeAvailability

The `ChangeAvailabilty` action provides a way to toggle a charge point connector on/off. See section
5.2 of the OCPP 1.6 specification for more information.

The following additional `params` values are defined for this action:

| Property | Description |
| :---     | :---        |
| `action` | `ChangeAvailabilty` |
| `connectorId` | The connector ID to change the availability of. |
| `type` | Either `Operative` to enable or `Inoperative` to disable. |

An example request looks like this `POST` to `/solaruser/api/v1/sec/instr/add/OCPP_v16`:

```json
{
  "nodeId": "1",
  "params": {
    "action": "ChangeAvailability",
    "chargerIdentifier": "CP0001",
    "connectorId": "1",
    "type": "Inoperative"
  }
}
```
