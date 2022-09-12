SolarNetwork provides an [Open Smart Charging Protocol][oscp] (OSCP) 2.0 Flexibility Provider
service that OSCP compliant Capacity Provider and Capacity Optimizer systems can integrate with,
in order to manage real-time electrical grid demand response functionality.

The following acronyms are used throughout the OSCP documentation in SolarNetwork:

| Acronym | Meaning |
|:--------|:--------|
| **FR**  | A **Flexibility Resource** or _asset_, is a device that produces or consumes electric energy, such as Charging Stations, PV panels, (stationary) batteries, etc. |
| **CP**  | A **Capacity Provider** system, that integrates with the SolarNetwork OSCP Flexibility Provider API. The CP manages the actual energy used or provided by the Flexibility Resources with respect to a wider electrical grid. The CP issues energy capacity forecasts to SolarNetwork, which are forwarded to an associated CO for potential load balancing action outcomes. |
| **CO**  | A **Capacity Optimizer** system, that integrates with the SolarNetwork OSCP Flexibility Provider API. The CO is responsible for analyzing and optimizing energy usage, and issuing instructions to SolarNetwork for executing any energy management tasks. |
| **FP**  | A **Flexibility Provider** system, in this case SolarNetwork, that facilitates electrical grid load balancing outcomes in response to forecasts issued by a CP and analyzed and then actioned by a CO. |
| **CG**  | A **Capacity Group** defines a set of Flexibility Resources that can be managed by a CP and CO pairing as a single unit. |

Within SolarNetwork, the OSCP Flexibility Provider system works like this:

 * SolarNode devices represent Flexibility Resources (assets) that have energy measurements captured
   into datum streams and can be controlled via the SolarNetwork [Instruction API][instr-api]. Note
   that [OCPP chargers integrated with SolarNetwork][ocpp] can be used as Flexibility Resources!
 * The [SolarUser OSCP API](SolarUser-OSCP-API) provides an API so you can manage the credentials
   and other settings required for CP and CO systems to integrate with SolarNetwork. Each system
   integration requires both inbound and outbound credentials, as in OSCP message requests flow
   in both directions between those systems and SolarNetwork.
 * OSCP defines its own token-based HTTP authentication scheme and a mutual registration process for
   systems to integrate with each other. SolarNetwork also supports using OAuth2 access tokens in
   place of that scheme, using the OAuth2 _client credentials_ authentication flow. OAuth can be
   used for both inbound and outgoing messages.
 * A Capacity Group is what SolarNetwork uses to facilitate integration between a CP system and a
   CO system. Any number of groups can be configured, and each group operates as an independent
   integration point.


# OSCP connection

To connect a CP or CO system to SolarNetwork using OSCP, the following settings must be used:

| Setting   | Value | Description |
|:----------|:------|:------------|
| URL       | https://oscp.solarnetwork.net/oscp/fp/2.0 | The URL systems must connect to. |
| Token URL | https://auth.oscp.solarnetwork.net/oauth2/token | If OAuth2 authentication is used, this is the URL for systems to acquire access tokens from. |


# OSCP entities

Within SolarNetwork, the following entities are managed via the
[SolarUser OSCP API](SolarUser-OSCP-API):

## Capacity Provider entity

The Capacity Provider entity contains the settings necessary for SolarNetwork to communiate with
an external CP system, such as the URL and credentials to use.

See the [Capacity Provider create](SolarUser-OSCP-API#capacity-provider-create) API for details.

## Capacity Optimizer entity

The Capacity Optimizer entity contains the settings necessary for SolarNetwork to communiate with
an external CO system, such as the URL and credentials to use.

See the [Capacity Optimizer create](SolarUser-OSCP-API#capacity-optimizer-create) API for details.

## Capacity Group entity

The Capacity Group entity pairs a single CP entity with a single CO entity and defines the
settings that define how the group operates, such as the measurement reporting frequency. A group
also defines a set of Asset entities.

See the [Capacity Group create](SolarUser-OSCP-API#capacity-group-create) API for details.

## Asset entity

The Asset entity contains the settings that define a Flexibility Resource within SolarNetwork. It
contains settings like the node ID and source ID  of the asset's measurement datum stream.

See the [Asset create](SolarUser-OSCP-API#asset-create) API for details.


[instr-api]: SolarUser-API#queue-instruction
[ocpp]: OCPP
[oscp]: https://www.openchargealliance.org/protocols/oscp-20/
