SolarIn also accepts data via the [MQTT][mqtt] protocol. SolarNode devices can integrate via MQTT by
installing the [MQTT Upload][upload-mqtt] plugin. This guide describes how SolarIn uses the MQTT
protocol.

# Connection requirements

SolarIn/MQTT requires a SSL connection that uses a SolarNode issued X.509 client certificate for
authentication. Here are the required MQTT connection properties:

| Property | Value | Description |
| :---     | :---  | :---        |
| URL | mqtts://queue.solarnetwork.net:8883 | The MQTT URL to connect to. This uses TLS encryption. |
| Client ID | _node ID_ | The ID of the SolarNode posting data. The ID must match the `UID` attribute of the X.509 client certificate. |
| Username | -| No username is used. |
| Password | - | No password is used. |


# Datum messages

Datum are posted via a MQTT topic that includes the node ID, according to this pattern:

```
node/N/datum
```

In that pattern, `N` is a _node ID_, which must match the value provided via the X.509 client
certificate and MQTT Client ID.

Example topics look like:

```
node/1/datum
node/2/datum
```

## Datum message format

The datum messages must be [CBOR][cbor] encoded indefinite-length maps. The following properties are
required:

| Property | Type | Description |
|----------|------|-------------|
| `created` | Number | The datum date as milliseconds since the epoch, typically the time it was captured at. |
| `sourceId` | String | The SolarNetwork source ID. |
| `samples` | Map | A [General Datum Sample](SolarNet-API-global-objects#general-datum-sample), including classifications. |

Here's an example datum message, expressed as JSON:

```json
{
  "created": 1545167905344, 
  "sourceId": "Ph2", 
  "samples": {
    "i": {
      "apparentPower": 2797, 
      "current": 11.800409317016602, 
      "phaseVoltage": 409.89337158203125, 
      "powerFactor": 1.2999000549316406, 
      "reactivePower": -1996, 
      "realPower": 1958, 
      "voltage": 236.9553680419922, 
      "watts": 1958
    },
    "a": {
      "wattHours": 2739874987928
    }
  }
}
```

# Instruction acknowledgement messages

Instruction acknowledgement messages are posted via a MQTT topic that includes the node ID, using this pattern:

```
node/N/instr
```

In that pattern, `N` is a _node ID_, which must match the value provided via the X.509 client
certificate and MQTT Client ID.

Example topics look like:

```
node/1/instr
node/2/instr
```

## Instruction acknowledgement message format

The instruction acknowledgement messages must be [CBOR][cbor] encoded indefinite-length maps. The following properties are
required:

| Property | Type | Description |
|----------|------|-------------|
| `__type__` | String | Must be the literal string `InstructionStatus`. |
| `created` | Number | The datum date as milliseconds since the epoch, typically the time it was captured at. |
| `instructionId` | Number | The instruction ID the node is posting acknowledgement to. |
| `status` | String | An [instruction status](SolarUser-API-enumerated-types#node-instruction-state-type) value. |

Here's an example instruction acknowledgement message, expressed as JSON:

```json
{
  "__type__": "InstructionStatus",
  "created": 1410064399000,
  "instructionId": 34982379, 
  "status": "Completed"
}
```

[cbor]: http://cbor.io/
[mqtt]: http://mqtt.org/
[upload-mqtt]: https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.upload.mqtt
