The [SolarSSH][solarssh] server acts as an intermediary between SolarNodes and
an administrator, allowing an administrator access to nodes that are not
directly accessible over the internet because of network configuration details
(such as firewalls). It exposes two main features for a given SolarNode:

 1. a URL for accessing the node web server (and thus, the setup GUI)
 2. a websocket connection to a SSH terminal shell on the node

To provide these features, SolarSSH exposes a RESTful API that a browser can use
to control the entire process of authenticating the administrator, getting
SolarNode to SSH to SolarSSH, and exposing the features listed above to the
browser.

# Overview

The general process of using SolarSSH follows these steps:

 1. Create a new SolarSSH session, which contains a unique session ID and other details
    needed in subsequent steps. A SolarNet security token is required to authenticate
    the administrator.
 2. Enqueue a [StartRemoteSsh][StartRemoteSsh] instruction with SolarNet, passing in details
    from the session details returned in step 1. The ID of the instruction is added to
    the session details for use in subsequent steps.
 3. Using the instruction ID returned in step 2, wait for the instruction to reach the
    `Completed` state, which signals that the SolarNode has established the SSH connection
    with SolarSSH.
 4. At this stage, feature #1 from above is available, and the browser can access the node
    web server via a URL on the SolarSSH server.
 5. To access the node via SSH, the browser can open a websocket connection to the SolarSSH
    server and then pass SSH credentials to SolarSSH. SolarSSH will then establish a SSH
    terminal shell on the node, and connect the shell to the websocket.
 6. At this stage, all text sent over the websocket will be passed to the node's terminal
    shell, and any text emitted by the shell will be passed back over the websocket to the
    browser. By using a JavaScript terminal emulator like [xterm.js][xterm.js] (with
    that project's [attach][xterm.js-attach] addon) a full interactive shell can be
    created right in the browser.

Many of the REST API methods require a [SNWSv2][snws2] header value be passed on
a <code>X-SN-PreSignedAuthorization</code> HTTP header that SolarSSH can use to
make requests to specific API methods on SolarNetwork.  Passing pre-computed
authorization serves a few purposes:

 1. The security token secret is never passed to SolarSSH, so SolarSSH never
    has any knowledge of it.
 2. SolarSSH can only make the specific requests to SolarNetwork that are explicitly
    encoded in the pre-computed authorization. As the authorization is unique
    to each request and includes the details of the request, SolarSSH cannot access
    anything other than what the authorization allows.
 3. SolarSSH can authenticate the API request when it invokes the HTTP
    request on SolarNetwork using the pre-computed authorization. If the
    request is authorized by SolarNetwork, then SolarSSH knows the API
    request is valid.

The [solarnetwork-d3][sn-d3] project has a helper class for [computing authorization
header values][sn-d3-compute-auth] that can be used as an example. SolarSSH issues
all requests using HTTPS URLs to the <code>data.solarnetwork.net</code> host.


# REST API

All REST responses are encoded as a JSON object, with a minimum of a `success`
boolean property. For example:

```json
{ "success": true }
```

If there is additional information, it will be provided on a `data` property,
for example:

```json
{ "success": true, "data": { "foo": "bar" } }
```

If an error occurs, a message and error code will be included, for example:

```json
{ "success": true, "code": 5000, "message": "Bad credentials." }
```

## Create session

This method will create a new SolarSSH session and is the required first step
for interacting with SolarSSH. See the [webterminal][webterm-create] source for
an example of invoking this endpoint.

### Create session request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/ssh/session/new</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>A query parameter containing the ID of the SolarNode to use the session with.</td>
	</tr>
	<tr>
		<th><code>X-SN-PreSignedAuthorization</code></th>
		<td>A HTTP header containing a SNWSv2 authorization header value for making
		a <code>GET</code> request to the SolarUser <a href="SolarUser-API#view-pending-instructions">view
		pending instructions</a> API for the given <code>nodeId</code>.</td>
	</tr>
	<tr>
		<th><code>X-SN-Date</code></th>
		<td>A HTTP header containing the the date used in the <code>X-SN-PreSignedAuthorization</code>
		value.</td>
	</tr>
</table>

### Create session response

The response includes a **session** object. A typical response looks like this:

```json
{
  "success": true,
  "code": null,
  "message": null,
  "data": {
    "sessionId": "8d0b329c-4845-49df-a7d9-c952fb395a8a",
    "created": 1498590980179,
    "nodeId": 246,
    "host": "ssh.solarnetwork.net",
    "port": 8022,
    "reversePort": 43332,
    "startInstructionId": null,
    "stopInstructionId": null,
    "established": false
  }
}
```

### Session object

A session object contains the following properties:

<table>
	<tr>
		<th><code>sessionId</code></th>
		<td>A unique ID for the session, as a string. This is also the username
		the node must use when connecting to SolarSSH.</td>
	</tr>
	<tr>
		<th><code>created</code></th>
		<td>The date the session was created, as milliseconds since the epoch.</td>
	</tr>
	<tr>
		<th><code>nodeId</code></th>
		<td>The SolarNode ID associated with the session.</td>
	</tr>
	<tr>
		<th><code>host</code></th>
		<td>The SSH hostname for the SolarNode to connect to. Typically this
		will be the same hostname SolarSSH is running on, but it could differ.</td>
	</tr>
	<tr>
		<th><code>port</code></th>
		<td>The SSH port for the SolarNode to connect to (on <code>host</code>).</td>
	</tr>
	<tr>
		<th><code>reversePort</code></th>
		<td>A reverse listen port for the SolarNode to establish when it connects
		via SSH, for forwarding to port <code>22</code> on <code>localhost</code>,
		for tunneling SSH traffic back to the node. This would be like the node passing
		<code>-R 127.0.0.1:reversePort:localhost:22</code> via OpenSSH. The node
		is then expected to also request <code>reversePort + 1</code> for reverse
		forwarding to port <code>8080</code> on <code>localhost</code>, for
		tunneling HTTP traffic back tothe node. This would be like the node
		passing <code>-R 127.0.0.1:reversePort+1:localhost:8080</code> via OpenSSH.</td>
	</tr>
	<tr>
		<th><code>startInstructionId</code></th>
		<td>The SolarNetwork instruction ID for the <code>StartRemoteSsh</code>
		instruction queued for the node. This ID can be used to query on the
		status of this instruction, and know if the node successfully connected
		to SolarSSH or not.</td>
	</tr>
	<tr>
		<th><code>stopInstructionId</code></th>
		<td>The SolarNetwork instruction ID for the <code>StopRemoteSsh</code>
		instruction queued for the node. This ID can be used to query on the
		status of this instruction, and know if the node successfully disconnected
		to SolarSSH or not.</td>
	</tr>
	<tr>
		<th><code>established</code></th>
		<td>A boolean that gets set to <code>true</code> when the node
		successfully connects and authenticates to SolarSSH.</td>
	</tr>
</table>

## Start session

This method will enqueue a `StartRemoteSsh` instruction for the session's node.
See the [webterminal][webterm-start] source for an example of invoking this
endpoint.

After this method returns, clients can invoke the [View
instruction](SolarUser-API#view-instruction) endpoint on SolarNetwork directly
to find out if the instruction has been handled correctly by the node. Once the
[instruction state](SolarUser-API-enumerated-types#node-instruction-state-type)
reaches the <code>Completed</code> state, the SSH connection will be ready for
use and the [HTTP proxy](#solarnode-http-proxy) and [websocket
shell](#websocket-remote-shell) can be used. See the [webterminal][webterm-wait]
source for an example of polling for the <code>Completed</code> instruction
state.

### Start session request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/ssh/session/<code>{sessionId}</code>/start</td>
	</tr>
	<tr>
		<th><code>sessionId</code></th>
		<td>A path variable containing the ID of the session (originally returned
		from the <a href="#createsession">Create session</a> endpoint).</td>
	</tr>
	<tr>
		<th><code>X-SN-PreSignedAuthorization</code></th>
		<td>A HTTP header containing a SNWSv2 authorization header value for making
		a <code>POST</code> request to the SolarUser <a href="SolarUser-API#queue-instruction">Queue
		instruction</a> API. The <code>nodeId</code> in the authorized request must be the
		same node ID value in the session. The <code>topic</code> in the authorized
		request must be <code>StartRemoteSsh</code>.
		</td>
	</tr>
	<tr>
		<th><code>X-SN-Date</code></th>
		<td>A HTTP header containing the the date used in the <code>X-SN-PreSignedAuthorization</code>
		value.</td>
	</tr>
</table>

For the <code>X-SN-PreSignedAuthorization</code> authorization, the order of the
instruction parameters in the authorized request must be:

 1. `host` - the `host` from the session
 2. `user` - the `sessionId` from the session
 3. `port` - the `port` from the session
 4. `rport` - the `reversePort` from the session


### Start session response

The response includes a [session][session-resp] object.


## Stop session

This method will enqueue a `StopRemoteSsh` instruction for the session's node.
See the [webterminal][webterm-stop] source for an example of invoking this
endpoint. Once this method is invoked, the session is invalidated and subsequent
use of the session will fail.

### Stop session request

<table>
	<tr>
		<th>GET</th>
		<td>/api/v1/ssh/session/<code>{sessionId}</code>/stop</td>
	</tr>
	<tr>
		<th><code>sessionId</code></th>
		<td>A path variable containing the ID of the session (originally returned
		from the <a href="#createsession">Create session</a> endpoint).</td>
	</tr>
	<tr>
		<th><code>X-SN-PreSignedAuthorization</code></th>
		<td>A HTTP header containing a SNWSv2 authorization header value for making
		a <code>POST</code> request to the SolarUser <a href="SolarUser-API#queue-instruction">Queue
		instruction</a> API. The <code>nodeId</code> in the authorized request must be the
		same node ID value in the session. The <code>topic</code> in the authorized
		request must be <code>StopRemoteSsh</code>.</td>
	</tr>
	<tr>
		<th><code>X-SN-Date</code></th>
		<td>A HTTP header containing the the date used in the <code>X-SN-PreSignedAuthorization</code>
		value.</td>
	</tr>
</table>

For the <code>X-SN-PreSignedAuthorization</code> authorization, the order of the
instruction parameters in the authorized request must be:

 1. `host` - the `host` from the session
 2. `user` - the `sessionId` from the session
 3. `port` - the `port` from the session
 4. `rport` - the `reversePort` from the session


### Stop session response

The response includes a [session][session-resp] object.


# SolarNode HTTP proxy

Once a session has been started, then SolarSSH will expose a HTTP reverse proxy
at `/nodeproxy/:sessionId/` that forwards all requests to the node's HTTP
server. That URL is <em>publicly</em> available and does not require any
authentication itself. However the node HTTP server by default shows the setup
GUI, which requires authentication to access. The proxy URL can thus be shared
with other administrators freely, and they can administer the node as long as
they have credentials to access the node setup GUI.

The HTTP proxy is valid as long as the session is valid. Once the session is
[stopped](#stop-session) the HTTP proxy will be closed.

See the [webterminal][webterm-nodeproxy] source for an example of exposing the
HTTP proxy to the browser.


# Websocket remote shell

Once a session has been started, then SolarSSH will expose a websocket
connection at `/ssh?sessionId=:sessionId`. The session ID must be passed as the
<code>sessionId</code> query parameter of the connect URL and a protocol of
<code>solarssh</code>. See the [webterminal][webterm-ws-open] source for an
example of opening a remote shell websocket connection.

Once the websocket is connected, then the browser must first send a text message
with a JSON payload containing an object with the following properties outlined
below. See the [webterminal][webterm-ws-auth] source for an example of
authenticating the remote shell websocket connection.

An example JSON payload looks like this:

```json
{
  "cmd": "attach-ssh",
  "data": {
    "authorization": "SNWS2 Credential=0934jLKdjd09d7809djd,SignedHeaders=host;x-sn-date,Signature=910d03505e32dd96a6e1ba60f43a1455335701347249c03c5c93dc495d244ee8",
    "authorization-date": 1498685326942,
    "cols": 100,
    "lines": 24,
    "password": "solar",
    "term": "xterm",
    "username": "solar"
  }
}
```

<table>
	<tr>
		<th><code>cmd</code></th>
		<td>The literal string <code>attach-ssh</code>.</td>
	</tr>
	<tr>
		<th><code>data</code></th>
		<td>A nested object with authentication details and optional terminal settings.</td>
	</tr>
</table>

The <code>data</code> authentication object <em>must</em> contain the following
properties:

<table>
	<tr>
		<th><code>authorization</code></th>
		<td>A string containing a SNWSv2 authorization HTTP header value for making
		a <code>GET</code> request to the SolarUser <a href="SolarUser-API#get-node-metadata">Get
		node metadata</a> endpoint. The <code>nodeId</code> in the authorized request must be the
		same node ID value in the session.</td>
	</tr>
	<tr>
		<th><code>authorization-date</code></th>
		<td>The date used in <code>authorization</code> as a number, as milliseconds since the epoch.</td>
	</tr>
	<tr>
		<th><code>username</code></th>
		<td>A string node SSH username to use when attaching the remote shell terminal.</td>
	</tr>
	<tr>
		<th><code>password</code></th>
		<td>A string node SSH password to use when attaching the remote shell terminal.</td>
	</tr>
</table>

In addition, the following optional properties <em>may</em> be provided:

<table>
	<tr>
		<th><code>term</code></th>
		<td>A string value to pass as the remote shell terminal type. Defaults to <code>xterm</code>.</td>
	</tr>
	<tr>
		<th><code>cols</code></th>
		<td>A number for the number of columns to use for the remote shell terminal. Defaults to <code>80</code>.</td>
	</tr>
	<tr>
		<th><code>lines</code></th>
		<td>The number of lines to use for the remote shell terminal. Defaults to <code>24</code>.</td>
	</tr>
	<tr>
		<th><code>width</code></th>
		<td>A number width in pixels to use for the remote shell terminal. Defaults to <code>640</code>.</td>
	</tr>
	<tr>
		<th><code>height</code></th>
		<td>>A number height in pixels to use for the remote shell terminal. Defaults to <code>480</code>.</td>
	</tr>
	<tr>
		<th><code>environment</code></th>
		<td>An object whose key/value pairs will be passed as environment variables on the remote shell.</td>
	</tr>
</table>



 [solarssh]: https://github.com/SolarNetwork/solarnetwork-mysolarnode/tree/master/solarssh
 [StartRemoteSsh]: https://github.com/SolarNetwork/solarnetwork/wiki/SolarUser-API-enumerated-types#startremotessh
 [xterm.js]: https://xtermjs.org/
 [xterm.js-attach]: https://xtermjs.org/docs/api/addons/attach/
 [snws2]: SolarNet-API-authentication-scheme-V2
 [sn-d3]: https://github.com/SolarNetwork/solarnetwork-d3/
 [sn-d3-compute-auth]: https://github.com/SolarNetwork/solarnetwork-d3/blob/3e2730e4314d978d169ad334578c14a85d3226a8/src/net/sec.js#L305-L395
 [session-resp]: #create-session-response
 [webterm-create]: https://github.com/SolarNetwork/solarnetwork-mysolarnode/blob/f1f5931d5a2eb155ef9e59818cadff10d5582b6e/solarssh-webterminal/web/solarssh.js#L237-L255
 [webterm-start]: https://github.com/SolarNetwork/solarnetwork-mysolarnode/blob/f1f5931d5a2eb155ef9e59818cadff10d5582b6e/solarssh-webterminal/web/solarssh.js#L269-L290
 [webterm-stop]: https://github.com/SolarNetwork/solarnetwork-mysolarnode/blob/f1f5931d5a2eb155ef9e59818cadff10d5582b6e/solarssh-webterminal/web/solarssh.js#L305-L330
 [webterm-wait]: https://github.com/SolarNetwork/solarnetwork-mysolarnode/blob/f1f5931d5a2eb155ef9e59818cadff10d5582b6e/solarssh-webterminal/web/solarssh.js#L343-L395
 [webterm-nodeproxy]: https://github.com/SolarNetwork/solarnetwork-mysolarnode/blob/f1f5931d5a2eb155ef9e59818cadff10d5582b6e/solarssh-webterminal/web/solarssh.js#L157-L160
 [webterm-ws-open]: https://github.com/SolarNetwork/solarnetwork-mysolarnode/blob/f1f5931d5a2eb155ef9e59818cadff10d5582b6e/solarssh-webterminal/web/solarssh.js#L430-L437
 [webterm-ws-auth]: https://github.com/SolarNetwork/solarnetwork-mysolarnode/blob/f1f5931d5a2eb155ef9e59818cadff10d5582b6e/solarssh-webterminal/web/solarssh.js#L440-L465
