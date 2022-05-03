The SolarQuery Stream API provides methods to query the data collected by SolarNodes, in an 
efficient datum stream format.

# Response formats

The SolarQuery Stream API supports different response data formats, which are based on the `Accept`
HTTP header used in the request. The supported `Accept` header values are:

 * `application/cbor` - [CBOR](https://en.wikipedia.org/wiki/CBOR)
 * `application/json` - [JSON](https://en.wikipedia.org/wiki/JSON)

In addition the responses can be compressed with the `gzip` compressor by adding an
`Accept-Encoding: gzip` HTTP header to the request.

# Endpoints

| Verb | Endpoint | Description |
|------|----------|-------------|
| `GET` | [`/datum/stream/datum`](#datum-stream-datum-list) | Query raw or aggregate data by time, node, source, or stream. |
| `GET` | [`/datum/stream/reading`](#datum-stream-reading-list) | Query for data at specific dates or the difference between two dates. |

# Datum stream datum list

This method returns datum stream values, either raw data or aggregated if the `aggregation` parameter is provided.

| GET | `/solarquery/api/v1/sec/datum/stream/datum` |
| :-- | :-- |
| `localStartDate` | An **inclusive** starting date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date will be interpreted in the time zone of the node associated with each datum. |
| `localEndDate` | An **exclusive** ending date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date will be interpreted in the time zone of the node associated with each datum. |
| `startDate` | An **inclusive** starting date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date must be provided in the UTC time zone. |
| `endDate` | An **exclusive** ending date to use in the query, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date must be provided in the UTC time zone. |
| `mostRecent` | If `true` then no date range is required, and the most recently posted datum for all matching nodes/sources will be returned. This can also be combined with the `aggregation` parameter to return the most recent calculated aggregate values instead of raw datum (only the `Hour`, `Day`, and `Month` types are supported). Date parameters _may_ be included to restrict the results to the most recently available datum _within the given date range_. |
| `aggregation` | An optional [aggregation type](SolarQuery-API-enumerated-types#aggregation-types). If not provided, then non-aggregated data will be returned. See the [SolarNet aggregation](SolarNet-aggregation) guide for more info. :warning: Note the `*Minute` types enforce a maximum date range of **5 weeks**. |
| `partialAggregation` | An optional [aggregation type](SolarQuery-API-enumerated-types#aggregation-types) for partial aggregation results to be included. See the [partial aggregation](SolarNet-aggregation#list-partial-aggregation) guide for more info. |
| `nodeId` | The ID of a single node. |
| `nodeIds` | A comma-delimited list of node IDs. This parameter may be also provided multiple times. |
| `sourceId` | The ID of a single source to restrict the results to. A [wildcard pattern](SolarNet-API-global-objects#wildcard-patterns) can be used to restrict the results to only source IDs that match the pattern. |
| `sourceIds` | A comma-delimited list of source IDs to restrict the results to. This parameter may also be provided multiple times. |
| `streamId` | The ID of a single stream to restrict the results to. |
| `streamIds` | A comma-delimited list of stream IDs to restrict the results to. This parameter may also be provided multiple times. |
| `combiningType` | An optional [combining type](SolarQuery-API-enumerated-types#combining-types) to combine raw results into virtual ones. Specifying a  type here requires some combintation of `nodeIdMaps` and `sourceIdMaps` parameters also be provided. See [Virtual IDs](SolarQuery-API-global-objects#virtual-id-queries) for more information. |
| `nodeIdMaps` | Return combined node IDs as virtual node IDs using the specified `combiningType`. The format of this parameter is `VID:IDLIST` where `VID` is a virtual node ID (integer) and `IDLIST` is a comma-delimited list of real node IDs. Multiple virtual IDs can be assigned by providing multiple `nodeIdMaps` query parameters. See [Virtual IDs](SolarQuery-API-global-objects#virtual-id-queries) for more information. |
| `sourceIdMaps` | Return combined source IDs as virtual source IDs using the specified `combiningType`. The format of this parameter is `VID:IDLIST` where `VID` is a virtual source ID and `IDLIST` is a comma-delimited list of real source IDs.  Multiple virtual IDs can be assigned by providing multiple `sourceIdMaps` query parameters. This parameter **requires** the `withoutTotalResultsCount` also be set to `true`. See [Virtual IDs](SolarQuery-API-global-objects#virtual-id-queries) for more information. |

Datum list queries support the following [sort query parameter](SolarQuery-API-global-objects#sort-query-parameters)
keys:

 * `created`
 * `node`
 * `source`

**Notes:**

 * Use **either** the `local*Date` or `*Date` parameters; do not mix the two styles. For example, 
   providing `localStartDate` and `endDate` parameters is not supported.

## Datum stream datum list response

The response contains a [general response object](SolarNet-API-global-objects#general-response) with
a `data` object containing the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `meta`   | object | An array of [datum stream metadata](SolarNet-API-global-objects#datum-stream-metadata), one element for every stream returned in the result data. |
| `data`   | array  | An array of [datum stream data](#datum-stream-datum-data) arrays for each datum matching the request criteria. |

An example response object looks like this (see [datum stream datum data](#datum-stream-datum-data)
for more detailed information):

```json
{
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

## Datum stream datum data

Each datum that matches the request criteria is represented as an array with 

 * A reference to the [datum stream metadata](SolarNet-API-global-objects#datum-stream-metadata)
   associated with this datum. The metadata defines the property names and their order within 
   the datum array, as well as the node/location/source/stream IDs associated with the datum stream
 * Datum timestamp
 * Instantaneous datum properties, as individual array elements
 * Accumulating datum properties, as individual array elements
 * Status datum properties, as individual array elements
 * Tags, as individual array elements
 
More formally, the datum data array structure looks like this:

| Index | Type | Description |
|:------|:-----|:------------|
| 0     | integer | The 0-based index in the `meta` array of the [datum stream metadata](SolarNet-API-global-objects#datum-stream-metadata) associated with this datum. |
| 1     | integer | The datum timestamp, in millisecond epoch format. |
| 2..x                          | decimal | The instantaneous datum property values, ordered by the `meta.i` array of the associated [datum stream metadata](SolarNet-API-global-objects#datum-stream-metadata). |
| (2+`iLen`)..`x`               | decimal | The accumulating datum property values, ordered by the `meta.a` array of the associated [datum stream metadata](SolarNet-API-global-objects#datum-stream-metadata). |
| (2+`iLen`+`aLen`)..`x`        | string  | The status datum property values, ordered by the `meta.s` array of the associated [datum stream metadata](SolarNet-API-global-objects#datum-stream-metadata). |
| (2+`iLen`+`aLen`+`sLen`)..`x` | string  | The tag values, if any tags available. |

The `iLen`, `aLen`, and `sLen` variables represent the number of instantaneous, accumulating, and
status datum properties (respectively) included in the metadata associated with the datum. `null`
will be inserted for any property defined in the metadata that the datum does not have.

Take the example datum data array shown previously:

```json
[
      0,
      1650667326308,
      12326,
      null,
      230.19719,
      50.19501,
      6472722
]
```

The elements of the array represent:

| Index | Value | Description |
|:------|:------|:------------|
| 0     | `0`   | the first [datum stream metadata](SolarNet-API-global-objects#datum-stream-metadata) returned in the `meta` array, i.e. stream `7714f762-2361-4ec2-98ab-7e96807b32a6` |
| 1     | `1650667326308` | the timestamp in millisecond epoch form, i.e. Saturday, April 23, 2022 10:42:06.308 AM in the `Pacific/Auckland` time zone given in the stream metadata. |
| 2     | `12326` | the `watts` instantaneous property |
| 3     | `null`  | the `current` instantaneous property (missing in datum) |
| 4     | `230.19719` | the `voltage` instantaneous property |
| 5     | `50.19501`  | the `frequency` instantaneous property |
| 6     | `6472722`   | the `wattHours` instantaneous property |

# Datum stream reading list

TODO
