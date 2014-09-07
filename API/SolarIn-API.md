The SolarIn API provides methods for nodes to post data they've collected into SolarNetwork. All paths are relative to a <code>/solarin</code> prefix. All dates and times are represented in the Gregorian calendar system. Unless noted, all requests must provide a valid X.509 client certificate (and thus, use TLS) -- typically issued as part of the SolarNode+SolarNetwork association process when nodes are first deployed.

# Bulk upload JSON datum

This endpoint accepts a simple JSON array payload of JSON objects representing individual datum. Each datum type supports specific attributes representative of that type.

## Request

<table>
	<tr>
		<th>POST</th>
		<td>/bulkCollector.do</td>
	</tr>
	<tr>
		<th>Content-Type</th>
		<td>application/json</td>
	</tr>
	<tr>
		<th>Content-Encoding</th>
		<td>Optional; supports <code>gzip</code>.</td>
	</tr>
</table>

An example JSON document is:

```json
[
	{"__type__":"PowerDatum", "created":1410064397000, "sourceId":"Solar", "watts":862, "wattHourReading":109298309 },
	{"__type__":"ConsumptionDatum", "created":1410064398000, "sourceId":"Main", "watts": 862, "wattHourReading": 109298309 },
	{"__type__":"InstructionStatus", "created":1410064399000, "instructionId":34982379, "status":"Completed" },
	{"created":1410064399289,"sourceId":"Main","samples":{"i":{"watts":244},"s":{"ploc":2502287},"t":["consumption"]}},
	{"created":1410064399289,"sourceId":"Office Temp","samples":{"i":{"temp":22.0},"t":["indoor"]}}
]
```

