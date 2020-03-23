This page lists the enumerated types used throughout the SolarUser OCPP API.

# OCPP measurand datum properties

SolarNetwork turns OCPP meter readings into datum streams. The OCPP Measurand values reported by
chargers are translated into datum properties and normailzed into standard units, as outlined in
the following table.

| Measurand | Datum Property | Units | Classif. | Description |
|:----------|:---------------|:------|:---------|:------------|
| Current.Export | `currentReverse` | A | `i` | Instantaneous current flow from EV. |
| Current.Import | `current` | A | `i` | Instantaneous current flow to EV. |
| Current.Offered | `currentOffered` | A | `i` | Maximum current offered to EV. |
| Energy.Active.Export.Interval | `wattHoursDiffReverse` | Wh | `i` | Absolute amount of "active electrical energy" exported to the grid during an associated time "interval", specified by a Metervalues ReadingContext, and applicable interval duration configuration values (in seconds) for "ClockAlignedDataInterval" and "MeterValueSampleInterval". |
| Energy.Active.Export.Register | `wattHoursReverse` | Wh | `a` | Numerical value read from the "active electrical energy" register of the most authoritative electrical meter measuring energy exported to the grid. |
| Energy.Active.Import.Interval | `wattHoursDiff` | Wh | `i` | Absolute amount of "active electrical energy" imported from the grid supply during an associated time "interval", specified by a Metervalues ReadingContext, and applicable interval duration configuration values (in seconds) for "ClockAlignedDataInterval" and "MeterValueSampleInterval". |
| Energy.Active.Import.Register | `wattHours` | Wh | `a` | Numerical value read from the "active electrical energy" register of the most authoritative electrical meter measuring energy imported from the grid supply. |
| Energy.Reactive.Export.Interval | `reactiveEnergyDiffReverse` | VARh | `i` | Absolute amount of "reactive electrical energy" exported to the grid during an associated time "interval", specified by a Metervalues ReadingContext, and applicable interval duration configuration values (in seconds) for "ClockAlignedDataInterval" and "MeterValueSampleInterval".|
| Energy.Reactive.Export.Register | `reactiveEnergyReverse` | VARh | `a` | Numerical value read from the "reactive electrical energy" register of the most authoritative electrical meter measuring energy exported to the grid. |
| Energy.Reactive.Import.Interval | `reactiveEnergyDiff` | VARh | `i` | Absolute amount of "reactive electrical energy" imported from the grid supply during an associated time "interval", specified by a Metervalues ReadingContext, and applicable interval duration configuration values (in seconds) for "ClockAlignedDataInterval" and "MeterValueSampleInterval". |
| Energy.Reactive.Import.Register | `reactiveEnergy` | VARh | `a` | Numerical value read from the "reactive electrical energy" register of the most authoritative electrical meter measuring energy imported from the grid supply. |
| Frequency | `frequency` | Hz | `i` | Instantaneous reading of powerline frequency. NOTE: OCPP 1.6 does not have a UnitOfMeasure for frequency, the UnitOfMeasure for any SampledValue with this measurand is Hertz. |
| Power.Active.Export | `wattsReverse` | W | `i` | Instantaneous active power exported by EV. |
| Power.Active.Import | `watts` | W | `i` | Instantaneous active power imported by EV. |
| Power.Factor | `powerFactor` |  | `i` | Instantaneous power factor of total energy flow. |
| Power.Offered | `wattsOffered` | W | `i` | Maximum power offered to EV. |
| Power.Reactive.Export | `reactivePowerReverse` | VAR | `i` | Instantaneous reactive power exported by EV. |
| Power.Reactive.Import | `reactivePower` | VAR | `i` | Instantaneous reactive power imported by EV. |
| RPM | `rpm` | RPM | `i` | Fan speed in RPM. |
| SoC | `soc` | % | `i` | State of charge of charging vehicle in percentage. |
| Temperature | `temp` | C | `i` | Temperature reading inside Charge Point. |
| Voltage | `voltage` | V | `i` | Instantaneous AC RMS supply voltage. |

