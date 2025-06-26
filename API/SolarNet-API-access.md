SolarNetwork is managed and hosted by the non-profit charity [SolarNetwork Foundation][snf]. The
service aims to be free to use for non-commercial purposes. Funding is done via low-cost
monthly subscriptions. If you'd like to support SolarNetwork, or wish to use the service for
commercial purposes, please get in touch via email at info@solarnetwork.net.

# SolarNetwork API service URLs

| Service | URL | Description |
|------|----------|-------------|
| [SolarDIN][solardin] | https://din.solarnetwork.net | Datum Input Endpoint API for non-native data ingestion. |
| [SolarFlux WebSocket][solarflux] | wss://flux.solarnetwork.net | MQTT over WebSocket access to SolarNode data. |
| [SolarFlux][solarflux] | mqtts://fluxion.solarnetwork.net:8885 | MQTT access to SolarNode data. |
| [SolarFlux Input][solarflux] | mqtts://influx.solarnetwork.net:8884 | MQTT access for SolarNode <-> SolarFlux integration. |
| [SolarIn][solarin] | https://in.solarnetwork.net/solarin | HTTP access for SolarNode <-> SolarIn integration. |
| [SolarIn MQTT][solarin-mqtt] | mqtts://queue.solarnetwork.net:8883 | MQTT access for SolarNode <-> SolarIn integration. |
| [SolarQuery][solarquery] | https://data.solarnetwork.net/solarquery | API access to data posted by SolarNodes. |
| [SolarQuery Proxy][solarquery-proxy] | https://query.solarnetwork.net/solarquery | Caching proxy API access to data posted by SolarNodes. |
| [SolarSSH Client Direct][solarssh-direct] | ssh.solarnetwork.net:9022 | Direct SSH client access for SolarSSH. |
| [SolarSSH Client Websocket][solarssh-web] | https://ssh.solarnetwork.net:8433 | Websocket client access to SolarSSH. |
| SolarSSH Node | ssh.solarnetwork.net:8022 | SSH access for SolarNode <-> SolarSSH integration. |
| [SolarUser][solaruser] | https://data.solarnetwork.net/solaruser | SolarNetwork [account management][solaruser-mgmt], and API access for account management. |

# Site network firewall requirements for SolarNode

SolarNode **never** requires an inbound (internet to node) connection. The following **outbound** rules (node to internet) are used:

| Port | Destination | Description |
|:-----|:------------|:------------|
| 443  | in.solarnetwork.net | HTTP integration to SolarIn API |
| 443  | data.solarnetwork.net | HTTP integration to SolarUser API |
| 8022 | ssh.solarnetwork.net | SSH management connection to SolarSSH |
| 8883 | queue.solarnetwork.net | MQTT integration to SolarIn. Required for real-time data collection and controls, but can be disabled for HTTP-only batch-style integration (only recommended in specialized scenarios) |
| 8884 | influx.solarnetwork.net | MQTT integration to SolarFlux. Required for SolarFlux integration only. If SolarFlux is not used, this port is not required. |


[snf]: https://solarnetwork.org.nz/
[solardin]: Datum-Input-Endpoint
[solarin]: SolarIn-API
[solarin-mqtt]: SolarIn-MQTT
[solarflux]: SolarFlux-API
[solarquery]: SolarQuery-API
[solarquery-proxy]: SolarQuery-Caching-Proxy
[solarssh-direct]: SolarSSH-Guide#direct-connection
[solarssh-web]: SolarSSH-Guide#websocket-connection
[solaruser]: SolarUser-API
[solaruser-mgmt]: https://data.solarnetwork.net/solaruser/
