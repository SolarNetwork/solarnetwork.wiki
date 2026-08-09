The SolarUser Datum Expire API provides methods to manage datum expiration policies and submit
ad hoc datum delete tasks. Expiration policies are applied continuously by SolarNetwork, for all
active configurations. Ad-hoc delete tasks are executed just once, after submitting one.

All dates and times are represented in the Gregorian calendar system. All requests must provide a
valid user authentication token. See [SolarNet API
authentication](SolarNet-API-authentication-scheme) for information on how to use authentication
tokens.

# Endpoints

| Verb | Endpoint | Description |
|:-----|:---------|:------------|
| `GET`    | [`/user/expire/configs`](#list-expire-configurations) | List previously submitted expire configurations. |
| `POST`   | [`/user/expire/configs/data`](#store-expire-data-configuration) | Store an [expiration data configuration](#expiration-data-configuration-object). |
| `DELETE` | [`/user/expire/configs/data/{id}`](#delete-expire-data-configuration) | Delete an [expiration data configuration](#expiration-data-configuration-object). |
| `GET`    | [`/user/expire/configs/data/{id}/preview`](#preview-expire-data) | Preview the impact of applying an [expiration data configuration](#expiration-data-configuration-object). |
| `POST`   | [`/user/expire/datum-delete`](#delete-datum-preview) | Preview the impact of an ad hoc delete datum request. |
| `POST`   | [`/user/expire/datum-delete/confirm`](#delete-datum) | Submit a delete datum request. |
| `POST`   | [`/user/expire/datum-delete/ids`](#delete-datum-by-id) | Delete datum matching specific IDs. |
| `GET`    | [`/user/expire/datum-delete/jobs`](#delete-datum-jobs-list) | List datum delete jobs. |
| `GET`    | [`/user/expire/datum-delete/jobs/{id}`](#delete-datum-job-view) | View information about a specific datum delete job. |
| `GET`    | [`/user/expire/services/aggregation`](#list-aggregation-types) | List the available aggregation types. |


# Localized responses

Many endpoints return localized messages. The locale of the response is determined by the
`Accept-Language` HTTP header passed on the request. If not provided, the default locale of the
SolarNetwork service will be used.


# Expiration data configuration object

A data configuration object represents the criteria for what data should be deleted. Each object
contains the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `id`                | number  | A unique identifier assigned by SolarNetwork. |
| `created`           | string  | The date the configuration was submitted, in `YYYY-MM-dd HH:mm:ss.SSS'Z'` format, in the UTC time zone. |
| `serviceIdentifier` | string  | A unique identifier for the type of data configuration. Will always be `net.solarnetwork.central.user.expire.standard.DefaultUserExpireDataFilterService`. |
| `userId`            | number  | The ID of the user that owns the configuration. |
| `name`              | string  | A user-assigned name for the configuration. |
| `active`            | boolean | `true` when this configuration is active. |
| `expireDays`        | number  | The minimum number of days old datum must be to be deleted. |
| `datumFilter`       | object  | An [expiration datum filter object](#expiration-datum-filter-object) to select which datum to delete. |

An example expiration data object looks like the following:

```json
{
  "id": 6,
  "created": "2018-07-11 04:01:41.859Z",
  "userId": 1,
  "name": "Raw power after 2y",
  "serviceIdentifier": "net.solarnetwork.central.user.expire.standard.DefaultUserExpireDataFilterService",
  "active": false,
  "expireDays": 730,
  "datumFilter": {
    "aggregation": "None",
    "nodeIds": 123,
    "sourceIds": ["/power/*"]
  }
}
```

# Expiration datum filter object

This object represents the criteria to choose from which datum streams to delete. Each object
contains the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `aggregationKey`    | string  | The largest [aggregation](#list-aggregation-types) to include in the delete task. Matching datum with lower aggregations, up to and **including** this aggregation, will be deleted.  |
| `nodeIds`           | array\<number\>  | The list of node IDs to match. |
| `sourceIds`         | array\<string\>  | The list of source IDs to match. [Wildcard patterns](SolarNet-API-global-objects#wildcard-patterns) are supported. |

An example expiration data object looks like the following:

```json
{
  "aggregationKey": "0",
  "nodeIds": 123,
  "sourceIds": ["/power/*"]
}
```

# Datum Delete User Application Events

SolarNetwork generates some [user application
events](SolarNet-API-global-objects#user-application-event) from datum delete processing. The
possible event data properties are shown below (not all events contain all properties):

| Property | Type | Description |
|:---------|:-----|:------------|
| `config`    | object | The delete job configuration. |
| `configId` | string | The delete job configuration ID.  |
| `datumCount` | number | The number of datum deleted. |
| `percentComplete` | number | A fractional percentage of job progress, in the range `0.0 - 1.0`.


The following table lists the possible datum delete events:

| Name | Tags | Properties | Description |
|:-----|:-----|:-----------|:------------|
| Datum delete start | `datum`, `delete` | `config`, `configId` | A datum delete job has started execution. |
| Datum delete progress | `datum`, `delete`, `progress` | `configId`, `datumCount`, `percentComplete` | A datum delete job has made progress. |
| Datum delete end | `datum`, `delete` | `configId`, `datumCount` | A datum delete job has finished execution. |

# List aggregation types

List the available aggregation types for configuring in an
[expiration datum filter object](#expiration-datum-filter-object).

| GET | `/solaruser/api/v1/sec/user/expire/services/aggregation` |
| :-- | :--- |

## List aggregation types response

The response is a list of aggregation localized service objects. An example looks like this:

```json
{
  "success": true,
  "data": [
    {
      "id": "0",
      "locale": "en-NZ",
      "localizedDescription": "None",
      "localizedName": "None"
    },
    {
      "id": "h",
      "locale": "en-NZ",
      "localizedDescription": "Hour",
      "localizedName": "Hour"
    },
    {
      "id": "d",
      "locale": "en-NZ",
      "localizedDescription": "Day",
      "localizedName": "Day"
    },
    {
      "id": "M",
      "locale": "en-NZ",
      "localizedDescription": "Month",
      "localizedName": "Month"
    }
  ]
}
```

# List expire configurations

List all available expire configurations.

| GET | `/solaruser/api/v1/sec/user/expire/configs` |
| :-- | :--- |

## List expire configurations response

The response contains a list of expire configuration objects. Each configuration has the following
properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `dataConfigs` | array\<object\> | The list of available [expiration data configuration objects](#expiration-data-configuration-object). |

An example response looks like:

```json
{
  "success": true,
  "data": {
    "dataConfigs": [
      {
        "id": 6,
        "created": "2018-07-11 04:01:41.859Z",
        "userId": 1,
        "name": "All raw after 2y",
        "serviceIdentifier": "net.solarnetwork.central.user.expire.standard.DefaultUserExpireDataFilterService",
        "active": false,
        "expireDays": 730,
        "datumFilter": {
          "aggregation": "None"
        }
      },
      {
        "id": 5,
        "created": "2018-07-11 01:49:11.335Z",
        "userId": 1,
        "name": "Fleeting",
        "serviceIdentifier": "net.solarnetwork.central.user.expire.standard.DefaultUserExpireDataFilterService",
        "active": false,
        "expireDays": 7,
        "datumFilter": {
          "sourceIds": [
            "/power/switch/*"
          ],
          "aggregation": "Month"
        }
      }
    ]
  }
}
```

# Store expire data configuration

Create or update an [expiration data configuration](#expiration-data-configuration-object) to define
a datum expiration policy. The request body must be a full JSON expiration data configuration object.

| POST | `/solaruser/api/v1/sec/user/expire/configs/data` |
|:-----|:----|

# Delete expire data configuration

Delete an [expiration data configuration](#expiration-data-configuration-object).

| DELETE | `/solaruser/api/v1/sec/user/expire/configs/data/{id}` |
|:-----|:----|
| `id` | The unique ID of the configuration to delete. |

# Preview expire data

Preview the effects of applying an [expiration data configuration](#expiration-data-configuration-object).
This will show you a summary of how many datum would be deleted if the configuration were applied.

| GET | `/solaruser/api/v1/sec/user/expire/configs/data/{id}/preview` |
|:-----|:----|
| `id` | The unique ID of the configuration to preview. |

## Preview expire data response

The response is a summary object with the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `date`              | string | The date the preview was executed, in `YYYY-MM-dd HH:mm:ss.SSS'Z'` format, in the UTC time zone. |
| `datumTotalCount`   | number | The total number of datum, across all aggregation types, that would be deleted. |
| `datumCount`        | number | The number of raw datum that would be deleted. |
| `datumHourlyCount`  | number | The number of hourly aggregate datum that would be deleted. |
| `datumDailyCount`   | number | The number of daily aggregate datum that would be deleted. |
| `datumCMonthlyount` | number | The number of monthly aggregate datum that would be deleted. |

An example response looks like:

```json
{
  "success": true,
  "data": {
    "date": "2022-03-21 11:00:00Z",
    "datumTotalCount": 1071,
    "datumCount": 819,
    "datumHourlyCount": 188,
    "datumDailyCount": 52,
    "datumMonthlyCount": 12
  }
}
```

# Delete datum preview

This method allows you to find out how many datum would be deleted if datum matching the submitted
criteria were deleted.

| POST | `/solaruser/api/v1/sec/user/expire/datum-delete` |
| :-- | :--- |
| `aggregationKey`    | The largest [aggregation](#list-aggregation-types) to include in the delete task. Matching datum with lower aggregations, up to and **including** this aggregation, will be deleted.  |
| `nodeIds`           | The list of node IDs to match. |
| `sourceIds`         | The list of source IDs to match. [Wildcard patterns](SolarNet-API-global-objects#wildcard-patterns) are supported. |
| `localStartDate`    | An **inclusive** minimum date of datum to delete, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date will be interpreted in the time zone of the node associated with each datum. |
| `localEndDate`      | An **exclusive** maximum date of datum to delete, in `YYYY-MM-dd` or `YYYY-MM-ddTHH:mm` patterns. The date will be interpreted in the time zone of the node associated with each datum. |

## Delete datum preview response

The response is the same as in the [preview expire data response](#preview-expire-data-response)
method. An example response looks like this:

```json
{
  "success": true,
  "data": {
    "date": "2022-03-21 11:00:00Z",
    "datumTotalCount": 1071,
    "datumCount": 819,
    "datumHourlyCount": 188,
    "datumDailyCount": 52,
    "datumMonthlyCount": 12
  }
}
```

# Delete datum

This method allows you to deleted a range of datum matching the submitted criteria. The request
takes the same parameters as the [Delete datum preview](#delete-datum-preview) method. The data is
not deleted immediately. Instead, a delete job is scheduled and will be performed at some point in
the future. You can view the status of jobs using the [Delete datum jobs list](#delete-datum-jobs-list)
method.

| POST | `/solaruser/api/v1/sec/user/expire/datum-delete/confirm` |
| :-- | :--- |

## Delete datum response

The response object is a delete datum job object, with the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `id`                | string | The unique ID of the delete job. |
| `jobState`          | string | The state of the job, one of `Queued`, `Claimed`, `Executing`, `Completed`. |
| `userId`            | number | The ID of the user that submitted the job. |
| `configuration`     | object | The delete filter criteria submitted with the job. |
| `percentComplete`   | number | The percent complete the job is, from `0` - `1`. |
| `submitDate`        | number | A millisecond epoch date when the delete job was created. |
| `startedDate`       | number | A millisecond epoch date when the delete job started, or `0` if not started yet. |
| `completionDate`    | number | A millisecond epoch date when the delete job completed, or `0` if not complete. |
| `resultCount`       | number | A millisecond epoch date when the delete job completed, or `0` if not complete. |
| `success`           | number | `true` if the delete job completed successfully. |
| `jobDuration`       | number | The number of milliseconds the job took to complete. |

An example response looks like this:

```json
{
  "success": true,
  "data": {
    "id": "7d8a3ad7-0c2c-44ab-b708-6555296f4af3"
    "jobState": "Queued",
    "userId": 147,
    "configuration": {
      "nodeIds": [1,2,3]
      "sourceIds": ["/power/1","/power/2"],
      "aggregation": "None",
      "localStartDate": "2019-01-22 00:50:00",
      "localEndDate": "2020-01-25 04:00:00"
    },
    "percentComplete": 0.0,
    "submitDate": 1648002593507,
    "startedDate": 0,
    "completionDate": 0,
    "resultCount": 0,
    "success": false,
    "jobDuration": 0,
  }
}
```

# Delete datum jobs list

This method allows you to deleted a range of datum matching the submitted criteria. The request
takes the same parameters as the [Delete datum preview](#delete-datum-preview) method. The data is
not deleted immediately. Instead, a delete job is scheduled and will be performed at some point in
the future. You can view the status of jobs using the [Delete datum jobs list](#delete-datum-jobs-list)
method.

| GET | `/solaruser/api/v1/sec/user/expire/datum-delete/jobs` |
| :-- | :--- |
| `states` | Comma-delimited list of job states to limit the results to. Possible job states include: `Queued`, `Claimed`, `Executing`, `Completed`. |

## Delete datum jobs list response

The response contains a list of delete datum job objects. See the [Delete datum
response](#delete-datum-response) for more information.

# Delete datum job view

This method allows you to view the status of a specific job.

| GET | `/solaruser/api/v1/sec/user/expire/datum-delete/jobs/{id}` |
| :-- | :--- |
| `id` | The ID of the job to view. |

The response will be a delete datum job object. See the [Delete datum
response](#delete-datum-response) for more information.

# Delete datum by ID

This method allows you to delete a small set of specific datum, based on unique identifiers.

| POST | `/solaruser/api/v1/sec/user/expire/datum-delete/ids` |
| :-- | :--- |

The request body must be a JSON array of [identifier objects](#delete-datum-identifier-object)
representing the specific datum you would like to delete.

> :warning: At most **100** identifiers can be submitted in a single request. In addition, only **node**
> datum may be deleted.

## Delete datum identifier object

Each datum identifier must uniquely identify a single datum, using one of two styles:
**node and source ID** or **stream ID**. These are detailed in the following sections.

> :bulb: Note that the [response](#delete-datum-by-id-response) will include identifiers with
> **all** identifying properties (node, source, and stream IDs).

### Node and source ID identifier style

This style uses node and source IDs to identify the datum. Each identifier object must include
the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `objectId`  | number  | The node ID. |
| `sourceId`  | string  | The source ID. |
| `timestamp` | string | The timestamp of the datum, in `YYYY-MM-DD HH:mm:ss.SSSZ` format. |

An example request using node and source IDs as identifiers looks like this:

```json
[
  {
    "objectId": 1,
    "sourceId": "meter/1",
    "timestamp": "2024-03-04 00:47:00Z"
  },
  {
    "objectId": 1,
    "sourceId": "meter/1",
    "timestamp": "2024-03-03 23:47:00Z"
  }
]
```

### Stream ID identifier style

This style uses stream IDs to identify the datum. Each identifier object must include
the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `streamId`  | string  | The stream ID. |
| `timestamp` | string | The timestamp of the datum, in `YYYY-MM-DD HH:mm:ss.SSSZ` format. |

> :warning: If an identifier object provides a `streamId` then any `objectId` and `sourceId` property
> values will be ignored.

An example request using stream IDs as identifiers looks like this:

```json
[
  {
    "streamId": "f59d583e-f5a9-48e4-9b00-f837ca87b5b7",
    "timestamp": "2024-03-04 00:47:00Z"
  },
  {
    "streamId": "f59d583e-f5a9-48e4-9b00-f837ca87b5b7",
    "timestamp": "2024-03-03 23:47:00Z"
  }
]
```

## Delete datum by ID response

The response is a list of all datum IDs actually deleted. There could be fewer IDs in the response
than were submitted if some ID did not match an actual datum.

An example response looks like this:

```json
{
  "success": true,
  "data": [
    {
      "kind": "n",
      "streamId": "f59d583e-f5a9-48e4-9b00-f837ca87b5b7",
      "objectId": 1,
      "sourceId": "meter/1",
      "timestamp": "2024-03-04 00:47:00Z",
      "aggregation": "None"
    },
    {
      "kind": "n",
      "streamId": "f59d583e-f5a9-48e4-9b00-f837ca87b5b7",
      "objectId": 1,
      "sourceId": "meter/1",
      "timestamp": "2024-03-03 23:47:00Z",
      "aggregation": "None"
    }
  ]
}
```

> :point_up: Note that the identifier objects in the response will include **all** identifying
> properties (node, source, and stream IDs), regardles of which
> [style](#delete-datum-identifier-object) was used in the request.
