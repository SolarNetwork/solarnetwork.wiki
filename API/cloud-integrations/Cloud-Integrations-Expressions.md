[Cloud Datum Stream Mapping Property](SolarUser-Cloud-Integrations-API#cloud-datum-stream-mapping-property) entities can be configured as a dynamic _expression_ that can perform a calculation on the acquired cloud data values. For example,
imagine a Cloud Datum Stream acquires a datum with properties like this:

```json
{
    "created": "2024-11-13 04:20:00Z",
    "nodeId": 123,
    "sourceId": "test/meter",
    "i": {
        "voltage_a": 287.652,
        "voltage_b": 287.652,
        "voltage_c": 287.318
    }
}
```

Here the meter has provided 3-phase voltage properties, but you would like the overall voltage as well, on a `voltage` property. You can use an expression property to do that, like this:

```json
{
    "enabled": true,
    "propertyType": "i",
    "propertyName": "voltage",
    "valueType": "s",
    "valueReference": "round(rms({voltage_a, voltage_b, voltage_c}), 1)"
}
```

The `valueType` value `s` means _Spel Expression_ and the `valueReference` value is the actual expression. In this example, a `rms()` function is passed the three phase voltage values to
calculate the root-mean-square value, which is then passed to `round()` to round the result to
at most one decimal place.

After the expression is evaulated, the resulting datum then looks like this:

```json
{
    "created": "2024-11-13 04:20:00Z",
    "nodeId": 123,
    "sourceId": "test/meter",
    "i": {
        "voltage_a": 287.652,
        "voltage_b": 287.652,
        "voltage_c": 287.318,
        "voltage":   287.5
    }
}
```

# Spel Syntax

"Spel" stands for Spring Expression Language. See the [Spring Expression Language Syntax](Spring-Expression-Language-Syntax) guide for more details.

The Cloud Datum Stream expression support is very similar to [SolarNode Datum Expressions](https://solarnetwork.github.io/solarnode-handbook/users/expressions/#datum-expressions). Expressions can refer
to datum properties directly, and many helper functions are provided.

# Spel Functions

The following sections detail the functions that are available to Cloud Datum Stream expressions.

## Bit functions

The same [bitwise integer manipulation functions provided in SolarNode](https://solarnetwork.github.io/solarnode-handbook/users/expressions/#bit-functions) are available.

## Date time functions

The same [date time functions provided in SolarNode](https://solarnetwork.github.io/solarnode-handbook/users/expressions/#date-time-functions) are available.

## Math functions

The same [math functions provided in SolarNode](https://solarnetwork.github.io/solarnode-handbook/users/expressions/#math-functions) are available.

## Node metadata functions

[Node metadata](SolarNet-API-global-objects#metadata) can be accessed with the following functions:

| Function | Arguments | Result | Description |
|:---------|:----------|:-------|:------------|
| `nodeMetadata()` |  | `MetadataOperations` | Returns a [MetadataOperations](#metadata-operations) object for the metadata associated with the datum's node ID. For location datum this returns `null`. |
| `nodeMetadata(path)` | `String` | `Object` | Extract the value at a [metadata key path](SolarNet-API-global-objects#metadata-filter-key-paths) on the metadata associated with the datum's node ID. For location datum this returns `null`. |
| `nodeTariffSchedule(path)` | `String` | `TariffSchedule` | Extracts a [TariffSchedule](#tariff-schedules) object from node metadata at a given path. For location datum this returns `null`. |
| `resolveNodeTariffScheduleRate( path, date, rateName)` | `String`, `LocalDateTime`, `String` | `Object` | Resolve a tariff schedule rate from node metadata at a given path, date, and tariff rate name. For location datum this returns `null`. The `date` and `rateName` arguments are optional. If no `date` is given then the current time in the UTC time zone will be used. If no `rateName` is given then the first-available resolved rate will be returned. |

### Metadata operations

A `MetadataOperations` object provides the same properties and functions as
[SolarNode Datum metadata](https://solarnetwork.github.io/solarnode-handbook/users/expressions/#datum-metadata).

## Tariff schedules

A `TariffSchedule` object represents a set of time-based criteria with associated tariffs. A tariff
in this scheme is nothing more than a set of one or more number values, each with an associated
name. See the [SolarNode TariffSchedule object
functions](https://solarnetwork.github.io/solarnode-handbook/users/expressions/#tariffschedule-object-functions)
guide for details on the properties and functions that are avaialble on a `TariffSchedule` object.

## Property functions

The same [property functions provided in SolarNode](https://solarnetwork.github.io/solarnode-handbook/users/expressions/#property-functions) are available.
