# SolarQuery API

The SolarQuery API provides methods to query the data collected by SolarNodes.

## Reportable interval

This method returns information about the span of time data is available for a particular node.

### Request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/range/interval</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of the SolarNode</td>
	</tr>
	<tr>
		<th><code>types</code></th>
		<td>List of data types to query for the range, one of <code>Consumption</code>, <code>Power</code>, or <code>Control</code>. If more than one type is specified, the returned interval represents the union of all individual type's intervals.</td>
	</tr>
</table>

If more 

### Example response

```json
{
    "success": true,
    "data": {
        "interval": {
            "end": "2013-09-22 04:39:06.781Z",
            "start": "2009-07-27 04:25:09.972Z"
            },
            "endMillis": 1379824746781,
            "startMillis": 1248668709972,
            "afterNow": false,
            "beforeNow": true
        },
        "timeZone": "Pacific/Auckland",
        "endDate": "2013-09-22 16:39",
        "startDate": "2009-07-27 16:25",
        "yearCount": 5,
        "monthCount": 51,
        "dayCount": 1519
    }
}
```
