The SolarUser API provides methods to manipulate nodes. All paths are relative to a <code>/solaruser</code> prefix.All dates and times are represented in the Gregorian calendar system. All requests must provide a valid authentication token. See [SolarNet API authentication](SolarNet-API-authentication-scheme) for information on how to use authentication tokens.

# List SolarNodes

This method will return a list of all the SolarNode IDs associated with the account.

This method supports [paged query parameters](SolarQuery-API-global-objects#paged-query-parameters).

## List SolarNodes request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/sec/nodes</td>
	</tr>
</table>

## List SolarNodes example response

```json
{
    "success": true,
    "data": {
    "results": [
      {
        "created": "2015-02-26 21:00:00.000Z",
        "description": "Example SolarNode",
        "id": 123,
        "idAndName": "160 - Home",
        "name": "Home",
        "node": {
          "created": "2015-02-26 21:00:00.000Z",
          "id": 160,
          "locationId": 11532079,
          "timeZone": "Pacific/Auckland"
        },
        "nodeLocation": {
          "country": "NZ",
          "created": "2013-05-29 22:00:00.000Z",
          "id": 11532079,
          "timeZoneId": "Pacific/Auckland"
        },
        "requiresAuthorization": false,
        "user": {
          "created": "2015-06-09 02:00:00.000Z",
          "email": "owner@localhost",
          "enabled": true,
          "id": 234,
          "name": "Example Owner"
        }
      }
    ],
    "returnedResultCount": 1,
    "startingOffset": 0,
    "totalResults": 1
  }
}
```


# Queue instruction

This method queues an instruction for a SolarNode to execute at some point in the future.

See [Node instruction state type](SolarUser-API-enumerated-types#node-instruction-state-type) for possible state types.

## Queue instruction request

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
		<td>The instruction to enqueue. See <a href="SolarUser-API-enumerated-types#node-instruction-topics">Node
		instruction topics</a> for more information.</td>
	</tr>
	<tr>
		<th><code>parameters[].name</code></th>
		<td>An indexed named instruction parameter name, which must be paired with a <code>parameters[].value</code>
		with the same index. Indices start at <code>0</code> and any number of <code>name</code> + <code>value</code>
		pairs may be included. For example the first parameter name would be written as <code>parameters[0].name</code>.</td>
	</tr>
	<tr>
		<th><code>parameters[].value</code></th>
		<td>In indexed named instruction parameter value, which must be paired with a <code>parameters[].name</code>
		with the same index. For example the first parameter value would be written as <code>parameters[0].value</code>.</td>
	</tr>
</table>

## Queue instruction example response

```json
{
  "success": true,
  "data": {
    "id": 4316548,
    "created": "2015-02-26 21:00:00.000Z",
    "topic": "SetControlParameter",
    "instructionDate": "2015-02-26 21:00:00.000Z",
    "state": "Queued",
    "parameters": [
      {
        "name": "/power/switch/1",
        "value": "1"
      }
    ]
  }
}
```

## Queue instruction response object

The response contains an instruction object, as detailed in [View
instruction response object](#view-instruction-response-object).


# View instruction

Obtain details on a single instruction.

## View instruction request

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

## Example view instruction response

```json
{
  "success": true,
  "code": null,
  "message": null,
  "data": {
    "id": 4316529,
    "created": "2015-02-26 21:00:00.000Z",
    "nodeId": 11,
    "topic": "SetControlParameter",
    "instructionDate": "2015-02-26 21:00:00.000Z",
    "state": "Declined",
    "parameters": [
      {
        "name": "/power/switch/1",
        "value": "1"
      }
    ],
    "resultParameters": {
    	"code" : "5000",
    	"message": "Control '/power/switch/1' not available."
    }
  }
}
```

## View instruction response object

The response contains an instruction object with the following properties:

<table>
	<tr>
		<th>id</th>
		<td>number</td>
		<td>A unique ID assigned to the instruction.</td>
	</tr>
	<tr>
		<th>created</th>
		<td>string</td>
		<td>The date the instruction was created, in <code>YYYY-MM-dd HH:mm:ss.SSSZ</code> format in GMT.</td>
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
		<th>instructionDate</th>
		<td>string</td>
		<td>The date of the instruction, in <code>YYYY-MM-dd HH:mm:ss.SSSZ</code> format in GMT.</td>
	</tr>
	<tr>
		<th>state</th>
		<td>string</td>
		<td>The instruction state value.</td>
	</tr>
	<tr>
		<th>parameters</th>
		<td>array</td>
		<td>An array of parameter objects, which all have <code>name</code> and <code>value</code> string properties.</td>
	</tr>
	<tr>
		<th>resultParameters</th>
		<td>object</td>
		<td>Holds parameters reported back by the node that executed the instruction. It is a JSON object with arbitrary
		string keys and associated values. Two standard keys are <code>code</code> to represent an error state and
		<code>message</code> to represent a message, such as an error message.</td>
	</tr>
</table>


# View active instructions

Obtain a list of *active* instructions, that is instructions that are in the `Queued` state.

## View active instructions request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/sec/instr/viewActive</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of the SolarNode to view the active (queued) instructions for.</td>
	</tr>
</table>

## View active instructions example response

```json
{
  "success": true,
  "data": [
    {
      "id": 4316529,
      "created": "2015-02-26 21:00:00.000Z",
      "topic": "SetControlParameter",
      "instructionDate": "2015-02-26 21:00:00.000Z",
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
      "created": "2015-02-26 22:00:00.000Z",
      "topic": "SetControlParameter",
      "instructionDate": "2015-02-26 22:00:00.000Z",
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

## View active instructions response object

The response contains an array of instruction objects, as detailed in [View
instruction response object](#view-instruction-response-object).


# View pending instructions

Obtain a list of *pending* instructions, that is instructions that are in the
`Queued`, `Received`, or `Executing` state. See [Node instruction state
type](SolarUser-API-enumerated-types#node-instruction-state-type) for an
explanation of the state types.

## View pending instructions request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/sec/instr/viewPending</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of the SolarNode to view the pending (unfinished) instructions for.</td>
	</tr>
</table>

## View pending instructions response object

The response contains an array of instruction objects, similar to the [View
active instructions example response](#view-active-instructions-example-response),
with instruction objects detailed in [View instruction response object](#view-instruction-response-object).


# Update instruction state

Change the state of an instruction. See [Node instruction state type](SolarUser-API-enumerated-types#node-instruction-state-type) for possible state types.

## Update instruction state request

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

## Update instruction state example response

```json
{
  "success": true
}
```

## Update instruction state response object

The response contains no data.


# Get node metadata

This endpoint works like the [SolarQuery Get node metadata](SolarQuery#get-node-metadata)
endpoint, and returns the metadata for a single node.

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/sec/nodes/meta/<code>{nodeId}</code></td>
	</tr>
</table>
