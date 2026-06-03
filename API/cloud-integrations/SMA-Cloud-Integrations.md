# SMA Cloud Integrations

This page descirbes the [Cloud Integrations](SolarUser-Cloud-Integrations-API) support for SMA.
See [SMA API](https://developer.sma.de/sma-apis) for information about their API.

# Integration service

The SMA integration service identifier is `s10k.c2c.i9n.sma`. The following service
properties are supported:

| Property | Description |
|:---------|:------------|
| `oauthClientId`   | The OAuth client identifier to use for refreshing access tokens. |
| `oauthClientSecret` | The OAuth client secret to use for refreshing access tokens. |
| `oauthAccessToken` | The OAuth access token to start with. This will be refreshed internally over time. See [below](#oauth-support) for more details. |
| `oauthRefreshToken` | The user login password to use for authentication. |
| `baseUrl` | An optional alternate URL to use to access the cloud service. Defaults to `https://monitoring.smaapis.de`. |
| `authBaseUrl` | An optional alternate URL to use to access the OAuth authorization service. Defaults to `https://auth.smaapis.de`. |

## OAuth support

SMA uses the _authorization code_ OAuth flow, which requires a browser-based UI to procure
access and refresh token values, as required by the `oauthAccessToken` and `oauthRefreshToken`
service properties. This UI must be handled outside the SolarNetwork API. See the [SMA developer
docs](https://developer.sma.de/api-access-control) for more details. Once the access and
refresh token values are obtained, they can be saved on the Cloud Integration entity. SolarNetwork
will then refresh the token going forward, as needed.

> :bulb: You can include the `offline_access` scope in the token request to give SolarNetwork a
> persistent refresh token. See the [Token Handling](https://developer.sma.de/api-access-control#c59512)
> section in the SMA documentation for more details.

> :point_up: Note that the refreshed token values will **not** be updated on the Cloud Integration
> entity service properties. SolarNetwork will maintain the updated values internally.

> :warning: If the token refresh process fails for any reason, such as from another application
> refreshing the same access token or the token being revoked, the integration with SMA will
> break as SolarNetwork will no longer be able to authenticate with Enphase. To remedy this
> situation, repeat the original token procurement process and update the Cloud Integration entity
> with new `oauthAccessToken` and `oauthRefreshToken` values.


## Datum Stream services

The SMA integration supports the following [Cloud Datum Stream Service](SolarUser-Cloud-Integrations-API#datum-stream-services-list) implementations:

| Service | Identifier | Description |
|:--------|:-----------|:------------|
| [SMA](#datum-stream-service) | `s10k.c2c.ds.sma` | Polling datum stream using the SMA API. |

# Datum Stream Service

The SMA datum stream service identifier is `s10k.c2c.ds.sma`.

The following service properties are supported:

| Property | Description |
|:---------|:------------|
| `energyValidationThreshold` | An optional expected energy multiplication factor threshold to use by the [energy-spike](#validation-types) validation. Defaults to `10.0`. |
| `placeholders` | An optional Map of placeholder names with asscoiated values, to make available to Datum Stream Mapping Property value references |
| `sourceIdMap` | A map or comma-delimited mapping list of component IDs to associated source ID values. See [source ID mapping](#datum-stream-explicit-source-id-mapping) for more information. |
| `upperCaseSourceId`   | When `true` then force all source ID values to upper case. Defaults to `false` if not specified. |
| `multiStreamMaximumLag` | A maximum amount of time to accommodate partially reported data across multiple datum streams before giving up. When resolving multiple datum streams within a request and any stream lags behind other streams, the polling reference time will not advance beyond the lagging stream's latest timestamp for at most this duration. Can be specified as an ISO duration like `PT2H` for "2 hours" or an integer number of seconds. Defaults to `PT3H` (3 hours). Configure as `PT0S` or `0` to disable. |
| `operationalDateRanges` | A map or comma-delimited mapping list of component IDs to associated date ranges representing the time span the component was operational. When equipment is replaced or added to a system, configuring this setting can improve the performance of the integration. See [Operational date ranges](Cloud-Integrations#operational-date-ranges) for more information. |
| `timeGapValidationThreshold` | An optional time duration threshold to use by the [time-gap](#validation-types) validation. Can be specified as an ISO 8601 duration string or an whole number of seconds. Defaults to `PT72H` (72 hours). |
| `validationIgnore` | A list, or comma-delimited string, of [validation types](#validation-types) to disable. By default all validation types are enabled. |
| `virtualSourceIds` | A list or comma-delimited list of virtual source IDs. See [Virtual datum streams](Cloud-Integrations-Expressions#virtual-datum-streams) for more information. |

The following placeholders are supported on the `placeholders` service property:

| Placeholder | Description |
|:------------|:------------|
| `systemId` | A single SMA plant ID value to associate with the datum stream |
| `deviceId` | A single SMA device ID value to associate with the datum stream |

The following [Data Filters](SolarUser-Cloud-Integrations-API#datum-stream-data-filters-list) are
supported:

| Filter Key | Description |
|:-----------|:------------|
| `systemId`      | An SMA plan ID value |
| `deviceId`      | An SMA device ID value |

## Datum Stream data value metadata

The SMA integration uses the following [data value](SolarUser-Cloud-Integrations-API#cloud-integration-data-values) cloud-speicifc metadata keys (refer to the SMA API documentation for more information on possible values):

| Key | Description |
|:----|:------------|
| `acNominalPower` | Plant nominal AC power, in watts |
| `co2SavingsFactor` | The CO2 savings factor, in g/kWh, that indicates how much CO2 is produced when generating one kilowatt hour of electricity, or how much CO2 was not produced by the environmentally friendly electricity generation of your PV system. |
| `dcPowerInputMax` | Maximum power (PV array power) of the plant's generators in Wp |
| `generatorPower` | Device nominal AC power, in watts |
| `generatorPowerDc` | Device maximum DC generator power in Wp |
| `peakPower` | Plant peak power, in watts |
| `productId` | Device type unique identifier |
| `type` | Device pre-defined category |


## Data value hierarchy

The SMA cloud data value model is represented in 3 levels:

 1. System (plant)
 2. Device
 3. Measurement Set (property group)
 3. Measurement (property)

System and Device objects have unique IDs. Measurement Set is one of `EnergyAndPowerBattery`, `EnergyAndPowerConsumption`,
`EnergyAndPowerInOut`, `EnergyAndPowerPv`, `EnergyMix`, `PowerAc`, `PowerDc`, `EnergyDc`, and `Sensor`. Measurements have names like `pvGeneration` or `dcPowerInput`.  Each Measurement Set defines a specific set of possible Measurements, but not all devices will provide all possible measurements for a given set.

Value references are formed as:

```
/{systemId}/{deviceId}/{measurementSet}/{measurementName}
```

For example:

```
/12345/67890/EnergyAndPowerPv/pvGeneration
```

Using placeholders a value reference could be instead specified like:

```
/{systemId}/{deviceId}/EnergyAndPowerPv/pvGeneration
```

> :bulb: The `EnergyAndPower*` measurement sets provide either energy or power values. SolarNetwork will **always** request **energy** values. Thus the example reference above will return PV generated energy values, in Wh.


## Datum Stream source ID mapping

 By default the SMA Datum Steam service will generate unique source IDs based on the combination
 of the Datum Stream `sourceId` value and the pattern `/{systemId}/{deviceId}` taken
 from the configured data value references in the stream's property mappings.

### Source ID mapping example

Assuming your [Datum Stream](SolarUser-Cloud-Integrations-API#cloud-datum-stream) was configured
with a `sourceId` of `S01`, you could configure mapping properties like this:

| Value Reference | SolarNetwork Property | Property Type |
|:----------------|:----------------------|:--------------|
| `/12345/67890/PowerAc/activePower`           | `watts`   | `i` |
| `/12345/67890/EnergyAndPowerPv/pvGeneration` | `wh`      | `i` |
| `/23456/78901/PowerAc/activePower`           | `watts`   | `i` |
| `/23456/78901/EnergyAndPowerPv/pvGeneration` | `wh`      | `i` |

Then SolarNetwork would generate 2 datum streams, each with `watts` and `wh` properties:

 1. `S01/12345/67890`
 1. `S01/23456/78901`


### Datum Stream explicit source ID mapping

You can also define an explicit mapping of components to source IDs with a `sourceIdMap` service
property on a [Datum Stream](SolarUser-Cloud-Integrations-API#cloud-datum-stream). This can be
specified as a map or comma-delimited mapping list of component IDs to associated source ID values.
For example in JSON, the `sourceIdMap` service property could be specified as an object like:

```json
{"/12345/67890":"S1/INV", "/23456/78901":"S2/INV"}
```

or a string like:

```json
"/12345/67890=S1/INV, /23456/78901=S2/INV"
```

A complete example of the Datum Stream could look like this:

```json
{
  "enabled": true,
  "name": "SMA Test",
  "datumStreamMappingId": 1,
  "schedule": "1800",
  "kind": "n",
  "objectId": 123,
  "sourceId": "unused",
  "serviceIdentifier": "s10k.c2c.ds.sma",
  "serviceProperties": {
	"sourceIdMap": {
	  "/12345/67890": "S1/INV",
	  "/23456/78901": "S2/INV"
	}
  }
}
```

The `unused` `sourceId` setting would not be used, and SolarNetwork would generate 2 datum
streams:

 1. `S1/INV`
 1. `S2/INV`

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
	  "/12345/67890": "S1/INV",
	  "/23456/78901": "S2/INV"
	}
}
```

and a set of property mappings like this:

| Value Reference | SolarNetwork Property | Property Type |
|:----------------|:----------------------|:--------------|
| `/{systemId}/{deviceId}/PowerAc/activePower`           | `watts`   | `i` |
| `/{systemId}/{deviceId}/EnergyAndPowerPv/pvGeneration` | `wh`      | `i` |

Then both the `S1/INV` and `S2/INV` datum streams would be resolved. The **effective** value
references are:

| Effective Value Reference | SolarNetwork Property | Property Type |
|:--------------------------|:----------------------|:--------------|
| `/12345/67890/PowerAc/activePower`           | `watts`   | `i` |
| `/12345/67890/EnergyAndPowerPv/pvGeneration` | `wh`      | `i` |
| `/23456/78901/PowerAc/activePower`           | `watts`   | `i` |
| `/23456/78901/EnergyAndPowerPv/pvGeneration` | `wh`      | `i` |

## Expression examples

Because SMA does not provide meter-reading style energy data channels typically mapped to an
accumulting `wattHours` property, an expression property can be used to derive one. For example,
assuming a `wh` property mapped from a `pvGeneration` measurement:

```js
has('wh') && hasOffset(1, timestamp) && offset(1, timestamp).props['wattHours'] != null
? offset(1, timestamp).wattHours + wh
: has('wh')
? wh
: 0
```

### Missing properties

With the SMA API, SolarNetwork must request each Measurement Set individually, and each set may contain "holes"
of missing data, when a device did not report a value. You might configure SolarNetwork to combine multiple
measurment sets into a single stream, which can lead to "missing" properties from gaps in one or more of
the measurement set data. Sometimes this can lead to unexpected results, especially if you are using
expressions that calculate differences, like the `wattHours` expression shown in the previous section.

For example, continuing the previous mapping example, we could end up with a situation like this:

| Timestamp | activePower | pvGeneration | Datum watts | Datum wh | Datum wattHours |
|:----------|-------------:|------------:|------------:|---------:|----------------:|
| `2025-03-01 12:00` | 1000 | 80 | 1000 | 80 | 80 |
| `2025-03-01 12:05` | - | 100 | - | 100 | 180 |
| `2025-03-01 12:10` | 2000 | 160 | 2000 | 160 | 340 |
| `2025-03-01 12:15` | 2500 | - | 2500 | - | 0 |

The last `wattHours` is not the expected outcome: we want `340` to be carried foward
by assumming that missing `pvGeneration` should be treated as `0`.

To handle this situation, you can add another expression on the `wh` property,
 **before** the `wattHours` expression, that coalesces missing `wh` values to `0`:

```js
has('wh') ? wh : 0
```

With that expression configured, the last row in our example changes to the expected result:

| Timestamp | activePower | pvGeneration | Datum watts | Datum wh | Datum wattHours |
|:----------|-------------:|------------:|------------:|---------:|----------------:|
| `2025-03-01 12:15` | 2500 |  | 2500 | 0 | 340 |



## Datum Import support

This service supports the [Cloud Datum Stream import service](SolarUser-Datum-Import-API#cloud-datum-stream-input-format).


## Validation types

The following validation types are supported, and can also be disabled by including on the `validationIgnore` service property:

| Validation type | Description |
|:----------------|:------------|
| [`energy-spike`](Cloud-Integrations#energy-spike-validation) | Identify unusually large energy values. Typically 5-minute granular energy readings are captured from SMA, but sometimes the reported energy value is very large. When this validation is enabled, energy values are compared to the rated power size of the device the value comes from. If the value is more than `energyValidationThreshold` times what the rated power size would produce, the value is treated as invalid and an auxiliary record will be created. |
| [`time-gap`](Cloud-Integrations#time-gap-validation) | Identify gaps of time in a datum stream. |
