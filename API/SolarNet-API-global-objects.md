# SolarNetwork API Global Objects

This page documents objects used throughout the SolarQuery, SolarIn, and SolarUser APIs.

# Metadata

In SolarNetwork metadata can be associated with the following items:

 * users
 * nodes
 * node datum sources

Metadata objects share a common structure across all these items:

<table>
	<tr>
		<th><code>m</code></th>
		<td>object</td>
		<td>An arbitrary tree data structure. Traditionally this was meant to be used as a single-level key/value pair style object.</td>
	</tr>
	<tr>
		<th><code>pm</code></th>
		<td>object</td>
		<td>An arbitrary tree of trees data structure. Traditionally this was meant to be used as a true multi-level tree of key/value pairs and values.</td>
	</tr>
	<tr>
		<th><code>t</code></th>
		<td>array of strings</td>
		<td>An array of strings to be treated as a set of <em>tags</em>. Duplicate values are discarded.</td>
	</tr>
</table>

For each associated object type, typically unique ID, creation date, and modification date properties are also available. For example a _node_ metadata object includes a <code>nodeId</code> property.

## Example

Here's an example metadata object, expressed as JSON:

```json
{
	"created" : "2016-11-11 07:57:46.561Z",
	"updated" : "2016-11-13 19:31:53.225Z",
	"m" : {
		"building" : "Warehouse",
		"room"     : "Office"
	},
	"pm" : {
		"hours": {
			"M-F"   : "08:00-18:00",
			"Sa-Su" : "10:00-14:00"
		},
		"managers": {
			"John" : "john@example.com",
			"Jane" : "jane@example.com"
		}
	},
	"t" : [
		"operations",
		"red"
	]
}
```


# Security Policy

Security policy objects can be associated with security tokens. A policy object contains the following items:

<table>
	<tr>
		<th><code>nodeIds</code></th>
		<td>array of numbers</td>
		<td>A list of node IDs the policy restricts access to.</td>
	</tr>
	<tr>
		<th><code>sourceIds</code></th>
		<td>array of strings</td>
		<td>A list of datum source IDs the policy restricts access to. Wildcard patterns are permitted (see below). Access to a datum source implies access to any associated datum source metadata.</td>
	</tr>
	<tr>
		<th><code>minAggregation</code></th>
		<td>string</td>
		<td>A minimum datum <a href="SolarQuery-API-enumerated-types#aggregation-types">gggregation type</a> to restrict access to.</td>
	</tr>
	<tr>
		<th><code>nodeMetadataPaths</code></th>
		<td>array of strings</td>
		<td>A list of <b>node</b> metadata paths to restrict access to. Wildcard patterns are permitted (see below). The metadata structure is treated like a path using object keys as path segment names.</td>
	</tr>
	<tr>
		<th><code>userMetadataPaths</code></th>
		<td>array of strings</td>
		<td>A list of <b>user</b> metadata paths to restrict access to. Wildcard patterns are permitted (see below). The metadata structure is treated like a path using object keys as path segment names.</td>
	</tr>
</table>

## Wildcard patterns

For policy items that support wildcard patterns, the property the pattern is compared to is treated like a URL path, using `/` as path delimiters. The text between the path delimiters are called _path segments_. The following special characters can be used in wildcard patterns:

<table>
	<tr>
		<th><code>?</code></th>
		<td>Match a single character in a path segment.</td>
	</tr>
	<tr>
		<th><code>*</code></th>
		<td>Match zero or more characters in a single path segment.</td>
	</tr>
	<tr>
		<th><code>**</code></th>
		<td>Match zero or more path segments.</td>
	</tr>
</table>

### Example wildcard patterns

Here are some example source ID wildcard patterns and how they would be interpreted, using the following source IDs:

 * `/power`
 * `/power/meter`
 * `/power/meter/1`
 * `/switch/1`
 * `/switch/2`
 * `/switch/3/a`
 * `/switch/3/b`
 * `/basement/bedroom/lights`
 * `/basement/bedroom/heater`
 * `/basement/tvroom/lights`
 * `/basement/tvroom/heater`
 * `/ground/dining/lights`

<table>
	<tr>
		<th><code>/power/**</code></th>
		<td>Would match <code>/power</code>, <code>/power/meter</code>, and <code>/power/meter/1</code>.</td>
	</tr>
	<tr>
		<th><code>/power/*</code></th>
		<td>Would match <code>/power/meter</code>.</td>
	</tr>
	<tr>
		<th><code>/**/1</code></th>
		<td>Would match <code>/power/meter/1</code> and <code>/switch/1</code>.</td>
	</tr>
	<tr>
		<th><code>/**/lights</code></th>
		<td>Would match <code>/basement/bedroom/lights</code>, <code>/basement/tvroom/lights</code>, and <code>/ground/dining/lights</code>.</td>
	</tr>
	<tr>
		<th><code>/basement/**/lights</code></th>
		<td>Would match <code>/basement/bedroom/lights</code>, <code>/basement/tvroom/lights</code>.</td>
	</tr>
</table>

Here are some example metadata wildcard patterns and how they would be interpreted, using the following metadata object:

```json
{
	"m" : {
		"building" : "Warehouse",
		"room"     : "Office"
	},
	"pm" : {
		"hours": {
			"M-F"     : "08:00-18:00",
			"Sa-Su"   : "10:00-14:00",
			"holiday" : {
				"M-F"     : "09:00-17:00",
				"Sa-Su"   : "Closed"
			}
		},
		"managers": {
			"John" : "john@example.com",
			"Jane" : "jane@example.com"
		},
		"building" : {
			"floors"    : 3,
			"employees" : 48
		}
	}
}
```

<table>
	<tr>
		<th><code>/m/*</code></th>
		<td>Would match <code>/m/building</code>, and <code>/m/room</code>.</td>
	</tr>
	<tr>
		<th><code>/**</code></th>
		<td>Would match all the metadata.</td>
	</tr>
	<tr>
		<th><code>/pm/hours/*</code></th>
		<td>Would match <code>/pm/hours/M-F</code> and <code>/pm/hours/Sa-Su</code>.</td>
	</tr>
	<tr>
		<th><code>/**/building/**</code></th>
		<td>Would match <code>/m/building</code>, <code>/pm/building/floors</code>, and <code>/pm/building/employees</code>.</td>
	</tr>
</table>

