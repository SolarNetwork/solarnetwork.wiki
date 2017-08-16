The SolarQuery API provides methods to query the data collected by SolarNodes. All paths are relative to a <code>/solarquery</code> prefix. All dates and times are represented in the Gregorian calendar system. API methods are usually offered under both <code>/pub</code> and <code>/sec</code> paths, the former is for SolarNodes which publicly share their data, and the later is for SolarNodes that require a secure authentication token to access their data. When you see a path like <code>/api/v1/{pub,sec}</code> that should use **either** <code>/pub</code> or <code>/sec</code> for the URL. See [SolarNet API authentication](SolarNet-API-authentication-scheme) for information on how to use <code>/sec</code> paths.

# Response formats

SolarQuery supports different response data formats, which are based on the **Accept** HTTP header used in the request. The supported formats, and their associated **Accept** header values, are:

 * [JSON](http://en.wikipedia.org/wiki/JSON) - `application/json`
 * [XML](http://en.wikipedia.org/wiki/XML) - `text/xml`
 * [CSV](http://en.wikipedia.org/wiki/Comma-separated_values) - `text/csv`


# Reportable interval

This method returns information about the span of time data is available for a particular node.

## Request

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
		<th><code>sourceId</code></th>
		<td>An optional source ID value to limit the result to. If not provided the returned interval represents
		    all available node data.</td>
	</tr>
	<tr>
		<th><code>types</code></th>
		<td>List of datum types to query for the range, separated by commas. If more than one type is specified, the returned interval represents the union of all individual type's intervals. This parameter is <b>deprecated</b> in favor of the
		    <code>sourceId</code> parameter and will be removed at some point. If this parameter is provided, the <code>sourceId</code> parameter is ignored.</td>
	</tr>
</table>

## Example response

```json
{
    "success": true,
    "data": {
        "timeZone": "Pacific/Auckland",
        "endDate": "2013-09-22 16:39",
        "startDate": "2009-07-27 16:25",
        "yearCount": 5,
        "monthCount": 51,
        "dayCount": 1519,
        "endDateMillis": 1379824746781,
        "startDateMillis": 1248668709972
    }
}
```

## Response object

<table>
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
	<tr>
		<th>endDateMillis</th>
		<td>number</td>
		<td>The start date of the time span, in the number of milliseconds since the epoch, in GMT.</td>
	</tr>
	<tr>
		<th>startDateMillis</th>
		<td>number</td>
		<td>The end date of the time span, in the number of milliseconds since the epoch, in GMT.</td>
	</tr>
</table>


# Reportable sources

This method returns the available *source ID* values for a given node, or all *source ID* values matching
a [datum metadata](#node-datum-metadata) [filter](SolarNet-API-global-objects#metadata-filter).

## Request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/range/sources</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of the SolarNode</td>
	</tr>
	<tr>
		<th><code>type</code></th>
		<td>The datum type to query for the available source IDs. This parameter is <b>deprecated</b> and will be removed at some point.</td>
	</tr>
	<tr>
		<th><code>startDate</code></th>
		<td>An <em>optional</em> start date, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns, to restrict the query range to. If omitted, the first available data for the SolarNode will be used as the start date. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>endDate</code></th>
		<td>An <em>optional</em> end date, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns, to restrict the query range to. If omitted, the most recent available data for the SolarNode will be used as the end date. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>metadataFilter</code></th>
		<td>An <em>optional</em> <a href="SolarNet-API-global-objects#metadata-filter">metadata filter</a> to limit the results to. If provided, the <code>startDate</code> and <code>endDate</code> dates are ignored. Additionally, multiple node IDs may be specified using a <code>nodeIds</code> parameter with a comma-delimited list of node IDs to search for.</td>
	</tr>
	<tr>
		<th><code>sourceId</code></th>
		<td>An <em>optional</em> <a href="SolarNet-API-global-objects#wildcard-patterns">source ID wildcard</a> pattern to limit the results to. This pattern
		restricts the resulting source IDs to only those that match the pattern.</td>
	</tr>
</table>

## Example response

If sources for a single node ID are found, the result will be an array of strings, like this:

```json
{
  "success": true,
  "data": [
    "Main2",
    "Main1",
    "Main"
  ]
}
```

If sources for **multiple node IDs** are found, the result will be an array of objects with `nodeId` and `sourceId` properties, like this:

```json
{
  "success": true,
  "data": [
    {"nodeId":1, "sourceId":"Main"},
    {"nodeId":2, "sourceId":"Main"},
    {"nodeId":2, "sourceId":"Main1"}
  ]
}
```

A **wildcard** pattern can be used to search for source IDs matching a [wildcard pattern](SolarNet-API-global-objects#metadata-filter).
For example a URL like this would restrict the results to just those starting with `/power`:

```
/api/v1/pub/range/sources?nodeId=123&sourceId=/power/**
```

which might return results like this:

```json
{
  "success": true,
  "data": [
    "/power/switch/1",
    "/power/switch/2",
    "/power/switch/3",
    "/power/switch/grid"
  ]
}
```

while

```
/api/v1/pub/range/sources?nodeId=123&sourceId=/power/switch/?
```

might only return results like this:

```json
{
  "success": true,
  "data": [
    "/power/switch/1",
    "/power/switch/2",
    "/power/switch/3"
  ]
}
```

## Response object

The response is an array of strings, each value representing a single source ID. They are not returned in any particular order.


# Most recent datum

This method returns the most recently posted datum of a specific type for a given SolarNode.

## Request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/datum/mostRecent</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of the SolarNode</td>
	</tr>
	<tr>
		<th><code>sourceIds</code></th>
		<td>An optional list of source ID values to limit the returned results to. This parameter may be provided
		multiple times to filter the results to multiple source IDs. Additionally, a <b>single</b> <a
		href="SolarNet-API-global-objects#wildcard-patterns">wildcard pattern</a> can be provided to restrict
		source IDs to only those that match the pattern. If not provided, the most recently available
		data for <i>all</i> sources will be returned.</td>
	</tr>
	<tr>
		<th><code>type</code></th>
		<td>The datum type to query for the most recent data. This parameter is <b>deprecated</b> in favor of the
		    <code>sourceIds</code> parameter and will be removed at some point. If this parameter is provided, the <code>sourceIds</code> parameter is ignored.</td>
	</tr>
</table>

## Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 12845075,
      "created": "2013-09-22 23:07:41.746Z",
      "nodeId": 1,
      "sourceId": "Main",
      "posted": "2013-09-22 23:07:42.151Z",
      "locationId": 2502287,
      "watts": 386,
      "wattHourReading": 4580494
    }
  ]
}
```

## Response object

The response will contain an array of objects, one for each available *source ID*. All response objects have the following properties:

<table>
	<tr>
		<th>id</th>
		<td>number</td>
		<td>A unique ID assigned to the data.</td>
	</tr>
	<tr>
		<th>created</th>
		<td>string</td>
		<td>The date the data was captured, as reported by the node, in <code>YYYY-MM-DD HH:mm:ss.SSSZ</code> format in GMT.</td>
	</tr>
	<tr>
		<th>nodeId</th>
		<td>number</td>
		<td>The ID of the SolarNode (will be the same as the <code>nodeId</code> request parameter).</td>
	</tr>
	<tr>
		<th>sourceId</th>
		<td>string</td>
		<td>The source ID for the datum, as assigned by the node.</td>
	</tr>
</table>

### General node datum response object

The `samples` object properties `a`, `i`, and `s` will have their values directly returned on the response object.
The `t` array will be returned as a `tags` property.
For example:

```json
{
	"created": "2014-02-02 21:06:22.122Z",
	"nodeId": 30,
	"sourceId": "Main",
	"localDate": "2014-02-03",
	"localTime": "08:06",
	"watts": 1065.228,
	"wattHours": 12775.876,
	"tags": [
	  "consumption"
	]
}
```

### Consumption response object

This type of object is only returned if the **deprecated** `type=Consumption` parameter is provided. The following additional properties will be returned:

<table>
	<tr>
		<th>watts</th>
		<td>number</td>
		<td>The instantaneous watts.</td>
	</tr>
	<tr>
		<th>wattHourReading</th>
		<td>number</td>
		<td>An accumulative watt hour reading. Not all nodes capture this value, so it might not be present in the response.</td>
	</tr>
</table>

### Power response object

This type of object is only returned if the **deprecated** `type=Power` parameter is provided. The following additional properties will be returned:

<table>
	<tr>
		<th>watts</th>
		<td>number</td>
		<td>The instantaneous watts.</td>
	</tr>
	<tr>
		<th>wattHourReading</th>
		<td>number</td>
		<td>An accumulative watt hour reading. Not all nodes capture this value, so it might not be present in the response.</td>
	</tr>
</table>

# Aggregated datum query

This method returns time-aggregated datum values. Note this endpoint is **deprecated** in favor of the [Datum list](#datum-list) endpoint,
and will be removed at some point.

See [Aggregation types](SolarQuery-API-enumerated-types#aggregation-types) for possible aggregate types.

## Request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/datum/query</td>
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

# Location lookup

Location data is not associated with a specific node, so many SolarNodes can share the same data. This method allows you to look up the unique ID for a location based on its name and other attributes. When querying, at least one `location.*` filter must be provided.

This method supports [paged query parameters](SolarQuery-API-global-objects#paged-query-parameters).

## Request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/location</td>
	</tr>
	<tr>
		<th><code>id</code></th>
		<td>A specific unique ID for the location.</td>
	</tr>
	<tr>
		<th><code>source</code></th>
		<td>A name of the source associated with the location. A source is an entity providing one or more locations, e.g. a utility that offers many different price schemes or a weather service.</td>
	</tr>
	<tr>
		<th>tags</th>
		<td>array</td>
		<td>An array of tag string values, e.g. <code>day</code>, <code>price</code>, or <code>weather</code>.</td>
	</tr>
	<tr>
		<th><code>location.name</code></th>
		<td>A name for the <em>price location</em>.</td>
	</tr>
	<tr>
		<th><code>location.country</code></th>
		<td>A 2-character country code for the country the location represents.</td>
	</tr>
	<tr>
		<th><code>location.region</code></th>
		<td>A region name the location represents.</td>
	</tr>
	<tr>
		<th><code>location.stateOrProvince</code></th>
		<td>A state or province name the location represents.</td>
	</tr>
	<tr>
		<th><code>location.postalCode</code></th>
		<td>A postal code for the place the location represents.</td>
	</tr>
	<tr>
		<th><code>location.timeZoneId</code></th>
		<td>A time zone name for the weather location, e.g. <code>Pacific/Auckland</code>.</td>
	</tr>
</table>

### Request sort parameters

This method supports the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters) keys:

 * `source`
 * `location.name`
 * `location.country`
 * `location.region`
 * `location.stateOrProvince`
 * `location.postalCode`
 * `location.timeZoneId`

## Example response

```json
{
  "success": true,
  "data": {
    "results": [
      {
        "id": 301025,
        "created": "2009-09-14 00:48:03.014Z",
        "country": "NZ",
        "region": "Auckland",
        "locality": "Auckland",
        "timeZoneId": "Pacific/Auckland"
      }
    ],
    "totalResults": 1,
    "startingOffset": 0,
    "returnedResultCount": 1
  }
}
```

## Response object

The response contains a [paged results object](SolarQuery-API-global-objects#paged-results-object) with an array of location objects. All location objects contain the following properties:

<table>
	<tr>
		<th><code>id</code></th>
		<td>number</td>
		<td>The unique ID of the price location.</td>
	</tr>
	<tr>
		<th><code>locationName</code></th>
		<td>string</td>
		<td>The name of the price location.</td>
	</tr>
	<tr>
		<th><code>country</code></th>
		<td>string</td>
		<td>The 2-character country code of the location.</td>
	</tr>
	<tr>
		<th><code>region</code></th>
		<td>string</td>
		<td>The region of the location.</td>
	</tr>
	<tr>
		<th><code>locality</code></th>
		<td>string</td>
		<td>The locality of the location.</td>
	</tr>
	<tr>
		<th><code>postalCode</code></th>
		<td>string</td>
		<td>The postal code of the location.</td>
	</tr>
	<tr>
		<th><code>timeZoneId</code></th>
		<td>string</td>
		<td>The time zone of the location, e.g. <code>Pacific/Auckland</code>.</td>
	</tr>
</table>


# Datum list

This method returns datum values, either raw data or aggregated if the `aggregation` parameter is provided.

This method supports [paged query parameters](SolarQuery-API-global-objects#paged-query-parameters). In addition, each datum type supports filtering and sorting the results based on the properties of the datum being queried.

## Request common parameters

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/datum/list</td>
	</tr>
	<tr>
		<th><code>type</code></th>
		<td>The datum type to query for.</td>
	</tr>
	<tr>
		<th><code>startDate</code></th>
		<td>An <b>inclusive</b> starting date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>endDate</code></th>
		<td>An <b>exclusive</b> ending date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>aggregation</code></th>
		<td>An optional <a href="SolarQuery-API-enumerated-types#aggregation-types">aggregation type</a>. Not all types are supported for all data types.
		    If not provided, then non-aggregated data will be returned.</td>
	</tr>
</table>

## General node datum

For general node datum, the <b>type</b> parameter <i>must not be supplied</i>. General node datum queries support the following additional request parameters:

<table>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of a single node.</td>
	</tr>
	<tr>
		<th><code>nodeIds</code></th>
		<td>A list of node IDs. This parameter may be provided multiple times to filter the results to multiple node IDs.</td>
	</tr>
	<tr>
		<th><code>sourceId</code></th>
		<td>The ID of a single source. A <b>single</b> <a
		href="SolarNet-API-global-objects#wildcard-patterns">wildcard pattern</a> can be used to restrict
		source IDs to only those that match the pattern.</td>
	</tr>
	<tr>
		<th><code>sourceIds</code></th>
		<td>A list of source IDs to restrict the results to. This parameter may be provided
		multiple times to filter the results to multiple source IDs. If omitted, data for all available sources will be returned.</td>
	</tr>
	<tr>
		<th><code>dataPath</code></th>
		<td>An optional JavaScript-like object access path to limit the returned data to. Some aggregate levels require this,
		such as the <code>HourOfDay</code> and <code>DayOfWeek</code> levels. For example, pass <code>i.watts</code> to return
		just the watts data value in the result JSON.</td>
	</tr>
</table>

General node datum queries support the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters) keys:

 * `created`
 * `node`
 * `source`

### General node datum response

The following additional properties will be returned:

<table>
	<tr>
		<th>localDate</th>
		<td>string</td>
		<td>The date of the datum, in a <code>YYYY-MM-dd</code> pattern in the node's local time zone.</td>
	</tr>
	<tr>
		<th>localTime</th>
		<td>string</td>
		<td>The time of the datum, in a <code>HH:mm</code> pattern in the node's local time zone.</td>
	</tr>
	<tr>
		<th><i>samples</i></th>
		<td>varies</td>
		<td>The general node datum <b>samples</b> <code>a</code>, <code>i</code>, and <code>s</code> objects will have their properties returned <i>directly
		    on the response object</i>.</td>
	</tr>
	<tr>
		<th>tags</th>
		<td>array</td>
		<td>An array of associated tag string values.</td>
	</tr>
</table>

An example response object looks like this:

```json
{
	"created": "2011-10-05 11:00:00.000Z",
	"nodeId": 30,
	"sourceId": "Main",
	"localDate": "2011-10-06",
	"localTime": "00:00",
	"watts": 1065.228,
	"wattHours": 12775.876,
	"tags": [
	  "consumption"
	]
}
```

## Consumption datum

This type of query is only performed if the **deprecated** `type=Consumption` parameter is provided. Consumption queries support the following additional request parameters:

<table>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of a single node.</td>
	</tr>
	<tr>
		<th><code>nodeIds</code></th>
		<td>A comma-delimited list of node IDs.</td>
	</tr>
	<tr>
		<th><code>sourceId</code></th>
		<td>The ID of a single source.</td>
	</tr>
	<tr>
		<th><code>sourceIds</code></th>
		<td>A comma-delimited list of source IDs.</td>
	</tr>
</table>

Consumption queries support the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters) keys:

 * `created`
 * `node`
 * `source`

### Consumption response

This type of object is only returned if the **deprecated** `type=Consumption` parameter is provided. The following additional properties will be returned:

<table>
	<tr>
		<th>watts</th>
		<td>number</td>
		<td>The measured instantaneous watts. This field may not be present, for example if <code>wattHourReading</code> is present.</td>
	</tr>
	<tr>
		<th>wattHourReading</th>
		<td>number</td>
		<td>An instantaneous watt hour reading. This field may not be present, for example if <code>watts</code> is present.</td>
	</tr>
</table>

## Power datum

This type of query is only performed if the **deprecated** `type=Power` parameter is provided. Power queries support the following additional request parameters:

<table>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of a single node.</td>
	</tr>
	<tr>
		<th><code>nodeIds</code></th>
		<td>A comma-delimited list of node IDs.</td>
	</tr>
	<tr>
		<th><code>sourceId</code></th>
		<td>The ID of a single source.</td>
	</tr>
	<tr>
		<th><code>sourceIds</code></th>
		<td>A comma-delimited list of source IDs.</td>
	</tr>
</table>

Power queries support the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters) keys:

 * `created`
 * `node`
 * `source`

### Power response

This type of object is only returned if the **deprecated** `type=Power` parameter is provided. The following additional properties will be returned:

<table>
	<tr>
		<th>watts</th>
		<td>number</td>
		<td>The measured instantaneous watts. This field may not be present, for example if <code>wattHourReading</code> is present.</td>
	</tr>
	<tr>
		<th>wattHourReading</th>
		<td>number</td>
		<td>An instantaneous watt hour reading. This field may not be present, for example if <code>watts</code> is present.</td>
	</tr>
</table>

# Location datum list

This method returns location datum values, either raw data or aggregated if the `aggregation` parameter is provided. Location data is not node-specific, so it can be shared across any number of nodes. The structure is similar to the [datum list](#datum-list) API, with a _location ID_ property associated with each datum instead of a _node ID_.

This method supports [paged query parameters](SolarQuery-API-global-objects#paged-query-parameters). In addition, each datum type supports filtering and sorting the results based on the properties of the datum being queried.

## Request common parameters

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/location/datum/list</td>
	</tr>
	<tr>
		<th><code>locationId</code></th>
		<td>The ID of the location to return data for. You can look up available IDs via <a href="#weather-location-lookup"</td>
	</tr>
	<tr>
		<th><code>startDate</code></th>
		<td>An <b>inclusive</b> starting date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>endDate</code></th>
		<td>An <b>exclusive</b> ending date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>aggregation</code></th>
		<td>An optional <a href="SolarQuery-API-enumerated-types#aggregation-types">aggregation type</a>. Not all types are supported for all data types.
		    If not provided, then non-aggregated data will be returned.</td>
	</tr>
</table>

## Location datum

Location datum queries support the following request parameters:

<table>
	<tr>
		<th><code>locationId</code></th>
		<td>The ID of a single node.</td>
	</tr>
	<tr>
		<th><code>sourceId</code></th>
		<td>The ID of a single source. A <b>single</b> <a
		href="SolarNet-API-global-objects#wildcard-patterns">wildcard pattern</a> can be used to restrict
		source IDs to only those that match the pattern.</td>
	</tr>
	<tr>
		<th><code>sourceIds</code></th>
		<td>A list of source IDs to restrict the results to. This parameter may be provided
		multiple times to filter the results to multiple source IDs. If omitted, data for all available sources will be returned.</td>
	</tr>
</table>

Location datum queries support the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters) keys:

 * `created`
 * `source`
 * `location.name`
 * `location.country`
 * `location.region`
 * `location.stateOrProvince`
 * `location.postalCode`

### Location datum response

The following additional properties will be returned:

<table>
	<tr>
		<th>localDate</th>
		<td>string</td>
		<td>The date of the datum, in a <code>YYYY-MM-dd</code> pattern in the node's local time zone.</td>
	</tr>
	<tr>
		<th>localTime</th>
		<td>string</td>
		<td>The time of the datum, in a <code>HH:mm</code> pattern in the node's local time zone.</td>
	</tr>
	<tr>
		<th><i>samples</i></th>
		<td>varies</td>
		<td>The general node datum <b>samples</b> <code>a</code>, <code>i</code>, and <code>s</code> objects will have their properties returned <i>directly
		    on the response object</i>.</td>
	</tr>
	<tr>
		<th>tags</th>
		<td>array</td>
		<td>An array of associated tag string values.</td>
	</tr>
</table>

An example response object looks like this:

```json
{
	"created": "2016-05-29 12:00:00.000Z",
	"locationId": 11536819,
	"sourceId": "NZ MetService Day",
	"localDate": "2016-05-30",
	"localTime": "00:00",
	"sunrise": "07:33",
	"sunset": "17:04",
	"moonrise": "00:02",
	"moonset": "13:18",
	"sky": "Partly cloudy"
}
```

### Example day location response

```json
{
    "success": true,
    "data": {
        "results": [{
            "created": "2016-05-29 12:00:00.000Z",
            "locationId": 11536819,
            "sourceId": "NZ MetService Day",
            "localDate": "2016-05-30",
            "localTime": "00:00",
            "sunrise": "07:33",
            "sunset": "17:04",
            "moonrise": "00:02",
            "moonset": "13:18",
            "sky": "Partly cloudy"
        }],
        "totalResults": 133,
        "startingOffset": 0,
        "returnedResultCount": 1
    }
}
```

### Example weather location response

```json
{
    "success": true,
    "data": {
        "results": [{
            "created": "2016-05-29 00:30:00.000Z",
            "locationId": 11536819,
            "sourceId": "NZ MetService",
            "localDate": "2016-05-29",
            "localTime": "12:30",
            "temp": 15,
            "humidity": 64,
            "atm": 99400,
            "sky": "Partly cloudy"
        },
        ],
        "totalResults": 1,
        "startingOffset": 0,
        "returnedResultCount": 1
    }
}
```


# Node datum metadata

Node datum [metadata](SolarNet-API-global-objects#metadata) is metadata associated with a specific source ID of a specific node ID. It may be queried using the following endpoints. All returned metadata objects will include `nodeId` and `sourceId` properties for the ID of the node and source the metadata is associated with.

## Find node datum metadata

This endpoint returns a list of node metadata for multiple nodes.

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/datum/meta/{nodeId}/{sourceId}</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The node ID to get metadata for.</td>
	</tr>
	<tr>
		<th><code>sourceId</code></th>
		<td>The source ID to get metadata for. If not specified, then all available sources for the associated node ID will be returned. The source ID may alternatively be specified as a query parameter, e.g. <code>datum/meta/123?sourceId=Foo</code>.</td>
	</tr>
</table>

### Example find node datum metadata response

```json
{
  "success": true,
  "data": {
    "results": [
      {
        "created": "2017-02-27 04:41:17.510Z",
        "updated": "2017-02-27 05:01:32.198Z",
        "nodeId": 250,
        "sourceId": "MockMeterA",
        "m": {
          "num": 12
        },
        "pm": {
          "room": {
            "foo": "bar"
          }
        },
        "t": [
          "green",
          "yellow"
        ],
      }
    ],
    "returnedResultCount": 1,
    "startingOffset": 0,
    "totalResults": 1
  },
}
```

## Add node datum metadata

This endpoint allows updating existing node datum metadata by adding new values (or replacing existing values). The request body should be a metadata document with values you want to merge into any existing values. If no metadata exists, it will be created.

<table>
	<tr>
		<th>POST</th>
		<td>/api/v1/{pub,sec}/datum/meta/{nodeId}/{sourceId}</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The node ID to update metadata for.</td>
	</tr>
	<tr>
		<th><code>sourceId</code></th>
		<td>The source ID to update metadata for. The source ID may alternatively be specified as a query parameter, e.g. <code>datum/meta/123?sourceId=Foo</code>.</td>
	</tr>
</table>

## Store node datum metadata

This endpoint allows storing complete node datum metadata documents, replacing any existing metadata for the given node and source ID. The request body should be the complete metadata document to store.

<table>
	<tr>
		<th>PUT</th>
		<td>/api/v1/{pub,sec}/datum/meta/{nodeId}/{sourceId}</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The node ID to store metadata for.</td>
	</tr>
	<tr>
		<th><code>sourceId</code></th>
		<td>The source ID to store metadata for. The source ID may alternatively be specified as a query parameter, e.g. <code>datum/meta/123?sourceId=Foo</code>.</td>
	</tr>
</table>


## Delete node datum metadata

This endpoint allows deleting entire node datum metadata documents.

<table>
	<tr>
		<th>DELETE</th>
		<td>/api/v1/{pub,sec}/datum/meta/{nodeId}/{sourceId}</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The node ID to delete metadata for.</td>
	</tr>
	<tr>
		<th><code>sourceId</code></th>
		<td>The source ID to delete metadata for. The source ID may alternatively be specified as a query parameter, e.g. <code>datum/meta/123?sourceId=Foo</code>.</td>
	</tr>
</table>


# Node metadata

Node [metadata](SolarNet-API-global-objects#metadata) may be queried using the following endpoints. All returned metadata objects will include a `nodeId` property for the ID of the node the metadata is associated with.

## Find node metadata

This endpoint returns a list of node metadata for multiple nodes.

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/nodes/meta</td>
	</tr>
	<tr>
		<th><code>nodeIds</code></th>
		<td>A comma-delimited list of node IDs to get metadata for. If not specified, then metadata for all nodes the current request is authorized to access will be returned.</td>
	</tr>
</table>

### Example find node metadata response

```json
{
	"success": true,
	"data": {
	"results": [
		{
			"nodeId": 1,
			"created": "2016-11-11 08:06:10.866Z",
			"updated": "2016-11-13 21:40:08.015Z",
			"m": {
				"a": "1",
				"b": "2"
			},
			"pm": {
				"A": {
					"a": "3",
					"b": "4"
				}
			},
			"t": [
				"test",
				"fun"
			]
		}
	],
	"totalResults": 1,
	"startingOffset": 0,
	"returnedResultCount": 1
	}
}
```

## Get node metadata

This endpoint returns a single node metadata.

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/nodes/meta/<code>{nodeId}</code></td>
	</tr>
</table>

### Example get node metadata response

```json
{
	"success": true,
	"data": {
		"nodeId": 1,
		"created": "2016-11-11 08:06:10.866Z",
		"updated": "2016-11-13 21:40:08.015Z",
		"m": {
			"a": "1",
			"b": "2"
		},
		"pm": {
			"A": {
				"a": "3",
				"b": "4"
			}
		},
		"t": [
			"test",
			"fun"
		]
	}
}
```


# User metadata

User [metadata](SolarNet-API-global-objects#metadata) may be queried using the following endpoints. All returned metadata objects will include a `userId` property for the ID of the user the metadata is associated with.

**Note** that by default user metadata is not accessible. It can only be accessed with an appropriate user security token or a data security token with a `userMetadataPaths` [security policy](SolarNet-API-global-objects#security-policy) specified.

## Get user metadata

This endpoint returns a single user metadata.

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/users/meta/<code>{userId}</code></td>
	</tr>
</table>

### Example get user metadata response

```json
{
	"success": true,
	"data": {
		"userId": 2,
		"created": "2016-11-11 08:06:10.866Z",
		"updated": "2016-11-13 21:40:08.015Z",
		"m": {
			"a": "6",
			"b": "7"
		},
		"pm": {
			"A": {
				"a": "8",
				"b": "9"
			}
		}
	}
}
```