Note this example contains a mix of _legacy_ typed node datum objects (the first two with `"__type__":"PowerDatum"` and `"__type__":"ConsumptionDatum"` and _general_ node datum objects (the last two with the `samples` properties). Support for the legacy format is deprecated and will be removed at some point. Note that only the node-specific **ConsumptionDatum**, **PowerDatum**, and **HardwareControlDatum** are considered _legacy_. Location-specific datum such as **DayDatum**, **PriceDatum**, and **WeatherDatum** are still valid.

For a description of the properties supported by the _legacy_ typed node datum objects, see the *Bulk upload XML datum* section later on.

### General node datum

The _general node datum_ is a generic object that represents some form of data sampled by a node, specific to that node.

<table>
	<tr>
		<th>created</th>
		<td>number</td>
		<td>The datum date, represented as the number of milliseconds since the Unix epoch (midnight 1 Jan 1970 UTC).</td>
	</tr>
	<tr>
		<th>sourceId</th>
		<td>string</td>
		<td>The node-unique ID of the datum. This represents some logical type associated with the sample, such as a 
		    name of the sensor the data was read from. This should be short and easily recognizable, such as 
		    "PV", "Mains", "Office", etcetera. The string can be at most 32 characters long.</td>
	</tr>
	<tr>
		<th>samples</th>
		<td>object</td>
		<td>The sampled data values. See the table below for detailed information on the supported properties.</td>
	</tr>
</table>

The `samples` property is a JSON object that contains the following properties, all of which are optional:

<table>
	<tr>
		<th>Property</th>
		<th>JSON type</th>
		<th>Description</th>
	</tr>
	<tr>
		<th>a</th>
		<td>Object</td>
		<td>Holds <i>accumulating</i> sample data. All values in this object must be JSON numbers.
		    SolarNet will aggregate these values over time by computing their differences.</td>
	</tr>
	<tr>
		<th>i</th>
		<td>Object</td>
		<td>Holds <i>instantaneous</i> sample data. All values in this object must be JSON numbers.
		    SolarNet will aggregate these values over time by computing their averages.</td>
	</tr>
	<tr>
		<th>s</th>
		<td>Object</td>
		<td>Holds <i>status</i> or <i>static</i> sample data. The values may be any JSON type. SolarNet
		    will not aggregate these values over time.</td>
	</tr>
	<tr>
		<th>t</th>
		<td>Array</td>
		<td>Holds an array of <i>tags</i>. The tags must be JSON strings.</td>
	</tr>
</table>

#### Example object

```json
{"created":1410064399289,"sourceId":"Office Temp","samples":{"i":{"temp":22.0},"t":["indoor"]}}
```

### Day datum

A `DayDatum` object represents daily conditions such as sunrise and sunset. The `locationId` attribute is required.

<table>
	<tr>
		<th>__type__</th>
		<td>string</td>
		<td>Must be the constant <code>DayDatum</code>.</td>
	</tr>
	<tr>
		<th>created</th>
		<td>number</td>
		<td>The datum date, represented as the number of milliseconds since the Unix epoch (midnight 1 Jan 1970 UTC).</td>
	</tr>
	<tr>
		<th>locationId</th>
		<td>number</td>
		<td>The SolarNet weather location ID to associate this datum with.</td>
	</tr>
	<tr>
		<th>sunrise</th>
		<td>number</td>
		<td>The time of sunrise, represented as the number of milliseconds since the Unix epoch (midnight 1 Jan 1970 UTC).
		    Note that only the <i>time</i> portion of this date is used.</td>
	</tr>
	<tr>
		<th>sunset</th>
		<td>number</td>
		<td>The time of sunset, represented as the number of milliseconds since the Unix epoch (midnight 1 Jan 1970 UTC).
		    Note that only the <i>time</i> portion of this date is used.</td>
	</tr>
</table>

#### Example object

```json
{"__type__":"DayDatum", "created":1410004800000, "locationId":4298974, "sunrise":-19380000, "sunset":21720000}
```

### InstructionStatus

A `InstructionStatus` object represents the status of an instruction previously requested by SolarNet.

<table>
	<tr>
		<th>__type__</th>
		<td>string</td>
		<td>Must be the constant <code>InstructionStatus</code>.</td>
	</tr>
	<tr>
		<th>created</th>
		<td>number</td>
		<td>The datum date, represented as the number of milliseconds since the Unix epoch (midnight 1 Jan 1970 UTC).</td>
	</tr>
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

#### Example object

```json
{"__type__":"InstructionStatus", "created":1410064399000, "instructionId":34982379, "status":"Completed"}
```

### NodeControlInfo

A `NodeControlInfo` object represents the status of a device a node is monitoring or controlling, such as a switch. The supported properties of this object are:

<table>
	<tr>
		<th>__type__</th>
		<td>string</td>
		<td>Must be the constant <code>NodeControlInfo</code>.</td>
	</tr>
	<tr>
		<th>created</th>
		<td>number</td>
		<td>The datum date, represented as the number of milliseconds since the Unix epoch (midnight 1 Jan 1970 UTC).</td>
	</tr>
	<tr>
		<th>controlId</th>
		<td>string</td>
		<td>The node-unique ID of the control. By convention these use path-like values, such as <code>/power/switch/1</code>.
		    The string can be at most 32 characters long.</td>
	</tr>
	<tr>
		<th>value</th>
		<td>string</td>
		<td>The value of the control.</td>
	</tr>
	<tr>
		<th>type</th>
		<td>string</td>
		<td>One of <code>Boolean</code>, <code>Float</code>, <code>Integer</code>, or <code>Percent</code>.</td>
	</tr>
</table>

#### Example object

```json
{"__type__":"NodeControlInfo", "created":1410064399000, "controlId":"/power/switch/1", "value":"true", "type":"Boolean"}
```

### Price datum

A `PriceDatum` object represents a monetary cost. The `locationId` attribute is required and represents a specific *price location* registered with SolarNetwork. The supported attributes are:

<table>
	<tr>
		<th>price</th>
		<td>number</td>
		<td>The price, for the associated price location.</td>
	</tr>
</table>

#### Example element

```json
{"__type__":"PriceDatum", "created":1410064399000, "price":12.57}
```

### Weather datum

A `WeatherDatum` object represents weather conditions. The `locationId` attribute is required.

<table>
	<tr>
		<th>created</th>
		<td>number</td>
		<td>The datum date, represented as the number of milliseconds since the Unix epoch (midnight 1 Jan 1970 UTC).</td>
	</tr>
	<tr>
		<th>temperatureCelsius</th>
		<td>number</td>
		<td>The air temperature, in Celsius.</td>
	</tr>
	<tr>
		<th>humidity</th>
		<td>number</td>
		<td>The relative humidity, as an integer percentage (0 - 100).</td>
	</tr>
	<tr>
		<th>barometricPressure</th>
		<td>number</td>
		<td>The barometric pressure, in millibars.</td>
	</tr>
	<tr>
		<th>barometerDelta</th>
		<td>number</td>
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
		<td>number</td>
		<td>The dew point.</td>
	</tr>
	<tr>
		<th>uvIndex</th>
		<td>integer</td>
		<td>The UV index.</td>
	</tr>
	<tr>
		<th>visibility</th>
		<td>number</td>
		<td>The visibility, in kilometers.</td>
	</tr>
</table>

#### Example object

```json
{"__type__":"WeatherDatum", "created":1410064399000, "skyConditions":"partly cloudy", "temperatureCelsius":19.2}
```

# Bulk upload XML datum

**Note** this endpoint is **deprecated** and will be removed at some point. The JSON variant should be used instead.

This endpoint accepts a simple XML payload using a root `<bulkDatumUpload>` element. Within that element can be any number of elements, each one representing a single supported datum type. Each data type element supports specific attributes representative of that type.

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


# Identity

This method is used in the SolarNode setup process to associate the node with SolarNetwork via an invitation from SolarNetwork. A client X.509 certificate is **not** required for this method, and it does not **need** to be called using TLS when the <strong>username</strong> and <strong>key</strong> parameters are omitted. Calling in that form will respond only with basic public details on the SolarNetwork service at the requested host. When the <strong>username</strong> and <strong>key</strong> parameters are included, TLS **should** be used as in this case the user's email and security phrase are included in the response.

## Request

<table>
	<tr>
		<th>GET</th>
		<td>/identity.do</td>
	</tr>
	<tr>
		<th>username</th>
		<td>When responding to an invitation, the <em>email</em> of the user inviting the node.</td>
	</tr>
	<tr>
		<th>key</th>
		<td>The invitation key, as generated on SolarNetwork.</td>
	</tr>
</table>

An example XML response when no username/key are provided:

```xml
<BasicNetworkIdentity 
	forceTLS="true" 
	host="in.solarnetwork.net" 
	port="11444" 
	identityKey="..." 
	termsOfService="..."/>
```

An example XML response is when a valid username/key are provided:

```xml
<BasicNetworkIdentity 
	forceTLS="true" 
	host="in.solarnetwork.net" 
	port="11444" 
	identityKey="..." 
	termsOfService="..."
	confirmationKey="11908udhjlsi3093y7039u3"
	securityPhrase="It's hard to see the forest when the trees block the view."
	username="foo@localhost"/>
```


# Price location lookup

This method is used to look up a price location ID based on a search criteria. The price location ID can then be used to associate that location with `PriceDatum` posted to SolarIn. A client X.509 certificate is **not** required for this method, and it does not **need** to be called using TLS. All query parameters are joined together using a logical **and** operand.

## Request

<table>
	<tr>
		<th>GET</th>
		<td>/priceLocationLookup.do</td>
	</tr>
	<tr>
		<th>sourceName</th>
		<td>A weather source to filter the results by.</td>
	</tr>
	<tr>
		<th>locationName</th>
		<td>The location name to filter the results by.</td>
	</tr>
</table>

An example XML response is:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<PriceLocation created="2011-02-21T08:44:15Z" currency="NZD" id="2502287" locationId="2502287" 
		locationName="HAY2201" name="HAY2201" sourceName="electricityinfo.co.nz" 
		timeZoneId="Pacific/Auckland" unit="MWh">
	<PriceSource created="2011-02-21T08:44:15Z" id="2502285" name="electricityinfo.co.nz"/>
</PriceLocation>
```


# Weather location lookup

This method is used to look up a weather location ID based on a search criteria. The weather location ID can then be used to associate that location with `WeatherDatum` posted to SolarIn. A client X.509 certificate is **not** required for this method, and it does not **need** to be called using TLS. All query parameters are joined together using a logical **and** operand.

## Request

<table>
	<tr>
		<th>GET</th>
		<td>/weatherLocationLookup.do</td>
	</tr>
	<tr>
		<th>sourceName</th>
		<td>A weather source to filter the results by.</td>
	</tr>
	<tr>
		<th>locationName</th>
		<td>The location name to filter the results by.</td>
	</tr>
	<tr>
		<th>location.country</th>
		<td>An optional 2-character ISO 3166 country code to filter the results by.</td>
	</tr>
	<tr>
		<th>location.region</th>
		<td>An optional region name to filter the results by.</td>
	</tr>
	<tr>
		<th>location.stateOrProvince</th>
		<td>An optional state/province name to filter the results by.</td>
	</tr>
	<tr>
		<th>location.postalCode</th>
		<td>An optional postal code to filter the results by.</td>
	</tr>
</table>

An example XML response is:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<result>
	<WeatherLocation created="2009-09-14T00:48:03Z" id="301026" sourceData="NZXX0049">
		<SolarLocation country="NZ" created="2009-09-14T00:48:03Z" id="301026" latitude="-41.2952" longitude="174.7895" name="Wellington" postalCode="6011" region="Wellington" timeZoneId="Pacific/Auckland"/>
		<WeatherSource created="2009-09-14T00:48:03Z" id="301023" name="weather.com"/>
	</WeatherLocation>
</result>
```
