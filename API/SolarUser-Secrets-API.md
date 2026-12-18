The SolarUser Secrets API provides methods to manage account-wide sensitive passwords for use by
other systems within SolarNetwork, such as [Cloud Integration
expressions](Cloud-Integrations-Expressions#user-secret-functions).

# Overview

The SolarUser Secrets API works by using public-key cryptography to encrypt sensitive information,
like passwords to remote systems, before storing it within SolarNetwork. You first upload one or
more public and private _key pairs_ to SolarNetwork, which stores them in a _key store_ encrypted
with a password you provide. The password you provide is stored securely in a separate _secret
store_. Once you have saved a _key pair_ you can then upload _secrets_ that specify which key pair
it should be encrypted with, and SolarNetwork then uses that key pair's public key to encrypt the
secret value before saving it.

When a system within SolarNetwork needs to use a secret value, it looks up the appropriate _key
pair_ to use, then gets the password needed to decrypt its _key store_ from the _secret store_, then
decrypts the _key store_ to obtain its _private key_ which it then uses to decrypt the secret value.


# Security details

SolarNetwork takes security seriously; this section provides more detail on the mechanisms outlined
in the previous overview section.

## Key pair storage (key store)

When you upload a key pair, you also provide a password. SolarNetwork takes the password provided
and derives a **key store encryption key** using the
[HMAC+SHA256](http://en.wikipedia.org/wiki/Hash-based_message_authentication_code) digest algorithm.
The key pair is then copied into a [PKCS#12](https://en.wikipedia.org/wiki/PKCS_12) **key store**
archive as a self-signed X.509 certificate, encrypted with that key store encryption key.
SolarNetwork then saves the key store to its internal database. The key store encryption key is then
saved to the **secret store** (see the next section).

With this procedure, SolarNetwork does not store the actual password you provided with the key pair, only
a one-way digested derivation of it.

## Key store encryption key storage (secret store)

The **key store encryption key** defined in the previous section is saved to the [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html).

## Secret value encryption

Secret values are encrypted first using [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) in [GCM](https://en.wikipedia.org/wiki/Galois/Counter_Mode) mode, using a randomly-generated password. The random password and encrypted secret value are then both encrypted   using the public key of the specified key pair, using the [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) algorithm. This final encrypted secret value is then saved to SolarNetwork's internal database.

In order to decrypt a secret value, SolarNetwork must first decrypt the key store associated
with the secret, using the key store encryption key obtained from the secret store (AWS Secrets Manager).
Then SolarNetwork can decrypt the encrypted secret value using the private key of the key pair stored
in the key store. That produces the randomly generated AES password and AES-encrypted secret value, so SolarNetwork can then perform the final AES decryption and return the original plain secret value.


# Date formatting

For endpoints that return timestamp values (full date and time) the timestamps will be rendered as
string values using the ISO 8601 timestamp format `YYYY-MM-dd HH:mm:ss.SSSSSS'Z'` in the UTC time
zone using a space delimiter between the date and time values, for example `2020-03-01
10:30:49.346827Z`. The fractional second can contain up to 6 digits for nanosecond level precision,
and will only display up to the precision set in the timestamp. That means the fractional seconds
might not appear if the timestamp has no fractional seconds.

For endpoints that accept timestamp values, the same ISO 8601 timestamp format is required, however
the fractional seconds may be omitted. For example `2020-03-01 10:30:49Z` is a valid value.
Alternatively the ISO 8601 form using a `T` delimiter between the date and time values can be used,
for example `2020-03-01T10:30:49Z`. Alternatively a millisecond Unix epoch number value can be used,
for example `1583058649000`.


# API Endpoints

The following endpoint paths are all relative to the base path `/solaruser/api/v1/sec/user/secrets`.

| API group | Description |
|:----------|:------------|
| [`/key-pair`](#key-pairs) | Key pair management |
| [`/secret`](#secrets) | Secret management |


# Key pairs

Key pairs are RSA public/private keys, identified by a unique name. The public key is used for
encryption; the private key is used for decryption. SolarNetwork stores each key pair in an
encrypted form, using a password that you provide when saving the key pair in SolarNetwork.


## Key pair endpoints

The following endpoint paths are all relative to the base path `/solaruser/api/v1/sec/user/secrets`.

| Verb     | Endpoint | Description |
|:---------|:---------|:------------|
| `POST`   | [`/key-pair`](#key-pair-save) | Save a key pair |
| `GET`    | [`/key-pair`](#key-pair-list) | List key pairs |
| `DELETE` | [`/key-pair`](#key-pair-delete) | Delete a key pair |


## Key pair save

This method creates or updates a KeyPair entity. An `application/json` request body must be provided with
the details to save.

| POST | `/solaruser/api/v1/sec/user/secrets/key-pair` |
| :-- | :--- |

The request body must be a JSON object with the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `key` | String | The account-wide unique name for the key pair. |
| `keyPem`    | String | PEM-encoded key pair data. |
| `password` | String | A password to encrypt the key pair with. |

For example:

```json
{
  "key": "c2c/i9n",
  "keyPem": "-----BEGIN RSA PRIVATE KEY-----\nMIICXgIBAAKBgQDG5hIi3Ul9NouUAZsC1Wld3YyR0h2Qg61vry1faabnjOqn1tWE...\n-----END RSA PRIVATE KEY-----",
  "password": "foobar"
}
```

> :point_up: **Note** that the PEM encoded key information must be provided in _unencrypted_ form.
> The `password` value will be used by SolarNetwork to encrypt the key pair.

The response will be a [KeyPair entity](#keypair-entity) object.

### Generating PEM key values

One method of generating a suitable `keyPem` value is to use OpenSSL, like this:

```sh
openssl genrsa 1024
```

That will output a suitable `keyPem` value. Another method is to use OpenSSH, like this:

```sh
ssh-keygen -m PEM -t rsa -b 1024 -f my-key.pem
```

> :point_up: When asked to enter a passphrase, just type <kbd>Enter</kbd> to save the key in
> unencrypted form, which is what SolarNetwork requires.
>
> Also note that this command will generate a `my-key.pem.pub` file, which you will not need.


## Key pair list

This method returns a list of KeyPair entities matching an optional search criteria.

| GET | `/solaruser/api/v1/sec/user/secrets/key-pair` |
| :-- | :--- |
| `key`    | The name of the key pair to match. |
| `keys`   | A comma-delimited list of names to match (logical OR). |
| `offset` | Optional starting result offset. Defaults to `0`. |
| `max`    | Optional maximum result count, or unlimited if not provided. |

### Key pair list response

The response will be a [paged results][paged-results] list of [KeyPair entity](#keypair-entity) objects.

An example response looks like:

```json
{
  "success": true,
  "data": {
    "totalResults": 1,
    "startingOffset": 0,
    "returnedResultCount": 1,
    "results": [
      {
        "userId": 123,
        "key": "c2c/i9n",
        "created": "2025-03-23 00:35:09.383563Z",
        "modified": "2025-03-23 00:35:09.383563Z"
      }
    ]
  }
}
```

### KeyPair entity

A KeyPair entity is an object with the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `userId`      | Number  | The SolarNetwork account ID that owns the entity. |
| `key`         | String  | A unique name assigned to the entity. |
| `created`     | String  | The creation [date](#date-formatting). |
| `modified`    | String  | The modification [date](#date-formatting). |

:point_up: Note the key store data is not returned by the API.


## Key pair delete

This method deletes a KeyPair entity. :warning: This will also invalidate all secrets
associated with the key pair.

| DELETE | `/solaruser/api/v1/sec/user/secrets/key-pair` |
| :-- | :--- |
| `key` | The name of the key pair to delete. |

The response will be a simple success or failure message.


# Secrets

Secrets are small data values (like passwords) that are saved in an encrypted form, using a [KeyPair](#key-pairs) entity to encrypt and decrypt them.


## Secret endpoints

The following endpoint paths are all relative to the base path `/solaruser/api/v1/sec/user/secrets`.

| Verb     | Endpoint | Description |
|:---------|:---------|:------------|
| `POST`   | [`/secret`](#secret-save) | Save a secret |
| `GET`    | [`/secret`](#secret-list) | List secrets |
| `DELETE` | [`/secret`](#secret-delete) | Delete a secret |


## Secret save

This method creates or updates a Secret entity. An `application/json` request body must be provided
with the details to save.

| POST | `/solaruser/api/v1/sec/user/secrets/secret` |
| :-- | :--- |

The request body must be a JSON object with the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `topic` | String | A reference to a [KeyPair entity](#keypair-entity) `key` value. |
| `key` | String | The name for the secret, unique within its topic. |
| `secretBase64` | String | The secret value as a Base64-encoded string. |
| `secretHex` | String | The secret value as a hex-encoded string. |
| `secretValue` | String | The secret value as a string. |

> :point_up: Only **one** `secret*` propery needs to be provided. The different properties
> are supported so you can provide the secret value in the most suitable format.

For example:

```json
{
  "topic": "c2c/i9n",
  "key": "my-service-password",
  "secretValue": "foobar"
}
```

The response will be a [Secret entity](#secret-entity) object.


## Secret list

This method returns a list of Secret entities matching optional search criteria.

| GET | `/solaruser/api/v1/sec/user/secrets/secret` |
| :-- | :--- |
| `topic`  | A topic to match. |
| `topics` | A comma-delimited list of topics to match (logic OR). |
| `key`    | The name of the secret to match. |
| `keys`   | A comma-delimited list of names to match (logical OR). |
| `offset` | Optional starting result offset. Defaults to `0`. |
| `max`    | Optional maximum result count, or unlimited if not provided. |

### Secret list response

The response will be a [paged results][paged-results] list of [Secret entity](#secret-entity) objects.

An example response looks like:

```json
{
  "success": true,
  "data": {
    "totalResults": 1,
    "startingOffset": 0,
    "returnedResultCount": 1,
    "results": [
      {
        "userId": 123,
        "topic": "c2c/i9n",
        "key": "my-service-password",
        "created": "2025-03-23 00:46:49.132139Z",
        "modified": "2025-03-23 00:46:49.132139Z"
      }
    ]
  }
}
```

:point_up: Note the secret value is not returned by the API.

### Secret entity

A Secret entity is an object with the following properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `userId`      | Number  | The SolarNetwork account ID that owns the entity. |
| `topic`       | String  | A reference to a [KeyPair entity](#keypair-entity) `key` value. |
| `key`         | String  | A name assigned to the entity, unique within its topic. |
| `created`     | String  | The creation [date](#date-formatting). |
| `modified`    | String  | The modification [date](#date-formatting). |


## Secret delete

This method deletes a Secret entity.

| DELETE | `/solaruser/api/v1/sec/user/secrets/secret` |
| :-- | :--- |
| `topic` | The topic of the secret to delete. |
| `key` | The name of the secret to delete. |

The response will be a simple success or failure message.



[paged-results]: SolarQuery-API-global-objects#paged-results-object
