# SolarUser API

The SolarUser API provides methods to manipulate nodes. All paths are relative to a <code>/solaruser</code> prefix.All dates and times are represented in the Gregorian calendar system. All requests must provide a valid authentication token. See [SolarNet API authentication](SolarNet-API-authentication-scheme) for information on how to use authentication tokens.

## Queue instruction

This method queues an instruction for a SolarNode to execute at some point in the future.

See [Node instruction state type](SolarUser-API-enumerated-types#Node-instruction-state-type) for possible state types.

### Request

<table>
	<tr>
		<th>POST</th>
		<td>/api/v1/sec/instr/add</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of the SolarNode to issue the instruction to.</td>
	</tr>
	<tr>
		<th><code>topic</code></th>
		<td>The instruction to enqueue.</td>
	</tr>
	<tr>
		<th><code>parameters[].name</code>
		<td>A named instruction parameter.</td>
	</tr>
	<tr>
		<th><code>parameters[].value</code>
		<td>The named instruction parameter value.</td>
	</tr>
</table>

### Example response

```json
{
  "success": true,
  "data": {
    "id": 4316548,
    "created": 1379902000534,
    "topic": "SetControlParameter",
    "instructionDate": 1379902000534,
    "state": "Queued",
    "parameters": [
      {
        "name": "/power/switch/1",
        "value": "1"
      }
    ],
    "nodeId": 11
  }
}
```

#### Parameter object

<table>
	<tr>
		<th>name</th>
		<td>string</td>
		<td>The parameter name.</td>
	</tr>
	<tr>
		<th>value</th>
		<td>string</td>
		<td>The parameter value.</td>
	</tr>
</table>

### Response object

<table>
	<tr>
		<th>id</th>
		<td>number</td>
		<td>A unique ID assigned to the instruction.</td>
	</tr>
	<tr>
		<th>nodeId</th>
		<td>number</td>
		<td>The node ID the instruction applies to.</td>
	</tr>
	<tr>
		<th>topic</th>
		<td>string</td>
		<td>The requested instruction topic.</td>
	</tr>
	<tr>
		<th>created</th>
		<td>number</td>
		<td>The date the instruction was created, as milliseconds since the epoch in GMT.</td>
	</tr>
	<tr>
		<th>instructionDate</th>
		<td>number</td>
		<td>The date of the instruction, as milliseconds since the epoch in GMT.</td>
	</tr>
	<tr>
		<th>state</th>
		<td>string</td>
		<td>The instruction state value.</td>
	</tr>
	<tr>
		<th>parameters</th>
		<td>array</td>
		<td>An array of parameter objects.</td>
	</tr>
</table>

### Supported instruction topics

The SolarNet supported instructions follow. Not all nodes support all instructions.

#### SetControlParameter

This instruction sets the value of a hardware control on the SolarNode to a specific value. You must provide a single parameter where the *name* is the control name to manipulate and the *value* is the value to set the control to. For example, to set the `/power/switch/1` control to `1` you would include these parameters:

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


## View active instructions

Obtain a list of *active* instructions, that is instructions that have not reached the `Completed` or `Declined` state.

### Request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/sec/instr/viewActive</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of the SolarNode to view the active instructions for.</td>
	</tr>
</table>

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 4316529,
      "created": 1367953666037,
      "topic": "SetControlParameter",
      "instructionDate": 1367953666037,
      "state": "Queued",
      "parameters": [
        {
          "name": "/power/switch/1",
          "value": "1"
        }
      ],
      "nodeId": 11
    },
    {
      "id": 4316530,
      "created": 1368055727761,
      "topic": "SetControlParameter",
      "instructionDate": 1368055727760,
      "state": "Queued",
      "parameters": [
        {
          "name": "/power/switch/1",
          "value": "1"
        }
      ],
      "nodeId": 11
    }
  ]
}
```

### Response object

The response contains an array of instruction objects, as detailed in the [Queue instruction response object](#Response-object).


## View instruction

Obtain details on a single instruction.

### Request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/sec/instr/view</td>
	</tr>
	<tr>
		<th><code>id</code></th>
		<td>The ID of the instruction to view.</td>
	</tr>
</table>

### Example response

```json
{
  "success": true,
  "code": null,
  "message": null,
  "data": {
    "id": 4316529,
    "created": 1367953666037,
    "topic": "SetControlParameter",
    "instructionDate": 1367953666037,
    "state": "Queued",
    "parameters": [
      {
        "name": "/power/switch/1",
        "value": "1"
      }
    ],
    "nodeId": 11
  }
}
```

### Response object

The response contains an instruction object, as detailed in the [Queue instruction response object](#Response-object).


## Update instruction state

Change the state of an instruction. See [Node instruction state type](SolarUser-API-enumerated-types#Node-instruction-state-type) for possible state types.

### Request

<table>
	<tr>
		<th>POST</th>
		<td>/api/v1/sec/instr/updateState</td>
	</tr>
	<tr>
		<th><code>id</code></th>
		<td>The ID of the instruction to view.</td>
	</tr>
	<tr>
		<th><code>state</code></th>
		<td>The instruction state to set the instruction to.</td>
	</tr>
</table>

### Example response

```json
{
  "success": true
}
```

### Response object

The response contains no data. 
