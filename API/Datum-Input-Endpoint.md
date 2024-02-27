SolarNetwork provides a fully-managed Datum Input Endpoint (DIN) HTTP integration layer that allows
arbitrary real-time measurements to be ingested as a SolarNetwork datum stream. This can be used to
integrate measurements posted directly from devices without using SolarNode to collect the
measurements.

The system works like this:

 * You create a [Transform](#transform-entity) configuration that specifies a Transform Service
   supported by SolarNetwork. A [Transform Service](#transform-services) is responsible for
   taking some input measurement data and converting it to native SolarNetwork [datum][datum].
 * You create an [Endpoint](#endpoint-entity) configuration that specifies attributes like the
   node ID and source ID to apply to the converted datum, and the Transform configuration to use.
   The Endpoint will define a unique Endpoint ID that becomes part of the HTTP URL used to post
   the measurement data to SolarNetwork.
 * You create a [Credential](#credential) configuration that defines a username and password that
   must be included when posting the measurement data to SolarNetwork.

For example, the [XSLT Transform Service](#xslt-transform-service) allows you to configure an XSLT
stylesheet that can convert arbitrary XML or JSON data into a SolarNetwork datum stream.


# Transform Services

A Transform Service is responsible for converting measurement data into native SolarNetwork
[datum][datum]. Native SolarNetwork datum look like this, in JSON form:

```json
{
	"created": "2024-02-22T12:00:00Z",
	"nodeId": 123,
	"sourceId": "meter/1"
	"i": {
		"watts": 123,
		"frequency": 50.1,
		"voltage": 244
	},
	"a": {
		"wattHours": 987654321
	},
	"s": {
		"mode": "auto"
	},
	"t": [
		"online"
	]
}
```

## XSLT Transform Service

The **XSLT Transform Service** uses XSLT (that you provide) to transform XML or JSON measurement
data into native SolarNetwork datum JSON. It can thus handle a wide variety of input data forms and
is a good choice when no other more specific Transform Service is available.

XSLT up to version 3 is supported. The XSLT stylesheet you provide will not be allowed to resolve
external entities or resources, so things like `<xsl:import>` are not supported.

<img alt="SolarDIN XSLT transform data flow diagram" src="images/solardin-xslt-transform-data-flow@2x.png" width="1586">

### XSLT Transform Service properties

The XSLT Transform Service has a Service ID of `net.solarnetwork.central.din.XsltTransformService`
and accepts the following service properties:

| Property | Description |
|:---------|:------------|
| `xslt`   | The XSLT stylesheet that produces datum JSON from the input data. If the input data is JSON then an XSLT input parameter `input-json` will be provided with the JSON string value. You can use the XSLT 3 function `json-to-xml($input-json)` to transform that into XML, and then use normal XSLT templates to perform the conversion to native SolarNetwork datum JSON. |
| `cache-seconds` | An optional templates cache period, in seconds. Typically you do not need to specify this. |

### XSLT Transform input parameters

The transform will be provided with the following input parameters, which you can access with XSLT
`<xsl:param>` declarations:

| Parameter | Type | Description |
|:----------|:-----|:------------|
| `input-json` | string | If the input data is JSON, this parameter will be set to the JSON value (and the XSLT will be provided an empty XML document). |
| `user-id` | integer | The SolarNetwork user ID that owns the Transform configuration. |
| `endpoint-id` | string | The ID of the Endpoint configuration being used. |
| `transform-id` | integer | The ID of the Transform configuration being used. |
| `preview` | boolean | Will be `true` if the transform is for preview purposes. |

# Datum Input Endpoint entities

Within SolarNetwork, the following entities are managed via the [SolarUser Datum Input Endpoint
API](SolarUser-DIN-API):

<img alt="SolarDIN entity relationship diagram" src="images/solardin-erd@2x.png" width="463">

## Credential entity

Username and password details that can be associated with [Endpoint Authorizations](#endpoint-authorization-entity).

See the [Credential create](SolarUser-DIN-API#credential-create) API for details.

## Transform entity

Transform Service configuration, which is specific to the [Transform Service](#transform-services)
configured.

See the [Transform create](SolarUser-DIN-API#transform-create) API for details.

## Endpoint entity

Defines a unique data input endpoint, with the [Transform](#transform-entity) to use and node and
source ID values to assign to the converted datum.

See the [Endpoint create](SolarUser-DIN-API#endpoint-create) API for details.

## Endpoint Authorization entity

Associates a username/password [Credential](#credential-entity) to an [Endpoint](#endpoint-entity),
allowing those credentials to be used to post data to the endpoint. Any number of Endpoint
Authorization entities can be associated with a given Endpoint, and a given Credential can be
associated with any number of Endpoint Authorizations. Or put another way, you can use the same
credentials across different endpoints, and configure multiple credentials on a single endpoint.

See the [Endpoint Authorization create](SolarUser-DIN-API#endpoint-authorization-create) API for
details.



[datum]: SolarNet-API-global-objects#datum
