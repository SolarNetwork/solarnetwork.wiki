The SolarUser Datum Input Endpoint API (DIN) provides methods to manage HTTP integration endpoint
entities within SolarNetwork, that allow arbitrary measurement data to be ingested as a datum
stream. All requests must provide a valid user authentication token. See [SolarNet API
authentication](SolarNet-API-authentication-scheme) for information on how to use authentication
tokens.

For general information about DIN support in SolarNetwork see the [Datum Input
Endpoint](Datum-Input-Endpoint) guide.

# Endpoints

| Verb     | Endpoint | Description |
|:---------|:---------|:------------|
| `POST`   | [`/user/din/credentials`](#credential-create) | Create credentials |
| `GET`    | [`/user/din/credentials`](#credential-list) | List credentials |
| `GET`    | [`/user/din/credentials/{credentialId}`](#credential-view) | View credential |
| `PUT`    | [`/user/din/credentials/{credentialId}`](#credential-update) | Update credential |
| `DELETE` | [`/user/din/credentials/{credentialId}`](#credential-delete) | Delete credential |
| `POST`   | [`/user/din/credentials/{credentialId}/enabled/{enabled}`](#credential-update-enabled) | Update credential enabled status |


# Date formatting

For endpoints that return timestamp values (full date and time) the timestamps will be rendered as
string values using the ISO 8601 timestamp format `YYYY-MM-dd HH:mm:ss.SSSSSS'Z'` in the UTC time
zone, for example `2020-03-01 10:30:49.346827Z`. The fractional second can contain up to 6 digits
for nanosecond level precision, and will only display up to the precision set in the timestamp. That
means the fractional seconds might not appear if the timestamp has no fractional seconds.

For endpoints that accept timestamp values, the same ISO 8601 timestamp format is required, however
the fractional seconds may be omitted. For example `2020-03-01 10:30:49Z` is a valid value.


# Credentials

Credential entities define username and password details that can be associated with
[Endpoint Authorizations](#endpoint-authorizations). A single Credential can be associated with
any number of Endpoint Authorizations, and a single Endpoint Authorization can be associated with
any number of Credentials.

## Credential create

This method creates a new Credential entity. An `application/json` request body must be provided with
the credential details to create.

| POST | `/solaruser/api/v1/sec/user/din/credentials` |
| :-- | :--- |

The request body accepts a Credential JSON object with the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `enabled` | Boolean | The desired enabled state of the entity. |
| `username`| String | The username. The username must be unique within your SolarNetwork account. |
| `password`| String | The password. |

For example:

```json
{"username":"my-user","password":"my-secret","enabled":true}
```

The response will be a Credential entity object that provides the ID assigned to the new Credential.
See [Credential view response](#credential-view-response) for more information. In addition a
`Location` HTTP header will be returned with the path to view the entity, for example:

```
Location: /solaruser/api/v1/sec/user/din/credentials/1
```

## Credential list

This method returns a list of Credential entities matching an optional search filter.

| GET | `/solaruser/api/v1/sec/user/din/credentials` |
| :-- | :--- |

The request body accepts a search filter JSON object with the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `credentialId`  | Number              | The ID of a credential to match. |
| `credentialIds` | Array&lt;Number&gt; | A list of credential IDs to match (logical OR). |
| `enabled`       | Boolean             | The desired enabled state to match. |

The response will be a list of Credential entity objects. See the
[Credential view response](#credential-view-response) for details.

## Credential view

This method returns a Credential entity.

| GET | `/solaruser/api/v1/sec/user/din/credentials/{credentialId}` |
| :-- | :--- |
| `credentialId` | The ID of the Credential to view. |

### Credential view response

The response will be a Credential entity object with the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `userId`       | Number  | The SolarNetwork account ID that owns the entity. |
| `credentialId` | Number  | A unique ID assigned to the entity. |
| `created`      | String  | The creation [date](#date-formatting). |
| `modified`     | String  | The modification [date](#date-formatting). |
| `enabled`      | Boolean | Enabled status indicator. Only enabled entities will be considered during authorization. |
| `username`     | String  | The username. |

> :warning: **Note** that the `password` provided when the Credential was created or updated will
> **not** be returned.

An example response looks like:

```json
{
  "success": true,
  "data": {
    "userId": 147,
    "credentialId": 2,
    "created": "2024-02-26 04:09:40.498708Z",
    "modified": "2024-02-26 04:09:40.498708Z",
    "enabled": true,
    "username": "test"
  }
}
```

## Credential update

This method updates an existing Credential entity. An `application/json` request body must be
provided with the **complete entity details** to save.

| PUT | `/solaruser/api/v1/sec/user/din/credentials/{credentialId}` |
| :-- | :--- |
| `credentialId` | The ID of the Credential to update. |


The request body accepts a Credential JSON object as specified in the
[Credential create](#credential-create) method.

## Credential delete

This method deletes a Credential entity. All Endpoint Authorization entities associated with the
entity will be deleted as well.

| DELETE | `/solaruser/api/v1/sec/user/din/credentials/{credentialId}` |
| :-- | :--- |
| `credentialId` | The ID of the Credential to delete. |

## Credential update enabled

This method updates the enabled status of a Credential entity.

| POST | `/solaruser/api/v1/sec/user/din/credentials/{credentialId}/enabled/{enabled}` |
| :-- | :--- |
| `credentialId` | The ID of the Credential to update. |
| `enabled` | The desired enabled state to set. |
