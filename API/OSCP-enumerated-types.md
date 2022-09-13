This page lists the enumerated types used throughout the [SolarUser OSCP API](SolarUser-OSCP-API).

# Asset Category

Defines the OSCP category used for assets.

| Value | Description |
|:------|:------------|
| `Charging` | All EV supply equipment. Could be bi-directional (V2G). |
| `Consumption` | Consumption unit with all loads in the group other than charging and storage units. |
| `Generation` | All one-way energy generation units. Examples are PV, wind turbines, generators. |
| `Storage` | All stationary two-way energy storage units (batteries). |


# Energy Direction

Defines the direction flow of energy in an asset measurement.

| Value | Description |
|:------|:------------|
| `Net` | Indicates an energy active net register. |
| `Import` | Indicates an energy active import register. |
| `Exoprt` | Indicates an energy active export register. |


# Energy Type

Defines the type of energy in an asset.

| Value | Description |
|:------|:------------|
| `Flexible` | Energy refers to the flexible load or generation. |
| `NonFlexible` | Energy refers to the non-flexible load or generation. |
| `Total` | Energy refers to total load or generation. |


# Measurement Period

Defines the frequency at which measurements should be reported to Capacity Provider and Optimizer
systems. The periods align to whole hours, for example `FifteenMinute` means 4 periods per hour, 
for example starting at midnight: `00:00 - 00:15`, `00:15 - 00:30`, `00:30 - 00:45`, and
`00:45 - 01:00`.

| Value | Description |
|:------|:------------|
| `Minute` | Once per minute. |
| `FiveMinute` | Every five minutes. |
| `TenMinute` | Every ten minutes. |
| `FifteenMinute` | Every fifteen minutes. |
| `TwentyMinute` | Every twenty minutes. |
| `ThirtyMinute` | Every thirty minutes. |
| `Hour` | Once per hour. |


# Measurement Unit

A unit of measure used in asset measurements.

| Value | Description |
|:------|:------------|
| `A` | Ampere per phase (current). |
| `W` | Watt (power). |
| `kW` | Kilowatt (power). |
| `Wh` | Watt-hours (energy). Represents the State Of Charge in case of measuring a battery. |
| `kWh` | Kilowatt-hours (energy). Represents the State Of Charge in case of measuring a battery. |


# Phase

Defines an AC phase within OSCP.

| Value | Description |
|:------|:------------|
| `Unknown` | All EV supply equipment. Could be bi-directional (V2G). |
| `A` | Consumption unit with all loads in the group other than charging and storage units. |
| `B` | All one-way energy generation units. Examples are PV, wind turbines, generators. |
| `C` | All stationary two-way energy storage units (batteries). |
| `All` | All stationary two-way energy storage units (batteries). |


# Statistic Type

The asset measurement aggregation style.

| Value | Description |
|:------|:------------|
| `Average` | The average of the property values seen within the aggregate period. |
| `Count` |  The count of property values that participated in the aggregate value. |
| `Minimum` | The minimum property value seen within the aggregate period. |
| `Maximum` | The maximum property value seen within the aggregate period. |
| `Start` | The first property value seen within the aggregate period. |
| `End` | The last property value seen within the aggregate period. |
| `Difference` | The difference between the end and start property values within the aggregate period. |
