This document describes the **legacy** SolarIn API endpoints that are still
supported by SolarNet, but will be removed at some point in the future. Refer to
the [supported SolarIn API](SolarIn-API) documentation for more information.

# Bulk upload XML datum

**Note** this endpoint is **deprecated** and will be removed at some point. The
[JSON](SolarIn-API#bulk-upload-json-datum) variant should be used instead.

This endpoint accepts a simple XML payload using a root `<bulkDatumUpload>`
element. Within that element can be any number of elements, each one
representing a single supported datum type. Each data type element supports
specific attributes representative of that type.

## Request

<table>
	<tr>
		<th>POST</th>
		<td>/bulkCollector.do</td>
	</tr>
	<tr>
		<th>Content-Type</th>
		<td>text/xml</td>
	</tr>
	<tr>
		<th>Content-Encoding</th>
		<td>Optional; supports <code>gzip</code>.</td>
	</tr>
</table>

An example XML document is:

```xml
<bulkDatumUpload>
	<PowerDatum watts="862" wattHourReading="109298309"/>
	<ConsumptionDatum created="2013-01-01 13:01:22.233Z" watts="862" wattHourReading="109298309"/>
	<InstructionStatus created="2013-01-01 13:01:22.233Z" instructionId="34982379" status="Completed"/>
</bulkDatumUpload>
```

### Common attributes

The following table contains the attributes that are common to all datum elements:

<table>
	<tr>
		<th>created</th>
		<td>timestamp</td>
		<td>The creation date of the datum, generally representing the time and date the reading was taken.</td>
	</tr>
	<tr>
		<th>locationId</th>
		<td>integer</td>
		<td>The ID of a SolarNetwork location, used to associate the datum with a place. Not all datums support this attribute.</td>
	</tr>
	<tr>
		<th>sourceId</th>
		<td>string</td>
		<td>A node-unique value used to distinguish two elements of the same type. This allows a single node to collect `PowerDatum` readings from more than one device.</td>
	</tr>
</table>

### Consumption datum

A `<ConsumptionDatum>` element represents electric power consumption. The supported attributes are:

<table>
	<tr>
		<th>watts</th>
		<td>integer</td>
		<td>An instantaneous watt reading.</td>
	</tr>
	<tr>
		<th>wattHourReading</th>
		<td>decimal</td>
		<td>A total cumulative watt hour reading.</td>
	</tr>
</table>

#### Example element

```xml
<ConsumptionDatum created="2013-01-01 13:01:22.233Z" watts="862" wattHourReading="109298309"/>
```

### Day datum

A `<DayDatum>` element represents daily conditions such as sunrise and sunset. The `locationId` attribute is required.

<table>
	<tr>
		<th>day</th>
		<td>date</td>
		<td>The date, in <code>YYYY-MM-dd</code> pattern, in the node's local time zone.</td>
	</tr>
	<tr>
		<th>sunrise</th>
		<td>time</td>
		<td>The time of sunrise, in <code>HH:mm</code> pattern, in the node's local time zone.</td>
	</tr>
	<tr>
		<th>sunset</th>
		<td>time</td>
		<td>The time of sunrise, in <code>HH:mm</code> pattern, in the node's local time zone.</td>
	</tr>
</table>

#### Example element

```xml
<DayDatum day="2013-01-01" sunrise="06:10" sunset="20:23"/>
```

### HardwareControl datum

A `<HardwareControlDatum>` element represents the value of a control on the node. The `sourceId` value is required. See also [NodeControlInfo](#nodecontrolinfo), which is mapped into this object.

<table>
	<tr>
		<th>integerValue</th>
		<td>integer</td>
		<td>An integer value of the control.</td>
	</tr>
	<tr>
		<th>floatValue</th>
		<td>decimal</td>
		<td>A decimal value of the control.</td>
	</tr>
</table>

#### Example element

```xml
<HardwareControlDatum created="2013-01-01 13:01:22.233Z" integerValue="1"/>
```

### InstructionStatus

A `<InstructionStatus>` element is a special datum that is used to relay the status of an instruction previously requested by SolarNetwork.

<table>
	<tr>
		<th>instructionId</th>
		<td>integer</td>
		<td>The ID of the instruction.</td>
	</tr>
	<tr>
		<th>status</th>
		<td>string</td>
		<td>The instruction status, one of <code>Received</code>, <code>Executing</code>, <code>Completed</code>, or <code>Declined</code>.</td>
	</tr>
</table>

#### Example element

```xml
<InstructionStatus created="2013-01-01 13:01:22.233Z" instructionId="34982379" status="Completed"/>
```

### NodeControlInfo

A `<NodeControlInfo>` element is a special datum that gets mapped into a `HardwareControlDatum` object by SolarIn.

<table>
	<tr>
		<th>controlId</th>
		<td>string</td>
		<td>The ID of the control. By convention these use path-like values, such as <code>/power/switch/1</code>. This is mapped into the <strong>sourceId</strong> attribute.</td>
	</tr>
	<tr>
		<th>propertyName</th>
		<td>string</td>
		<td>If provided, this is appended to the <strong>controlId</strong> value after a semicolon when mapped to the <strong>sourceId</strong> attribute.</td>
	</tr>
	<tr>
		<th>value</th>
		<td>string</td>
		<td>The value of the control. Depending on the <strong>type</strong> type attribute this will be mapped to the <strong>integerValue</strong> or <strong>floatValue</strong> attribute.</td>
	</tr>
	<tr>
		<th>type</th>
		<td>string</td>
		<td>One of <code>Boolean</code>, <code>Float</code>, <code>Integer</code>, or <code>Percent</code>. <code>Boolean</code> values are mapped to the <strong>integerValue</strong> attribute using <code>1</code> for <em>true</em> or <em>yes</em> and <code>0</code> for all other values. <code>Integer</code> values are mapped directly to the <strong>integerValue</code> attribute. <code>Float</code> and <code>Percent</code> values are mapped directly to the <strong>floatValue</strong> attribute.</td>
	</tr>
</table>

#### Example element

```xml
<NodeControlInfo created="2013-01-01 13:01:22.233Z" controlId="/power/switch/1" value="true" type="Boolean"/>
```

### Power datum

A `<PowerDatum>` element represents electric power generation. The supported attributes are:

<table>
	<tr>
		<th>watts</th>
		<td>integer</td>
		<td>An instantaneous watt reading.</td>
	</tr>
	<tr>
		<th>batteryVolts</th>
		<td>decimal</td>
		<td>An instantaneous battery volt reading.</td>
	</tr>
	<tr>
		<th>batteryAmpHours</th>
		<td>decimal</td>
		<td>An instantaneous battery amp-hours reading, for the available energy in the battery.</td>
	</tr>
	<tr>
		<th>wattHourReading</th>
		<td>decimal</td>
		<td>A total cumulative watt hour reading.</td>
	</tr>
	<tr>
		<th>KWattHoursToday</th>
		<td>decimal</td>
		<td>A daily cumulative watt hour reading. This is expected to reset to zero each day, and is an alternative to the `wattHourReading` attribute.</td>
	</tr>
</table>

#### Example element

```xml
<PowerDatum created="2013-01-01 13:01:22.233Z" watts="862" wattHourReading="109298309"/>
```

### Price datum

A `<PriceDatum>` element represents a monetary cost. The `locationId` attribute is required and represents a specific *price location* registered with SolarNetwork. The supported attributes are:

<table>
	<tr>
		<th>price</th>
		<td>decimal</td>
		<td>The price, for the associated price location.</td>
	</tr>
</table>

#### Example element

```xml
<PriceDatum created="2013-01-01 13:01:22.233Z" price="12.57"/>
```

### Weather datum

A `<WeatherDatum>` element represents weather conditions. The `locationId` attribute is required.

<table>
	<tr>
		<th>infoDate</th>
		<td>timestamp</td>
		<td>The date the weather is current of. In many cases weather readings might be from sources that do not update their data as frequently as samples are taken, so this date is used to identify when the data is valid for.</td>
	</tr>
	<tr>
		<th>temperatureCelsius</th>
		<td>decimal</td>
		<td>The air temperature, in Celsius.</td>
	</tr>
	<tr>
		<th>humidity</th>
		<td>decimal</td>
		<td>The relative humidity, as an integer percentage (0 - 100).</td>
	</tr>
	<tr>
		<th>barometricPressure</th>
		<td>decimal</td>
		<td>The barometric pressure, in millibars.</td>
	</tr>
	<tr>
		<th>barometerDelta</th>
		<td>decimal</td>
		<td>The barometric pressure, in millibars.</td>
	</tr>
	<tr>
		<th>skyConditions</th>
		<td>string</td>
		<td>The sky conditions, using general text. For example <em>clear</em> or <em>rain</em>.</td>
	</tr>
	<tr>
		<th>condition</th>
		<td>string</td>
		<td>The sky condition for the day, using normalized weather condition values.</td>
	</tr>
	<tr>
		<th>dewPoint</th>
		<td>decimal</td>
		<td>The dew point.</td>
	</tr>
	<tr>
		<th>uvIndex</th>
		<td>integer</td>
		<td>The UV index.</td>
	</tr>
	<tr>
		<th>visibility</th>
		<td>decimal</td>
		<td>The visibility, in kilometers.</td>
	</tr>
</table>

#### Example element

```xml
<WeatherDatum infoDate="2013-01-01 13:01:22.233Z" skyConditions="partly cloudy" temperatureCelsius="19.2"/>
```
