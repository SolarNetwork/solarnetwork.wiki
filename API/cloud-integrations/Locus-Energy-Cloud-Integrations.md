# Locus Energy Cloud Integrations

This page descirbes the [Cloud Integrations](SolarUser-Cloud-Integrations-API) support for Locus
Energy (AlsoEnergy).

# Locus Energy Integration service

The Locus Energy integration service identifier is `s10k.c2c.i9n.locus`. The following service
properties are supported:

| Property | Description |
|:---------|:------------|
| `oauthClientId`   | The OAuth client identifier to use for authentication. |
| `oauthClientSecret`   | The OAuth client secret to use for authentication. |
| `username` | The user login name to use for authentication. |
| `password` | The user login password to use for authentication. |
| `partnerId` | The partner identifier of the Locus Energy account. |
| `baseUrl` | An optional alternate URL to use to access the cloud service. |

## Locus Energy Datum Stream services

The Locus Energy integration supports the following [Cloud Datum Stream Service](SolarUser-Cloud-Integrations-API#datum-stream-services-list) implementations:

| Service | Identifier | Description |
|:--------|:-----------|:------------|
| [Locus Energy](#locus-energy-datum-stream-service) (AlsoEnergy) | `s10k.c2c.ds.locus` | Polling datum stream using the Locus Energy API. |

# Locus Energy Datum Stream Service

The Locus Energy datum stream service identifier is `s10k.c2c.ds.locus`. The following service
properties are supported:

| Property | Description |
|:---------|:------------|
| `granularity`   | The resolution of the data to request. One of `Latest`, `OneMinute`, `FiveMinute`, `FifteenMinute`, `Hour`, `Day`, `Month`, `Year`. Defaults to `Latest` if not specified. |
| `placeholders` | An optional Map of placeholder names with asscoiated values, to make available to Datum Stream Mapping Property value references |
| `multiStreamMaximumLag` | A maximum amount of time to accommodate partially reported data across multiple datum streams before giving up. When resolving multiple datum streams within a request and any stream lags behind other streams, the polling reference time will not advance beyond the lagging stream's latest timestamp for at most this duration. Can be specified as an ISO duration like `PT2H` for "2 hours" or an integer number of seconds. Defaults to `PT3H` (3 hours). Configure as `PT0S` or `0` to disable. |
| `timeGapValidationThreshold` | An optional time duration threshold to use by the [time-gap](#validation-types) validation. Can be specified as an ISO 8601 duration string or an whole number of seconds. Defaults to `PT72H` (72 hours). |
| `validationIgnore` | A list, or comma-delimited string, of [validation types](#validation-types) to disable. By default all validation types are enabled. |
| `virtualSourceIds` | A list or comma-delimited list of virtual source IDs. See [Virtual datum streams](Cloud-Integrations-Expressions#virtual-datum-streams) for more information. |

The following placeholders are supported on the `placeholders` service property:

| Placeholder | Description |
|:------------|:------------|
| `siteId`      | A single Locus Energy site ID value to associate with the datum stream |
| `componentId` | A single Locus Energy component ID value to associate with the datum stream |

The following [Data Filters](SolarUser-Cloud-Integrations-API#datum-stream-data-filters-list) are
supported:

| Filter Key | Description |
|:-----------|:------------|
| `siteId`      | A Locus Energy site ID value |
| `componentId` | A Locus Energy component ID value |

## Locus Energy Datum Stream data value metadata

The Locus Energy integration uses the following [data
value](SolarUser-Cloud-Integrations-API#cloud-integration-data-values) cloud-speicifc metadata keys:

| Key | Description |
|:----|:------------|
| `aggregation` | Aggregation for this value. Options are `min`, `max`, `avg`, and `sum` |
| `application` | Use of component. Options are: `GENERATION` or `NET-GRID` |
| `generationType` | Type of generation. Options are: `SOLAR`, `WIND`, `THERMAL`, `OTHER`, `NET-GRID`, or `EVSE`|
| `nodeId` | Unique MAC address of the physical device that this component represents, for example `OB.001EC6666666.11` |
| `nodeType` | Type of comopnent, for example `METER` |
| `source` | Type of data. This can be `Measured`, `Modeled`, or `Expected` |

## Datum Import support

This service supports the [Cloud Datum Stream import service](SolarUser-Datum-Import-API#cloud-datum-stream-input-format).

## Validation types

The following validation types are supported, and can also be disabled by including on the `validationIgnore` service property:

| Validation type | Description |
|:----------------|:------------|
| [`time-gap`](Cloud-Integrations#time-gap-validation) | Identify gaps of time in a datum stream. |
