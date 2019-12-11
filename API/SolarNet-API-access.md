SolarNetwork is managed and hosted by the non-profit charity [SolarNetwork Foundation][snf]. The
service aims to be free to use for non-commercial purposes. Funding is done via low-cost 
monthly subscriptions. If you'd like to support SolarNetwork, or wish to use the service for
commercial purposes, please get in touch via email at info@solarnetwork.net.

# SolarNetwork API service URLs

| Service | URL | Description |
|------|----------|-------------|
| [SolarFlux WebSocket][solarflux] | wss://flux.solarnetwork.net | MQTT over WebSocket access to SolarNode data. |
| [SolarFlux][solarflux] | mqtts://fluxion.solarnetwork.net:8885 | MQTT access to SolarNode data. |
| [SolarFlux Input][solarflux] | mqtts://influx.solarnetwork.net:8884 | MQTT access for SolarNode <-> SolarFlux integration. |
| [SolarIn][solarin] | https://in.solarnetwork.net/solarin | API access for SolarNodes to post data to. |
| [SolarIn MQTT][solarin-mqtt] | mqtts://queue.solarnetwork.net:8883 | MQTT access for SolarNode <-> SolarIn integration. |
| [SolarQuery][solarquery] | https://data.solarnetwork.net/solarquery | API access to data posted by SolarNodes. |
| [SolarQuery Proxy][solarquery-proxy] | https://query.solarnetwork.net/solarquery | Caching proxy API access to data posted by SolarNodes. |
| [SolarUser][solaruser] | https://data.solarnetwork.net/solaruser | SolarNetwork [account management][solaruser-mgmt], and API access for to account management. |


[snf]: https://solarnetwork.org.nz/
[solarin]: SolarIn-API
[solarin-mqtt]: SolarIn-MQTT
[solarflux]: SolarFlux-API
[solarquery]: SolarQuery-API
[solarquery-proxy]: SolarQuery-Caching-Proxy
[solaruser]: SolarUser-API
[solaruser-mgmt]: https://data.solarnetwork.net/solaruser/
