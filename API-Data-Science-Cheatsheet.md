# SolarNetwork API Data Science Cheatsheet

This page is a brief reference guide targeted for data science consumers of the SolarNetwork API.
That is to say, people who are mostly interested in downloading large sets of data from SolarNetwork.

## SolarNetwork TL;DR

SolarNetwork is composed of two main systems:

 1. **SolarNode** — the IoT "edge" computer collecting data from physical devices; data is organized into **datum streams** (see next section); often referred to as simply "node"
 2. **SolarNet** — the cloud-based data repository that nodes post data to, and where APIs are available for querying the data

 ### SolarNetwork data model

 At its core SolarNetwork uses a general and flexible time-based data model. The smallest unit of information
 is known as a **datum**, which is composed of a _timestamp_ (when the data was collected), a _unique stream ID_, and any number of key/value pairs known as _properties_. A _property_ could be any measured value, like _watts: 1234_.

A **datum stream** is just a collection of **datum** with the same **stream ID** over time. You could visualize a datum stream with a stream ID of `abc-1234-def-456` like this:

```
+------------------+    +------------------+    +------------------+
| abc-1234-def-456 |    | abc-1234-def-456 |    | abc-1234-def-456 |
| 2024-11-05 15:01 |    | 2024-11-05 15:02 |    | 2024-11-05 15:03 |
+------------------| -- +------------------| -- +------------------| ...
| watts: 1234      |    | watts: 987       |    | watts: 2345      |
| frequency: 49.9  |    | frequency: 50.0  |    | frequency: 50.1  |
| status: ok       |    | status: ok       |    | status: ok       |
+------------------+    +------------------+    +------------------+
```

:point_up: Each box in the diagram represents a **datum**. The boxes together represent a **datum stream**.


 #### Stream ID == Node + Source ID

A **stream ID** is a randomly-assigned and difficult to remember value, so SolarNetwork lets you work with
a friendly pair of identifiers: a **node ID** and **source ID** combination. A **node ID** is a simple number, assigned to all SolarNodes when they are joined to SolarNetwork. A **source ID** is just some text assigned by a human managing a node. It can take any form, but SolarNetwork by convention uses a path-like format with `/` delimiters, like a URL, to help convey meaning, for example `site1/building2/floor3/inverter1`.

The point is that most APIs accept node and source IDs as query parameters, so you do not have to remember stream ID values. The previous diagram could equally represent the same datum stream using node and source ID values, for example node ID `12345` and source ID `s1/b2/f3/inv1` like this:

```
+------------------+    +------------------+    +------------------+
| 12345            |    | 12345            |    | 12345            |
| s1/b2/f3/inv1    |    | s1/b2/f3/inv1    |    | s1/b2/f3/inv1    |
| 2024-11-05 15:01 |    | 2024-11-05 15:02 |    | 2024-11-05 15:03 |
+------------------| -- +------------------| -- +------------------| ...
| watts: 1234      |    | watts: 987       |    | watts: 2345      |
| frequency: 49.9  |    | frequency: 50.0  |    | frequency: 50.1  |
| status: ok       |    | status: ok       |    | status: ok       |
+------------------+    +------------------+    +------------------+
```

#### Standard properties

