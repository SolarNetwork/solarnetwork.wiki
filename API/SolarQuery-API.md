# SolarQuery API

The SolarQuery API provides methods to query the data collected by SolarNodes.

## Reportable interval

<table>
	<tr>
		<th>URL</th>
		<td>`/solarquery/reportableInterval.json`</td>
	</tr>
</table>

| **URL** | /solarquery/reportableInterval.json
| **Method** | `GET`
| **nodeId** | The ID of the node
| **types** | List of data types to query for the range, one of `Consumption`, `Power`, or `Control` 

This method returns information about the span of time data is available for a particular node.
