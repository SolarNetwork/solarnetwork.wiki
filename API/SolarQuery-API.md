# SolarQuery API

The SolarQuery API provides methods to query the data collected by SolarNodes. All dates and times are represented in the Gregorian calendar system. API methods are usually offered under both <code>/pub</code> and <code>/sec</code> paths, the former is for SolarNodes which publicly share their data, and the later is for SolarNodes that require a secure authentication token to access their data. When you see a path like <code>/api/v1/{pub,sec}</code> that should use **either** <code>/pub</code> or <code>/sec</code> for the URL.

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

### Example response

```json
{
    "success": true,
    "data": {
        "interval": {
            "end": "2013-09-22 04:39:06.781Z",
            "start": "2009-07-27 04:25:09.972Z",
            "endMillis": 1379824746781,
            "startMillis": 1248668709972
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

### Response object

<table>
	<tr>
		<th>interval</th>
		<td>object</td>
		<td>Details on the interval, see below.</td>
	</tr>
	<tr>
		<th>timeZone</th>
		<td>string</td>
		<td>The time zone the node is in.</td>
	</tr>
	<tr>
		<th>endDate</th>
		<td>string</td>
		<td>The ending date of the time span, in <code>YYYY-MM-dd HH:mm</code> format,
		in the node's time zone.</td>
	</tr>
	<tr>
		<th>startDate</th>
		<td>string</td>
		<td>The starting date of the time span, in <code>YYYY-MM-dd HH:mm</code> format,
		in the node's time zone.</td>
	</tr>
	<tr>
		<th>yearCount</th>
		<td>number</td>
		<td>The number of years represented by the time span.</td>
	</tr>
	<tr>
		<th>monthCount</th>
		<td>number</td>
		<td>The number of months represented by the time span.</td>
	</tr>
	<tr>
		<th>dayCount</th>
		<td>number</td>
		<td>The number of days represented by the time span.</td>
	</tr>
</table>

### Interval object

<table>
	<tr>
		<th>end</th>
		<td>string</td>
		<td>The end date of the time span, in <code>YYYY-MM-DD HH:mm:ss.SSSZ</code> format (GMT).</td>
	</tr>
	<tr>
		<th>start</th>
		<td>string</td>
		<td>The start date of the time span, in <code>YYYY-MM-DD HH:mm:ss.SSSZ</code> format (GMT).</td>
	</tr>
	<tr>
		<th>endMillis</th>
		<td>number</td>
		<td>The start date of the time span, in the number of milliseconds since the epoch, in GMT.</td>
	</tr>
	<tr>
		<th>startMillis</th>
		<td>number</td>
		<td>The end date of the time span, in the number of milliseconds since the epoch, in GMT.</td>
	</tr>
</table>
