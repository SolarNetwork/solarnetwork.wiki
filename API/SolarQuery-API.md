The SolarQuery API provides methods to query the data collected by SolarNodes.
All paths are relative to a <code>/solarquery</code> prefix. All dates and times
are represented in the Gregorian calendar system. API methods are usually
offered under both <code>/pub</code> and <code>/sec</code> paths, the former is
for SolarNodes which publicly share their data, and the later is for SolarNodes
that require a secure authentication token to access their data. When you see a
path like <code>/api/v1/{pub,sec}</code> that should use **either**
<code>/pub</code> or <code>/sec</code> for the URL. See [SolarNet API
authentication](SolarNet-API-authentication-scheme-V2) for information on how to
use <code>/sec</code> paths.

Some [legacy API endpoints](SolarQuery-API-legacy) are still available, but should
be transitioned to the supported methods outlined here.


# Response formats

SolarQuery supports different response data formats, which are based on the
**Accept** HTTP header used in the request. The supported formats, and their
associated **Accept** header values, are:

 * [JSON](http://en.wikipedia.org/wiki/JSON) - `application/json`
 * [XML](http://en.wikipedia.org/wiki/XML) - `text/xml`
 * [CSV](http://en.wikipedia.org/wiki/Comma-separated_values) - `text/csv`


# Endpoints

| Verb | Endpoint | Description |
|------|----------|-------------|
| `GET` | [`/auth-tokens/refresh/v2`](#refresh-token) | Refresh an authentication token. |
| `GET` | [`/datum/list`](#datum-list) | Query raw or aggregate data by time, source, and node. |
| `GET` | [`/datum/meta/{nodeId}/{sourceId}`](#find-node-datum-metadata) | Get metadata for node datum sources. |
| `POST` | [`/datum/meta/{nodeId}/{sourceId}`](#add-node-datum-metadata) | Add metadata a node datum source. |
| `PUT` | [`/datum/meta/{nodeId}/{sourceId}`](#store-node-datum-metadata) | Store metadata a node datum source. |
| `DELETE` | [`/datum/meta/{nodeId}/{sourceId}`](#delete-node-datum-metadata) | Delete metadata a node datum source. |
| `GET` | [`/datum/mostRecent`](#most-recent-datum) | Get the most recently posted data by source. |
| `GET` | [`/datum/reading`](#datum-reading) | Get datum at specific dates or the difference between two dates. |
| `GET` | [`/location`](#location-lookup) | Find locations by name. |
| `GET` | [`/location/datum/list`](#location-datum-list) | Query raw or aggregate location data by time, source, and location. |
| `GET` | [`/location/datum/meta`](#location-datum-metadata-lookup) | Find location metadata, or locations via metadata. |
| `GET` | [`/nodes`](#reportable-nodes) | Get the available node IDs for the authenticated token. |
| `GET` | [`/nodes/meta`](#find-node-metadata) | Get metadata for a set of nodes. |
| `GET` | [`/nodes/meta/{nodeId}`](#get-node-metadata) | Get metadata for a single node. |
| `GET` | [`/range/interval`](#reportable-interval) | Get the available date range for data sets. |
| `GET` | [`/range/sources`](#reportable-sources) | Get the available source IDs for a set of node IDs. |
| `GET` | [`/users/meta/{userId}`](#get-user-metadata) | Get metadata for a single user. |


# Refresh token

This method allows you to refresh the signing key of an authentication token,
for when you have been given a token ID and a signing key, but not the original
token secret key. A signing key is only valid for a limited time. Calling this
method with a properly authenticated token will return a new signing key for
that token, good for another window of time. See
[Signing key](SolarNet-API-authentication-scheme-V2#signing-key)
for more information on tokens.

**Note** that only tokens that specifically allow refreshing will work.

## Refresh token request

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/sec/auth-tokens/refresh/v2</code></td>
	</tr>
	<tr>
		<th><code>date</code></th>
		<td>The desired signing date to use, using the syntax <code>YYYY-MM-DD</code>. The
		UTC time zone is assumed. Typically the current date will be used, which will result in
		the maximum allowable time before the signing key expires. Use a date in the past if a
		shorter time span is desired.</td>
	</tr>
</table>

## Refresh token response object

<table>
	<tr>
		<th>key</th>
		<td>string</td>
		<td>A hexadecimal-encoded signing key.</td>
	</tr>
</table>

## Refresh token example response

```json
{
    "success": true,
    "data": {
        "key": "22dd38b0a4c4bfc66968dd2bc153174fc1a58a03dd7d5957a9c8702d2e790ade"
    }
}
```


# Reportable interval

This method returns information about the span of time data is available for a particular node.

## Request

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/{pub,sec}/range/interval</code></td>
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

## Reportable sources request

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/{pub,sec}/range/sources</code></td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of the SolarNode</td>
	</tr>
	<tr>
		<th><code>nodeIds</code></th>
		<td>A list of node IDs. This parameter may be provided as a comma-delimited list
		or multiple times to filter the results to multiple node IDs.</td>
	</tr>
	<tr>
		<th><code>withNodeIds</code></th>
		<td>If <code>true</code> then always return node ID and source ID objects in the
		response. With <code>false</code> (or not specified) then only source ID values
		are returned. See the <a href="#reportable-sources-response-object">response
		object</a> section for more info.</td>
	</tr>
	<tr>
		<th><code>type</code></th>
		<td>The datum type to query for the available source IDs. This parameter is
		<b>deprecated</b> and will be removed at some point.</td>
	</tr>
	<tr>
		<th><code>startDate</code></th>
		<td>An <em>optional</em> start date, in <code>YYYY-MM-dd</code> or
		<code>YYYY-MM-ddTHH:mm</code> patterns, to restrict the query range to. If
		omitted, the first available data for the SolarNode will be used as the start
		date. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>endDate</code></th>
		<td>An <em>optional</em> end date, in <code>YYYY-MM-dd</code> or
		<code>YYYY-MM-ddTHH:mm</code> patterns, to restrict the query range to. If
		omitted, the most recent available data for the SolarNode will be used as the end
		date. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>metadataFilter</code></th>
		<td>An <em>optional</em> <a
		href="SolarNet-API-global-objects#metadata-filter">metadata filter</a> to limit
		the results to. If provided, the <code>startDate</code> and <code>endDate</code>
		dates are ignored. Additionally, multiple node IDs may be specified using a
		<code>nodeIds</code> parameter with a comma-delimited list of node IDs to search
		for.</td>
	</tr>
	<tr>
		<th><code>sourceId</code></th>
		<td>An <em>optional</em> <a
		href="SolarNet-API-global-objects#wildcard-patterns">source ID wildcard</a>
		pattern to limit the results to. This pattern restricts the resulting source IDs
		to only those that match the pattern.</td>
	</tr>
</table>

## Reportable sources response object

The response takes one of two forms:

 * an array of strings, each value representing a single source ID
 * an array of objects with `nodeId` and `sourceId` properties, only if a `metadataFilter`
   is provided and multiple node IDs are found, **or** if `withNodeIds=true` is specified

The results are not returned in any particular order.

## Reportable sources example response

By default the result will be an array of strings, like this:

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

When searching with a `metadataFilter` and multiple node IDs are found, **or**
`withNodesIds` is `true`, the result will be an array of objects with `nodeId` and
`sourceId` properties, like this:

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

A **wildcard** pattern can be used to search for source IDs matching a [wildcard
pattern](SolarNet-API-global-objects#metadata-filter). For example a URL like this would
restrict the results to just those starting with `/power`:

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
/api/v1/pub/range/sources?nodeId=123&sourceId=/power/switch/%3F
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

# Reportable nodes

This method returns the available *node ID* values for the active user. When
accessed with a user security token, all node IDs owned by that user are
returned. When accessed with a data security token, only the node IDs in the
security policy attached to the token that are owned by the issuer of the data
token are return. If the security policy does not have any node ID restrictions,
then all node IDs owned by the issuer of the data token are returned.

**Note** that archived node IDs are not returned in the results.

**Note** this endpoint is similar to the [SolarUser /nodes](SolarUser-API#list-solarnodes)
endpoint, but works with data security tokens.

## Reportable nodes request

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/sec/nodes</code></td>
	</tr>
</table>

## Reportable nodes response object

The response is an array of numbers, each value representing a single node ID.
They are returned in ascending order.

## Reportable nodes example response

```json
{
  "success": true,
  "data": [
    123,
    234,
    345
  ]
}
```


# Most recent datum

This method returns the most recently posted datum, by source, for a given node or set of nodes.

## Most recent datum request

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/{pub,sec}/datum/mostRecent</code></td>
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

## Most recent datum example response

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

## Most recent datum response object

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


# Datum list

This method returns datum values, either raw data or aggregated if the
`aggregation` parameter is provided.

This method supports [paged query
parameters](SolarQuery-API-global-objects#paged-query-parameters). In addition,
each datum type supports filtering and sorting the results based on the
properties of the datum being queried.

## Datum list request

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/{pub,sec}/datum/list</code></td>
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
	<tr>
		<th><code>withoutTotalResultsCount</code></th>
		<td>If <code>true</code> then the results will <b>not</b> contain a <code>totalResults</code> value. This
		allows the query to execute faster. When iterating over the result data pages, you then iterate until less
		than the requested page size is returned.</td>
	</tr>
	<tr>
		<th><code>combiningType</code></th>
		<td>An optional <a href="SolarQuery-API-enumerated-types#combining-types">combining type</a> to combine
		raw results into virtual ones. Specifying a  type here requires some combintation of <code>nodeIdMaps</code>
		and <code>sourceIdMaps</code> parameters also be provided. See
		<a href="SolarQuery-API-global-objects#virtual-id-queries">Virtual IDs</a> for more information.</td>
	</tr>
	<tr>
		<th><code>nodeIdMaps</code></th>
		<td>Return combined node IDs as virtual node IDs using the specified <code>combiningType</code>. The
		format of this parameter is <code>VID:IDLIST</code> where <code>VID</code> is a virtual node ID (integer)
		and <code>IDLIST</code> is a comma-delimited list of real node IDs. Multiple virtual IDs can be assigned
		by providing multiple <code>nodeIdMaps</code> query parameters.
		See <a href="SolarQuery-API-global-objects#virtual-id-queries">Virtual IDs</a> for more information.<td>
	</tr>
	<tr>
		<th><code>sourceIdMaps</code></th>
		<td>Return combined source IDs as virtual source IDs using the specified <code>combiningType</code>. The
		format of this parameter is <code>VID:IDLIST</code> where <code>VID</code> is a virtual source ID
		and <code>IDLIST</code> is a comma-delimited list of real source IDs.  Multiple virtual IDs can be assigned
		by providing multiple <code>sourceIdMaps</code> query parameters.
		See <a href="SolarQuery-API-global-objects#virtual-id-queries">Virtual IDs</a> for more information.<td>
	</tr>
</table>

Datum list queries support the following [sort query
parameter](SolarQuery-API-global-objects#sort-query-parameters) keys:

 * `created`
 * `node`
 * `source`

## Datum list response

The response contains a [paged results
object](SolarQuery-API-global-objects#paged-results-object) with the following
properties returned for each result datum:

<table>
	<tr>
		<th><code>created</code></th>
		<td>string</td>
		<td>The datum creation date, in <code>yyyy-MM-dd HH:mm:ss.SSS'Z'</code> format in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>number</td>
		<td>The SolarNode ID.</td>
	</tr>
	<tr>
		<th><code>sourceId</code></th>
		<td>string</td>
		<td>The source ID.</td>
	</tr>
	<tr>
		<th><code>localDate</code></th>
		<td>string</td>
		<td>The date of the datum, in a <code>YYYY-MM-dd</code> pattern in the node's local time zone.</td>
	</tr>
	<tr>
		<th><code>localTime</code></th>
		<td>string</td>
		<td>The time of the datum, in a <code>HH:mm</code> pattern in the node's local time zone.</td>
	</tr>
	<tr>
		<th><i>sample properties</i></th>
		<td>varies</td>
		<td>The general node datum <b>samples</b> <code>a</code>, <code>i</code>, and <code>s</code> objects will have their properties returned <i>directly
		    on the response object</i>.</td>
	</tr>
	<tr>
		<th><code>tags</code></th>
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

# Datum reading

This method returns datum values, either "virtual" raw values derived from actual raw
data across time, or aggregated as a difference between raw data at two points in time.
This endpoint is helpful for "meter reading" style applications that need to know how
much of something was measured over time, for example how much energy a power meter
measured over time.

The calculations used by this endpoint are not the same as those used by the
[/datum/list](#datum-list) endpoint. That endpoint calculates aggregate values for
individual hourly time slots, even for larger aggregates, and will ignore differences
in data if the difference in time between two raw datum is too large. This endpoint
will look for datum as close as possible to the requested dates, and then produce a result
based on just those found datum. This is akin to taking a meter reading at the start
and end of a billing cycle, where the change for the bill is the difference between the
two readings.

## Datum reading request

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/{pub,sec}/datum/reading</code></td>
	</tr>
	<tr>
		<th><code>readingType</code></th>
		<td>The type of reading to perform. One of <code>NearestDifference</code> (find datum
		nearest to and not after the given start/end dates and compute the difference between them),
		<code>CalculatedAt</code> (derive a reading from the datum nearest before and after the
		given start date), or <code>CalcualtedAtDifference</code> (derive readings like <i>CalculatedAt</i>
		for the given start and end dates and compute the difference between them).</td>
	</tr>
	<tr>
		<th><code>localStartDate</code></th>
		<td>An <b>inclusive</b> starting date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns.
		The date will be interpreted in the time zone of the node associated with each datum.</td>
	</tr>
	<tr>
		<th><code>endDate</code></th>
		<td>An <b>exclusive</b> ending date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns.
		The date will be interpreted in the time zone of the node associated with each datum.</td>
	</tr>
	<tr>
		<th><code>startDate</code></th>
		<td>An <b>inclusive</b> starting date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns.
		The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>endDate</code></th>
		<td>An <b>exclusive</b> ending date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns.
		The date must be provided in the UTC time zone.</td>
	</tr>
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
		<th><code>tolerance</code></th>
		<td>An optional time duration to restrict how far in time the query is allowed to look
		for matching raw datum. This duration is applied to both the start and end dates. The
		syntax is <a href="https://en.wikipedia.org/wiki/ISO_8601#Durations">ISO 8601<a>
		and defaults to <code>P1M</code> (one month). Generally the shorter the duration, the
		faster the query can execute.</td>
	</tr>
</table>

## Datum reading response

The response contains a list of datum with the same basic properties as returned by
the [/datum/list](#datum-list-response) endpoint, with some additions as shown below.
**Note** that the <i>Difference</i> reading type queries only support returning the
<i>accumulating</i> datum properties of the datum, as those are only ones suitable
for those queries.

<table>
	<tr>
		<th><code>endDate</code></th>
		<td>string</td>
		<td>The date of the raw datum used for the end of the time range, in <code>yyyy-MM-dd HH:mm:ss.SSS'Z'</code>
		format in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>localEndDate</code></th>
		<td>string</td>
		<td>The date of the raw datum used for the end of the time range, in <code>yyyy-MM-dd HH:mm:ss.SSS</code>
		format in the time zone returned by the <code>timeZone</code> property.</td>
	</tr>
	<tr>
		<th><code>timeZone</code></th>
		<td>string</td>
		<td>The time zone associated with the node associated with this datum, e.g. <code>Pacific/Auckland</code>.</td>
	</tr>
</table>

In addition to the above properties, all _accumulating_ properties will have two
additional properties added, named after the property and one a `_start`
suffix and one with an `_end` suffix. These represent the value of the associated property in
the found raw datum for the start and end of the time range.

Here's an example response object (note the `wattHours_end` and `wattHours_start`
properties associated with the calculated `wattHours` difference):

```json
{
	"created": "2018-07-01 03:59:42.014Z",
	"nodeId": 18,
	"sourceId": "/GEN/1",
	"localDate": "2018-06-30",
	"localTime": "23:59",
	"wattHours": 10320000,
	"wattHours_end": 805703000,
	"wattHours_start": 795383000,
	"endDate": "2018-08-01 03:58:42.014Z",
	"timeZone": "America/New_York",
	"localEndDate": "2018-07-31 23:58:42.014"
}
```

This result shows that SolarNetwork found a starting datum at *2018-07-01 03:59:42.014Z*
with a *wattHour* reading of *795383000* and an ending datum at *2018-08-01 03:58:42.014Z*
with a *wattHour* reading of *805703000* and calculated the difference as *10320000*.

# Location lookup

Location data is not associated with a specific node, so many SolarNodes can
share the same data. This method allows you to look up the unique ID for a
location based on its name and other attributes. When querying, at least one
`location.*` filter must be provided.

This method supports [paged query parameters](SolarQuery-API-global-objects#paged-query-parameters).

## Location lookup request

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/{pub,sec}/location</code></td>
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
		<th><code>tags</code></th>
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

### Location lookup  request sort parameters

This method supports the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters) keys:

 * `source`
 * `location.name`
 * `location.country`
 * `location.region`
 * `location.stateOrProvince`
 * `location.postalCode`
 * `location.timeZoneId`

## Location lookup example response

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

## Location lookup response object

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


# Location datum list

This method returns location datum values, either raw data or aggregated if the
`aggregation` parameter is provided. Location data is not node-specific, so it
can be shared across any number of nodes. The structure is similar to the [datum
list](#datum-list) API, with a _location ID_ property associated with each datum
instead of a _node ID_.

This method supports [paged query
parameters](SolarQuery-API-global-objects#paged-query-parameters). In addition,
each datum type supports filtering and sorting the results based on the
properties of the datum being queried.

## Location datum list request common parameters

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/{pub,sec}/location/datum/list</code></td>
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

## Location datum list request sort parameters

Location datum queries support the following [sort query
parameter](SolarQuery-API-global-objects#sort-query-parameters) keys:

 * `created`
 * `source`
 * `location.name`
 * `location.country`
 * `location.region`
 * `location.stateOrProvince`
 * `location.postalCode`

### Location datum list response object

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

### Location datum list example day location response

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

### Location datum list example weather location response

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


# Location datum metadata lookup

Location data can have metadata associated with it, which is used for things like
identifying locations with weather data. This method allows you to look up locations based
on that metadata, returning both the matching metadata and associated location details.
At least one query parameter must be used, and multiple parameters are logically `AND`-ed
together.

This method supports [paged query parameters](SolarQuery-API-global-objects#paged-query-parameters).

## Location metadata lookup request

| GET | `/api/v1/{pub,sec}/location/meta` |
| :-- | :--- |
| `query` | An optional general text-based query to search for. |
| `sourceId` | The ID of a single source to restrict the results to. |
| `sourceIds` | A comma-delimited list of sources to restrict the results to. |
| `tags` | A comma-delimited list of tag values to restrict the results to, e.g. `day`, `price`, `weather`. |
| `location.country` | The 2-character country code for the country of the location. |
| `location.region` | The region name of the location. |
| `location.stateOrProvince` | The state or province name of the location. |
| `location.postalCode` | The postal code of the location. |
| `location.timeZoneId` | The time zone name of the location, e.g. `Pacific/Auckland`. |

### Location metadata lookup request sort parameters

This method supports the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters) keys:

 * `created` - the metadata creation time
 * `location` - the location ID
 * `source` - the source ID
 * `updated` the metadata update time

## Location metadata lookup response

The response contains a [paged results
object](SolarQuery-API-global-objects#paged-results-object) with an array of location
metadata objects. Location metadata objects contain all available
[metadata](SolarNet-API-global-objects#metadata) properties (such as `m`, `pm`, and `t`)
along with the following properties:

| Property | Type | Description |
| :---     | :--- | :---        |
| `created` | timestamp | |
| `updated` | timestamp | |
| `locationId` | number | The unique ID of the location associated with the metadata. |
| `sourceId` | string | The unique source ID of the metadata. |
| `location` | object | The [location object](#location-lookup-response-object) associated with the metadata. |

An example response looks like this:

```json
{
  "success": true,
  "data": {
    "totalResults": 1,
    "startingOffset": 0,
    "returnedResultCount": 1,
    "results": [
      {
        "created": "2018-09-17 22:26:13.777Z",
        "updated": "2018-09-17 22:26:13.777Z",
        "locationId": 11537068,
        "sourceId": "OpenWeatherMap",
        "location": {
          "id": 7068,
          "created": "2018-05-08 18:29:16.630Z",
          "country": "US",
          "stateOrProvince": "DE",
          "locality": "Wilmington",
          "timeZoneId": "America/New_York"
        },
        "m": {
          "name": "Wilmington"
        },
        "t": [
          "weather"
        ]
      }
    ]
  }
}
```


# Node datum metadata

Node datum [metadata](SolarNet-API-global-objects#metadata) is metadata
associated with a specific source ID of a specific node ID. It may be queried
using the following endpoints. All returned metadata objects will include
`nodeId` and `sourceId` properties for the ID of the node and source the
metadata is associated with.

## Find node datum metadata

This endpoint returns a list of node metadata for multiple nodes.

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/{pub,sec}/datum/meta/{nodeId}/{sourceId}</code></td>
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

### Find node datum metadata example response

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

This endpoint allows updating existing node datum metadata by adding new values
(or replacing existing values). The request body should be a metadata document
with values you want to merge into any existing values. If no metadata exists,
it will be created.

<table>
	<tr>
		<th>POST</th>
		<td><code>/api/v1/{pub,sec}/datum/meta/{nodeId}/{sourceId}</code></td>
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

This endpoint allows storing complete node datum metadata documents, replacing
any existing metadata for the given node and source ID. The request body should
be the complete metadata document to store.

<table>
	<tr>
		<th>PUT</th>
		<td><code>/api/v1/{pub,sec}/datum/meta/{nodeId}/{sourceId}</code></td>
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
		<td><code>/api/v1/{pub,sec}/datum/meta/{nodeId}/{sourceId}</code></td>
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

Node [metadata](SolarNet-API-global-objects#metadata) may be queried using the
following endpoints. All returned metadata objects will include a `nodeId`
property for the ID of the node the metadata is associated with.

## Find node metadata

This endpoint returns a list of node metadata for multiple nodes.

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/{pub,sec}/nodes/meta</code></td>
	</tr>
	<tr>
		<th><code>nodeIds</code></th>
		<td>A comma-delimited list of node IDs to get metadata for. If not specified, then metadata for all nodes the current request is authorized to access will be returned.</td>
	</tr>
</table>

### Find node metadata example response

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
		<td><code>/api/v1/{pub,sec}/nodes/meta/{nodeId}</code></td>
	</tr>
</table>

### Fet node metadata example response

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

User [metadata](SolarNet-API-global-objects#metadata) may be queried using the
following endpoints. All returned metadata objects will include a `userId`
property for the ID of the user the metadata is associated with.

**Note** that by default user metadata is not accessible. It can only be
accessed with an appropriate user security token or a data security token with a
`userMetadataPaths` [security
policy](SolarNet-API-global-objects#security-policy) specified.

## Get user metadata

This endpoint returns a single user metadata.

<table>
	<tr>
		<th>GET</th>
		<td><code>/api/v1/sec/users/meta/{userId}</code></td>
	</tr>
</table>

### Get user metadata example response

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

