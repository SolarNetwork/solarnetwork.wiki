The SolarQuery Stream API provides methods to query the data collected by SolarNodes, in an
efficient datum stream format. The methods in this API do not limit the number of returned results
by default, so your client must be prepared to handle potentially large results. As with the
[SolarQuery API](SolarQuery-API), the methods are offered under both `/pub` and `/sec` paths.

# Response formats

The SolarQuery Stream API supports different response data formats, which are based on the `Accept`
HTTP header used in the request. The supported `Accept` header values are:

 * `application/cbor` - [CBOR](https://en.wikipedia.org/wiki/CBOR)
 * `application/json` - [JSON](https://en.wikipedia.org/wiki/JSON)
 * `text/csv` - [CSV](https://en.wikipedia.org/wiki/Comma-separated_values)

In addition the responses can be compressed with the `gzip` compressor by adding an
`Accept-Encoding: gzip` HTTP header to the request.

# Endpoints

| Verb | Endpoint | Description |
|------|----------|-------------|
| `GET` | [`/datum/stream/datum`](#datum-stream-datum-list) | Query raw or aggregate data by time, node, source, or stream. |
| `GET` | [`/datum/stream/reading`](#datum-stream-reading-list) | Query for data at specific dates or the difference between two dates. |


# JavaScript SDK

The [solarnetwork-api-core][solarnetwork-api-core-js] package provides support for working with the
[datum stream metadata](SolarNet-API-global-objects#datum-stream-metadata) and
[datum stream datum](SolarQuery-API-global-objects#datum-stream-datum) returned by the SolarQuery
Stream API endpoints. For example:

 * The [DatumStreamMetadataRegistry][DatumStreamMetadataRegistry] class helps you parse the `meta`
   array of [datum stream metadata](SolarNet-API-global-objects#datum-stream-metadata) into a
   mapping of [DatumStreamMetadata][DatumStreamMetadata] objects so you can work with the stream's
   time zone and property names. See the
   [`fromJsonEncoding()`](https://solarnetwork.github.io/docs/api/js/solarnetwork-api-core/1.0.0/module-util-DatumStreamMetadataRegistry.html#.fromJsonEncoding__anchor)
   and [`fromJsonObject()`](https://solarnetwork.github.io/docs/api/js/solarnetwork-api-core/1.0.0/module-util-DatumStreamMetadataRegistry.html#.fromJsonObject__anchor) methods,
   and this [example unit test](https://github.com/SolarNetwork/sn-api-core-js/blob/1.0.0/test/util/datumStreamMetadataRegistryTests.js#L104-L112)
   for starting points.
 * The [datumForStreamData(data, meta)](https://solarnetwork.github.io/docs/api/js/solarnetwork-api-core/1.0.0/module-util.html#~streamDatumForData__anchor)
   function can decode a datum stream datum array object into a [Datum][Datum] or
   [AggregateDatum][AggregateDatum] object. See examples in the unit tests
   [here](https://github.com/SolarNetwork/sn-api-core-js/blob/1.0.0/test/util/streamDatumUtilsTests.js#L57)
   and [here](https://github.com/SolarNetwork/sn-api-core-js/blob/1.0.0/test/util/streamDatumUtilsTests.js#L103-L114) for starting points.
 * The [Datum][Datum] and [AggregateDatum][AggregateDatum] objects support a
   [`toObject()`](https://solarnetwork.github.io/docs/api/js/solarnetwork-api-core/1.0.0/module-domain-StreamDatumMetadataMixin.html#toObject__anchor)
   method that turn them into plain “generic datum” objects like what is returned from the
   non-stream APIs. See examples in the unit tests
   [here](https://github.com/SolarNetwork/sn-api-core-js/blob/1.0.0/test/domain/streamDatumMetadataMixinTests.js#L54-L73)
   and [here](https://github.com/SolarNetwork/sn-api-core-js/blob/1.0.0/test/domain/streamDatumMetadataMixinTests.js#L90-L116).


# Datum stream datum list

This method returns datum stream values, either raw data or aggregated if the `aggregation`
parameter is provided.

This method supports [paged query
parameters](SolarQuery-API-global-objects#paged-query-parameters).

| GET | `/solarquery/api/v1/{pub,sec}/datum/stream/datum` |
| :-- | :-- |
| `localStartDate` | An **inclusive** starting date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date will be interpreted in the time zone of the node associated with each datum. |
| `localEndDate` | An **exclusive** ending date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date will be interpreted in the time zone of the node associated with each datum. |
| `startDate` | An **inclusive** starting date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date must be provided in the UTC time zone. |
| `endDate` | An **exclusive** ending date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date must be provided in the UTC time zone. |
| `mostRecent` | If `true` then no date range is required, and the most recently posted datum for all matching nodes/sources will be returned. This can also be combined with the `aggregation` parameter to return the most recent calculated aggregate values instead of raw datum (only the `Hour`, `Day`, and `Month` types are supported). Date parameters _may_ be included to restrict the results to the most recently available datum _within the given date range_. If no `startDate` or `localStartDate` is given, an implicit `startDate` **90 days** before the query execution date is assumed, so only sources that have posted within the past 90 days are returned. |
| `aggregation` | An optional [aggregation type](SolarQuery-API-enumerated-types#aggregation-types). If not provided, then non-aggregated data will be returned. The `Minute` type is not supported. See the [SolarNet aggregation](SolarNet-aggregation) guide for more info. :warning: Note some aggregation levels enforce [time range limits](#datum-stream-datum-list-aggregate-time-range-limits). |
| `partialAggregation` | An optional [aggregation type](SolarQuery-API-enumerated-types#aggregation-types) for partial aggregation results to be included. See the [partial aggregation](SolarNet-aggregation#list-partial-aggregation) guide for more info. |
| `nodeId` | The ID of a single node. |
| `nodeIds` | A comma-delimited list of node IDs. This parameter may be also provided multiple times. |
| `sourceId` | The ID of a single source to restrict the results to. A [wildcard pattern](SolarNet-API-global-objects#wildcard-patterns) can be used to restrict the results to only source IDs that match the pattern. Also, read more about how [source IDs resolve](SolarQuery-API-global-objects#source-id-resolving) with [security policy](SolarNet-API-global-objects#security-policy) restrictions. |
| `sourceIds` | A comma-delimited list of source IDs to restrict the results to. This parameter may also be provided multiple times. |
| `propertyName` | A single property name to limit the output to. See `propertyNames` for more info. |
| `propertyNames` | A comma-delimited list of property names to limit the output to. This can be uesd to reduce the amount of data returned if you only need a subset of the available properties in the matching datum. If not provided all available properties will be returned. This parameter may also be provided multiple times. |
| `streamId` | The ID of a single stream to restrict the results to. |
| `streamIds` | A comma-delimited list of stream IDs to restrict the results to. This parameter may also be provided multiple times. |
| `includeStreamAliases` | If `true` then stream/node/source ID criteria can match [datum stream alias](SolarNet-API-global-objects#datum-stream-alias) values. Otherwise only non-alias values will be considered. |
| `combiningType` | An optional [combining type](SolarQuery-API-enumerated-types#combining-types) to combine aggregate results into virtual ones. Specifying a type here requires some combination of `nodeIdMaps` and `sourceIdMaps` parameters also be provided, and an `aggregation`. See [Virtual IDs](SolarQuery-API-global-objects#virtual-id-queries) for more information. |
| `nodeIdMaps` | Return combined node IDs as virtual node IDs using the specified `combiningType`. The format of this parameter is `VID:IDLIST` where `VID` is a virtual node ID (integer) and `IDLIST` is a comma-delimited list of real node IDs. Multiple virtual IDs can be assigned by providing multiple `nodeIdMaps` query parameters. See [Virtual IDs](SolarQuery-API-global-objects#virtual-id-queries) for more information. |
| `sourceIdMaps` | Return combined source IDs as virtual source IDs using the specified `combiningType`. The format of this parameter is `VID:IDLIST` where `VID` is a virtual source ID and `IDLIST` is a comma-delimited list of real source IDs. Multiple virtual IDs can be assigned by providing multiple `sourceIdMaps` query parameters. See [Virtual IDs](SolarQuery-API-global-objects#virtual-id-queries) for more information. |

**Notes:**

 * Use **either** the `local*Date` or `*Date` parameters; do not mix the two styles. For example,
   providing `localStartDate` and `endDate` parameters is not supported.
 * Virtual IDs require an `aggregation`: a `combiningType` without one returns a `422` error.

## Datum stream datum list aggregate time range limits

Some aggregates enforce time range limits, and will return a `422` error if exceeded:

| Query aggregate | Limit |
|:----------------|:------|
| `*Minute` | 840 hours (5 weeks) |

## Datum stream datum list sorting

Datum stream list queries support the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters)
keys:

 * `created`
 * `node`
 * `source`
 * `stream`
 * `time`

The default sort order, if none provided, is (`stream`, `created`), both in ascending order.

> :bulb: Sorting can be an expensive operation and slow your query down. The best-performing sort
> is by `stream` then `created`.

## Datum stream datum list response

The response contains a [general response object](SolarNet-API-global-objects#general-response) with
the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `meta`   | object | An array of [datum stream metadata](SolarNet-API-global-objects#datum-stream-metadata), one element for every stream returned in the result data. |
| `data`   | array  | An array of [datum stream datum](SolarQuery-API-global-objects#datum-stream-datum) arrays for each datum matching the request criteria. |

An example response object for a **non-aggregate query** looks like this (see
[datum stream datum](SolarQuery-API-global-objects#datum-stream-datum) for more
detailed information):

```json
{
  "success" : true,
  "meta": [
    {
      "streamId": "7714f762-2361-4ec2-98ab-7e96807b32a6",
      "zone": "Pacific/Auckland",
      "kind": "n",
      "objectId": 123,
      "sourceId": "/power/1",
      "i": [
        "watts",
        "current",
        "voltage",
        "frequency"
      ],
      "a": [
        "wattHours"
      ]
    }
  ],
  "data": [
    [
      0,
      1650667326308,
      12326,
      null,
      230.19719,
      50.19501,
      6472722
    ]
  ]
}
```

That same example as CSV looks like this:

```csv
ts,streamId,objectId,sourceID,watts,current,voltage,frequency,wattHours,tags
2022-04-22T22:42:06.308Z,7714f762-2361-4ec2-98ab-7e96807b32a6,123,/power/1,12326,,230.19719,50.19501,6472722,
```

An example JSON response object for an **aggregate query** looks like this (see
[datum stream aggregate](SolarQuery-API-global-objects#datum-stream-aggregate) for more
detailed information):

```json
{
  "success" : true,
  "meta": [
    {
      "streamId": "7714f762-2361-4ec2-98ab-7e96807b32a6",
      "zone": "Pacific/Auckland",
      "kind": "n",
      "objectId": 123,
      "sourceId": "/power/1",
      "i": [
        "watts",
        "current",
        "voltage",
        "frequency"
      ],
      "a": [
        "wattHours"
      ]
    }
  ],
  "data": [
    [
      0,
      [
        1650667326308,
        null
      ],
      [
        12326,
        600,
        8290,
        14222
      ],
      null,
      [
        230.19719,
        600,
        228.2922,
        233.12324
      ],
      [
        50.19501,
        600,
        49.94322,
        50.20012
      ],
      [
        6472722,
        2819093834849,
        2819100307571
      ]
    ]
  ]
}
```

That same example as CSV looks like this:

```csv
ts_start,ts_end,streamId,objectId,sourceID,watts,watts_count,watts_min,watts_max,current,current_count,current_min,current_max,voltage,voltage_count,voltage_min,voltage_max,frequency,frequency_count,frequency_min,frequency_max,wattHours,wattHours_start,wattHours_end,tags
2022-04-22T22:42:06.308Z,,7714f762-2361-4ec2-98ab-7e96807b32a6,123,/power/1,12326,600,8290,14222,,,,,230.19719,600,228.2922,233.12324,50.19501,600,49.94322,50.20012,6472722,2819093834849,2819100307571,
```


# Datum stream reading list

This method returns datum stream reading values, either raw data or aggregated if the `aggregation`
parameter is provided.

This method supports [paged query
parameters](SolarQuery-API-global-objects#paged-query-parameters).

| GET | `/solarquery/api/v1/{pub,sec}/datum/stream/reading` |
| :-- | :-- |
| `readingType` | The type of reading to perform. See [Datum reading types](SolarQuery-API-enumerated-types#datum-reading-types) for possible values. |
| `localStartDate` | An **inclusive** starting date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date will be interpreted in the time zone of the node associated with each datum. |
| `localEndDate` | An **exclusive** ending date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date will be interpreted in the time zone of the node associated with each datum. |
| `startDate` | An **inclusive** starting date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date must be provided in the UTC time zone. |
| `endDate` | An **exclusive** ending date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date must be provided in the UTC time zone. |
| `aggregation` | An optional [aggregation type](SolarQuery-API-enumerated-types#aggregation-types). If provided, then individual aggregate results covering the time range between the start/end dates will be returned, instead of just one result for the overall range. Only `Hour`, `Day`, and `Month` values are supported. Only the `Difference` reading type is supported. See the [SolarNet aggregation](SolarNet-aggregation) guide for more info. |
| `partialAggregation` | An optional [aggregation type](SolarQuery-API-enumerated-types#aggregation-types) for partial aggregation results to be included. See the [partial aggregation](SolarNet-aggregation#list-partial-aggregation) guide for more info. |
| `nodeId` | The ID of a single node. |
| `nodeIds` | A comma-delimited list of node IDs. This parameter may be also provided multiple times. |
| `sourceId` | The ID of a single source to restrict the results to. A [wildcard pattern](SolarNet-API-global-objects#wildcard-patterns) can be used to restrict the results to only source IDs that match the pattern. Also, read more about how [source IDs resolve](SolarQuery-API-global-objects#source-id-resolving) with [security policy](SolarNet-API-global-objects#security-policy) restrictions. |
| `sourceIds` | A comma-delimited list of source IDs to restrict the results to. This parameter may also be provided multiple times. |
| `propertyName` | A single property name to limit the output to. See `propertyNames` for more info. |
| `propertyNames` | A comma-delimited list of property names to limit the output to. This can be uesd to reduce the amount of data returned if you only need a subset of the available properties in the matching datum. If not provided all available properties will be returned. This parameter may also be provided multiple times. |
| `rollupType` | If `readingType` is `Difference` and `aggregation` is also specified, this can be set to `All` to roll up the aggregate results into a single value (per stream). The effect is similar to a query where no `aggregation` was specified, but the query rolls up existing aggregate records and may be able to execute faster. |
| `rollupTypes` | A comma-delimited list of `rollupType` values. |
| `streamId` | The ID of a single stream to restrict the results to. |
| `streamIds` | A comma-delimited list of stream IDs to restrict the results to. This parameter may also be provided multiple times. |
| `tolerance` | An optional time period to restrict how far in time the query is allowed to look for matching raw datum. This period is applied to both the start and end dates. The syntax is an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Durations) period of days, weeks, months or years, such as `P1D` or `P1M`, and defaults to `P1M` (one month). A period with a time part, such as `PT12H`, is not supported. Generally the shorter the period, the faster the query can execute. |
| `includeStreamAliases` | If `true` then stream/node/source ID criteria can match [datum stream alias](SolarNet-API-global-objects#datum-stream-alias) values. Otherwise only non-alias values will be considered. |

**Notes:**

 * Use **either** the `local*Date` or `*Date` parameters; do not mix the two styles. For
   example, providing `localStartDate` and `endDate` parameters is not supported.
 * When `aggregation` is provided, results for the specified aggregation are returned. For example,
   if the date range is specified as `2000-01-01` to `2001-01-01` and `Month` aggregation is used,
   12 results will be returned _per stream_, one for each month. Each month's results shows the
   reading values for just that month.
 * If no datum exists before a given start date, either because there simply isn't any
   data or there isn't any data within the `tolerance` range of the start date, the queries will
   include the first available datum _within_ the given start/end dates. This can happen if datum are
   posted infrequently or at the very start of a datum stream, for example when querying for datum in
   the month the stream started and the stream starts in the middle of the month.

### Datum stream reading list sorting

Datum stream reading queries support the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters)
keys:

 * `created`
 * `node`
 * `source`
 * `stream`
 * `time`

The default sort order, if none provided, is (`stream`, `created`), both in ascending order.

> :bulb: Sorting can be an expensive operation and slow your query down. The best-performing sort
> is by `stream` then `created`.

## Datum stream reading list response

The response contains a [general response object](SolarNet-API-global-objects#general-response) with
the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `meta`   | object | An array of [datum stream metadata](SolarNet-API-global-objects#datum-stream-metadata), one element for every stream returned in the result data. |
| `data`   | array  | An array of either [datum stream datum](SolarQuery-API-global-objects#datum-stream-datum) **or** [datum stream aggregate](SolarQuery-API-global-objects#datum-stream-aggregate) arrays for each datum matching the request criteria. |

The `CalculatedAt` reading type will return [datum stream datum](SolarQuery-API-global-objects#datum-stream-datum) while
all other types will return [datum stream aggregate](SolarQuery-API-global-objects#datum-stream-aggregate) results.

An example response object looks like this (see [datum stream aggregate](SolarQuery-API-global-objects#datum-stream-aggregate)
for more detailed information):

```json
{
  "success": true,
  "meta": [
    {
      "streamId": "5514f762-2361-4ec2-98ab-7e96807b3255",
      "zone": "America/New_York",
      "kind": "n",
      "objectId": 123,
      "sourceId": "/pyrometer/1",
      "i": [
        "irradiance",
        "temperature"
      ],
      "a": [
        "irradianceHours"
      ]
    }
  ],
  "data": [
    [
      0,
      [
        1650945600000,
        1651032000000
      ],
      [
        3.6,
        2,
        0,
        7.2
      ],
      [
        19.1,
        2,
        18.1,
        20.1
      ],
      [
        1.422802,
        1138.446687,
        1139.869489
      ]
    ]
  ]
}
```

That same example as CSV looks like this:

```csv
ts_start,ts_end,streamId,objectId,sourceID,irradiance,irradiance_count,irradiance_min,irradiance_max,temperature,temperature_count,temperature_min,temperature_max,irradianceHours,irradianceHours_start,irradianceHours_end,tags
2022-04-26T04:00:00Z,2022-04-27T04:00:00Z,7714f762-2361-4ec2-98ab-7e96807b32a6,123,/pyrometer/1,3.6,2, 0,7.2,19.1,2,18.1,20.1, 1.422802,1138.446687, 1139.869489,
```

[AggregateDatum]: https://solarnetwork.github.io/docs/api/js/solarnetwork-api-core/1.0.0/module-domain-AggregateDatum.html
[Datum]: https://solarnetwork.github.io/docs/api/js/solarnetwork-api-core/1.0.0/module-domain-Datum.html
[DatumStreamMetadata]: https://solarnetwork.github.io/docs/api/js/solarnetwork-api-core/1.0.0/module-domain-DatumStreamMetadata.html
[DatumStreamMetadataRegistry]: https://solarnetwork.github.io/docs/api/js/solarnetwork-api-core/1.0.0/module-util-DatumStreamMetadataRegistry.html
[solarnetwork-api-core-js]: https://www.npmjs.com/package/solarnetwork-api-core
