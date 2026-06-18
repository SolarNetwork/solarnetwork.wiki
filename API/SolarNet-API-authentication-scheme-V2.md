SolarNet uses a custom HTTP authentication scheme respectively adapted from the Amazon S3 web API V4 scheme. Clients of the API must use a security token pair to authenticate each request using a [HMAC+SHA256](http://en.wikipedia.org/wiki/Hash-based_message_authentication_code) digest of specific request data.

The [V1 version](SolarNet-API-authentication-scheme) is still supported, but clients should migrate to this version.


# API Explorer

See https://go.solarnetwork.net/dev/api/ for a JavaScript client implementation of this authentication scheme designed to showcase how the API can be used.


# Request date

The request *must* include a HTTP date header, either using the standard HTTP `Date` header or the custom `X-SN-Date` header. If `X-SN-Date` is provided, it will be used in preference to the `Date` header. The exact date included in HTTP header is used in the signature [message digest](#signed-header-names) and the [key used to sign the message](#signing-key) so its value must be known by the client. As many browser AJAX fameworks set the `Date` header automatically, the `X-SN-Date` can be easier to use.

The value of the request date must match the current date on SolarNetwork at the time the request is made, within a small tolerance value. If the difference between the HTTP header date and the SolarNetwork system date is too large, a HTTP **401** error will be returned with a message along the lines of *date skew too large*.


# Authorization

The request *must* include a standard HTTP `Authorization` header using `SNWS2` as the authorization scheme. The authorization value is in the form `Credential=tokenId,SignedHeaders=headerList,Signature=hash` where `tokenId` is a SolarUser generated authorization token, `headerList` is a semicolon-delimited list of [HTTP headers included in the signature](#signed-header-names), and `hash` is the [HMAC+SHA256 digest](#signature-value) using a signing key [derived from the token secret](#signing-key) and signing message [derived from the request details](#signing-message), encoded as a [hexidecimal](https://en.wikipedia.org/wiki/Hexadecimal) string.

An example `Authorization` HTTP header using this scheme looks like this:

	Authorization: SNWS2 Credential=_tA{l51G2c08^icCXMyC,SignedHeaders=host;x-sn-date,Signature=854ed87aa277436d6771cd28fa4fb400ccccc7befe6cad8814b1f2e2bad66d32

# Terms

The following table describes some terms used throughout this document.

<table>
	<tbody>
		<tr>
			<td><code>tokenId</code></td>
			<td>The SolarUser generated token value. This is the value shown in the SolarUser token management screen.</td>
		</tr>
		<tr>
			<td><code>tokenSecret</code></td>
			<td>The SolarUser generated token secret. This value is shown only once in the SolarUser token management screen, when the token is first created.</td>
		</tr>
		<tr>
			<td>newline character <code>\n</code></td>
			<td>The newline character is the ASCII character <code>0x0A</code>, or <code>\n</code> in most programming languages.</td>
		</tr>
		<tr>
			<td><code>UriEncode()</code></td>
			<td>An encoding function that accepts a UTF-8 string argument and returns a copy where all characters other than A-Z, a-z, 0-9, <code>_</code>, <code>-</code>, <code>~</code>, and <code>.</code> are replaced by <code>%X</code>, where <code>X</code> is the <b>upper case</b> hexidecimal number of the character's code point (see <a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a>). For example, <code>UriEncode("Hello, world.")</code> results in <code>Hello%2C%20world.</code> <b>Note</b> these rules are stricter than what JavaScript's <code>encodeURIComponent()</code> method performs. See the <a href="https://github.com/SolarNetwork/sn-api-core-js/blob/cc12ba93eec84882042986c398bd5dd3f7abcfd7/src/net/authV2.js#L627-L633"><code>_encodeURIComponent()</code> example JavaScript function</a> that performs the required encoding.</td>
		</tr>
		<tr>
			<td><code>Trim()</code></td>
			<td>A function that accepts a string argument and returns a copy where all leading and trailing whitespace characters have been removed.</td>
		</tr>
		<tr>
			<td><code>Hex()</code></td>
			<td>A function that accepts an arbitrary array of bytes and returns an ASCII-encoded string where all bytes have been treated as unsigned values (0-255) and converted to <b>lower case</b> hexidecimal string values (<code>00</code> - <code>ff</code>).</td>
		</tr>
		<tr>
			<td><code>SHA256()</code></td>
			<td>A SHA256 encoding function that accepts a string argument and produces a 32-byte SHA256 digest.</td>
		</tr>
		<tr>
			<td><code>HMAC_SHA256()</code></td>
			<td>A HMAC+SHA256 encoding function that accepts a secret key and message data as arguments, e.g. <code>HMAC(key, message)</code> and produces a 32-byte HMAC signed SHA256 digest.</td>
		</tr>
	</tbody>
</table>

# Canonical request message

A set of *6* items from the request is used to form a _canonical request message_ string. The string is formed by concatenating the following items with the `\n` newline character:

<table>
	<tbody>
		<tr>
			<td><b>HTTP verb</b></td>
			<td>The uppercase HTTP verb used in the request, for example <code>GET</code> or <code>POST</code>.</td>
		</tr>
		<tr>
			<td><b>Canonical URI</b></td>
			<td>This is the path of the request URL, starting at <code>/</code>, without any query parameters, for example <code>/solarquery/api/v1/sec/range/sources</code>.</td>
		</tr>
		<tr>
			<td><b>Canonical query parameters</b></td>
			<td>This is a string of all query parameters, either provided as URL query parameters or via a <code>application/x-www-form-urlencoded</code> encoded request body on <code>POST</code> requests, for example <code>nodeId=1&sourceId=Foo</code>. See <a href="#canonical-query-parameters">Canonical query parameters</a> for more information.</td>
		</tr>
		<tr>
			<td><b>Canonical headers</b></td>
			<td>This is a newline-delimited string of all headers and associated values used to sign the request. The header names that appear here must match the <b>signed header names</b> list described next. See <a href="#canonical-headers">Canonical headers</a> for more information.</td>
		</tr>
		<tr>
			<td><b>Signed header names</b></td>
			<td>This is a semicolon-delimited string of all header names used to sign the request. The names must be in lowercase and sorted. The header names that appear here must match those that also appear in the <b>canonical headers</b> list described previously. See <a href="#signed-header-names">Signed header names</a> for more information.</td>
		</tr>
		<tr>
			<td><b>Body content SHA256 digest</b></td>
			<td>This is a <code>Hex(SHA256())</code> digest of the request body content. If no body content is included then the <code>Hex(SHA256())</code> digest of an empty string must be used. For example a JSON body of <code>{"m":{"foo":"BAR"}}</code> would result in <code>3fb055786e256de47c267183d53d67337afe7aed40e200a7ad798a256688782b</code></td>
		</tr>
	</tbody>
</table>

To summarise more succinctly in pseudo code, the canonical request message is composed of lines like this:

	HTTPVerb + '\n'
	CanonicalUri + '\n'
	CanonicalQueryParameters + '\n'
	CanonicalHeaderList + '\n'
	SignedHeaderNames + '\n'
	BodyContentSHA256

For example, a `GET` request might result in a canonical request message like this:

	GET
	/solarquery/api/v1/sec/datum/meta/50
	sourceId=Foo
	host:data.solarnetwork.net
	x-sn-date:Fri, 03 Mar 2017 04:36:28 GMT
	host;x-sn-date
	e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855

Here's an example of a `POST` request:

	POST
	/solarquery/api/v1/sec/datum/meta/50
	sourceId=Foo
	content-type:application/json; charset=UTF-8
	digest:SHA-256=P7BVeG4lbeR8JnGD1T1nM3r+eu1A4gCnrXmKJWaIeCs=
	host:data.solarnetwork.net
	x-sn-date:Fri, 03 Mar 2017 04:29:07 GMT
	content-type;digest;host;x-sn-date
	3fb055786e256de47c267183d53d67337afe7aed40e200a7ad798a256688782b

## Canonical query parameters

The canonical query parameters string is formed via the following algorithm.
Keep in mind and any `POST` request with a `Content-Type` of
`application/x-www-form-urlencoded` the body content is treated like query
parameters.

 1. Sort all query parameter keys
 3. For each sorted `key` + associated `value` pair:
   1. If this is not the first key, append `&` to the result
   2. Append `UriEncode(key)`, `=`, and `UriEncode(value)` to the result

For example, if a request URL includes query parameters like
`/solarquery/api/v1/sec/range/interval?nodeId=1&sourceId=/foo/bar` then the
canonical query parameters string is:

	nodeId=1&sourceId=%2Ffoo%2Fbar

## Canonical headers

The canonical headers string is formed via this algorithm:

 1. Lowercase all HTTP headers that will be included in the signature data
 2. Sort the lowercase header names
 3. For each sorted, lowercase header `name` and `value` pair:
    1. If this is not the first name, append `\n` to the result
    2. Append `Trim(name)`, `:`, and `Trim(value)` to the result

For example, if a request includes a `Host` header value `data.solarnetwork.net` and a `X-SN-Date` header value `Fri, 03 Mar 2017 04:00:23 GMT` then the canonical headers string is:

	host:data.solarnetwork.net
	x-sn-date:Fri, 03 Mar 2017 04:00:23 GMT

## Signed header names

The request must at a minimum sign the following HTTP header names:

 1. `Host`
 2. `Date` (unless `X-SN-Date` is provided)
 3. `Content-Type` (if body content is included in the request)
 3. Any header starting with `X-SN-`.

The signed header names string is formed via this algorithm:

 1. Lowercase all HTTP headers that will be included in the signature data
 2. Sort the lowercase header names
 3. For each sorted, lowercase header `name`:
    1. If this is not the first name, append `;` to the result
    2. Append `Trim(name)` to the result

For example, if the request includes the `Host` and `X-SN-Date` headers, the signed header names string is:

	host;x-sn-date

If the HTTP request includes body content then a `Digest` or `Content-MD5` header *should* be included. The [RFC 5843](https://tools.ietf.org/html/rfc5843) `Digest` header using the `SHA-256` algorithm is preferred. Examples headers are `Digest: SHA-256=P7BVeG4lbeR8JnGD1T1nM3r+eu1A4gCnrXmKJWaIeCs=` and `Content-MD5: /o1mwr8CitmYCfPTCeZp4A==`.

Another example, for a request including body content and the additional `Digest` header, would result in a signed header names string of:

	content-type;digest;host;x-sn-date

## Host header proxy support

When running behind a proxy, the SolarNet server needs to know the original request's `Host` value. SolarNet expects the `Host` HTTP header value to be set to the original request host, not the proxied host. If the `Host` header value does not contain a port (i.e. the proxy server does not pass this), a `X-Forwarded-Port` header can be provided to pass the requesting port number. If `X-Forwarded-Port` is not provided, a `X-Forwarded-Proto` header can be provided; if that value is `https` then a port of `443` will be assumed.

For example, given the following request headers:

	Host: data.solarnetwork.net
	X-Forwarded-Proto: https

the canonical `Host` value will be treated as `data.solarnetwork.net:443`. Similarly, given the following request headers:

	Host: data.solarnetwork.net
	X-Forwarded-Port: 443

the canonical `Host` value will also be treated as `data.solarnetwork.net:443`.

Here is an example Nginx configuration snippet that sets these headers appropriately:

```
proxy_pass https://data.solarnetwork.net:443;
proxy_set_header Host $http_host;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Port $server_port;
```

# Signing key

The SolarUser token secret is not used directly to sign the final HMAC message.
Instead a 32-byte key derived from the SolarUser token secret value is used. The
algorithm to derive this key is defined as:

	HMAC_SHA256(HMAC_SHA256("SNWS2"+tokenSecret, utcDate), "snws2_request")

The <code>utcDate</code> value is the signing date formatted as
<code>YYYYMMDD</code>. A signing key is valid for up to **7 days** from the date
it is signed. For some security-sensitive applications this can be useful so the
actual token secret does not have to be held in memory, just the derived signing
key does. The signing key can be [refreshed](SolarQuery-API#refresh-token) before
it expires, allowing long-running apps to work without needing to know the token
secret. After the signing key expires, the token secret would then need to be
used again to generate a new signing key.

For example, if the token secret is <code>ABC123</code> and the UTC date is
January 1, 2017, the result is derived like:

	HMAC_SHA256(HMAC_SHA256("SNWS2ABC123", "20170101"), "snws2_request")

which results in a hex-encoded key of:

	1f96b28b651285e49d06989aebaee169fa67a5f6a07fb72a8325fce83b425ad6

**Note** that when signing the message, use the actual output of the
`HMAC_SHA256()` function, not the hex encoded version of it.

# Signing message

The final message to sign is 3 lines of data delimited by a newline character:

 1. The literal string `SNWS2-HMAC-SHA256`
 2. The request date, formatted as an UTC ISO8601 timestamp like <code>YYYYMMDD'T'HHmmss'Z'</code>
 3. The `Hex(SHA256(CanonicalRequestMessage))` where `CanonicalRequestMessage` is the [canonical request message](#canonical-request-message) string as described in the previous section.

For example, the signing message for a request might look like:

	SNWS2-HMAC-SHA256
	20170303T043628Z
	8f732085380ed6dc18d8556a96c58c820b0148852a61b3c828cb9cfd233ae05f

# Signature value

The final signature value is calculated as `Hex(HMAC_SHA256(signingKey,signingMessage))`, where `signingKey` is the [signing key](#signing-key) and `signingMessage` is the [signing message](#signing-message) as described previously.
