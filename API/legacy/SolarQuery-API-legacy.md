This document describes the **legacy** SolarQuery API endpoints that are still
supported by SolarNet, but will be removed at some point in the future. Refer to
the [supported SolarQuery API](SolarQuery-API) documentation for more information.


# Response formats

SolarQuery supports different response data formats, which are based on the
**Accept** HTTP header used in the request. The supported formats, and their
associated **Accept** header values, are:

 * [JSON](http://en.wikipedia.org/wiki/JSON) - `application/json`
 * [XML](http://en.wikipedia.org/wiki/XML) - `text/xml`
 * [CSV](http://en.wikipedia.org/wiki/Comma-separated_values) - `text/csv`


# Aggregated datum query

This method returns time-aggregated datum values. Note this endpoint is
**deprecated** in favor of the [Datum list](SolarQuery-API#datum-list) endpoint,
and will be removed at some point.

See [Aggregation types](SolarQuery-API-enumerated-types#aggregation-types) for
possible aggregate types.

## Request

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/{pub,sec}/datum/query</code></td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of the SolarNode</td>
	</tr>
	<tr>
		<th><code>sourceIds</code></th>
		<td>An optional list of source IDs to restrict the results to. This parameter may be provided
		multiple times to filter the results to multiple source IDs. If omitted, data for all available sources will be returned.</td>
	</tr>
	<tr>
		<th><code>type</code></th>
		<td>The datum type to query for.</td>
	</tr>
	<tr>
		<th><code>startDate</code></th>
		<td>The <i>inclusive</i> starting date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>endDate</code></th>
		<td>The <i>exclusive</i> ending date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>aggregate</code></th>
		<td>The aggregation type. SolarNet may or may not honor the requested aggregation type. If the requested time span is very large, for example, SolarNet might restrict the aggregate type to <code>Month</code>.</td>
	</tr>
</table>

## Example response

```json
{
  "success": true,
  "data": [
    {
      "sourceId": "Main",
      "watts": 397,
      "wattHours": 9420,
      "cost": 0.28233625036682947,
      "currency": "NZD",
      "localDate": "2013-01-01",
      "localTime": "00:00"
    },
    {
      "sourceId": "Main",
      "watts": 398,
      "wattHours": 9434,
      "cost": 0.3785878495508431,
      "currency": "NZD",
      "localDate": "2013-01-02",
      "localTime": "00:00"
    }
  ]
}
```

## Response object

The response contains an array of aggregated datum objects. All datum objects contain the following properties:

<table>
	<tr>
		<th>sourceId</th>
		<td>string</td>
		<td>The datum source ID.</td>
	</tr>
	<tr>
		<th>localDate</th>
		<td>string</td>
		<td>The date of the datum, in a <code>YYYY-MM-dd</code> pattern in the node's time zone.</td>
	</tr>
	<tr>
		<th>localTime</th>
		<td>string</td>
		<td>The time of the datum, in a <code>HH:mm</code> pattern in the node's time zone.</td>
	</tr>
</table>

### Consumption response object

The following additional properties will be returned:

<table>
	<tr>
		<th>watts</th>
		<td>number</td>
		<td>The average instantaneous watts for the aggregated datum.</td>
	</tr>
	<tr>
		<th>wattHours</th>
		<td>number</td>
		<td>The overall watt hours for the aggregated datum.</td>
	</tr>
</table>

### Power response object

The following additional properties will be returned:

<table>
	<tr>
		<th>watts</th>
		<td>number</td>
		<td>The average instantaneous watts for the aggregated datum.</td>
	</tr>
	<tr>
		<th>wattHours</th>
		<td>number</td>
		<td>The overall watt hours for the aggregated datum.</td>
	</tr>
</table>

