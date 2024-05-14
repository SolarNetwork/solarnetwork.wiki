SolarNetwork exposes some web service methods for use by developers wishing to create applications
that integrate with SolarNetwork.

# API Explorer

Use the [API Explorer][api-explorer] to try out the SolarNetwork API, which has API templates to
help you form appropriate API calls.

# JavaScript library

Use the [solarnetwork-api-core][sn-api-core] JavaScript library to help you use the SolarNetwork
API in web applications.

Use the [solarnetwork-datum-loader][sn-datum-loader] JavaScript library to help you query datum
streams using the [SolarQuery API][solarquery-qpi].

Use the [solarnetwork-control-toggler][sn-control-toggler] JavaScript library to help you manage and
monitor a SolarNode control using the [SolarUser API][solaruser-api].

## JavaScript examples

Here are some examples that demonstrate using the SolarNetwork API:

| Example | Description |
|:--------|:------------|
| [Chart using TypeScript and Billboard.js][typescript-chart-billboard] | TypeScript project that demonstrates using the `solarnetwork-api-core` package to make authenticated API calls that drive the generation of an area chart using the billboard.js library. |
| [Control Toggler using TypeScript][typescript-control-toggler] | TypeScript project that demonstrates using the `solarnetwork-control-toggler` package to make authenticated API calls to manage and monitor a SolarNode control. |
| [Datum Loader using TypeScript][typescript-datum-loader] | TypeScript project that demonstrates using the `solarnetwork-datum-loader` package to make authenticated API calls to fetch large data sets from SolarNetwork. |
| [Datum Loader CLI][node-datum-loader] | NodeJS CLI app that demonstrates using the `solarnetwork-datum-loader` package to make authenticated API calls to fetch large data sets from SolarNetwork in a NodeJS environment. |

# SolarNetwork API access

For information on the URLs needed to access SolarNetwork services, see the [SolarNet API
access](SolarNet-API-access) page.

# SolarNetwork API authentication

Some web services require authentication. All SolarNetwork applications use the same authentication
scheme, detailed on the [SolarNet API authentication](SolarNet-API-authentication-scheme-V2) page.

# SolarIn API

The **SolarIn** application exposes methods for posting the data collected by SolarNodes. See the
[SolarIn API](SolarIn-API) page for more details.

# SolarQuery API

The **SolarQuery** application exposes methods for querying the data collected by SolarNodes. See
the [SolarQuery API](SolarQuery-API) page for more details.

# SolarUser API

The **SolarUser** application exposes methods for manipulating SolarNodes and managing SolarNetwork
resources. See the [SolarUser API](SolarUser-API) page for more details.

[api-explorer]: https://go.solarnetwork.net/dev/api/
[node-datum-loader]: https://github.com/SolarNetwork/solarnetwork-example-node-datum-loader/
[sn-api-core]: https://www.npmjs.com/package/solarnetwork-api-core
[sn-control-toggler]: https://www.npmjs.com/package/solarnetwork-control-toggler
[sn-datum-loader]: https://www.npmjs.com/package/solarnetwork-datum-loader
[solarquery-api]: https://github.com/SolarNetwork/solarnetwork/wiki/SolarQuery-API
[solaruser-api]: https://github.com/SolarNetwork/solarnetwork/wiki/SolarUser-API
[typescript-chart-billboard]: https://github.com/SolarNetwork/solarnetwork-example-ts-chart-billboard/
[typescript-control-toggler]: https://github.com/SolarNetwork/solarnetwork-example-ts-control-toggler/
[typescript-datum-loader]: https://github.com/SolarNetwork/solarnetwork-example-ts-datum-loader/
