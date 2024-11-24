# AlsoEnergy Cloud Integrations

This page descirbes the [Cloud Integrations](SolarUser-Cloud-Integrations-API) support for AlsoEnergy.

# AlsoEnergy Integration service

The AlsoEnergy integration service identifier is `s10k.c2c.i9n.also`. The following service
properties are supported:

| Property | Description |
|:---------|:------------|
| `oauthClientId`   | The OAuth client identifier to use for authentication. **Note** this value is not actually used, but one must be provided and can be configured as anything. |
| `username` | The user login name to use for authentication. |
| `password` | The user login password to use for authentication. |
| `baseUrl` | An optional alternate URL to use to access the cloud service. |

## AlsoEnergy Datum Stream services

The AlsoEnergy integration supports the following [Cloud Datum Stream Service](SolarUser-Cloud-Integrations-API#datum-stream-services-list) implementations:

| Service | Identifier | Description |
|:--------|:-----------|:------------|
| [AlsoEnergy](#also-energy-datum-stream-service) | `s10k.c2c.ds.also` | Polling datum stream using the AlsoEnergy API. |

# AlsoEnergy Datum Stream Service

The AlsoEnergy datum stream service identifier is `s10k.c2c.ds.also`. The following service
properties are supported:

| Property | Description |
|:---------|:------------|
| `granularity`   | The resolution of the data to request. One of `Raw`, `FiveMinute`, `FifteenMinute`, `Hour`, `Day`, `Month`, `Year`. Defaults to `Raw` if not specified. |
| `placeholders` | An optional Map of placeholder names with asscoiated values, to make available to Datum Stream Mapping Property value references |

The following placeholders are supported on the `placeholders` service property:

| Placeholder | Description |
|:------------|:------------|
| `siteId`      | A single AlsoEnergy site ID value to associate with the datum stream |
| `hardwareId` | A single AlsoEnergy hardware ID value to associate with the datum stream |

The following [Data Filters](SolarUser-Cloud-Integrations-API#datum-stream-data-filters-list) are
supported:

| Filter Key | Description |
|:-----------|:------------|
| `siteId`      | An AlsoEnergy site ID value |

## Datum Stream data value metadata

The AlsoEnergy integration uses the following [data
value](SolarUser-Cloud-Integrations-API#cloud-integration-data-values) cloud-speicifc metadata keys:

| Key | Description |
|:----|:------------|
| `functionCode` | Hardware function code, from the `Hardware.functionCode` AlsoEnergy API property  |
| `deviceType` | Hardware configuration device type, from the `DeviceConfig.deviceType` AlsoEnergy API property |

## Data value hiearachy

The AlsoEnergy cloud data value model is represented in 4 levels:

 1. Site
 2. Hardware (device),
 3. Field (property)
 4. Function (aggregate)

Site and Hardware objects have unique number IDs, fields have names like `KwhAC` or `Iab`, and functions are
a fixed enumeration of values like `Last`, `Avg`, `Min`, `Max`, and so on. Value references are formed as:

```
/{siteId}/{hardwareId}/{fieldName}/{function}
```

For example:

```
/12345/23456/KwhAC/Avg
```

Using placeholders a value reference could be instead specified like:

```
/{siteId}/{hardwareId}/KwhAC/Avg
```

## Datum Import support

This service supports the [Cloud Datum Stream import service](SolarUser-Datum-Import-API#cloud-datum-stream-input-format).

