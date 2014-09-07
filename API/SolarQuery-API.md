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

This method returns the available *source ID* values for a given node.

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
		<th><code>start</code></th>
		<td>An <em>optional</em> start date, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns, to restrict the query range to. If omitted, the first available data for the SolarNode will be used as the start date. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>end</code></th>
		<td>An <em>optional</em> end date, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns, to restrict the query range to. If omitted, the most recent available data for the SolarNode will be used as the end date. The date must be provided in the UTC time zone.</td>
	</tr>
</table>

## Example response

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

## Response object

The response is an array of strings, each value representing a single source ID. They are not returned in any particular order.


# Most recent weather conditions

This method returns details about the weather conditions most recently reported for a SolarNode. This data is only available for nodes that are configured to collect weather information. 

See [Weather conditions](SolarQuery-API-enumerated-types#weather-conditions) for possible *condition* values.

## Request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/weather/recent</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The ID of the SolarNode</td>
	</tr>
</table>

## Example response

```json
{
  "success": true,
  "data": {
    "weather": {
      "locationId": 301026,
      "infoDate": "2013-09-22 22:29:00.000Z",
      "skyConditions": "Few showers",
      "temperatureCelsius": 14.1,
      "humidity": 85,
      "barometricPressure": 1012,
      "condition": "ShowersScattered",
      "localDate": "2013-09-23",
      "localTime": "10:29"
    },
    "day": {
      "id": 11559772,
      "created": "2013-09-22 14:15:00.039Z",
      "locationId": 301026,
      "day": "2013-09-23",
      "sunrise": "06:09",
      "sunset": "18:18",
      "temperatureHighCelsius": 14.1,
      "temperatureLowCelsius": 12.3,
      "skyConditions": "Few showers",
      "condition": "ShowersScattered"
    },
    "timeZone": "Pacific/Auckland"
  }
}
```

## Response object

The response object contains the node's time zone and `day` and `weather` nested objects.

<table>
	<tr>
		<th>timeZone</th>
		<td>string</td>
		<td>The time zone the node is in.</td>
	</tr>
	<tr>
		<th>day</th>
		<td>object</td>
		<td>Information about the day, such as sunrise, sunset, and average conditions.</td>
	</tr>
	<tr>
		<th>weather</th>
		<td>object</td>
		<td>Instantaneous weather conditions, such as temperature and humidity.</td>
	</tr>
</table>

### Day response object

<table>
	<tr>
		<th>locationId</th>
		<td>number</td>
		<td>A unique ID assigned to the location of the weather data.</td>
	</tr>
	<tr>
		<th>day</th>
		<td>string</td>
		<td>The date, in <code>YYYY-MM-dd</code> format, in the node's time zone.</td>
	</tr>
	<tr>
		<th>sunrise</th>
		<td>string</td>
		<td>The sunrise time, in <code>HH:mm</code> format, in the node's time zone.</td>
	</tr>
	<tr>
		<th>sunset</th>
		<td>string</td>
		<td>The sunset time, in <code>HH:mm</code> format, in the node's time zone.</td>
	</tr>
	<tr>
		<th>temperatureHighCelsius</th>
		<td>number</td>
		<td>The highest reported temperature for the day, in Celsius.</td>
	</tr>
	<tr>
		<th>temperatureLowCelsius</th>
		<td>number</td>
		<td>The lowest reported temperature for the day, in Celsius.</td>
	</tr>
	<tr>
		<th>skyConditions</th>
		<td>string</td>
		<td>The most-reported sky condition for the day, using the conditions as reported by the SolarNode. See the <em>conditions</em> property for a normalized version of this value.</td>
	</tr>
	<tr>
		<th>conditions</th>
		<td>string</td>
		<td>The most-reported sky condition for the day, using normalized weather condition values.</td>
	</tr>
</table>

### Weather response object

<table>
	<tr>
		<th>locationId</th>
		<td>number</td>
		<td>A unique ID assigned to the location of the weather data.</td>
	</tr>
	<tr>
		<th>infoDate</th>
		<td>string</td>
		<td>The date the weather information was captured, in <code>YYYY-MM-dd HH:mm:ss.SSSZ</code> format, in GMT.</td>
	</tr>
	<tr>
		<th>temperatureCelsius</th>
		<td>number</td>
		<td>The air temperature, in Celsius.</td>
	</tr>
	<tr>
		<th>humidity</th>
		<td>number</td>
		<td>The relative humidity, as an integer percentage (0 - 100).</td>
	</tr>
	<tr>
		<th>barometricPressure</th>
		<td>number</td>
		<td>The barometric pressure, in millibars.</td>
	</tr>
	<tr>
		<th>skyConditions</th>
		<td>string</td>
		<td>The most-reported sky condition for the time span, using the conditions as reported by the SolarNode. See the <em>condition</em> property for a normalized version of this value.</td>
	</tr>
	<tr>
		<th>condition</th>
		<td>string</td>
		<td>The most-reported sky condition for the time span, using normalized weather condition values.</td>
	</tr>
	<tr>
		<th>localDate</th>
		<td>string</td>
		<td>The day for the weather conditions, in <code>YYYY-MM-dd</code> format, in the node's time zone.</td>
	</tr>
	<tr>
		<th>localTime</th>
		<td>string</td>
		<td>The time for the weather conditions, in <code>HH:mm</code> format, in the node's time zone.</td>
	</tr>
</table>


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
		multiple times to filter the results to multiple source IDs. If not provided, the most recently available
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

This method returns time-aggregated datum values.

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
		<td>The datum type to query for. This parameter is <b>deprecated</b> in favor of the 
		    <code>sourceIds</code> parameter and will be removed at some point. If this parameter is provided, the <code>sourceIds</code> parameter is ignored.</td>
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

This type of object is only returned if the **deprecated** `type=Consumption` parameter is provided. The following additional properties will be returned:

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

This type of object is only returned if the **deprecated** `type=Power` parameter is provided. The following additional properties will be returned:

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

### General node datum response object

The `samples` object properties `a`, `i`, and `s` will have their values directly returned on the response object.
The `t` array will be returned as a `tags` property. For example:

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

# Price location lookup

Price data is associated with a unique _price location_, so many SolarNodes can share the same data. This method allows you to look up the unique ID for a price location based on its name and other attributes.

This method supports [paged query parameters](SolarQuery-API-global-objects#paged-query-parameters).

## Request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/location/price</td>
	</tr>
	<tr>
		<th><code>id</code></th>
		<td>A specific unique ID for the location.</td>
	</tr>
	<tr>
		<th><code>currency</code></th>
		<td>The currency code to look up.</td>
	</tr>
	<tr>
		<th><code>sourceName</code></th>
		<td>A name for the <em>price source</em> associated with the price location. A source is an entity providing one or more price locations, e.g. a utility that offers many different price schemes.</td>
	</tr>
	<tr>
		<th><code>location.name</code></th>
		<td>A name for the <em>price location</em>.</td>
	</tr>
	<tr>
		<th><code>location.timeZoneId</code></th>
		<td>A time zone name for the price location, e.g. <code>Pacific/Auckland</code>.</td>
	</tr>
</table>

### Request sort parameters

This method supports the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters) keys:

 * `currency`
 * `sourceName`
 * `location.name`
 * `location.timeZoneId`

## Example response

```json
{
  "success": true,
  "data": {
    "results": [
      {
        "id": 2502287,
        "currency": "NZD",
        "unit": "MWh",
        "timeZoneId": "Pacific/Auckland",
        "locationName": "HAY2201",
        "sourceName": "electricityinfo.co.nz"
      },
      {
        "id": 2964749,
        "currency": "NZD",
        "unit": "MWh",
        "timeZoneId": "Pacific/Auckland",
        "locationName": "OTA2201",
        "sourceName": "electricityinfo.co.nz"
      },
      {
        "id": 2502286,
        "currency": "--",
        "unit": "--",
        "timeZoneId": "GMT",
        "locationName": "Unknown",
        "sourceName": "Unknown"
      }
    ],
    "totalResults": 3,
    "startingOffset": 0,
    "returnedResultCount": 3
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
		<th><code>sourceName</code></th>
		<td>string</td>
		<td>The name of the price source.</td>
	</tr>
	<tr>
		<th><code>locationName</code></th>
		<td>string</td>
		<td>The name of the price location.</td>
	</tr>
	<tr>
		<th><code>currency</code></th>
		<td>string</td>
		<td>The currency code for this price location.</td>
	</tr>
	<tr>
		<th><code>unit</code></th>
		<td>string</td>
		<td>The currency unit that price data is collected with for this location.</td>
	</tr>
</table>


# Weather location lookup

Weather data is associated with a unique _weather location_, so many SolarNodes can share the same data. This method allows you to look up the unique ID for a weather location based on its name and other attributes.

This method supports [paged query parameters](SolarQuery-API-global-objects#paged-query-parameters).

## Request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/location/weather</td>
	</tr>
	<tr>
		<th><code>id</code></th>
		<td>A specific unique ID for the location.</td>
	</tr>
	<tr>
		<th><code>sourceName</code></th>
		<td>A name for the <em>weather source</em> associated with the weather location. A source is an entity providing one or more weather locations, e.g. a weather service that offers weather details for many different locations.</td>
	</tr>
	<tr>
		<th><code>location.name</code></th>
		<td>A name for the <em>weather location</em>.</td>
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

 * `sourceName`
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
        "location": {
          "id": 301025,
          "created": "2009-09-14 00:48:03.014Z",
          "name": "Auckland",
          "country": "NZ",
          "region": "Auckland",
          "timeZoneId": "Pacific/Auckland"
        },
        "sourceData": "NZXX0003",
        "sourceName": "weather.com",
        "locationName": "Auckland"
      },
      {
        "id": 301026,
        "created": "2009-09-14 00:48:03.014Z",
        "location": {
          "id": 301026,
          "created": "2009-09-14 00:48:03.014Z",
          "name": "Wellington",
          "country": "NZ",
          "region": "Wellington",
          "timeZoneId": "Pacific/Auckland"
        },
        "sourceData": "NZXX0049",
        "sourceName": "weather.com",
        "locationName": "Wellington"
      },
      {
        "id": 4298974,
        "created": "2011-10-19 02:56:15.350Z",
        "location": {
          "id": 301026,
          "created": "2009-09-14 00:48:03.014Z",
          "name": "Wellington",
          "country": "NZ",
          "region": "Wellington",
          "timeZoneId": "Pacific/Auckland"
        },
        "sourceData": "Wellington",
        "sourceName": "NZ MetService",
        "locationName": "Wellington"
      }
    ],
    "totalResults": 3,
    "startingOffset": 0,
    "returnedResultCount": 3
  }
}
```

## Response object

The response contains a [paged results object](SolarQuery-API-global-objects#paged-results-object) with an array of location objects. All location objects contain the following properties:

<table>
	<tr>
		<th><code>id</code></th>
		<td>number</td>
		<td>The unique ID of the weather location.</td>
	</tr>
	<tr>
		<th><code>sourceData</code></th>
		<td>string</td>
		<td>Some source-specific information.</td>
	</tr>
	<tr>
		<th><code>sourceName</code></th>
		<td>string</td>
		<td>A name for the <em>weather source</em> associated with the weather location. A source is an entity providing one or more weather locations, e.g. a weather service that offers weather details for many different locations.</td>
	</tr>
	<tr>
		<th><code>locationName</code></th>
		<td>string</td>
		<td>The name of the weather location.</td>
	</tr>
	<tr>
		<th><code>location</code></th>
		<td>object</td>
		<td>The base location details, see below.</td>
	</tr>
</table>

### Location response object

Each `location` object contains the following properties:

<table>
	<tr>
		<th><code>id</code></th>
		<td>number</td>
		<td>The unique ID of the location.</td>
	</tr>
	<tr>
		<th><code>name</code></th>
		<td>string</td>
		<td>The name of the location.</td>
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

This method returns non-aggregated datum values.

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
		<td>An inclusive starting date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns. The date must be provided in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>endDate</code></th>
		<td>An <b>exclusive</b> ending date to use in the query, in <code>YYYY-MM-dd</code> or <code>YYYY-MM-ddTHH:mm</code> patterns. The date must be provided in the UTC time zone.</td>
	</tr>
</table>

## General node datum

General node datum queries support the following additional request parameters:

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
		<td>The ID of a single source.</td>
	</tr>
	<tr>
		<th><code>sourceIds</code></th>
		<td>A list of source IDs to restrict the results to. This parameter may be provided 
		multiple times to filter the results to multiple source IDs. If omitted, data for all available sources will be returned.</td>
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
</table>

The `samples` object properties `a`, `i`, and `s` will have their values directly returned on the response object.
The `t` array will be returned as a `tags` property. For example:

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

Consumption queries support the following additional request parameters:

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

Power queries support the following additional request parameters:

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

## Day/Weather datum

Day and weather queries support the following additional request parameters:

<table>
	<tr>
		<th><code>locationId</code></th>
		<td>The ID of the weather location.</td>
	</tr>
	<tr>
		<th><code>location.name</code></th>
		<td>A name for the <em>weather location</em>.</td>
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
</table>

Day and weather queries support the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters) keys:

 * `locationId`
 * `infoDate`
 * `location.name`
 * `location.country`
 * `location.region`
 * `location.stateOrProvince`
 * `location.postalCode`

### Example day response

```json
{
    "success": true,
    "data": {
        "results": [{
            "id": 9722620,
            "created": "2012-10-09 13:15:00.073Z",
            "locationId": 4298974,
            "day": "2012-10-10",
            "sunrise": "06:40",
            "sunset": "19:37",
            "temperatureHighCelsius": 14.7,
            "temperatureLowCelsius": 10.8,
            "skyConditions": "Few showers",
            "condition": "ShowersScattered"
        }],
        "totalResults": 133,
        "startingOffset": 0,
        "returnedResultCount": 1
    }
}
```

### Example weather response

```json
{
    "success": true,
    "data": {
        "results": [{
            "id": 9734072,
            "created": "2012-10-10 10:30:00.279Z",
            "locationId": 4298974,
            "infoDate": "2012-10-10 10:28:00.000Z",
            "skyConditions": "Fine",
            "temperatureCelsius": 11.4,
            "humidity": 78,
            "barometricPressure": 1009,
            "condition": "Clear"
        }],
        "totalResults": 9067,
        "startingOffset": 0,
        "returnedResultCount": 1
    }
}
```

### Day response object

A day object contains the following properties:

<table>
	<tr>
		<th><code>id</code></th>
		<td>number</td>
		<td>The unique ID of the datum.</td>
	</tr>
	<tr>
		<th><code>locationId</code></th>
		<td>number</td>
		<td>The ID of the weather location associated with this datum.</td>
	</tr>
	<tr>
		<th><code>day</code></th>
		<td>string</td>
		<td>The date of the datum, in <code>YYYY-MM-DD</code> format, in the local time zone of the datum's location.</td>
	</tr>
	<tr>
		<th><code>sunrise</code></th>
		<td>string</td>
		<td>The time of sunrise, in <code>HH:mm</code> format, in the local time zone of the datum's location.</td>
	</tr>
	<tr>
		<th><code>sunset</code></th>
		<td>string</td>
		<td>The time of sunset, in <code>HH:mm</code> format, in the local time zone of the datum's location.</td>
	</tr>
	<tr>
		<th><code>temperatureHighCelsius</code></th>
		<td>number</td>
		<td>The recorded high temperature for the weather location associated with this datum. This value will change during the day while weather data is collected.</td>
	</tr>
	<tr>
		<th><code>temperatureLowCelsius</code></th>
		<td>number</td>
		<td>The recorded low temperature for the weather location associated with this datum. This value will change during the day while weather data is collected.</td>
	</tr>
	<tr>
		<th><code>condition</code></th>
		<td>string</td>
		<td>The average <a href="SolarQuery-API-enumerated-types#weather-conditions">weather condition</a> value for the weather location associated with this datum. This value will change during the day while weather data is collected.</td>
	</tr>
</table>

### Weather response object

A weather object contains the following properties:

<table>
	<tr>
		<th><code>id</code></th>
		<td>number</td>
		<td>The unique ID of the datum.</td>
	</tr>
	<tr>
		<th><code>locationId</code></th>
		<td>number</td>
		<td>The ID of the weather location associated with this datum.</td>
	</tr>
	<tr>
		<th><code>infoDate</code></th>
		<td>string</td>
		<td>The date of the datum, in <code>YYYY-MM-DD HH:mm:ss.SSSZ</code> format, in the UTC time zone.</td>
	</tr>
	<tr>
		<th><code>condition</code></th>
		<td>string</td>
		<td>The <a href="SolarQuery-API-enumerated-types#weather-conditions">weather condition</a> value.</td>
	</tr>
	<tr>
		<th><code>temperatureCelsius</code></th>
		<td>number</td>
		<td>The air temperature.</td>
	</tr>
	<tr>
		<th><code>humidity</code></th>
		<td>number</td>
		<td>The relative humidity, as an integer percentage from 0-100.</td>
	</tr>
	<tr>
		<th><code>barometricPressure</code></th>
		<td>number</td>
		<td>The barometric pressure, in millibars.</td>
	</tr>
</table>

# Aggregated list datum query

This method returns aggregated datum values. This is not a stand-alone endpoint, but rather the same [/list](SolarQuery-API#raw-datum-query) endpoint that returns aggregated results with the `aggregation` parameter is specified. See the documentation for that endpoint for more details.

## Aggregation parameters

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/{pub,sec}/datum/list</td>
	</tr>
	<tr>
		<th><code>aggregation</code></th>
		<td>The <a href="SolarQuery-API-enumerated-types#aggregation-types">aggregation type</a>. Not all types are supported for all data types.</td>
	</tr>
</table>
