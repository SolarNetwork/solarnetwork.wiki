# Fronius Cloud Integrations

This page descirbes the [Cloud Integrations](SolarUser-Cloud-Integrations-API) support for Fronius.
See [Fronius Solar.web API](https://www.fronius.com/en/solarweb-query-api) for information about the
Fronius API.

# Integration service

The Fronius integration service identifier is `s10k.c2c.i9n.fronius`. The following service
properties are supported:

| Property | Description |
|:---------|:------------|
| `accessKeyId` | The Fronius access key ID to use. |
| `accessKeySecret`   | The Fronius access key value to use. |
| `baseUrl` | An optional alternate URL to use to access the cloud service. |

## Datum Stream services

The Fronius integration supports the following [Cloud Datum Stream Service](SolarUser-Cloud-Integrations-API#datum-stream-services-list) implementations:

| Service | Identifier | Description |
|:--------|:-----------|:------------|
| [Fronius](#datum-stream-service) | `s10k.c2c.ds.fronius` | Polling datum stream using the Fronius API. |

# Datum Stream Service

The Fronius datum stream service identifier is `s10k.c2c.ds.fronius`.

The following service properties are supported:

| Property | Description |
|:---------|:------------|
| `placeholders` | An optional Map of placeholder names with asscoiated values, to make available to Datum Stream Mapping Property value references |
| `sourceIdMap` | A map or comma-delimited mapping list of component IDs to associated source ID values. See [source ID mapping](#datum-stream-explicit-source-id-mapping) for more information. |
| `upperCaseSourceId`   | When `true` then force all source ID values to upper case. Defaults to `false` if not specified. |
| `multiStreamMaximumLag` | A maximum amount of time to accommodate partially reported data across multiple datum streams before giving up. When resolving multiple datum streams within a request and any stream lags behind other streams, the polling reference time will not advance beyond the lagging stream's latest timestamp for at most this duration. Can be specified as an ISO duration like `PT2H` for "2 hours" or an integer number of seconds. Defaults to `PT3H` (3 hours). Configure as `PT0S` or `0` to disable. |
| `timeGapValidationThreshold` | An optional time duration threshold to use by the [time-gap](#validation-types) validation. Can be specified as an ISO 8601 duration string or an whole number of seconds. Defaults to `PT72H` (72 hours). |
| `validationIgnore` | A list, or comma-delimited string, of [validation types](#validation-types) to disable. By default all validation types are enabled. |
| `virtualSourceIds` | A list or comma-delimited list of virtual source IDs. See [Virtual datum streams](Cloud-Integrations-Expressions#virtual-datum-streams) for more information. |

The following placeholders are supported on the `placeholders` service property:

| Placeholder | Description |
|:------------|:------------|
| `systemId` | A single Fronius system ID value to associate with the datum stream |
| `deviceId` | A single Fronius device ID value to associate with the datum stream |

The following [Data Filters](SolarUser-Cloud-Integrations-API#datum-stream-data-filters-list) are
supported:

| Filter Key | Description |
|:-----------|:------------|
| `systemId`      | An Fronius system ID value |
| `deviceId`      | An Fronius device ID value |

## Datum Stream data value metadata

The Fronius integration uses the following [data
value](SolarUser-Cloud-Integrations-API#cloud-integration-data-values) cloud-speicifc metadata keys (refer to
the Fronius API documentation for more information on possible values):

| Key | Description |
|:----|:------------|
| `activationDate` | A device activation date, in ISO 8601 timestamp format |
| `capacity`       | A battery capacity |
| `channelType` | The device channel type, for example `EnergyExported` |
| `deactivationDate` | A device deactivation date, in ISO 8601 timestamp format |
| `deviceCategory` | A device categorization, for example `Primary Meter` |
| `deviceLocation` | A device location description, for example `Grid` |
| `deviceType` | The device type; the supported types are: `Battery`, `EVCharger`, `Inverter`, `Ohmpilot`, `Sensor`, `SmartMeter` |
| `installationDate` | The device install date, in ISO 8601 timestamp format |
| `isOnline`   | A boolean used in `EVCharger` devices |
| `lastImport` | The date a system last received data from one of its devices, in ISO 8601 timestamp format |
| `maxChargePower` | A battery maximum charge power |
| `maxDischargePower` | A battery maximum discharge power |
| `maxSOC`     | A batter maximum state of charge |
| `minSOC`     | A battery minimum state of charge |
| `numberMPPTrackers` | An inverter number of MPTT trackers |
| `numberPhases` | The number of AC phases supported by the device |
| `peakPower` | The maximum power output of a system |


## Data value hierarchy

The Fronius cloud data value model is represented in 3 levels:

 1. System
 2. Device
 3. Channel (property)

System and Device objects have unique IDs. Channels have names like `EnergyExported` or `GridPowerA`.  Value references are formed as:

```
/{systemId}/{deviceId}/{channelName}
```

For example:

```
/3e210d7d-2b9e-43d6-830a-000000000000/5faf4ac6-e79e-4b42-a644-000000000000/ApparentPower
```

Using placeholders a value reference could be instead specified like:

```
/{systemId}/{deviceId}/EnergyExported
```

## Datum Stream source ID mapping

 By default the Fronius Datum Steam service will generate unique source IDs based on the combination
 of the Datum Stream `sourceId` value and the pattern `/{systemId}/{deviceId}` taken
 from the configured data value references in the stream's property mappings.

### Source ID mapping example

Assuming your [Datum Stream](SolarUser-Cloud-Integrations-API#cloud-datum-stream) was configured
with a `sourceId` of `S01`, you could configure mapping properties like this:

| Value Reference | SolarNetwork Property | Property Type |
|:----------------|:----------------------|:--------------|
| `/3e210d7d/5faf4ac6/VoltageA`           | `voltage_a`   | `i` |
| `/3e210d7d/5faf4ac6/EnergyExported`     | `wh_exp`      | `i` |
| `/3e210d7d/4b42a644/GridEnergyExported` | `wh_exp`      | `i` |
| `/3e210d7d/4b42a644/GridEnergyImported` | `wh_imp`      | `i` |

> :point_up: Note the reference component IDs shown here have been shortened for brevity.

Then SolarNetwork would generate 2 datum streams:

 1. `S01/3e210d7d/5faf4ac6`
 1. `S01/3e210d7d/4b42a644`


### Datum Stream explicit source ID mapping

You can also define an explicit mapping of components to source IDs with a `sourceIdMap` service
property on a [Datum Stream](SolarUser-Cloud-Integrations-API#cloud-datum-stream). This can be
specified as a map or comma-delimited mapping list of component IDs to associated source ID values.
For example in JSON, the `sourceIdMap` service property could be specified as an object like:

```json
{"/3e210d7d/5faf4ac6":"S1/INV", "/3e210d7d/4b42a644":"S1/GEN"}
```

or a string like:

```json
"/3e210d7d/5faf4ac6=S1/INV, /3e210d7d/4b42a644=S1/GEN"
```

A complete example of the Datum Stream could look like this:

```json
{
  "enabled": true,
  "name": "Fronius Test",
  "datumStreamMappingId": 1,
  "schedule": "3600",
  "kind": "n",
  "objectId": 123,
  "sourceId": "unused",
  "serviceIdentifier": "s10k.c2c.ds.fronius",
  "serviceProperties": {
	"sourceIdMap": {
	  "/3e210d7d/5faf4ac6": "S1/INV",
	  "/3e210d7d/4b42a644": "S1/GEN"
	}
  }
}
```

Here the generated datum streams would be `S1/INV` and `S1/GEN` because of the `sourceIdMap`
setting. The `unused` `sourceId` setting would not be used, and SolarNetwork would generate 2 datum
streams:

 1. `S1/INV`
 1. `S1/GEN`

> :point_up: When `sourceIdMap` is configured, only the devices explicitly included will be
> generated into datum streams, and all other devices will be ignored.

### Datum Stream explicit source ID mapping automatic placeholders

When an explicit `sourceIdMap` service property is configured, a set of placeholders is automatically
generated from the mapping keys:

 1. `{systemId}`
 2. `{deviceId}`

This means you can configure value references that take advantage of those placeholders in the
stream's associated datum property mappings. For example, given the previous `sourceIdMap` example:

```json
{
   "sourceIdMap": {
	  "/3e210d7d/5faf4ac6": "S1/INV",
	  "/3e210d7d/4b42a644": "S1/GEN"
	}
}
```

and a set of property mappings like this:

| Value Reference | SolarNetwork Property | Property Type |
|:----------------|:----------------------|:--------------|
| `/{systemId}/{deviceId}/VoltageA`           | `voltage_a`   | `i` |
| `/{systemId}/{deviceId}/EnergyExported`     | `wh_exp`      | `i` |
| `/{systemId}/{deviceId}/GridEnergyExported` | `wh_exp`      | `i` |
| `/{systemId}/{deviceId}/GridEnergyImported` | `wh_imp`      | `i` |

Then both the `S1/INV` and `S1/GEN` datum streams would be resolved. Although all mappings will be
applied to all datum, only inverter devices support `VoltageA` and `EnergyExported` and only meter
devices support `GridEnergyExported` and `GridEnergyImported`, so the **effective** value references
are:

| Effective Value Reference | SolarNetwork Property | Property Type |
|:--------------------------|:----------------------|:--------------|
| `/3e210d7d/5faf4ac6/VoltageA`           | `voltage_a`   | `i` |
| `/3e210d7d/5faf4ac6/EnergyExported`     | `wh_exp`      | `i` |
| `/3e210d7d/4b42a644/GridEnergyExported` | `wh_exp`      | `i` |
| `/3e210d7d/4b42a644/GridEnergyImported` | `wh_imp`      | `i` |

## Expression examples

Because Fronius does not provide meter-reading style energy data channels typically mapped to an
accumulting `wattHours` property, an expression property can be used to derive one. For example,
assuming a `wh_exp` property mapped from a `EnergyExported` or `GridEnergyExported` channel:

```js
has('wh_exp') && hasOffset(1, timestamp) && offset(1, timestamp).props['wattHours'] != null
? offset(1, timestamp).wattHours + wh_exp
: has('wh_exp')
? wh_exp
: 0
```

Similaryly, a "reverse" style meter-reading style expression could generate a `wattHoursReverse`
property, assuming a `wh_imp` property mapped from a `EnergyImported` or `GridEnergyImported`
channel:

```js
has('wh_imp') && hasOffset(1, timestamp) && offset(1, timestamp).props['wattHoursReverse'] != null
? offset(1, timestamp).wattHoursReverse + wh_imp
: has('wh_imp')
? wh_imp
: 0
```

Additionally, Fronius may not provide "phase aggregate" data channels. For example a meter might
provide `GridPowerA`, `GridPowerA`, `GridPowerC` channels. Assuming you map each of those channels
to properties named `watts_a`, `watts_b`, and `watts_c`, you could configure an expression to
generate a `watts` total power property like this:

```js
has('watts_a') ? sum(group('watts_.*')) : null
```

Another phase aggregate example is to calculate an average voltage from `voltage_a`, `voltage_b`,
and `voltage_c` properties configured from `GridVoltageA`, `GridVoltageB`, and `GridVoltageC`
channels:

```js
has('voltage_a') ? round(avg(group('voltage_.*')), 1) : null
```

## Datum Import support

This service supports the [Cloud Datum Stream import service](SolarUser-Datum-Import-API#cloud-datum-stream-input-format).

## Validation types

The following validation types are supported, and can also be disabled by including on the `validationIgnore` service property:

| Validation type | Description |
|:----------------|:------------|
| [`time-gap`](Cloud-Integrations#time-gap-validation) | Identify gaps of time in a datum stream. |
