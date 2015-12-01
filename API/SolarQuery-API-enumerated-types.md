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

  * `Minute`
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
  * `RunningTotal`

For the `HourOfDay` type, the timestamps in returned objects will not have any
meaning other than providing the associated _hour of the day_ the result represents
(using a Gregorian calendar). For the `SeasonalHourOfDay` type, the timestamps in
returned objects will be further qualified with a _month_ representing the start of a
season, with seasons defined as:

 1. **Dec**, Jan, Feb: northern hemisphere winter, southern summer
 2. **Mar**, Apr, May: northern hemisphere spring, southern autumn
 3. **Jun**, Jul, Aug: northern hemisphere summer, southern winter
 4. **Sep**, Oct, Nov: northern hemisphere autumn, southern spring

For the `DayOfWeek` type, the dates in returned objects will not have any meaning
other than providing the associated _day of the week_ the result represents (using a
Gregorian calendar). For the `SeasonalDayOfWeek` type, the dates in returned objects
will be further qualified with a _month_ representing the start of a season, with
seasons as defined previously.

For the `RunningTotal` time, a single row will be returned with an aggregate of
all data up to the specified end date. If no end date is specified, the current
time is used. The timestamps returned reflect the end date used.