Although SolarNetwork does not dictate what property names are used, there are some [standard names
used by convention](https://github.com/SolarNetwork/solarnetwork/wiki/SolarNet-API-global-objects#standard-property-names),
along with associated standard measurement units.

 ## API Documentation

The [SolarQuery API](https://github.com/SolarNetwork/solarnetwork/wiki/SolarQuery-API) and
[SolarQuery Stream API](https://github.com/SolarNetwork/solarnetwork/wiki/SolarQuery-Stream-API) pages cover the majority of data access API methods. These assume some basic knowledge of using web-based APIs.

## API Explorer

The [API Explorer](https://go.solarnetwork.net/dev/api/) is the easiest way to test out API queries. You can use this to download JSON or CSV data. Some useful APIs are:

| API | Description |
|:----|:------------|
| [/datum/mostRecent](https://github.com/SolarNetwork/solarnetwork/wiki/SolarQuery-API#most-recent-datum) | View recent datum for a node :bulb: Given just a node ID, this is a handy way to see what datum streams are available |
| [/datum/stream/meta/node](https://github.com/SolarNetwork/solarnetwork/wiki/SolarQuery-API#datum-stream-metadata-list) | See what properties are available for datum streams |
| [/datum/list](https://github.com/SolarNetwork/solarnetwork/wiki/SolarQuery-API#datum-list) | List datum over time, with time range limits |
| [/datum/stream/datum](https://github.com/SolarNetwork/solarnetwork/wiki/SolarQuery-Stream-API#datum-stream-datum-list) | List datum over time, no time range limits :point_left: This is the best API for large sets of CSV output |

## API date ranges

API methods that accept date range query parameters generally work with ISO 8601 local timestamps in the UTC time zone with `startDate` and `endDate` parameters. The `endDate` is **exclusive**. The time component is optional. For example:

```
# one day (UTC)
?startDate=2024-10-01&endDate=2024-10-02

# one hour (UTC)
?startDate=2024-10-01T12:00&endDate=2024-10-01T13:00
```

Instead of UTC you can work in the "node local" time zone with `localStartDate` and `localEndDate` parameters, which is often more convenient. For example:

```
# one day (node local zone)
?localStartDate=2024-10-01&localEndDate=2024-10-02

# one hour (node local zone)
?localStartDate=2024-10-01T12:00&localEndDate=2024-10-01T13:00
```


### Generating `curl` commands to download data

In API Explorer you can generate `curl` commands to download data from your command line.
This can be especially handy for downloding large data sets with the `/datum/stream/datum`
API using CSV output.

Click on the **Curl command** header in API Explorer to view a `curl` command for the
most recent API method you've invoked. You can also check the **No request** checkbox to
skip executing the request in the browser, which for large result sets can overwhelm it
and/or cause it to crash. For example:

```sh
curl -H 'Accept: text/csv' \
-H 'X-SN-Date: Mon, 04 Nov 2024 17:51:04 GMT' \
-H 'Authorization: SNWS2 Credential=11111111111111111111,SignedHeaders=host;x-sn-date,Signature=e5fdea8c1f305a9b3e537b3f2e9ada997e0402e0be0bf18e0a065e21c8149b61' \
'https://data.solarnetwork.net/solarquery/api/v1/sec/datum/stream/reading?nodeId=123&sourceIds=meter1&localStartDate=2024-01-01&localEndDate=2024-11-01&aggregation=Hour&readingType=Difference' \
>meter1-data-2024-hourly-reading.csv
```

## s10k tool

The [s10k](https://solarnetwork.github.io/sn-cli/) tool provides many handy commands you
can run from your command line, including [downloading sets of data](https://solarnetwork.github.io/sn-cli/commands/datum/list/)
and [discovering the data structure](https://solarnetwork.github.io/sn-cli/commands/datum/stream/list/). For example:

```sh
# discover the available datum streams for a given node
s10k datum stream list --node-id 101

+--------------------------------------+------+-----+---------------+------------------+---------------------------------+--------------+--------+
| Stream ID                            | Kind | ID  | Source ID     | Time Zone        | Instantaneous                   | Accumulating | Status |
+--------------------------------------+------+-----+---------------+------------------+---------------------------------+--------------+--------+
| f68e81cd-2ac3-4760-b449-16ebce64c15a | Node | 101 | switch/1      | Pacific/Auckland |                                 |              | val    |
+--------------------------------------+------+-----+---------------+------------------+---------------------------------+--------------+--------+
| 6718cc51-e5fb-43a9-a33f-344bc34916f2 | Node | 101 | power/limit   | Pacific/Auckland | v                               |              | val    |
+--------------------------------------+------+-----+---------------+------------------+---------------------------------+--------------+--------+
| cc114908-cc0f-4680-a92e-718690742ba9 | Node | 101 | gen/1         | Pacific/Auckland | current,frequency,voltage,watts | wattHours    |        |
+--------------------------------------+------+-----+---------------+------------------+---------------------------------+--------------+--------+

# download 1 month's worth of hourly data for the gen/1 stream, in CSV format
s10k datum list --display-mode csv --node-id 101 --source-id gen/1 \
  --local-dates --min-date 2025-08-01 --max-date 2025-09-01 --aggregation Hour

ts_start,ts_end,streamId,objectId,sourceId,watts,watts_count,watts_min,watts_max,current,current_count,current_min,current_max,voltage,voltage_count,voltage_min,voltage_max,frequency,frequency_count,frequency_min,frequency_max,wattHours,wattHours_start,wattHours_end,tags
2025-08-01T05:00:00Z,,03c6bd01-9241-4771-ad3c-a1d5eb06b68a,101,gen/1,2473.9038461538500000,52,1153,3518,10.7490174230769000,52,5.0912933,14.998348,230.1490155769230000,52,225.00418,234.99796,49.9755515576923000,52,49.800114,50.199997,2078.5,8186363,8225742,
2025-08-01T06:00:00Z,,03c6bd01-9241-4771-ad3c-a1d5eb06b68a,101,gen/1,2374.8166666666700000,60,1130,3501,10.3080711733333000,60,5.0031877,14.948236,230.273054,60,225.00723,234.97006,50.0040209666667000,60,49.800064,50.2,2347.3,8225742,8228086,
# ... and so on
```


## sqc tool

The [sqc](https://github.com/ecosuite/solarquant) tool created by our friends at
[Ecosuite](https://ecosuite.io/) is another handy way of downloading sets of data.

Run with a Docker volume `sqc-data` mounted on `/var/tmp` in container to save data to:

```sh
# get sqc image
docker pull ecosuite/solarquant:latest

# run sqc image, with `sqc-data` data volume
docker run --rm -it --entrypoint bash --mount src=sqc-data,dst=/var/tmp ecosuite/solarquant:latest
```

Then use the `sqc` command to download data:

```sh
# provide token credentials
sqc config authenticate sn

# view source available properties
sqc projects source meter1

┌────────┬──────────────────┬───────────────┬──────────────┬────────┐
│ source │ field            │ instantaneous │ accumulating │ status │
├────────┼──────────────────┼───────────────┼──────────────┼────────┤
│ meter1 │ watts            │ Y             │              │        │
│ meter1 │ current          │ Y             │              │        │
│ meter1 │ voltage          │ Y             │              │        │
│ meter1 │ frequency        │ Y             │              │        │
│ meter1 │ wattHours        │               │ Y            │        │
│ meter1 │ wattHoursReverse │               │ Y            │        │
└────────┴──────────────────┴───────────────┴──────────────┴────────┘

# download month of raw data
sqc datums stream \
  --source meter1 \
  --format timestamp,watts,current,voltage,frequency,wattHours \
  --start 2024-10-01 --end 2024-10-01 \
  --output /var/tmp/meter1-data-202410.csv

# download month of hourly data, with some min/max aggregates
sqc datums stream \
  --source meter1 \
  --format timestamp,watts,watts\$minimum,watts\$maximum,current,voltage,frequency,wattHours \
  --start 2024-10-01 --end 2024-10-01 \
  --aggregation Hour \
  --output /var/tmp/meter1-data-202410-hourly.csv
```

Because the file is saved into `/var/tmp`, which is the `sqc-data` Docker data volume, you can
easily copy the file to your workstation using Docker tools.

### Format millisecond Unix epoch timestamps in Excel

The `timestamp` output from `sqc datums stream` will be in the form of a millisecond-resolution Unix
epoch. Excel does not treat these values as dates, but you can create a new columnn and use a
formula like `=DATE(1970,1,1)+C2/86400000` where `C2` is a `timestamp` cell to convert the value
into an Excel date, which you can then format as needed.
