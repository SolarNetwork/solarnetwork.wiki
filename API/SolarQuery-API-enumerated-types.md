This page lists the enumerated types used throughout the SolarQuery API.

# Datum types

Datum types represent the high-level types of data SolarNet collects.

  * `Consumption`
  * `Day`
  * `HardwareControl`
  * `Power`
  * `Weather`

# Weather conditions

Normalized set of weather conditions.

  * `Clear`, `ClearNight`
  * `FewClouds`, `FewCloudsNight`
  * `Fog`
  * `Overcast`
  * `SevereAlert`
  * `ShowersScattered`
  * `Showers`
  * `Snow`
  * `Storm`

# Aggregation types

  * `FiveMinute`
  * `TenMinute`
  * `FifteenMinute`
  * `ThirtyMinute`
  * `Hour`
  * `HourOfDay`
  * `SeasonalHourOfDay`
  * `Day`
  * `DayOfWeek`
  * `SeasonalDayOfWeek`
  * `Week`
  * `Month`
  * `Year`
  * `RunningTotal`

## Hour of day

For the `HourOfDay` type, the timestamps in returned objects will not have any meaning other than
providing the associated _hour of the day_ the result represents (using a Gregorian calendar). For
the `SeasonalHourOfDay` type, the timestamps in returned objects will be further qualified with a
_month_ representing the start of a season, with seasons defined as:

 1. **Dec**, Jan, Feb: northern hemisphere winter, southern summer
 2. **Mar**, Apr, May: northern hemisphere spring, southern autumn
 3. **Jun**, Jul, Aug: northern hemisphere summer, southern winter
 4. **Sep**, Oct, Nov: northern hemisphere autumn, southern spring

> :warning: **Note** that only a single `nodeId` parameter is supported by these aggregation types.

## Day of week

For the `DayOfWeek` type, the dates in returned objects will not have any meaning other than
providing the associated _day of the week_ the result represents (using a Gregorian calendar). For
the `SeasonalDayOfWeek` type, the dates in returned objects will be further qualified with a _month_
representing the start of a season, with seasons as defined previously.

> :warning: **Note** that only a single `nodeId` parameter is supported by these aggregation types.

## Running total

For the `RunningTotal` time, a single row will be returned with an aggregate of all data up to the
specified end date. At least one source ID must be provided. A start date is not supported. If no
end date is specified, the current time is used. The timestamps returned reflect the end date used.


# Combining types

The combining type is used when combining node IDs or source IDs into virtual IDs.
This type represents the aggregation style to perform on the combined values. If
not specified and not otherwise noted, the `Sum` type is assumed.

 * `Average`
 * `Difference`
 * `Sum`

> :warning: **Note** that for the `Difference` type the order of the combined values is significant.
